# Class 18: Kubernetes Networking Deep Dive
**Topic of Study:** CNI, Service Internals, and Packet Flow

---

## 1. The Kubernetes Networking Model
Kubernetes imposes 3 fundamental requirements (The "Flat Network" Rule):
1.  **Pod-to-Pod:** Every Pod can talk to every other Pod without NAT.
2.  **Node-to-Pod:** Nodes can talk to all Pods.
3.  **IP-per-Pod:** Pods see themselves as the same IP that others see them.

---

## 2. Cross-Node Communication (CNI)
How does a Pod on Node A (`10.244.1.5`) talk to a Pod on Node B (`10.244.2.9`)?
*   **The Problem:** Router A doesn't know where `10.244.2.x` is.
*   **The Solution:** **Container Network Interface (CNI)** plugins.

### 2.1 Overlay Networks (VXLAN / IP-in-IP)
Plugins like **Flannel** and **Weave** use encapsulation.
1.  **Packet Origin:** Pod A sends packet to Pod B.
2.  **Encapsulation:** The CNI agent wraps the packet inside a UDP packet (VXLAN).
    *   *Outer Header:* Node A IP -> Node B IP.
    *   *Inner Header:* Pod A IP -> Pod B IP.
3.  **Transport:** Physical network sees traffic between Nodes.
4.  **Decapsulation:** Node B receives UDP packet, unwraps it, and delivers Inner Packet to Pod B.
*   *Pros:* Works on any network (AWS/On-Prem).
*   *Cons:* CPU overhead for encap/decap.

### 2.2 Direct Routing (BGP)
Plugins like **Calico** (in BGP mode) use Layer 3 routing.
*   Nodes talk via **BGP** (Border Gateway Protocol) to exchange routes.
*   "Hey, I have the subnet `10.244.1.0/24`. Send those packets to me."
*   *Pros:* Wire speed performance (No encapsulation).
*   *Cons:* Requires network support (AWS/Azure limits this without special setup).

---

## 3. Service Internals: kube-proxy
We know Services provide a Virtual IP (ClusterIP). How does it actually work?
*   **Component:** `kube-proxy` runs on every node.
*   **Mechanism:** It watches the API Server for new Services and Endpoints.

### 3.1 Packet Flow (Iptables Mode)
1.  **Client:** Pod A sends request to Service VIP (`10.96.0.100`).
2.  **Kernel Hook:** `iptables` rules intercept traffic destined for `10.96.0.100`.
3.  **DNAT (Destination NAT):**
    *   Rule: `Select random backend pod (Statistic Mode)`.
    *   Action: Change Destination IP from `10.96.0.100` -> `10.244.2.9` (Pod B).
4.  **Forwarding:** Packet is routed to Pod B.
5.  **Return:** Pod B replies. The Node tracks the connection (conntrack) and un-NATs the reply so Pod A thinks it came from the Service VIP.

### 3.2 IPVS Mode (IP Virtual Server)
*   Legacy `iptables` gets slow with 1000+ services (Linear O(n) lookup).
*   **IPVS:** Uses a Hash Table (O(1) lookup). Much faster for large clusters.

---

## 4. DNS: CoreDNS
Service Discovery relies on DNS.
*   **CoreDNS:** A Deployment running inside the cluster.
*   **Service:** `kube-dns` usually at `10.96.0.10`.
*   **Config:** Every Pod's `/etc/resolv.conf` is set to point to `10.96.0.10`.

**Resolution Flow:**
1.  App calls `db-service`.
2.  Pod DNS resolver asks `10.96.0.10` "What is the IP of db-service?".
3.  CoreDNS returns `10.96.0.50` (ClusterIP).
4.  App sends traffic to `10.96.0.50`.
5.  Iptables takes over.

---

## 5. Industry Context: Debugging
> [!TIP]
> **Debugging Network Issues:**
> 1.  **Can I ping the Pod IP?** (Tests CNI/Overlay).
> 2.  **Can I ping the Service IP?** (Tests kube-proxy/iptables).
> 3.  **Can I resolve the DNS name?** (Tests CoreDNS).
>     *   `kubectl run -it --rm debug --image=busybox -- nslookup my-service`
