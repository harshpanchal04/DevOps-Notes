# Class 08: Container Internals & Runtime Architecture
**Date:** 14th Nov  
**Topic of Study:** Process Isolation, Namespaces, and the Container Lifecycle

---

## 1. Defining the Container
A container is **not** a Virtual Machine. It is **not** an emulator.
**Definition:** A container is a standard Linux process with **restrictions** and **segmentation** applied to it.
*   **Formula:** Container = Process + Namespaces (Isolation) + Cgroups (Limits) + Capabilities (Permissions).

### 1.1 The "Fake World"
When you start `docker run nginx`, the Nginx process *thinks*:
1.  **PID 1:** "I am the first process on this computer." (PID Namespace).
2.  **Network:** "I have my own IP address (172.17.0.2)." (Network Namespace).
3.  **User:** "I am Root." (User Namespace).
4.  **Disk:** "I can see the whole filesystem." (Mount Namespace).

**Reality:** The Host OS sees it as just "Process 4533" running as a standard user, limited to a folder on the disk.

---

## 2. Docker Engine Internals
When you type `docker run`, a complex chain of events occurs involves 3 separate binaries.

### 2.1 The Chain of Command
1.  **Docker Client:** Sends JSON to the Daemon.
2.  **Docker Daemon:** Validates config, pulls image. Talks to `containerd`.
3.  **containerd:** The industry-standard "Container Manager". It creates the bundle (filesystem + config). Talks to `runc`.
4.  **runc:** The low-level runtime.
    *   It talks power-level kernel syscalls (`clone`, `unshare`, `pivot_root`) to actually spawn the process.
    *   Once the process starts, `runc` **exits**.
5.  **containerd-shim:** A tiny process that stays alive to watch the container. It captures STDOUT/STDERR and ensures the container doesn't die if the Docker Daemon restarts (Crash-loop protection).

---

## 3. Namespaces: The Walls
Namespaces partition the kernel resources so that one process sees one set of resources, while another process sees a different set.

| Namespace | What it Isolates | Result |
| :--- | :--- | :--- |
| **PID** | Process IDs | Container sees itself as PID 1. |
| **NET** | Network Stack | Own IP, Port Range (0-65535), Routing Table. |
| **MNT** | Filesystem | Own Root (`/`), `/proc`, `/tmp`. |
| **UTS** | Hostname | Can have hostname `web-01` distinct from Host. |
| **IPC** | Inter-Process Comm | Cannot read shared memory of other containers. |
| **USER** | User IDs | UID 0 inside can mapped to UID 1000 outside. |

---

## 4. Control Groups (Cgroups): The Budget
While Namespaces limit **Vision** (What you can see), Cgroups limit **Resources** (What you can use).
*   **Memory Controller:** "Limit this group to 512MB RAM." (If exceeded -> OOM Kill).
*   **CPU Controller:** "Limit this group to 0.5 CPU cores." (Throttling).
*   **PIDs Controller:** "Limit this group to 100 processes." (Prevents Fork Bombs).

---

## 5. Industry Context: The "PID 1" Problem
> [!WARNING]
> **Why `docker kill` takes 10 seconds:**
> When you run `docker stop`, Docker sends `SIGTERM` to PID 1.
> *   Standard Linux processes handle SIGTERM by shutting down gracefully.
> *   **The Problem:** Kernels treat PID 1 specially. It ignores default signal handlers. If your app (e.g., a Java Jar) runs as PID 1 and doesn't explicitly listen for SIGTERM, it ignores the stop command.
> *   **Result:** Docker waits 10s, gets annoyed, and sends `SIGKILL` (Force Kill).
>
> **Best Practice:** Use an "init" process like `tini` as the ENTRYPOINT, which handles signals and passes them to your app.

---

## 6. The Ephemeral Lifecycle
*   **Start:** `runc` creates the namespaces.
*   **Run:** Process runs. `shim` monitors it.
*   **Stop:** Process exits.
    *   `shim` tells `containerd`.
    *   `containerd` tears down the namespaces.
    *   **Data Loss:** The writable layer is deleted (unless Volume used).

**Conclusion:** Containers are designed to die. Do not treat them like pets; treat them like cattle.
