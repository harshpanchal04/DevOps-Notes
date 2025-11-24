# Class 11: Introduction to Kubernetes (K8s) Architecture
**Date:** 24th Nov  
**Topic of Study:** Orchestration, Control Plane, Data Plane, and The Flow of a Request

---

## 1. Why Orchestration?
Docker is great for running 1 container. But what if you need to run **1,000 containers**?
Who will:
*   Restart them if they fail? (Self-healing)
*   Move them to a bigger server if RAM is full? (Scheduling)
*   Allow them to find each other? (Service Discovery)
*   Scale them up when traffic spikes? (Auto-scaling)

**Kubernetes (K8s)** is the Operating System for the Cloud. It abstracts the "Servers" away and lets you treat a cluster of machines as a single super-computer.

---

## 2. The Architecture: Cluster Anatomy
A K8s cluster creates a clear separation of concerns.

### 2.1 The Control Plane (The Brain)
Responsible for making global decisions (scheduling), detecting events (pod scaling), and maintaining cluster state.
1.  **API Server (kube-apiserver):**
    *   The "Front Door". All components (kubectl, Kubelet, Scheduler) talk ONLY to the API Server.
    *   It is the only component that talks to `etcd`.
    *   Stateless and scalable.
2.  **etcd:**
    *   The "Memory". A highly available Key-Value store.
    *   Source of Truth. If it's not in etcd, it doesn't exist.
3.  **Scheduler (kube-scheduler):**
    *   The "Planner". It sees an unscheduled Pod and selects a Node for it.
    *   Decision factors: Resources (CPU/RAM), Taints/Tolerations, Affinity.
4.  **Controller Manager (kube-controller-manager):**
    *   The "Loops". Checks Desired State vs Actual State.
    *   Includes: Node Controller, Deployment Controller, ReplicaSet Controller.

### 2.2 The Data Plane (Worker Nodes)
Where your applications actually run.
1.  **Kubelet:**
    *   The "Captain" of the Node. It talks to the API Server.
    *   It accepts orders ("Run Pod A") and instructs the Container Runtime.
2.  **Kube Proxy:**
    *   The "Networker". Maintains network rules (iptables) to allow Service communication.
3.  **Container Runtime (CRI):**
    *   The "Engine". Docker, containerd, or CRI-O. Actually runs the container.

---

## 3. The Lifecycle of a Request (Deep Dive)
What happens when you type `kubectl run nginx`?

1.  **AuthN/AuthZ:** API Server verifies your certificate (User) and RBAC roles (Permission).
2.  **Admission Control:** Webhooks validate the request (e.g., "Is this image allowed?").
3.  **Persist:** API Server writes the Pod object to `etcd`.
4.  **Scheduler Loop:**
    *   Scheduler notices a Pod with `nodeName: ""`.
    *   Runs filtering algorithms (Node capacity checks).
    *   Selects `Node-01`.
    *   Tells API Server: "Bind Pod to Node-01".
5.  **Kubelet Loop:**
    *   Kubelet on Node-01 (watching API Server) sees it has a new job.
    *   Talks to CRI (containerd) to pull image and start container.
6.  **Status Update:**
    *   Kubelet reports back to API Server: "IP is 10.244.1.5, Status is Running".

---

## 4. Key Kubernetes Concepts

### 4.1 Declarative vs Imperative
*   **Imperative:** "Run separate command to start 3 containers."
*   **Declarative:** "Here is a YAML file saying I want 3 replicas. Make it happen."
    *   K8s loves Declarative. You define the **Desired State**, K8s ensures **Actual State** matches it.

### 4.2 The Pod
*   **Atomic Unit:** You never deploying a "Container" in K8s. You deploy a **Pod**.
*   **Definition:** A group of one or more containers sharing:
    *   **Network Namespace:** Same IP, same `localhost`.
    *   **Storage:** Shared Volumes.
    *   **Lifecycle:** They die together.

---

## 5. Industry Context: Managed K8s
> [!IMPORTANT]
> **Kubeadm vs EKS/GKE:**
> *   **Hard Way (Kubeadm):** You manage the Control Plane (Backups, Etcd encryption, Upgrades).
> *   **Easy Way (EKS/GKE/AKS):** Cloud Provider manages Control Plane. You only manage Worker Nodes.
> *   *Industry Standard:* 95% of companies use Managed K8s (EKS/GKE) to avoid the "Etcd Management" headache.

> [!TIP]
> **Etcd Sensitivity:**
> Etcd is sensitive to disk latency. Always run Etcd on NVMe SSDs. If disk latency is high, the cluster becomes unstable.
