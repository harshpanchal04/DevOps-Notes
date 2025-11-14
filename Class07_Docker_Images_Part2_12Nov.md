# Class 07: Dockerfile & Image Building Deep Dive
**Date:** 12th Nov  
**Topic of Study:** Infrastructure as Code for Containers, Dockerfile Syntax

---

## 1. What is a Dockerfile?
A `Dockerfile` is a text document that contains all the commands a user could call on the command line to assemble an image.
*   It is the **Source Code** for your infrastructure.
*   It automates the creation of the image.

---

## 2. Core Instructions Breakdown

### 2.1 `FROM`
The foundation.
*   **Must** be the first non-comment instruction.
*   `FROM ubuntu:20.04`
*   **Multistage Builds:** You can have multiple `FROM` lines to optimize size (Build in one, Copy artifact to another).

### 2.2 `RUN` (Build Time)
Executes commands inside the image **during the build process**.
```dockerfile
RUN apt-get update && apt-get install -y python3
```
*   **Layering:** Each `RUN` creates a committed layer.
*   **Optimization:** Chain commands with `&&` to reduce layer count and image size.

### 2.3 `CMD` vs `ENTRYPOINT` (Runtime)
The most confusing topic for beginners.

| Instruction | Behavior | Can be overridden? |
| :--- | :--- | :--- |
| **CMD** | Default arguments or command. | Yes, easily by arguments in `docker run`. |
| **ENTRYPOINT** | The main executable. | No, arguments are *appended* to it. |

**The Golden Combo:**
```dockerfile
ENTRYPOINT ["python", "app.py"]
CMD ["--help"]
```
*   If user runs `docker run myapp`: Executes `python app.py --help`
*   If user runs `docker run myapp --version`: Executes `python app.py --version`

### 2.4 `COPY` vs `ADD`
*   **COPY:** strictly copies local files -> container. **(Preferred)**.
*   **ADD:** Can copy local files, BUT ALSO:
    *   Download from URL (`ADD https://google.com/...`).
    *   Auto-extract tarballs (`ADD data.tar.gz /data`).
*   **Why COPY?** It's explicit. `ADD` does magic things that can surprise you.

### 2.5 `WORKDIR`
Sets the current directory for following commands.
*   Like `cd` in Linux.
*   **Best Practice:** Always use absolute paths. `WORKDIR /app`.

---

## 3. The Build Context
```bash
docker build -t my-app .
```
What does the `.` mean?
*   It is the **Context**.
*   Docker CLI zips **everything** in the current folder and sends it to the Daemon.
*   **Warning:** If you have a 5GB ISO file in the folder, Docker sends 5GB to the daemon before building.
*   **Solution:** Use `.dockerignore` (works like `.gitignore`) to exclude files.

---

## 4. Hands-On: A Complete Example
**File: `Dockerfile`**
```dockerfile
# 1. Base Image - Semantic Versioning
FROM python:3.9-slim

# 2. Setup Working Dir
WORKDIR /app

# 3. Install Dependencies (Cached Layer)
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# 4. Copy Code (Frequent Change Layer)
COPY . .

# 5. Runtime
ENTRYPOINT ["python"]
CMD ["server.py"]
```

**Understanding Layer Caching:**
*   We copy `requirements.txt` **before** the code.
*   **Why?** If you change your code (`server.py`), Docker sees line 4 changed. It invalidates cache for line 4 and below.
*   But it **keeps the cache** for line 3 (pip install).
*   This makes builds take **2 seconds** instead of **2 minutes**.

---

## 5. Industry Context: Vulnerability Management
> [!IMPORTANT]
> **Supply Chain Attacks:**
> Public images can contain malware.
> *   **Docker Scan:** Use `docker scan my-image` to check for CVEs (Common Vulnerabilities).
> *   **Golden Images:** Companies rarely use `FROM ubuntu` directly. They build a hardened internal base image, security scan it, host it on a private registry, and force developers to `FROM private-registry/ubuntu`.

> [!TIP]
> **Multi-Stage Builds for Go/Java:**
> Don't ship your compiler to production.
> 1.  Stage 1 (Build): `FROM golang:1.19` -> Run `go build`.
> 2.  Stage 2 (Run): `FROM alpine` -> Copy binary from Stage 1.
> *   **Result:** A 10MB image instead of a 800MB image.
