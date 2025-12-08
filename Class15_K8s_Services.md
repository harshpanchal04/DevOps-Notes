# Class 15: Kubernetes Services & Networking
**Topic of Study:** Service Discovery, Load Balancing, and Cluster Networking

---

## 1. The Problem: Ephemeral Pods
Pods are mortal. They die. They get new IPs (e.g., `10.244.1.5` -> `10.244.2.9`).
*   **The Issue:** If your Frontend talks to Backend by IP, the app breaks every time the Backend restarts.
*   **The Solution:** A **Service**.
    *   A static Virtual IP (VIP).
    *   A static DNS name (`my-backend`).
    *   Load Balances traffic to healthy Pods.

---

## 2. Service Types

### 2.1 ClusterIP (Default)
*   **Visibility:** Internal Only.
*   **Behavior:** Gets a VIP (e.g., `10.96.0.1`) that is only reachable from *inside* the cluster.
*   **Use Case:** Backend APIs, Databases.

### 2.2 NodePort
*   **Visibility:** External (via Node IP).
*   **Behavior:** Opens a port (30000-32767) on **every Worker Node**.
*   **Traffic Flow:** User -> NodeIP:30001 -> Service VIP -> Pod.
*   **Use Case:** Quick demos, or Bare Metal clusters without a Load Balancer.

### 2.3 LoadBalancer
*   **Visibility:** External (via Cloud LB).
*   **Behavior:** Talks to AWS/GCP/Azure API to provision a real cloud Load Balancer (ELB/ALB).
*   **Traffic Flow:** Internet -> Cloud LB -> NodePort -> Service VIP -> Pod.
*   **Use Case:** Production Public APIs.

### 2.4 Headless Service (None)
*   **Special Type:** `clusterIP: None`.
*   **Behavior:** No Virtual IP. DNS returns the **List of Pod IPs** directly.
*   **Use Case:** StatefulSets (Databases) where you need to talk to a specific replica (`db-0`).

---

## 3. Service Discovery: DNS
Kubernetes runs **CoreDNS**.
Every Service gets a DNS entry:
`my-service.my-ns.svc.cluster.local`

*   **Same Namespace:** You can just call `http://my-service`.
*   **Different Namespace:** You must call `http://my-service.other-ns`.

---

## 4. Implementation Details: kube-proxy
How does the "Virtual IP" actually work? There is no process listening on `10.96.0.1`.
*   **kube-proxy:** Runs on every Node.
*   **Mode:** It uses `iptables` (or IPVS) to intercept traffic.
*   **Rule:** "If destination is 10.96.0.1:80, Randomly Network Address Translate (DNAT) it to one of the Pod IPs (10.244.1.5:8080)".

---

## 5. Lab: Exposing Nginx
1.  **Create Deployment:**
    ```bash
    kubectl create deployment nginx --image=nginx --replicas=3
    ```
2.  **Expose (Create Service):**
    ```bash
    kubectl expose deployment nginx --port=80 --target-port=80 --type=NodePort
    ```
3.  **Find Port:**
    ```bash
    kubectl get svc
    > nginx   NodePort   10.96.x.x   <none>   80:31256/TCP
    ```
4.  **Access:** Open Browser to `http://<Node_IP>:31256`.

---

## 6. Industry Context: Ingress
> [!IMPORTANT]
> **Why rarely use LoadBalancer Type?**
> If you have 50 microservices, `type: LoadBalancer` creates 50 AWS ELBs ($$$).
>
> **Best Practice:** Use an **Ingress Controller**.
> *   Create **One** LoadBalancer (Nginx Ingress).
> *   Configure Routing Rules (`/api/v1` -> Svc A, `/api/v2` -> Svc B).
> *   Result: 1 ELB for the whole cluster.
