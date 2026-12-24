## Task
Deployments work great for stateless apps, but what about databases? You need stable pod names, ordered startup, and persistent storage per replica. Today you learn StatefulSets — the workload designed for stateful applications like MySQL, PostgreSQL, and Kafka.

---

## Expected Output
- A StatefulSet with 3 replicas and stable pod names
- DNS resolution tested for individual pods
- Data persistence verified across pod deletion
- A markdown file: `day-56-statefulsets.md`

## Challenge Tasks

### Task 1: Understand the Problem
1. Create a Deployment with 3 replicas using nginx
2. Check the pod names — they are random (`app-xyz-abc`)
3. Delete a pod and notice the replacement gets a different random 
This is fine for web servers but not for databases where you need stable identity.
| Feature | Deployment | StatefulSet |
|---|---|---|
| Pod names | Random | Stable, ordered (`app-0`, `app-1`) |
| Startup order | All at once | Ordered: pod-0, then pod-1, then pod-2 |
| Storage | Shared PVC | Each pod gets its own PVC |
| Network identity | No stable hostname | Stable DNS per pod |

Delete the Deployment before moving on.
**Verify:** Why would random pod names be a problem for a database cluster?
- Random pod names break database clusters because nodes need stable names for connections, replication, and storage.
- [deployment-name-chnage](ScreenShots)
- ### Task 2: Create a Headless Service
1. Write a Service manifest with `clusterIP: None` — this is a Headless Service
2. Set the selector to match the labels you will use on your StatefulSet pods
3. Apply it and confirm CLUSTER-IP shows `None`

A Headless Service creates individual DNS entries for each pod instead of load-balancing to one IP. StatefulSets require this.

**Verify:** What does the CLUSTER-IP column show?
- no ip show on service 

- ![alt text](ScreenShots/Headless-services.png)
### Task 3: Create a StatefulSet
1. Write a StatefulSet manifest with `serviceName` pointing to your Headless Service
2. Set replicas to 3, use the nginx image
3. Add a `volumeClaimTemplates` section requesting 100Mi of ReadWriteOnce storage
4. Apply and watch: `kubectl get pods -l <your-label> -w`

Observe ordered creation — `web-0` first, then `web-1` after `web-0` is Ready, then `web-2`.

Check the PVCs: `kubectl get pvc` — you should see `web-data-web-0`, `web-data-web-1`, `web-data-web-2` (names follow the pattern `<template-name>-<pod-name>`).

**Verify:** What are the exact pod names and PVC names?
Pod names : web-0 web-1 web-2
PVC names : web-data-web-0 web-data-web-1 web-data-web-2
- ![alt text](ScreenShots/StatefulSet-service.png)
### Task 4: Stable Network Identity
Each StatefulSet pod gets a DNS name: `<pod-name>.<service-name>.<namespace>.svc.cluster.local`

1. Run a temporary busybox pod and use `nslookup` to resolve `web-0.<your-headless-service>.default.svc.cluster.local`
2. Do the same for `web-1` and `web-2`
3. Confirm the IPs match `kubectl get pods -o wide`

**Verify:** Does the nslookup IP match the pod IP?
- yes 
![alt text](ScreenShots/DNS-Resolve.png)
### Task 5: Stable Storage — Data Survives Pod Deletion
1. Write unique data to each pod: `kubectl exec web-0 -- sh -c "echo 'Data from web-0' > /usr/share/nginx/html/index.html"`
2. Delete `web-0`: `kubectl delete pod web-0`
3. Wait for it to come back, then check the data — it should still be "Data from web-0"

The new pod reconnected to the same PVC.

**Verify:** Is the data identical after pod recreation?
- Yes 
![alt text](ScreenShots/PVC-Check.png)
### Task 6: Ordered Scaling
1. Scale up to 5: `kubectl scale statefulset web --replicas=5` — pods create in order (web-3, then web-4)
2. Scale down to 3 — pods terminate in reverse order (web-4, then web-3)
3. Check `kubectl get pvc` — all five PVCs still exist. Kubernetes keeps them on scale-down so data is preserved if you scale back up.

**Verify:** After scaling down, how many PVCs exist?
-  5 PVC persent 
### Task 7: Clean Up
1. Delete the StatefulSet and the Headless Service
2. Check `kubectl get pvc` — PVCs are still there (safety feature)
3. Delete PVCs manually

**Verify:** Were PVCs auto-deleted with the StatefulSet?
- Not Auto deleted .
- ![alt text](ScreenShots/Clean-Up.png)
1. Kubernetes Deployment
A Deployment is a Kubernetes workload controller used to manage stateless applications.

It maintains the desired number of Pod replicas and automatically replaces failed or deleted Pods.
- How Deployment works
1. We define the desire number of replica
2. Deployment creates pods through replicsets.
3. if a Pod crashes or gets delete
#### Important characteristics
- Pods are interchangeable.
- Pod names are not stable.
- Pod IP addresses can change.
- Supports rolling updates and rollbacks.
- Supports easy scaling.
- Commonly used for stateless applications.
#### Where do we use Deployment?
- Java Spring Boot REST APIs
- React frontend applications
- Microservices
- Example: An e-commerce application can run multiple replicas of its Order Service using Deployment. Any replica can handle an incoming request.
2. Kubernetes StatefulSet
- A StatefulSet is a Kubernetes workload controller designed for stateful applications that require stable identity and persistent storage.

Unlike Deployment, StatefulSet maintains a unique identity for every Pod.
- How StatefulSet works

1. We define the desired number of replicas.
2. StatefulSet creates Pods with predictable names.
3. Each Pod gets a stable network identity.
4. Each Pod can get its own PersistentVolumeClaim (PVC).
5. When a Pod is recreated, it retains its identity and can reuse its existing PVC.
#### Important characteristics
- Pods have stable, predictable names.
- Pods have stable network identities through a Headless Service.
- Each Pod can have its own PVC.
- Pods are created in an ordered sequence by default.
- Pods are deleted in reverse order by default.
- PVCs are retained by default when scaling down or deleting a StatefulSet, subject to configured retention policies.
#### . Headless Service in StatefulSet
- A Headless Service is used to provide DNS discovery for individual StatefulSet Pods.

Unlike a normal ClusterIP Service, it does not provide a virtual ClusterIP.
- Why is this useful?
Distributed applications such as databases need to discover individual cluster members.

A Headless Service allows applications to resolve individual StatefulSet Pods through DNS.

Important: StatefulSet and Headless Service provide stable identity and discovery. They do not automatically manage database replication, primary election, or failover.
