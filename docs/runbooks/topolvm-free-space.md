# Freeing space in a topolvm thin pool

Runbook for a topolvm thin pool running out of space (LAB-432: the `nvme` pool on `compute-xlarge` sat at 100% and model downloads finished at the right size with zeroed regions).

## Why `rm` does not free space

topolvm PVs are thin-provisioned LVM volumes formatted XFS, mounted without `discard`. Deleting a file frees extents inside the filesystem only; the thin pool still holds those blocks until a trim. Writes to an unprovisioned thin block fail with EIO and read back as zeros, and downloaders that never call `fsync` (e.g. `hf download`) never see the error.

So: **delete → `fstrim` → verify the pool percentage dropped**. Skipping the trim frees nothing.

## Detect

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

## Clean up and trim from a debug pod

The `FITRIM` ioctl behind `fstrim` needs `CAP_SYS_ADMIN`, which the workload pods do not have. Trimming from them fails:

```
basalt@basalt-0:/opt/basalt$ fstrim -v /models
fstrim: /models: FITRIM ioctl failed: Operation not permitted
basalt@basalt-0:/opt/basalt$ sudo fstrim -v /models
bash: sudo: command not found
```

None of the workload images ship `sudo` either. Spin up a one-off **privileged debug pod** on the node that hosts the volume instead. The PVCs are ReadWriteOnce, which is node-scoped: a second pod on the same node can mount the same PVC alongside the workload pod, and the StatefulSet PVCs stay bound when a workload is scaled to 0 — so the debug pod works in both cases.

| Volume | PVC | Workload pod (node reference) |
| --- | --- | --- |
| `models-basalt-0` | `ai/models-basalt-0` | `basalt-0` |
| `models-llamacpp-0` | `ai/models-llamacpp-0` | `llamacpp-0` |
| `comfyui-models` | `ai/comfyui-models` | comfyui pod |

The pod must run where the volume lives (topolvm volumes are node-local); that is the workload pod's node:

```sh
kubectl -n ai get pod basalt-0 -o jsonpath='{.spec.nodeName}'
```

Create the debug pod, adjusting `nodeName`, `claimName` and `mountPath` to the volume at hand (`ubuntu:24.04` ships `fstrim`, util-linux):

```sh
kubectl -n ai apply -f - <<'EOF'
apiVersion: v1
kind: Pod
metadata:
  name: topolvm-trim
  namespace: ai
spec:
  nodeName: compute-xlarge
  containers:
  - name: trim
    image: ubuntu:24.04
    command: ["sleep", "infinity"]
    securityContext:
      privileged: true
    volumeMounts:
    - name: models
      mountPath: /models
  volumes:
  - name: models
    persistentVolumeClaim:
      claimName: models-basalt-0
EOF
kubectl -n ai wait --for=condition=Ready pod/topolvm-trim --timeout=120s
```

Inspect and delete only files you are sure are unused, then trim:

```sh
kubectl -n ai exec topolvm-trim -- df -h /models
kubectl -n ai exec topolvm-trim -- sh -c 'du -h --max-depth=2 /models | sort -hr | head -30'
kubectl -n ai exec topolvm-trim -- rm -rf /models/jesdga/Gemma-4-Basalt

kubectl -n ai exec topolvm-trim -- fstrim -v /models
# e.g.: /models: 45.6 GiB trimmed
```

Verify the pool percentage dropped (Detect above), then remove the debug pod:

```sh
kubectl -n ai delete pod topolvm-trim
```

## Prevention

- Add `mountOptions: ["discard"]` to the `topolvm` StorageClass for **new** PVs; existing PVs need a `kubectl patch pv … spec.mountOptions` plus a remount (scale the workload to 0 and back). Online discard frees whole thin chunks as files are deleted, but a periodic `fstrim` (clean-up section above) is still needed for partial chunks.
- Keep `overprovision-ratio` in view: at 30× the node advertises ~40 TiB of virtual capacity (`capacity.topolvm.io/nvme` annotation, 39.7 TiB at the incident) on a 1.39 TiB physical pool. No topolvm-scheduler is deployed, so nothing filters placement against the physical size and GPU-pinned workloads keep landing large PVCs here.
