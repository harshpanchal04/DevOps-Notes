# Class 03: Linux Foundations & CI/CD Pipelines
**Date:** 31st Oct  
**Topic of Study:** Operating System Internals, Testing Strategies, and Pipeline Architecture

---

## 1. CI/CD: The Engine of DevOps
**CI/CD** automates the software supply chain.

### 1.1 Continuous Integration (CI)
The practice of merging code to the main branch **frequently** (daily).
*   **Trigger:** Developer pushes code (`git push`).
*   **Steps:**
    1.  **Checkout:** Get code.
    2.  **Build:** Compile (Java/C++) or Transpile (TS -> JS).
    3.  **Test:** Run Unit Tests.
    4.  **Scan:** Run SAST/Linting.
    5.  **Package:** Create the Artifact (Docker Image).
*   **Outcome:** A verified artifact ready for deployment.

### 1.2 Continuous Delivery (CD) vs Deployment
*   **Continuous Delivery:** The artifact is deployed to Staging automatically. Deployment to **Production** requires a **Manual Approval** (Button Click).
    *   *Use Case:* Banks, Enterprise Software (Risk Control).
*   **Continuous Deployment:** The artifact goes all the way to Production **automatically** if tests pass.
    *   *Use Case:* Tech Startups, Facebook, Netflix (Speed).

---

## 2. Testing Strategies in CI/CD
A pipeline without tests is just a "Bug Shipping Mechanism".

| Test Type | Scope | Tools |
| :--- | :--- | :--- |
| **Unit Testing** | Smallest function. (e.g., `calc_tax()`). Mocks all external dependencies (DB, API). | JUnit, PyTest, Jest |
| **Integration Testing** | Interaction between modules. (e.g., API talks to DB). | Postman, REST Assured |
| **System Testing** | End-to-End flows. (e.g., "User logs in and buys item"). | Selenium, Cypress |
| **Performance Testing** | Load/Stress testing. (e.g., "Can we handle 10k users?"). | JMeter, K6 |

### The Importance of Mocking
**Mocking** simulates the behavior of real objects.
*   **Scenario:** You want to unit test a function that sends an SMS via Twilio.
*   **Problem:** If you run the test 100 times, you send 100 SMS messages (Cost + Time).
*   **Solution:** **Mock** the Twilio Client. "If I call `sendSMS`, assume it returned `200 OK`."
*   **Result:** Test runs in milliseconds, costs $0.

---

## 3. Linux Foundations
Linux is the kernel of the internet. 90% of the Cloud runs on Linux.

### 3.1 Architecture Layer Cake
1.  **Hardware:** CPU, RAM, Disk.
2.  **Kernel:** The Core. Communicates directly with hardware.
    *   *Monolithic Kernel:* Linux (Drivers are inside the kernel).
    *   *Microkernel:* Minix (Drivers are user processes).
3.  **Shell:** The Command Line Interface (CLI). It interprets your text commands (`ls`, `cd`) and tells the Kernel what to do. (Bash, Zsh).
4.  **User Space:** Where your applications (Nginx, Chrome, Python) run.

### 3.2 Key Concepts
*   **"Everything is a File":** Hard drives (`/dev/sda`), Keyboards, Processes (`/proc/123`) — all are accessed as files in the directory tree.
*   **The Root (`/`):** The top of the hierarchy. There are no "C: Drives". Drives are **Mounted** to folders (e.g., `/mnt/usb`).

---

## 4. AWS Networking Refresher: IP Types
When you launch a Linux VM (EC2) in AWS, it has IP addresses.

| IP Type | Persistence | Accessibility |
| :--- | :--- | :--- |
| **Private IP** | Permanent (for life of instance). | Internal VPC only. |
| **Public IP** | **Dynamic**. Changes on Stop/Start. | Public Internet. |
| **Elastic IP (EIP)** | **Static**. Costs money if unused. | Public Internet. Reserved for your account. |

> [!IMPORTANT]
> **Industry Context (EIP Limit):**
> AWS limits Elastic IPs (usually 5 per region).
> **Best Practice:** Do not assign EIPs to every server. Put servers behind a **Load Balancer** or **NAT Gateway**, which hold the static IPs.
