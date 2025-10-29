# Class 02: DevOps Culture, SDLC & AWS Networking
**Date:** 29th Oct  
**Topic of Study:** DevOps Methodology, DevSecOps, and Cloud Networking (VPC)

---

## 1. What is DevOps?
DevOps is not a specific tool (like Jenkins) or a role (like "DevOps Engineer").
It is a **Cultural Methodology** that bridges the gap between:
*   **Development (Dev):** Who want to ship features *fast*.
*   **Operations (Ops):** Who want to maintain system *stability*.

**The Core Conflict:** Devs introduce change (bugs), Ops resist change (stability).
**The Solution:** Shared ownership, automation, and faster feedback loops.

### The CALMS Framework
A standard industry framework to define DevOps:
1.  **C**ulture: Breaking down silos. Devs take responsibility for production bugs.
2.  **A**utomation: Removing manual toil (e.g., automated deployments vs manual file copying).
3.  **L**ean: Delivering value in small, incremental batches (Agile).
4.  **M**easurement: Tracking metrics (MTTR - Mean Time To Recovery).
5.  **S**haring: Knowledge transfer between teams.

---

## 2. SDLC vs. DevOps Lifecycle

| SDLC Phase | DevOps Equivalent | Tools Example |
| :--- | :--- | :--- |
| **Plan** | Plan | Jira, Trello |
| **Code** | Code | Git, VS Code |
| **Build** | Continuous Integration (CI) | Maven, Gradle, Docker |
| **Test** | Automated Testing | Selenium, JUnit, SonarQube |
| **Release** | Continuous Delivery (CD) | Jenkins, GitHub Actions |
| **Deploy** | Deployment | Kubernetes, ArgoCD |
| **Operate** | Infrastructure as Code (IaC) | Terraform, Ansible |
| **Monitor** | Observability | Prometheus, Grafana, ELK |

**Key Difference:** In traditional Waterfall SDLC, these steps happen once every few months. In DevOps, this loop can happen **multiple times a day**.

---

## 3. DevSecOps: Shift-Left Security
Traditionally, Security audits happened *after* development (just before release).
*   **Problem:** Finding a critical bug at the end delays the release by weeks.
*   **Solution:** **Shift Left**. Move security checks to the *beginning* of the pipeline.

### Security Scanning Types
1.  **SAST (Static Application Security Testing):** Scans *Source Code* for bad patterns (e.g., SQL Injection strings, hardcoded passwords).
    *   *Tools:* SonarQube, Checkmax.
2.  **SCA (Software Composition Analysis):** Scans *Dependencies* (3rd party libraries) for known CVEs.
    *   *Tools:* JFrog Xray, Snyk, Black Duck.
3.  **DAST (Dynamic Application Security Testing):** Scans the *Running Application* (Black-box testing) by trying to hack it.
    *   *Tools:* OWASP ZAP, Burp Suite.
4.  **Container Scanning:** Scans Docker images for OS-level vulnerabilities.
    *   *Tools:* Trivy, Clair.

---

## 4. Infrastructure as Code (IaC)
Managing servers manually (Clicking in AWS Console) is "ClickOps". It is error-prone and unrepeatable.
**IaC** treats infrastructure definitions (Servers, Networks, DBs) as **Code**.

*   **Declarative (Terraform):** "I want 3 servers." (Tool figures out how).
*   **Imperative (Bash/Ansible):** "Run these 5 commands to create servers."
*   **Benefits:** Version Control (Git), Audit trails, Disaster Recovery.

---

## 5. AWS VPC: Virtual Private Cloud
A **VPC** is your own logical data center within AWS. It provides complete network isolation.

### Core Components
1.  **Subnet:** A subdivision of the VPC IP range.
    *   **Public Subnet:** Has a route to the Internet Gateway.
    *   **Private Subnet:** No direct route to the internet.
2.  **Internet Gateway (IGW):** The logical router that connects the VPC to the public internet.
3.  **NAT Gateway:** Allows *Private Subnets* to send requests OUT (e.g., download updates) but prevents the internet from initiating connections IN.
4.  **Security Groups (SG):** A **Stateful** firewall attached to the Instance (EC2).
    *   *Rule:* "Allow Port 80 Inbound". (Outbound is allowed by default).
5.  **NACL (Network ACL):** A **Stateless** firewall attached to the Subnet.
    *   *Rule:* You must explicitly allow both Inbound AND Outbound traffic.

> [!TIP]
> **Packet Flow (Industry Context):**
> When a user requests your website:
> User -> IGW -> Router -> NACL (Subnet) -> Security Group (Instance) -> EC2.

---

## 6. Deployment Strategies
How do you update an application without downtime?

### 6.1 Blue-Green Deployment
*   **Setup:** Two identical environments (Blue = Live, Green = Idle).
*   **Action:** Deploy v2 to Green. Test it. Switch the Load Balancer to Green.
*   **Pros:** Instant rollback (switch back to Blue).
*   **Cons:** Double the cost (need 2x resources).

### 6.2 Canary Deployment
*   **Action:** Route 10% of traffic to v2, 90% to v1.
*   **Monitor:** If error rate is low, increase to 20%, 50%, 100%.
*   **Pros:** Lowest risk. Real-user testing.
*   **Cons:** Complex to set up (needs advanced Load Balancer).

### 6.3 Rolling Deployment
*   **Action:** Replace instances one by one (Update Server A, then B, then C).
*   **Pros:** No extra cost.
*   **Cons:** Rollback takes time.

---

## 7. Artifacts
An **Artifact** is the immutable output of a build process (e.g., `.jar`, `.war`, Docker Image, Binary).
*   **Repository Managers:** Nexus, JFrog Artifactory.
*   **Rule:** Never rebuild the same artifact twice. Build once, promote through environments (Dev -> QA -> Prod).
