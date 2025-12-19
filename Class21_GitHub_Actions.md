# Class 21: GitHub Actions (CI Implementation)
**Topic of Study:** Workflow Syntax, Runners, and Automation

---

## 1. Components of GitHub Actions
GitHub Actions is an event-driven automation platform built into GitHub.

### 1.1 The Workflow File (`.github/workflows/main.yml`)
*   **Location:** Must be in `.github/workflows/`.
*   **Format:** YAML.

### 1.2 Key Hierarchy
1.  **Workflow:** The top-level container (e.g., "Build and Test").
2.  **Event (`on`):** What triggers it? (Push, PR, Schedule).
3.  **Job:** A set of steps that run on a specific runner. Jobs run in **Parallel** by default.
4.  **Step:** A single task (Run a script or use an Action). Steps run in **Sequence**.
5.  **Runner:** The server executing the job (e.g., `ubuntu-latest`).

---

## 2. Basic Workflow Syntax

```yaml
name: CI Pipeline

on:
  push:
    branches: [ "main" ]
  pull_request:
    branches: [ "main" ]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout Code
        uses: actions/checkout@v3

      - name: Run Script
        run: echo "Hello, World!"
```

### 2.1 Triggers (`on`)
*   `push`: Runs when code is pushed.
*   `pull_request`: Runs when a PR is opened/updated.
*   `schedule`: Runs on a cron schedule (`cron: '0 0 * * *'`).
*   `workflow_dispatch`: Adds a "Run Workflow" button in the UI (Manual).

---

## 3. Actions vs. Shell Commands

### 3.1 `uses` (Pre-built Actions)
Reuse code written by the community.
*   `actions/checkout`: Clones your repo. **Mandatory** for 99% of jobs.
*   `actions/setup-node`: Installs Node.js.
*   `docker/login-action`: Logs into Docker Hub.

### 3.2 `run` (Shell Commands)
Executes bash/powershell commands.
```yaml
- name: Install Dependencies
  run: npm install

- name: Run Tests
  run: |
    npm test
    npm run build
```

---

## 4. Advanced: Matrix Strategies
Want to test on Node 14, 16, and 18? Don't write 3 jobs. Use a Matrix.

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        node-version: [14.x, 16.x, 18.x]
    steps:
      - uses: actions/setup-node@v3
        with:
          node-version: ${{ matrix.node-version }}
```
**Result:** GitHub creates 3 parallel jobs, one for each version.

---

## 5. Industry Context: Secrets Management
Never hardcode passwords.
1.  Go to Repo Settings -> Secrets and variables -> Actions.
2.  Add `DOCKER_PASSWORD`.
3.  Use in workflow:
    ```yaml
    - name: Docker Login
      run: docker login -u myuser -p ${{ secrets.DOCKER_PASSWORD }}
    ```
    *GitHub automatically redacts secrets in logs (`***`).*
