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

The **TopoLVM Thin Pool Storage** Grafana dashboard (uid `topolvm`) shows the same panels. Alerts live in [`infrastructure/prometheus/alerts/storage-rules.yaml`](../../infrastructure/prometheus/alerts/storage-rules.yaml).

Do not start a large download while a pool is above 98%.

## 2. Clean up via the running pod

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

## Prevention

- Add `mountOptions: ["discard"]` to the `topolvm` StorageClass for **new** PVs; existing PVs need a `kubectl patch pv … spec.mountOptions` plus a remount (scale the workload to 0 and back). Online discard frees whole thin chunks as files are deleted, but a periodic `fstrim` (steps 3–4) is still needed for partial chunks.
- Keep `overprovision-ratio` in view: at 30× the node advertises ~40 TiB of virtual capacity (`capacity.topolvm.io/nvme` annotation, 39.7 TiB at the incident) on a 1.39 TiB physical pool. No topolvm-scheduler is deployed, so nothing filters placement against the physical size and GPU-pinned workloads keep landing large PVCs here.
