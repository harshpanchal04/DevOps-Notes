# Class 22: DevSecOps & Security Automation
**Topic of Study:** SAST, SCA, and Container Scanning

---

## 1. The Secure Pipeline
A standard CI pipeline builds code. A **DevSecOps** pipeline builds code *securely*.

### 1.1 The Security Gates
1.  **SCA (Software Composition Analysis):** Checks libraries/dependencies (e.g., `log4j`, `express`).
    *   *Tool:* OWASP Dependency Check, Snyk.
2.  **SAST (Static Application Security Testing):** Checks source code (SQL Injection, XSS).
    *   *Tool:* SonarQube, GitHub CodeQL.
3.  **Container Scanning:** Checks the base image (Alpine, Ubuntu) for CVEs.
    *   *Tool:* Trivy, Grype.

---

## 2. Implementing SCA (Dependency Checks)
Your code might be secure, but your dependencies might not be.
*   **Action:** `dependency-check/Dependency-Check_Action`
*   **Workflow Integration:**
    ```yaml
    - name: Run OWASP Dependency Check
      uses: dependency-check/Dependency-Check_Action@main
      with:
        project: 'MyProject'
        path: '.'
        format: 'HTML'
    ```
*   **Output:** Generates an HTML report identifying known vulnerabilities (CVEs) in `pom.xml` or `package.json`.

---

## 3. Implementing SAST (Code Analysis)
Find bugs before running the app.

### 3.1 SonarQube Cloud
1.  Create project on SonarCloud.io.
2.  Get `SONAR_TOKEN` and add to GitHub Secrets.
3.  **Workflow Integration:**
    ```yaml
    - name: SonarCloud Scan
      uses: SonarSource/sonarcloud-github-action@master
      env:
        GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
    ```
*   *Result:* A dashboard showing "Quality Gate" status (Passed/Failed).

---

## 4. Container Security (Trivy)
Scanning Docker images for OS-level vulnerabilities.
*   **Tool:** Aquasecurity Trivy.
*   **Integration:**
    ```yaml
    - name: Run Trivy Scanner
      uses: aquasecurity/trivy-action@master
      with:
        image-ref: 'myapp:${{ github.sha }}'
        format: 'table'
        exit-code: '1' # Fail build if High/Critical issues found
        ignore-unfixed: true
        severity: 'CRITICAL,HIGH'
    ```
*   *Outcome:* If your `FROM node:14` image has a critical OpenSSL bug, the build fails.

---

## 5. Lab: The "Golden Image" Pipeline
**Goal:** Build, Scan, and only Push if Secure.
1.  **Build** Docker Image tag `latest`.
2.  **Scan** `latest` with Trivy.
    *   *If Scan fails:* Stop. Do not push.
    *   *If Scan passes:* Push to DockerHub.

```yaml
jobs:
  build-secure:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Build Docker Image
        run: docker build -t myapp:latest .
      
      - name: Trivy Scan
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: 'myapp:latest'
          severity: 'CRITICAL,HIGH'
          exit-code: '1'
      
      - name: Push to DockerHub
        if: success()
        run: |
          docker login ...
          docker push myapp:latest
```
