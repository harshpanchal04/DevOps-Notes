# Class 06: Docker Under the Hood & VM Comparison
**Date:** 10th Nov  
**Topic of Study:** Virtualization vs Containerization, Layers, and Boot Process

---

## 1. Implementation Models: Bare Metal vs VM vs Container

### 1.1 Bare Metal
The traditional way.
*   **Stack:** Hardware -> Kernel -> App.
*   **Pros:** Performance (100% hardware access).
*   **Cons:** Single Tenant. If App A requires Lib v1 and App B requires Lib v2, they conflict (Dependency Hell). Efficiency is low (one app usually can't use 64 cores fully).

### 1.2 Virtual Machines (Hypervisor)
The virtualization era.
*   **Stack:** Hardware -> Hypervisor -> **Guest OS** -> App.
*   **Components:**
    *   **Type 1 (ESXi):** Hypervisor runs on metal. (Data center standard).
    *   **Type 2 (VirtualBox):** Hypervisor runs on OS. (Desktop standard).
*   **The Heavy Cost:** Each VM has a full BIOS, Bootloader, Kernel, and Init System.
    *   *Boot Time:* Minutes.
    *   *Size:* GBs.

### 1.3 Containers (Docker)
The modern era.
*   **Stack:** Hardware -> Host Kernel -> Engine -> App.
*   **The Trick:** There is **NO Guest OS**.
    *   The container uses the **Host's Kernel** for CPU/RAM scheduling.
    *   It only brings its own **User Space** (Binaries, Libraries, `/etc`, `/bin`).

---

## 2. The Boot Process: Why Docker is Fast
Let's compare the startup sequence.

| Step | Virtual Machine | Docker Container |
| :--- | :--- | :--- |
| **1** | Power On (BIOS/UEFI) | N/A |
| **2** | MBR/GPT Lookup | N/A |
| **3** | Bootloader (Grub) | N/A |
| **4** | Kernel Load | **Already Loaded** (Shared) |
| **5** | Init System (Systemd) | N/A (Usually) |
| **6** | Application Start | Application Start |

**Conclusion:** Docker skips steps 1-5. It essentially just starts a process (`fork/exec`), which takes **milliseconds**.

---

## 3. Docker Image Architecture
An image is not a single file. It is a **collection of Read-Only Layers**.

### Automatic Layering (Union File System)
When you pull `ubuntu`, you might see 3 layers download.
When you pull `nginx`, you might see 5 layers.
*   **Sharing:** If both images start with `FROM debian`, they **share** the Debian base layer on disk. This saves massive storage.

### The Writable Layer
When a container starts, Docker adds a thin **Read-Write Layer** on top.
*   Any file you change is copied from the Read-Only later to the Read-Write layer (**Copy-On-Write**).
*   When the container is deleted, this top layer is destroyed. The underlying image remains untouched.

---

## 4. Hands-On: Managing Images

### Basic Commands
1.  **List Images:**
    ```bash
    docker images
    ```
2.  **Pull specific version:**
    ```bash
    docker pull nginx:1.21
    ```
    *   *Note:* Always use tags tags in production. `latest` is dangerous because it changes.
3.  **Remove Image:**
    ```bash
    docker rmi <image_id>
    ```

### Saving & Loading (Air-Gapped Environments)
How do you move an image to a server with no internet?
1.  **Export:**
    ```bash
    docker save -o my-app.tar my-app:v1
    ```
2.  **Transfer:** Copy `.tar` to USB/SCP.
3.  **Import:**
    ```bash
    docker load -i my-app.tar
    ```

---

## 5. Industry Context: The "Latest" Trap
> [!IMPORTANT]
> **Never use `:latest` in Production.**
> *   `postgres:latest` today might be v14. Tomorrow it might be v16 (Breaking changes).
> *   **Golden Rule:** Pin your versions. Use `postgres:14.2-alpine`.

> [!TIP]
> **Alpine Linux:**
> You will often see images like `python:3.9-alpine`.
> **Alpine** is a lightweight Linux distro (5MB size) vs Ubuntu (70MB).
> *   *Pros:* Faster pull, smaller attack surface (security).
> *   *Cons:* Uses `musl` libc instead of `glibc`, which can break some C-extensions (DNS resolution, Python wheels). Test thoroughly before switching.
