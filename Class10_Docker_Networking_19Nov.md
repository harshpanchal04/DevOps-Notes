# Class 10: Docker Networking & Connectivity
**Date:** 19th Nov  
**Topic of Study:** Advanced Networking, Bridges, Service Discovery, and Subnetting

---

## 1. Networking Fundamentals (Refresher)
To understand Docker, we must understand standard Networking.
1.  **Switch (L2):** Connects devices on a LAN via MAC Address.
2.  **Router (L3):** Connects different Networks via IP Address.
3.  **Gateway:** The "Exit Door" of a network. If an IP is not local, send it here.
4.  **NAT (Network Address Translation):** Allows private IPs (`192.168.x`) to talk to the public internet by "borrowing" the public IP of the router.

---

## 2. Docker's Network Model (CNM)
When you install Docker, it creates a virtual ethernet bridge called `docker0`.
*   **The Bridge:** Acts as a virtual Switch. All containers plug into it.
*   **Subnet:** Usually `172.17.0.0/16`.
*   **VETH Pairs:** Virtual cables. One end is inside the container (`eth0`), the other is plugged into the bridge (`veth7a1b`).

### 2.1 Network Modes
| Mode | Command | Description |
| :--- | :--- | :--- |
| **Bridge** | `--net bridge` | Default. Isolated network. Containers talk via IP. |
| **Host** | `--net host` | DANGEROUS. Removes network isolation. Container uses Host IP directly. Performance is max. |
| **None** | `--net none` | Sandbox. No ETH interface. Loopback only. High security. |
| **Container** | `--net container:id` | Reuse another container's network stack. (Pod concept). |

---

## 3. Service Discovery: DNS
Old Docker (Legacy) used "Links". Modern Docker uses **Embedded DNS**.
*   **Default Bridge:** DNS does *not* work by name. Only IP.
*   **Custom Bridge:** `docker network create my-net`.
    *   **Magic:** Docker runs a mini DNS server at `127.0.0.11`.
    *   It automatically resolves container names (`db`, `web`) to their current private IP (`172.18.0.4`).

---

## 4. Publishing Ports (Ingress)
Since containers live on a private subnet (`172.17.x`), you cannot reach them from the outside world.
**Port Mapping (`-p`):**
```bash
docker run -p 8080:80 nginx
```
*   **Mechanism:** Docker creates an `iptables` DNAT rule on the Host.
*   `Traffic to Host:8080` -> `DNAT` -> `Container:80`.

---

## 5. Packet Flow Examples

### 5.1 Container to Internet
1.  Container sends packet to google.com (`8.8.8.8`).
2.  Routing table sends to Gateway (`172.17.0.1` - The Bridge).
3.  Bridge sends to Host ETH0.
4.  Host Kernel performs **IP Masquerade (SNAT)**. ("Pretend this packet came from the Host IP").
5.  Packet goes to internet.

### 5.2 Container to Container (Same Bridge)
1.  Container A (`172.17.0.2`) pings Container B (`172.17.0.3`).
2.  ARP Request: "Who has .3?"
3.  Bridge broadcasts.
4.  Container B answers.
5.  Traffic flows directly through the Bridge (L2 switching).

---

## 6. Industry Context: The Overlay Network
> [!NOTE]
> **Multi-Host Networking:**
> The Bridge network only works on **ONE** server.
> If you have a cluster (Swarm/Kubernetes), Container A on Server 1 cannot talk to Container B on Server 2 using standard Bridges.
>
> **Solution:** **Overlay Networks** (VXLAN).
> It encapsulates packet-in-packet to create a massive "Virtual LAN" that spans across the entire data center.

> [!TIP]
> **Debugging:**
> *   `docker network inspect bridge`: See all IPs assigned.
> *   `nsenter -t <pid> -n ip addr`: Run `ip addr` *inside* a container without entering it.
