# Class 13: ReplicaSets & Controller Logic
**Topic of Study:** Reliability, Scaling, and Self-Healing Systems

---

## 1. The Limitation of Bare Pods
If you run `kubectl run nginx`, you get one Pod.
*   **Scenario:** The Worker Node crashes (Power failure).
*   **Result:** The Pod status becomes `Terminating` or `Unknown`. It does not move. Your app is down.
*   **Reason:** The API Server is just a database. It doesn't actively "fix" things unless a **Controller** is watching.

---

## 2. The ReplicaSet Object
A **ReplicaSet (RS)** is a Controller that guarantees a specified number of Pod replicas are running at all times.
*   **Loop:**
    1.  Check current number of Pods.
    2.  Check desired number (`replicas: 3`).
    3.  If `Current < Desired`: Create Pod.
    4.  If `Current > Desired`: Delete Pod.

### 2.1 The Manifest
```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: frontend-rs
spec:
  replicas: 3
  selector:
    matchLabels:
      app: frontend
  template:
    metadata:
      labels:
        app: frontend  # Must match Selector
    spec:
      containers:
      - name: nginx
        image: nginx
```
*   **Selector:** How the RS finds its Pods. It queries `etcd` for Pods with label `app: frontend`.
*   **Template:** The blueprint used to create *new* Pods if count is low.

---

## 3. Label Selectors: The Glue
Kubernetes is loosely coupled.
The ReplicaSet doesn't "own" the Pods by ID. It owns them by **Label**.
*   **Experiment:**
    1.  Create RS with 3 replicas.
    2.  Manually edit one Pod and remove the label `app: frontend`.
    3.  **Result:**
        *   RS sees only 2 Pods match the label.
        *   RS creates a new Pod (Total running: 4).
        *   The "unlabeled" Pod is now orphaned (unmanaged).

---

## 4. Scaling
Scaling is simply changing the `replicas` field in the Spec.
*   **Imperative:** `kubectl scale rs frontend-rs --replicas=5`
*   **Declarative:** Edit YAML to `5` and `kubectl apply -f rs.yaml`.

---

## 5. Industry Context: Deprecation
> [!WARNING]
> **ReplicaSet vs Deployment:**
> You will almost **never** create a `kind: ReplicaSet` in the real world.
> *   **ReplicaSet** knows how to scale, but it doesn't know how to **Update** (e.g., Change Image v1 -> v2).
> *   **Deployment** wraps ReplicaSets. It manages updates by creating a *new* RS and slowly moving Pods from *old* RS to *new* RS (Rolling Update).
>
> **Standard:** Always use `kind: Deployment`. It automatically creates ReplicaSets for you.

---

## 6. Lab: Self Healing Test
1.  Create an RS with 2 replicas.
2.  `kubectl get pods` (See 2 running).
3.  `kubectl delete pod <pod-name>`.
4.  Watch closely.
5.  **Result:** As soon as the Pod terminates, the RS detects count=1 and immediately launches a replacement.
