# Class 20: CI/CD Principles & DevOps Culture
**Topic of Study:** The Software Delivery Lifecycle (SDLC) Automation

---

## 1. Evolution of Delivery
*   **Waterfall (1970s):** Sequential. Requirements -> Design -> Code -> Test -> Deploy.
    *   *Problem:* 6-month cycles. High risk. "It works on my machine."
*   **Agile (2001):** Iterative. 2-week sprints.
    *   *Problem:* Developers moved fast, but Operations couldn't keep up.
*   **DevOps (2009):** Cultural shift. Dev + Ops share ownership.
    *   *Goal:* High velocity *and* high stability.

---

## 2. What is CI/CD?

### 2.1 Continuous Integration (CI)
The practice of merging code changes into a central repository frequently (multiple times a day).
*   **Key Action:** Automated Build & Test.
*   **Goal:** Detect integration errors as quickly as possible (`Fail Fast`).
*   **Workflow:**
    1.  Dev commits code.
    2.  CI Server (Jenkins/GitHub Actions) wakes up.
    3.  Runs Unit Tests.
    4.  Runs Linters & Security Scans (SAST).
    5.  Builds Artifact (Docker Image).

### 2.2 Continuous Delivery (CD)
The practice of automatically preparing the code for production release.
*   **Key Action:** Deploy to Staging.
*   **Condition:** Requires **Manual Approval** to go to Production.

### 2.3 Continuous Deployment (CD)
The Holy Grail. Every change that passes all tests is deployed to production automatically.
*   **Condition:** Requires extreme confidence in automated testing (99% coverage).

---

## 3. Deployment Strategies
How do we update the app without downtime?

### 3.1 Rolling Update (K8s Default)
Update one instance at a time.
*   *Pros:* Zero downtime. Cheap (no extra infra).
*   *Cons:* Rollback is slow.

### 3.2 Blue/Green Deployment
Create a full copy of the environment.
*   **Blue:** Live (v1).
*   **Green:** New (v2).
*   **Switch:** Move Load Balancer from Blue to Green.
*   *Pros:* Instant Rollback.
*   *Cons:* Double the cost (2x resources).

### 3.3 Canary Deployment
Release to a small subset of users (e.g., 5%).
*   *Monitor:* Error rates, Latency.
*   *Success:* Rollout to 10%, 50%, 100%.
*   *Failure:* Kill the canary immediately.
*   *Pros:* Lowest risk. Real-world testing.

---

## 4. Industry Context: Shift Left
> [!IMPORTANT]
> **Shift Left Security (DevSecOps):**
> Traditionally, Security Audits happened *after* deployment (Right side of the timeline).
> **Shift Left** means moving security to the *start* (Left side):
> 1.  **IDE:** Plugins scan for secrets while typing.
> 2.  **Commit:** Pre-commit hooks block bad code.
> 3.  **PR:** CI runs SAST (Static Analysis) before merge.
> 4.  **Register:** Container Scanning before it hits the registry.
