# Class 12: Deep Dive into Pods
**Date:** 01st Dec  
**Topic of Study:** Pod Architecture, YAML Specifications, and multi-container patterns.

---

## 1. What IS a Pod?
A Pod is the **Atomic Unit** of Kubernetes.
*   **Why not just containers?**
    *   Sometimes you need two processes to work tightly together (e.g., A web server and a log shipper).
    *   They need to share `localhost` and disk.
    *   Docker containers are isolated. **Pods** are a wrapper allowing partial sharing.

### 1.1 Inside the Pod
When a Pod starts, Kubelet actually launches a hidden container first: the **Pause Container** (Infra Container).
*   **Role:** It holds the Network Namespace (IP address).
*   **App Containers:** They "join" the namespace of the Pause container.
*   **Result:** All containers in the Pod share the same IP and Port range.

---

## 2. Pod YAML Manifest
Everything in K8s is defined in YAML.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-nginx
  labels:
    app: frontend
    env: production
spec:
  containers:
  - name: nginx-container
    image: nginx:1.21
    ports:
    - containerPort: 80
```

### Key Fields:
1.  **apiVersion:** `v1` for Pods.
2.  **kind:** `Pod`.
3.  **metadata:**
    *   `name`: Unique ID in the namespace.
    *   `labels`: Key-value tags for selection (Critical for Services).
4.  **spec:** The Desired State.

---

## 3. Pod Lifecycle & Phases
A Pod is not immortal. It is born, it works, it dies.
**Phases:**
1.  **Pending:** API Server accepted it, but Scheduler hasn't found a Node yet (or Image is pulling).
2.  **Running:** Bound to a node, all containers started.
3.  **Succeeded:** Process exited with `0` (Completed).
4.  **Failed:** Process exited with non-zero.
5.  **CrashLoopBackOff:** App keeps dying immediately after start. Kubelet pauses restart attempts exponentially.

---

## 4. Multi-Container Design Patterns
Why put multiple containers in one Pod?

### 4.1 Sidecar Pattern
*   **Main Container:** The Web App (Node.js).
*   **Sidecar:** A Log Agent (Fluentd).
*   **Logic:** The App writes logs to a shared volume. Fluentd reads them and pushes to Splunk.
*   **Benefit:** The App doesn't need to know about Splunk.

### 4.2 Init Containers
*   Run **before** the main containers.
*   Run to completion. If it fails, the Pod restarts.
*   **Use Case:** Waiting for Database.
    *   `initContainer`: `nc -z db-service 5432`. (Waits for DB port to open).
    *   `mainContainer`: Starts App.

---

## 5. Troubleshooting Pods
Common error states:
1.  **ImagePullBackOff:**
    *   *Cause:* Image name typo, or missing credentials for private registry.
    *   *Fix:* Check `kubectl describe pod <name>`.
2.  **CrashLoopBackOff:**
    *   *Cause:* App is throwing an exception on startup.
    *   *Fix:* `kubectl logs <name>`.
3.  **Pending (stuck):**
    *   *Cause:* No nodes have enough RAM/CPU, or Taints prevents scheduling.
    *   *Fix:* `kubectl describe pod <name>` (Look at "Events").

---

## 6. Industry Context: Pets vs Cattle
> [!IMPORTANT]
> **Don't use bare Pods.**
> In production, you almost **never** create a Pod directly (`kind: Pod`).
> Why? If the Node dies, the Pod dies and **never comes back**.
>
> **Best Practice:** Use a **Controller** (Deployment, StatefulSet).
> *   Controllers manage Pods.
> *   If Node dies, Controller creates a *replacement* Pod on a healthy Node.
