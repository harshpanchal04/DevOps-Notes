# Class 23: Self-Hosted Runners & CD Agents
**Topic of Study:** Deploying to Private Infrastructure

---

## 1. The Deployment Problem
GitHub Actions Runners are great, but they are in the cloud (Azure).
*   **Problem:** Your Production Kubernetes Cluster is in a VPC (Private Network). GitHub cannot see it.
*   **Solution:** **Self-Hosted Runners**.

### 1.1 Architecture
Instead of GitHub pushing to you, **you pull from GitHub**.
1.  Provision a VM inside your VPC (e.g., an EC2 instance).
2.  Install the **GitHub Actions Runner Agent** on that VM.
3.  The Agent opens a long-polling connection **outbound** to GitHub.
4.  No firewall ports need to be opened Inbound.

---

## 2. Setting Up a Self-Hosted Runner

### 2.1 Provision the VM
*   OS: Ubuntu 22.04 LTS.
*   Tools needed: `docker`, `kubectl`, `helm`, `aws-cli`.
    *   *Note:* The runner needs tools installed locally because it won't be using a pre-configured image like `ubuntu-latest`.

### 2.2 Register the Runner
1.  Go to Repo -> Settings -> Actions -> Runners -> New self-hosted runner.
2.  Select "Linux".
3.  Run the provided commands on your VM:
    ```bash
    # Download
    curl -o actions-runner-linux-x64.tar.gz -L https://...
    tar xzf ./actions-runner-linux-x64.tar.gz

    # Value: Create the config
    ./config.sh --url https://github.com/myuser/myrepo --token ABC123XYZ

    # Install as Service (Important for persistence)
    sudo ./svc.sh install
    sudo ./svc.sh start
    ```

---

## 3. Workflow Implementation
To use this runner, change `runs-on`:

```yaml
name: CD Pipeline (Private)

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: [self-hosted, linux]  # Targets your agents
    steps:
      - uses: actions/checkout@v3

      - name: Deploy to K8s
        run: |
          # executed INSIDE your VPC
          kubectl apply -f k8s/
```

---

## 4. Industry Context: Security Risks
> [!WARNING]
> **Security Warning:**
> Never use Self-Hosted Runners on **Public Repositories**.
> *   *Attack Vector:* A malicious user forks your repo, modifies the workflow to run a crypto miner, and opens a PR.
> *   *Result:* The PR triggers the workflow on *your* server, compromising your internal network.
> *   *Mitigation:* Only use self-hosted runners on Private Repositories or require approval for all external PRs.
