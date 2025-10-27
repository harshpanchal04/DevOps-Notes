# Class 01: Microservices & Architecture Fundamentals
**Date:** 27th Oct  
**Topic of Study:** Modern Software Architecture, Networking Basics, and Systems Design

---

## 1. Architectural Styles: Monolith vs. Microservices

### 1.1 The Monolithic Architecture
A **Monolithic application** is built as a single, unified unit.
*   **Structure:** All modules (User, Product, Payment) are packaged into one deployable artifact (e.g., a single `.war` file in Java or one `.exe`).
*   **Database:** Typically uses a **single, shared database** for everything.
*   **The Problem:**
    *   **Single Point of Failure (SPOF):** If the *Payment* module has a memory leak, it crashes the entire server, taking down *User* and *Product* features with it.
    *   **Scaling Limitations:** You cannot scale just the "Search" feature. You must replicate the *entire* application, which wastes RAM and CPU.
    *   **Tight Coupling:** A change in one class might break an unrelated feature due to shared libraries.

### 1.2 The Microservices Architecture
**Microservices** decompose a monolithic system into small, autonomous, and clearly defined services.
*   **Structure:** Each "Domain" (e.g., Orders, Users, Cart) is a separate project, running in its own process.
*   **Communication:** They talk via reliable APIs (REST over HTTP, gRPC, or Message Queues).
*   **Key Characteristics:**
    *   **Independent Deployment:** You can deploy version 2.0 of the *Cart Service* without touching the *User Service*.
    *   **Polyglot:** The *Data Science* service can be Python, while the *Web Backend* is Node.js.
    *   **Fault Isolation:** If the *Recommendation Service* dies, the rest of the app (like *Checkout*) keeps working.

---

## 2. Infrastructure Foundations: DNS
**DNS (Domain Name System)** is the critical "Phonebook of the Internet."
*   Computers speak numbers (IP Addresses: `142.250.72.14`).
*   Humans speak names (Domains: `google.com`).
*   DNS bridges this gap.

### Why DNS Matters for DevOps
It's not just about naming websites. In a **Microservices** cluster (like Kubernetes):
*   Services change IPs dynamically.
*   We rely on **Internal DNS** so that Service A can find Service B by name (`http://payment-service`) rather than tracking its changing IP.
*   **Scalability:** DNS allows us to map one name to multiple backend IPs (primitive load balancing).

---

## 3. Load Balancing (LB)
When you have millions of users, one server is not enough. You need 10, or 100.
A **Load Balancer** sits in front of these servers and acts as the "Traffic Cop."

### Types of Routing
1.  **L4 (Transport Layer):** Distributes traffic based on IP/Port. (Fast, "dumb").
2.  **L7 (Application Layer):** Inspects the HTTP content (URL, Headers) to make decisions.
    *   **Path-Based Routing:**
        *   `example.com/api/users` → user-service
        *   `example.com/api/orders` → order-service
    *   **Instance-Based Routing:** Round-robin distribution across 5 copes of `user-service`.

### Introduction to Industry Context
> [!NOTE]
> **Industry Terminology:**
> In AWS, this L7 routing is handled by an **ALB (Application Load Balancer)**.
> In Kubernetes, this is often handled by an **Ingress Controller** (like Nginx).

---

## 4. Security: AuthN vs. AuthZ
These two terms are often confused but are distinct steps in the security flow.

| Concept | Question Answered | Industry Standard |
| :--- | :--- | :--- |
| **Authentication (AuthN)** | "Who are you?" | **SAML, OIDC, LDAP.** Verifying identity (Passwords, MFA). |
| **Authorization (AuthZ)** | "What are you allowed to do?" | **RBAC, ABAC, ACLs.** Verifying permissions (Admin vs User). |

**The Golden Rule:** You must be *Authenticated* before you can be *Authorized*.

---

## 5. Database per Service Pattern
In a pure Microservices architecture:
**"Keep your hands off my Database."**

