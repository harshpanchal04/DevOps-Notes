# Class 14: Deployments & Rollout Strategies
**Topic of Study:** Application Lifecycle Management, Updating, and Rollbacks

---

## 1. The Deployment Object
A **Deployment** is a high-level controller that provides declarative updates for Pods and ReplicaSets.
*   **Hierarchy:** Deployment manages ReplicaSet. ReplicaSet manages Pods.
*   **Why use it?** ReplicaSets are good for *keeping* Pods running. Deployments are good for *changing* Pods (e.g., v1 -> v2).

### 1.1 Key Features
1.  **Rolling Updates:** Update Pods without downtime.
2.  **Rollbacks:** "Undo" a failed deployment instantly.
3.  **Versioning:** Maintains a history of revisions (`revision 1`, `revision 2`).
4.  **Pausing:** Freeze a deployment to debug.

---

## 2. The Manifest
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deploy
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template: # This is the Pod Template
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.14.2
        ports:
        - containerPort: 80
```
**Constraint:** The `spec.selector` must match `spec.template.metadata.labels`.

---

## 3. Deployment Strategies
How does K8s go from v1 to v2?

### 3.1 Rolling Update (Default)
Slowly replaces old Pods with new ones.
*   **MaxUnavailable:** How many Pods can happen to be down? (25% default).
*   **MaxSurge:** How many extra Pods can we create? (25% default).
*   **Mechanism:**
    1.  Create New RS (Size 1).
    2.  Wait for Ready.
    3.  Scale Old RS down (Size 2).
    4.  Scale New RS up (Size 2).
    5.  Repeat until New RS is Size 3 and Old RS is Size 0.

### 3.2 Recreate Strategy
Kills all old Pods at once, then creates new ones.
*   *Pros:* Simple. No version mismatch.
*   *Cons:* **Downtime** exists between "Kill All" and "Start New".
*   *Use Case:* Databases that cannot handle two versions writing to disk simultaneously.

---

## 4. Managing Updates (Imperative Commands)

### 4.1 Trigger an Update
```bash
# Imperative way (Not recommended for Prod)
kubectl set image deployment/nginx-deploy nginx=nginx:1.16.1 --record
```
*   `--record`: Saves the command in the history.

### 4.2 Check Status
```bash
kubectl rollout status deployment/nginx-deploy
```

### 4.3 View History
```bash
kubectl rollout history deployment/nginx-deploy
```
*   You will see Revision 1 and Revision 2.

### 4.4 Rollback (Undo)
Something broke? Go back instantly.
```bash
kubectl rollout undo deployment/nginx-deploy
```
*   This points the Deployment back to the *Previous* ReplicaSet.

---

## 5. Industry Context: Blue/Green & Canary
Kubernetes *native* Deployment object only supports Rolling Update and Recreate.
For advanced strategies, we use tools like **ArgoCD** or **Istio**.
1.  **Blue/Green:**
    *   Spin up v2 (Green) alongside v1 (Blue).
    *   Run tests on Green.
    *   Switch Service Load Balancer to Green instantly.
2.  **Canary:**
    *   Send 1% of traffic to v2.
    *   Monitor errors.
    *   Gradually increase to 10%, 50%, 100%.

---

## 6. How It Works Under the Hood
1.  **Deployment Controller** sees the change.
2.  It creates a **New ReplicaSet** (v2).
3.  It scales **New RS** up (0 -> 1).
4.  It scales **Old RS** down (3 -> 2).
5.  It keeps the Old RS around (size 0) for *Rollback purposes*.
