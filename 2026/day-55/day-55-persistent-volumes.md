# Day 55 – Persistent Volumes (PV) and Persistent Volume Claims (PVC)

## Task
Containers are ephemeral — when a Pod dies, everything inside it disappears. That is a serious problem for databases and anything that needs to survive a restart. Today you fix this with Persistent Volumes and Persistent Volume Claims.
## Challenge Tasks

### Task 1: See the Problem — Data Lost on Pod Deletion
1. Write a Pod manifest that uses an `emptyDir` volume and writes a timestamped message to `/data/message.txt`
2. Apply it, verify the data exists with `kubectl exec`
3. Delete the Pod, recreate it, check the file again — the old message is gone

**Verify:** Is the timestamp the same or different after recreation?
Yes,timstamp is different after recreation
---
- ![alt text](ScreenShots/Pod-deleted-emptyDir.png)
[text](MainfestFile/EmptyDir-Pod.yml)

### Task 2: Create a PersistentVolume (Static Provisioning)
1. Write a PV manifest with `capacity: 1Gi`, `accessModes: ReadWriteOnce`, `persistentVolumeReclaimPolicy: Retain`, and `hostPath` pointing to `/tmp/k8s-pv-data`
2. Apply it and check `kubectl get pv` — status should be `Available`

Access modes to know:
- `ReadWriteOnce (RWO)` — read-write by a single node
- `ReadOnlyMany (ROX)` — read-only by many nodes
- `ReadWriteMany (RWX)` — read-write by many nodes

`hostPath` is fine for learning, not for production.

**Verify:** What is the STATUS of the PV?
Status of the PV is Available
---
- ![alt text](ScreenShots/PV.png)
[text](MainfestFile/k8s-pv-data.yml)

### Task 3: Create a PersistentVolumeClaim
1. Write a PVC manifest requesting `500Mi` of storage with `ReadWriteOnce` access
2. Apply it and check both `kubectl get pvc` and `kubectl get pv`
3. Both should show `Bound` — Kubernetes matched them by capacity and access mode

**Verify:** What does the VOLUME column in `kubectl get pvc` show?
- The VOLUME column in kubectl get pvc shows the name of the PersistentVolume (PV) that the PersistentVolumeClaim (PVC) is bound to.

---
- ![alt text](ScreenShots/PVC.png)
- [text](MainfestFile/k8s-pvc.yml)

---

### Task 4: Use the PVC in a Pod — Data That Survives
1. Write a Pod manifest that mounts the PVC at `/data` using `persistentVolumeClaim.claimName`
2. Write data to `/data/message.txt`, then delete and recreate the Pod
3. Check the file — it should contain data from both Pods

**Verify:** Does the file contain data from both the first and second Pod?

---
![alt text](ScreenShots/PVC-Volume-Mount.png)
### Task 5: StorageClasses and Dynamic Provisioning
1. Run `kubectl get storageclass` and `kubectl describe storageclass`
2. Note the provisioner, reclaim policy, and volume binding mode
3. With dynamic provisioning, developers only create PVCs — the StorageClass handles PV creation automatically

**Verify:** What is the default StorageClass in your cluster?
- ![alt text](ScreenShots/stroageclassdescribe.png)
Default StorageClass: standard This is the automatically used storage when no class is specified in a PVC
Provisioner: rancher.io/local-path Uses local node storage to create volumes
Reclaim Policy: Delete Storage is deleted automatically when the PVC is deleted
Volume Binding Mode: WaitForFirstConsumer Volume is created only when a Pod actually uses it
### Task 6: Dynamic Provisioning
1. Write a PVC manifest that includes `storageClassName: standard` (or your cluster's default)
2. Apply it — a PV should appear automatically in `kubectl get pv`
3. Use this PVC in a Pod, write data, verify it works

**Verify:** How many PVs exist now? Which was manual, which was dynamic?
two pv avilable
- my-pv - manual
-  pvc-8e60726d-c77f-4c97-bba8-3ced9ed81011 - dyanamic
---
- ![alt text](ScreenShots/dynamicprovising.png)
- [text](MainfestFile/dynamicpod.yml)
- [text](MainfestFile/dyanamicpvc.yml)

### Task 7: Clean Up
1. Delete all pods first
2. Delete PVCs — check `kubectl get pv` to see what happened
3. The dynamic PV is gone (Delete reclaim policy). The manual PV shows `Released` (Retain policy).
4. Delete the remaining PV manually
- ![alt text](<ScreenShots/clean up.png>)
**Verify:** Which PV was auto-deleted and which was retained? Why?

- What happens to persistent storage when a Pod is deleted versus when a PVC is deleted?


When a Pod is deleted, its associated PVC and PV normally remain intact, allowing a replacement Pod to access the existing data. When a PVC is deleted, the lifecycle of the PersistentVolume and its underlying storage depends on the configured reclaim policy. Retain preserves the storage for manual reclamation, whereas Delete allows the provisioner to remove the volume and its underlying storage.