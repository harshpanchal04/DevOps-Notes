# Class 19: Kubernetes Auto-Scaling (HPA)
**Topic of Study:** Horizontal Pod Autoscaler, Metrics Server, and Scaling Strategies

---

## 1. The Need for Auto-Scaling
Manual scaling (`kubectl scale --replicas=10`) is reactive and slow.
*   **Scenario:** A flash sale starts at 2 AM. You are asleep. The site crashes.
*   **Solution:** **HPA (Horizontal Pod Autoscaler)** watches traffic/load and scales Pods up/down automatically.

---

## 2. Prerequisites: Metrics Server
HPA cannot see "CPU Loading". It needs a metrics collector.
*   **Metrics Server:** A slim addon that queries Kubelets for CPU/Memory usage.
*   **Verify Installation:**
    ```bash
    kubectl top nodes
    kubectl top pods
    ```
    *If this command fails, HPA will not work.*

---

## 3. How HPA Works
HPA is a control loop that runs every 15 seconds (default).
1.  **Query:** Asks Metrics Server "What is the average CPU usage of these Pods?"
2.  **Calculate:** uses the formula:
    $$
    DesiredReplicas = \lceil CurrentReplicas \times \frac{CurrentMetric}{TargetMetric} \rceil
    $$
3.  **Act:** Updates the `replicas` field in the Deployment/ReplicaSet.

---

## 4. Configuring HPA (Declarative)
Do not use `kubectl autoscale` command in production. Use YAML.

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: php-apache
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: php-apache
  minReplicas: 1
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 50
```
**Interpretation:** "Keep the average CPU usage across all Pods at 50%. If it goes higher, add Pods (up to 10). If lower, remove Pods (down to 1)."

**Critical Requirement:**
The target Deployment **MUST** have `resources.requests` defined.
```yaml
    resources:
      requests:
        cpu: 200m
```
*   Without requests, HPA doesn't know what "50%" assumes as the base.

---

## 5. Testing HPA
1.  **Deploy App:** PHP-Apache (CPU intensive).
2.  **Generate Load:**
    ```bash
    kubectl run -it load-generator --image=busybox /bin/sh
    # inside pod
    while true; do wget -q -O- http://php-apache; done
    ```
3.  **Watch it Scale:**
    ```bash
    kubectl get hpa -w
    ```
    *   *Result:* Replicas will jump 1 -> 4 -> 8 -> 10.
4.  **Stop Load:** Replicas will slowly scale down (default cooldown is 5 minutes to prevent thrashing).

---

## 6. Industry Context: The Scaling Triad
HPA is just one part of the puzzle.
1.  **HPA (Horizontal):** Adds more Pods. (Fast).
2.  **VPA (Vertical):** Makes Pods bigger (More CPU/RAM). Requires restart. (Slow).
    *   *Startups use VPA to find right sizing, then switch to HPA.*
3.  **Cluster Autoscaler (CA):** Adds more **Nodes** (EC2 Instances).
    *   *Scenario:* HPA wants to scale to 50 pods, but the Cluster is full. Pods go to `Pending`.
    *   *CA Action:* Talks to AWS Auto Scaling Group -> Provisions new EC2 -> Pods get scheduled.
