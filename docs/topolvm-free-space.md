# Freeing space in a topolvm thin pool

Runbook for a topolvm thin pool running out of space (LAB-432: the `nvme` pool on `compute-xlarge` sat at 100% and model downloads finished at the right size with zeroed regions).

## Why `rm` does not free space

topolvm PVs are thin-provisioned LVM volumes formatted XFS, mounted without `discard`. Deleting a file frees extents inside the filesystem only; the thin pool still holds those blocks until a trim. Writes to an unprovisioned thin block fail with EIO and read back as zeros, and downloaders that never call `fsync` (e.g. `hf download`) never see the error.

So: **delete → `fstrim` → verify the pool percentage dropped**. Skipping the trim frees nothing.

## 1. Detect

```promql
# Data usage per node (alerts fire at >90% for 10m, >98% for 5m)
max by (node, device_class) (topolvm_thinpool_data_percent)

# Free physical bytes per node (act below ~140 GiB on compute-xlarge, i.e. >90%)
max((100 - topolvm_thinpool_data_percent{node="compute-xlarge"}) / 100
    * topolvm_thinpool_size_bytes{node="compute-xlarge"}) / 2^30

# Metadata usage (alert at >80%)
max by (node, device_class) (topolvm_thinpool_metadata_percent)

# Used bytes of one mounted PVC
kubelet_volume_stats_used_bytes{namespace="ai", persistentvolumeclaim="models-basalt-0"}
```

The **TopoLVM Thin Pool Storage** Grafana dashboard (uid `topolvm`) shows the same panels. Alerts live in [`infrastructure/prometheus/alerts/storage-rules.yaml`](../infrastructure/prometheus/alerts/storage-rules.yaml).

Do not start a large download while a pool is above 98%.

## 2. Pre-flight: pool discards

The `lvmd` container itself ships no LVM CLI (it talks to device-mapper directly), so run the `lvm-init` image as an ephemeral container on the existing lvmd pod — it has `/usr/sbin/lvm` and inherits the pod's host `/dev` mount. No new pod is created:

```sh
LVMD=$(kubectl -n storage get pod -l app.kubernetes.io/name=topolvm,app.kubernetes.io/component=lvmd -o jsonpath='{.items[?(@.spec.nodeName=="compute-xlarge")].metadata.name}')
kubectl -n storage debug pod/"$LVMD" --image=ghcr.io/mmontes11/lvm-init:v0.1.0 --target=lvmd -i --tty -- sh
# inside the ephemeral container:
lvm lvs -o lv_name,lv_size,data_percent,metadata_percent,discards topolvm
exit
kubectl -n storage debug pod/"$LVMD" --cleanup
```

Expect one row per LV, including `pool0` with a `data_percent` matching the Prometheus metric and `discards` set to `passdown` or `nopassdown` — TopoLVM creates the pool with a plain `lvcreate -T` and no `--discards` option, so the LVM default `passdown` applies. If `pool0` shows `ignore` (changed out of band), `fstrim` reclaims nothing: stop and fix it first (`lvm lvchange --discards nopassdown topolvm/pool0`, may need a maintenance window). Keep `$LVMD` set — step 6 reuses it.

## 3. Clean up via the running pod (no new pods)

Use `kubectl exec` into the pod that already mounts the volume. The Ubuntu-based images (basalt, llamacpp, comfyui) ship `fstrim` (util-linux, `/usr/sbin/fstrim`). Scale the workload up first if its pod is not running.

| Volume | Pod / container | Mount | PVC |
| --- | --- | --- | --- |
| `models-basalt-0` | `basalt-0` / `basalt` | `/models` | `ai/models-basalt-0` |
| `models-llamacpp-0` | `llamacpp-0` / `llama-server` | `/models` | `ai/models-llamacpp-0` |
| `comfyui-models` | `comfyui` pod | `/app/models` | `ai/comfyui-models` |

```sh
# Confirm the binary and the mount, then list what is there
kubectl -n ai exec basalt-0 -c basalt -- command -v fstrim
kubectl -n ai exec basalt-0 -c basalt -- df -h /models
kubectl -n ai exec basalt-0 -c basalt -- sh -c 'du -h --max-depth=2 /models | sort -hr | head -30'

# Delete only files you are sure are unused, then trim the same mount
kubectl -n ai exec basalt-0 -c basalt -- rm -rf /models/jesdga/Gemma-4-Basalt
kubectl -n ai exec basalt-0 -c basalt -- fstrim -v /models
```

Notes:

- `comfyui` and `basalt` hold exclusive DRA claims on the single GPU: scale `basalt` to 0 before scaling `comfyui` up, and vice versa.
- `fstrim` needs `CAP_SYS_ADMIN`. If it returns `Permission denied`, the pod cannot trim; do not force it — use the PVC-deletion path in step 5 instead.
- After deleting a corrupt pack, re-download it and check the sha256 (basalt packs never hash-verify on load):

```sh
sha256sum /models/jesdga/*/*.basalt
# gemma 47b5c5a4fcabee663544a4a6b1f7551bfe780b4925b02b6f1cd0ff5ae8e2db9d
# muse  81e22de281e86879333edc91f5a0b1c9e0bbd98c58f9a6da013921260cab385e
# qwen4 09bc931b1a7b8e25...
```

## 4. Verify

Re-run the free-bytes query from step 1. Aim for data usage below 90% before starting a large download. `fstrim` reclaims blocks freed in the past too, so the first run often frees space before you delete anything.

## 5. Delete an unrecoverable PVC instead

If the volume's contents are corrupt beyond repair, deleting the PVC frees the whole thin LV immediately (`reclaimPolicy: Delete`), with no trim needed:

```sh
kubectl -n ai scale deploy comfyui --replicas=0
kubectl -n ai wait --for=delete pod -l app=comfyui --timeout=120s
kubectl -n ai delete pvc comfyui-models
```

Flux recreates the PVC empty on the next reconcile (a new thin LV uses almost no pool space until written). No `VolumeSnapshot` pins these blocks (snapshots on `compute-xlarge` are topolvm only for the old `ai/qwen` snapshot, already deleted).

## 6. Grow the pool (optional)

```sh
kubectl -n storage debug pod/"$LVMD" --image=ghcr.io/mmontes11/lvm-init:v0.1.0 --target=lvmd -i --tty -- sh
# inside the ephemeral container:
lvm vgs topolvm   # check unallocated space
lvm lvextend -L +40G topolvm/pool0   # keep spare-gb: 30 free
exit
kubectl -n storage debug pod/"$LVMD" --cleanup
```

For a permanent fix, grow the guest disk on the Proxmox host (`qm resize`), rescan the device and `pvresize` in the guest, then `lvextend` the pool.

## Prevention

- Add `mountOptions: ["discard"]` to the `topolvm` StorageClass for **new** PVs; existing PVs need a `kubectl patch pv … spec.mountOptions` plus a remount (scale the workload to 0 and back). Online discard frees whole thin chunks as files are deleted, but a periodic `fstrim` (steps 3–4) is still needed for partial chunks.
- Keep `overprovision-ratio` in view: at 30× the node advertises ~40 TiB of virtual capacity (`capacity.topolvm.io/nvme` annotation, 39.7 TiB at the incident) on a 1.39 TiB physical pool. No topolvm-scheduler is deployed, so nothing filters placement against the physical size and GPU-pinned workloads keep landing large PVCs here.
