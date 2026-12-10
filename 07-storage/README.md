# Part 7: Storage

Container files disappear when the container restarts. For data that must survive, Kubernetes separates the disk from the Pod that uses it.

| Object | Who creates it | Meaning |
| --- | --- | --- |
| Volume (`emptyDir`, `configMap`, `hostPath`) | You, inside the Pod spec | Lives as long as the Pod (`emptyDir`) or maps something existing |
| PersistentVolume (PV) | Admin, or automatically | A piece of real storage in the cluster |
| PersistentVolumeClaim (PVC) | You | A request for storage of a size and access mode |
| StorageClass | Admin | A recipe for creating PVs on demand (dynamic provisioning) |

A PVC binds to a matching PV. Your Pod then mounts the PVC by name. With a StorageClass, creating the PVC makes the PV for you. kind ships a default StorageClass named `standard` that stores data on the node.

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: data
spec:
  accessModes: [ReadWriteOnce]
  resources:
    requests:
      storage: 1Gi
---
apiVersion: v1
kind: Pod
metadata:
  name: writer
spec:
  containers:
  - name: w
    image: busybox:1.36
    command: ["sh","-c","date >> /data/log; sleep 3600"]
    volumeMounts:
    - { name: d, mountPath: /data }
  volumes:
  - name: d
    persistentVolumeClaim: { claimName: data }
```

**Access modes**

- `ReadWriteOnce` (RWO): one node can mount it read-write.
- `ReadOnlyMany` (ROX): many nodes, read-only.
- `ReadWriteMany` (RWX): many nodes, read-write (needs a shared filesystem such as EFS or NFS).
- `ReadWriteOncePod`: exactly one Pod.

**Reclaim policy**

When you delete a PVC, `Delete` removes the underlying storage and `Retain` keeps it for an admin. Dynamic volumes default to `Delete`, so do not delete PVCs holding data you need. Volumes can be expanded if the StorageClass has `allowVolumeExpansion: true`: edit the PVC size and the volume grows.

**Scenarios**

1. **Shared emptyDir.** Task: two containers in one Pod share an `emptyDir`; one writes, the other reads. Check: reading shows the written text. Delete the Pod and confirm the data is gone.
2. **Dynamic PVC.** Task: create a 1 Gi PVC with the default StorageClass and mount it in a Pod that writes a file. Check: `k get pvc` is `Bound`, `k get pv` shows a new volume.
3. **Data survives.** Task: delete the Pod from scenario 2, create it again with the same PVC, and read the old file. Check: the file is still there.
4. **Static PV.** Task: create a PV of 500 Mi with `hostPath` `/mnt/data` and `storageClassName: manual`, then a PVC that binds to it. Check: PVC status `Bound` to your PV by name.
5. **Pending PVC.** Task: create a PVC asking for a StorageClass that does not exist and read the reason. Check: `describe pvc` explains it. Fix by using the right class.
6. **Access mode mismatch.** Task: request `ReadWriteMany` on the default class and observe the result. Explain what the cluster would need to support it.
7. **Reclaim.** Task: set a PV's reclaim policy to `Retain`, delete its PVC, and see the PV go to `Released`. Check: the data directory still exists on the node.
8. **Expand.** Task: increase a PVC from 1 Gi to 2 Gi. Check: if the class allows expansion, `k get pvc` shows the new size; if not, read the error and say what is missing.
9. **StatefulSet storage.** Task: scale a StatefulSet down to 1 and back up to 3 and confirm the old PVCs are reused. Check: same PVC names, data intact.

---

[Previous](../06-services-and-networking/README.md) | [Course index](../README.md) | [Next](../08-security-and-rbac/README.md)