*   **Rule:** Service A cannot query Service B's database directly. It must ask Service B via API.
*   **Why?**
    *   **Decoupling:** Service B can change its schema (rename columns) without breaking Service A.
    *   **Polyglot Persistence:** User Service might use SQL (MySQL) while Catalog Service uses NoSQL (MongoDB).

> [!WARNING]
> **The Cost of Decoupling (Distributed Joins):**
> In a monolith, you can `JOIN` tables. In microservices, you cannot. You must fetch data from Service A, then Service B, and "join" them in your application code. This is slower and more complex.

---

## 6. Service Discovery
In dynamic environments (Cloud/Containers), servers come and go (Ephemeral). Hardcoding IPs is impossible.

**The Solution:**
1.  **Registration:** When `Order-Service` starts, it calls a Registry: "I am Order-Service, my IP is 10.0.0.5."
2.  **Lookup:** When `Frontend` needs to call orders, it asks the Registry: "Where is Order-Service?"
3.  **Connection:** Registry replies with the current IP.

**Tools:** Consul, Eureka, Zookeeper, CoreDNS (Kubernetes).

---

## 7. Communication Patterns

### 7.1 Synchronous (Blocking)
*   **Protocol:** HTTP/REST, gRPC.
*   **Analogy:** A Phone Call. You speak, you wait for a reply.
*   **Pros:** Real-time, simple.
*   **Cons:** If the Receiver is down, the Sender fails. (Cascading Failure).

### 7.2 Asynchronous (Non-Blocking)
*   **Protocol:** AMQP, Kafka.
*   **Analogy:** Email / Text Message. You send it and go back to work.
*   **Models:**
    *   **Queue (1-to-1):** One worker picks up the job (e.g., RabbitMQ).
    *   **Pub/Sub (1-to-Many):** One event triggers multiple listeners (e.g., Kafka Topics).
*   **Pros:** Decoupled. If Receiver is down, message waits in the Queue.
*   **Cons:** Complexity. You don't know *when* (or if) it finished.

---

## 8. Observability: Event Sinking
With 50 services, "grepping logs" on a server is impossible.
**Event Sinking** aggregates logs and metrics into a central system.
*   **The ELK Stack:**
    *   **E**lasticsearch: Storage & Search Engine.
    *   **L**ogstash: Data processing pipeline (ingest).
    *   **K**ibana: Visual Dashboard.
*   **Goal:** Trace a single user request across 5 different microservices (Distributed Tracing).

---

## 9. The 12-Factor App methodology
A manifesto for building modern, cloud-native (SaaS) applications.
**Key Factors for DevOps:**
1.  **Codebase:** One Git repo per service.
2.  **Dependencies:** Explicitly declare them (pom.xml, package.json). No "system-wide" installs.
3.  **Config:** **Store config in Environment Variables**, not code. (Prod config != Dev config).
4.  **Backing Services:** Treat DB/Cache as attached resources.
5.  **Build, Release, Run:** Strict separation of stages. CI builds artifacts; CD releases them.
6.  **Processes:** Execute as stateless processes. (Don't store session data in RAM).
7.  **Port Binding:** App exports itself via a port (e.g., `localhost:8080`).
8.  **Concurrency:** Scale out via the process model (add more replicas).
9.  **Disposability:** Fast startup, graceful shutdown (Critical for Auto-Scaling).
10. **Dev/Prod Parity:** Keep them identical to prevent "It works on my machine."
11. **Logs:** Treat logs as event streams (stdout/stderr). Don't manage logfiles.
12. **Admin Processes:** Run migration scripts as one-off tasks.

---

## 10. Industry Context Checklist
> [!IMPORTANT]
> - **Monolith First:** Almost all startups should start with a Monolith. Microservices introduce "Distributed System Complexity" that kills early productivity. Move to Microservices only when you *need* to scale teams or traffic.
> - **Idempotency:** In async messaging (Kafka), messages can be delivered twice. Your code must handle this gracefully (e.g., don't charge the customer twice).
> - **Service Mesh:** Advanced Service Discovery and Security (mTLS) is now often handled by a "Mesh" (like Istio), moving this logic out of your code and into the infrastructure.
