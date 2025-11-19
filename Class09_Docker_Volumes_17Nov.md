# Class 09: Docker Volumes & Storage Strategies
**Date:** 17th Nov  
**Topic of Study:** Data Persistence, Storage Drivers, and Backup Strategies

---

## 1. The Persistence Problem
By design, containers are **Stateless**.
1.  Image (Read-Only) + Writable Layer (Read-Write).
2.  When container is removed (`docker rm`), the Writable Layer is **deleted**.
3.  **Problem:** If you run a Database inside a container, your data is gone when the container upgrades.

**The Solution:** Volumes.
A Volume is a directory on the Host filesytem that is "punched through" into the container. It bypasses the Copy-On-Write driver and works at native disk speed.

---

## 2. Storage Types

### 2.1 Named Volumes (The Standard)
Managed by Docker. Stored in `/var/lib/docker/volumes/`.
*   **Create:** `docker volume create my-data`
*   **Usage:** `docker run -v my-data:/var/lib/mysql mysql`
*   **Pros:** Easy to backup, works with Volume Drivers (Cloud storage), Permissions managed by Docker.
*   **Cons:** Hard to access files from Host (root access needed).

### 2.2 Bind Mounts (The Developer's Friend)
A specific folder on the Host is mapped to the Container.
*   **Usage:** `docker run -v /home/user/project:/app nginx`
*   **Pros:** Changes on Host are instantly visible in Container. Essential for **Local Development** (Hot Reload).
*   **Cons:** Permissions issues (User ID inside vs User ID outside). Relies on specific host path structure (not portable).

### 2.3 tmpfs Mounts (The Secure Option)
Stores data in **RAM** only. Never written to disk.
*   **Usage:** `docker run --tmpfs /secrets nginx`
*   **Use Case:** Storing private keys, security tokens, or high-speed cache that must not survive a reboot.

---

## 3. Storage Drivers: Overlay2
How does Docker simulate a "merged" filesystem?
*   **Overlay2:** The current standard driver.
*   **LowerDir:** The Image layers (Read-Only).
*   **UpperDir:** The Writable Container layer.
*   **MergedDir:** The unified view the application sees.
*   **Copy-On-Write (CoW):** If you try to edit a file that exists in LowerDir, Docker **copies** the entire file up to UpperDir first, then modifies it.
    *   *Performance Impact:* First write is slow. Subsequent writes are fast.

---

## 4. Industry Context: Storage in Production
> [!IMPORTANT]
> **Docker Volumes vs Kubernetes PVs:**
> In a single-node Docker setup, "Named Volumes" are fine.
> In a **Kubernetes Cluster**, a local Named Volume is dangerous.
> *   *Scenario:* Pod A runs on Node 1 and saves data to Volume X. Pod A crashes and moves to Node 2. Volume X is still on Node 1. **Data is lost to the app.**
>
> **Best Practice:** In Production/Orchestration, we use **Network File Systems** (NFS, AWS EBS, Azure Disk) via CSI (Container Storage Interface) drivers, so the storage "follows" the container.

---

## 5. Practical Lab: Persistence Test
1.  **Create Volume:** `docker volume create test-vol`
2.  **Run v1:** `docker run -v test-vol:/data ubuntu echo "Hello" > /data/file.txt`
3.  **Destroy v1:** `docker rm <id>`
4.  **Run v2:** `docker run -v test-vol:/data ubuntu cat /data/file.txt`
5.  **Result:** "Hello". Data survived the death of the container.
