# Day 58 – Metrics Server and Horizontal Pod Autoscaler (HPA)
## Challenge Tasks

### Task 1: Install the Metrics Server
1. Check if it is already running: `kubectl get pods -n kube-system | grep metrics-server`
2. If not, install it:
   - Minikube: `minikube addons enable metrics-server`
   - Kind/kubeadm: apply the official manifest from the metrics-server GitHub releases
3. On local clusters, you may need the `--kubelet-insecure-tls` flag (never in production)
4. Wait 60 seconds, then verify: `kubectl top nodes` and `kubectl top pods -A`

**Verify:** What is the current CPU and memory usage of your node?
-- cpu : CPU usage is 0% and memory usage is 8-17% across nodes.
---
![alt text](ScreenShots/cpu&memoryusage.png)

### Task 2: Explore kubectl top
1. Run `kubectl top nodes`, `kubectl top pods -A`, `kubectl top pods -A --sort-by=cpu`
2. `kubectl top` shows real-time usage, not requests or limits — these are different things
3. Data comes from the Metrics Server, which polls kubelets every 15 seconds

**Verify:** Which pod is using the most CPU right now?
controle plane usage maximum memory 8%
---
- ![alt text](<ScreenShots/real-time usage.png>)

### Task 3: Create a Deployment with CPU Requests
1. Write a Deployment manifest using the `registry.k8s.io/hpa-example` image (a CPU-intensive PHP-Apache server)
2. Set `resources.requests.cpu: 200m` — HPA needs this to calculate utilization percentages
3. Expose it as a Service: `kubectl expose deployment php-apache --port=80`

Without CPU requests, HPA cannot work — this is the most common HPA setup mistake.

**Verify:** What is the current CPU usage of the Pod?
- Current CPU Usage is: 1m
---
- ![alt text](ScreenShots/top-cpu-usage.png)
- [text](Scripts/php-apache-deployement.yml)
### Task 4: Create an HPA (Imperative)
1. Run: `kubectl autoscale deployment php-apache --cpu-percent=50 --min=1 --max=10`
2. Check: `kubectl get hpa` and `kubectl describe hpa php-apache`
3. TARGETS may show `<unknown>` initially — wait 30 seconds for metrics to arrive

This scales up when average CPU exceeds 50% of requests, and down when it drops below.

**Verify:** What does the TARGETS column show?
  cpu: 0%/50%
---
- ![alt text](ScreenShots/HPA-craeted.png)
### Task 5: Generate Load and Watch Autoscaling
1. Start a load generator: `kubectl run load-generator --image=busybox:1.36 --restart=Never -- /bin/sh -c "while true; do wget -q -O- http://php-apache; done"`
2. Watch HPA: `kubectl get hpa php-apache --watch`
3. Over 1-3 minutes, CPU climbs above 50%, replicas increase, CPU stabilizes
4. Stop the load: `kubectl delete pod load-generator`
5. Scale-down is slow (5-minute stabilization window) — you do not need to wait

**Verify:** How many replicas did HPA scale to under load?
- 10 replicas under load.
---
![alt text](ScreenShots/autoscale.png)
### Task 6: Create an HPA from YAML (Declarative)
1. Delete the imperative HPA: `kubectl delete hpa php-apache`
2. Write an HPA manifest using `autoscaling/v2` API with CPU target at 50% utilization
3. Add a `behavior` section to control scale-up speed (no stabilization) and scale-down speed (300 second window)
4. Apply and verify with `kubectl describe hpa`

`autoscaling/v2` supports multiple metrics and fine-grained scaling behavior that the imperative command cannot configure.

**Verify:** What does the `behavior` section control?
- -scaleTargetRef: Batata hai ki kis Deployment ko scale karna hai.
- averageUtilization: 50: CPU target 50%.
- scaleUp: Load badhne par scaling behavior.
- stabilizationWindowSeconds: 0: Scale-up ke liye stabilization delay nahi.
- scaleDown: Load kam hone par scaling behavior.
- stabilizationWindowSeconds: 300: Scale-down decision mein pichhle 5 minutes ke metrics consider honge.
- policies: Ek scaling operation mein replicas kitni speed se change ho sakti hain.
- ![alt text](ScreenShots/Autoscale-HPA.png)
- ### Task 7: Clean Up
Delete the HPA, Service, Deployment, and load-generator pod. Leave the Metrics Server installed.

- What is Metrics Server?

Metrics Server collects CPU and memory usage from Kubernetes nodes and Pods. It provides resource metrics to Kubernetes components such as Horizontal Pod Autoscaler.
- Installation:kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
- What is HPA?
 Horizontal Pod Autoscaler automatically increases or decreases the number of Pods in a Deployment, StatefulSet, or supported scalable workload based on resource metrics such as CPU utilization.
 - Q2. What is the difference between Metrics Server and Prometheus?

Metrics Server provides basic resource metrics, mainly for autoscaling and commands such as kubectl top.

Prometheus is a monitoring and metrics collection system that supports time-series storage, querying, alerting, and application-level monitoring. 
- Q4. How does HPA calculate CPU utilization?

It compares actual CPU consumption against the CPU request configured for the container.

For example:

CPU request = 200m
Actual CPU usage = 100m

Utilization = (100 / 200) × 100 = 50%.
- The difference between autoscaling/v1 and v2

autoscaling/v1

Supports only CPU-based scaling
Basic configuration
autoscaling/v2

Supports multiple metrics (CPU,memory,custom)
Advanced behavior control (scale-up/down rules)