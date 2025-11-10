# Class 05: Introduction to Docker
**Date:** 07th Nov  
**Topic of Study:** Containerization Basics, Docker Architecture, and First Run

---

## 1. The Container Revolution
Before Docker, we had "it works on my machine."
After Docker, we ship the machine.

### 1.1 What is a Container?
A container is a standard unit of software that packages code and all its dependencies so the application runs quickly and reliably from one computing environment to another.
*   **Virtual Machines (VMs)** virtualize the *Hardware*.
*   **Containers** virtualize the *Operating System*.

**Key Difference:**
*   **VM:** Heavy (GBs). Boots a full OS (Kernel, Drivers, Init). Takes minutes to start.
*   **Container:** Lightweight (MBs). Shares the Host Kernel. Starts in milliseconds.

---

## 2. Docker Architecture
Docker is a Client-Server application.

### 2.1 The Components
1.  **Docker Client (`docker` CLI):** The command line tool you type into. It uses REST API to talk to the Daemon.
2.  **Docker Daemon (`dockerd`):** The heavy lifter. A background process (service) that manages images, containers, networks, and storage.
3.  **Docker Registry (Hub):** The "App Store" for container images.

> **Packet Flow:**
> User runs `docker run nginx` -> Client sends API request to Daemon -> Daemon checks local cache -> If missing, Daemon pulls from Registry -> Daemon creates Container.

---

## 3. Hands-On: First Run
Connecting to an EC2 instance and running your first container.

### 3.1 The `hello-world` test
```bash
docker run hello-world
```

**Output Analysis:**
```text
Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world
...
Hello from Docker!
This message shows that your installation appears to be working correctly.
```

**What really happened?**
1.  **Resolution:** Docker checked local disk. Image missing.
2.  **Pull:** Docker downloaded layers from `docker.io/library/hello-world`.
3.  **Create:** Docker created a new container ID.
4.  **Start:** Docker executed the binary inside the container.
5.  **Stop:** The binary finished printing and the container stopped (Exited).

---

## 4. The `docker run` Lifecycle
The command `docker run` is actually a combination of three commands:
1.  `docker pull`: Download the image.
2.  `docker create`: Set up the filesystem and namespaces (but don't run).
3.  `docker start`: Create the process and execute ENTRYPOINT.

### 4.1 Interactive Mode
To enter a container like a virtual machine:
```bash
docker run -it ubuntu bash
```
*   `-i` (Interactive): Keep STDIN open.
*   `-t` (TTY): Allocate a pseudo-terminal (so you get a prompt).
*   `bash`: The command to run inside.

**Check Process Isolation:**
Inside the container, run `ps -ef`. You will see **PID 1** is `bash`. Utilization is near zero. The container *thinks* it is the only thing running on the machine.

---

## 5. Industry Context: The Daemon Security Risk
> [!WARNING]
> **Root Privileges:**
> The Docker Daemon (`dockerd`) runs as **root**.
> If you give a user access to the `docker` CLI group, you are effectively giving them **root access** to the host.
> *   *Exploit:* A user can mount the host's root filesystem into a container (`-v /:/host`) and delete system files.

> [!TIP]
> **Rootless Docker:**
> Modern security standards often require "Rootless Docker" or "Podman", which run containers without requiring superuser privileges on the host.

---

## 6. Troubleshooting
*   **"Cannot connect to the Docker daemon at unix:///var/run/docker.sock":**
    *   *Cause:* The daemon is not running, or your user is not in the `docker` group.
    *   *Fix:* `sudo systemctl start docker` OR `sudo usermod -aG docker $USER`.
