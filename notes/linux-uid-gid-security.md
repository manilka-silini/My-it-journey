# Linux UID & GID Ranges: Security & DevSecOps Notes

> **Why I noted this:**  
> While setting up my Linux lab, I got curious about what is actually happening under the hood—what these `UID`/`GID` numbers mean, how the system uses them to enforce ownership, and what security mistakes I can prevent or fix myself. Documenting this is my first step toward understanding Linux permissions from first principles before moving into container security and DevSecOps.

A practical reference on how Debian/Kali Linux assigns User IDs (UIDs) and Group IDs (GIDs), privilege separation (`root`, `sudo`, and standard non-sudo accounts), real-world DevSecOps risks, and quick audit commands.

---

## 1. Debian / Kali Linux UID & GID Map

| Range (UID & GID) | Type | Privilege / Description |
| :--- | :--- | :--- |
| **`0`** | **Root (Superuser)** | Full administrative control over the entire system. **Not** a service account—has unrestricted access to all files, processes, and kernel operations. |
| **`1–99`** | **Static System** | Fixed IDs pre-assigned by Debian (`base-passwd`) so they remain identical across all Debian/Kali/Ubuntu machines (e.g., `www-data` = `33`, `sudo` group GID = `27`). |
| **`100–999`** | **Dynamic System** | Assigned dynamically when packages are installed (e.g., service UIDs/GIDs). Numbers can vary between different machines, but remain fixed on a single system once created. |
| **`1000–59999`** | **Regular / Standard (Non-Sudo)** | Default human user accounts and their primary groups (e.g., first user = `1000`). A **clean standard account** has **no `sudo` access** and can only manage its own files and permitted resources (Principle of Least Privilege). |
| **`1000–59999` + GID `27` (`sudo`)** | **Sudo-Enabled Standard Account** | A regular human user (`UID 1000+`) added to the secondary **`sudo` group (`GID 27`)**. Runs normally with limited privileges, but can temporarily elevate commands to `root` (`UID 0`) using `sudo` + password. |
| **`60000–64999`** | **On-Demand Static** | Special static IDs reserved by Debian for specific packages; created only when those packages are installed. |
| **`65534`** | **Unprivileged Fallback** | `nobody` (user) / `nogroup` (group). Holds minimal/no privileges—used for isolated daemons or unmapped permissions. |
| **`65535`** | **Reserved (Do Not Use)** | Historically tied to a 16-bit error code (`-1`). Never assigned to users or groups in Linux. |
| **`100000–600100000`** | **Subordinate IDs (`subuid` / `subgid`)** | ID blocks allocated for **rootless containers** (Docker/Podman). Each regular user gets a block of 65,536 subordinate IDs to map container users safely onto the host. |

> **Key Distinction (`root` vs. `sudo` vs. non-sudo):**  
> - **Non-sudo (Standard Account):** Safest daily user—cannot install system packages or modify OS files.  
> - **Sudo User:** Still has a `1000+` UID, but belongs to group `27 (sudo)` so administrative actions are deliberate, password-protected, and logged.  
> - **Root (`UID 0`):** Unrestricted at all times. Avoid logging in directly as `root` for daily tasks.

---

## 2. Real-World & DevSecOps Concepts

### 1. The Underscore (`_`) Convention & `nologin`
Under Debian Policy, packages are encouraged to prefix newly created system usernames with an underscore (e.g., `_apt`) to prevent naming collisions with human user accounts. These accounts typically use `/usr/sbin/nologin` as their shell, blocking interactive SSH or console logins.

### 2. Orphaned Files & UID Reuse Risk (Security Vulnerability)
If an employee's account (e.g., `UID 1001`) is deleted **without** removing or reassigning their files, those files still belong to numeric ID `1001`. When a new intern is created later and the OS automatically assigns `UID 1001` to them, the intern immediately inherits ownership of the former employee's sensitive files.  
* **DevSecOps Fix:** Always run a `-nouser` audit during user offboarding to catch and clean up orphaned files.

### 3. Cross-Machine UID Mismatch (Shared Storage & Backups)
The Linux kernel evaluates file ownership by **numeric ID**, not username. Because Dynamic System (`100–999`) and Regular (`1000+`) IDs can differ across servers, mounting shared folders (NFS) or restoring backups onto another machine can cause `"Permission denied"` errors or expose files to the wrong user.

### 4. Containers (Docker / Podman) & `100000+` (`subuid`)
Containers share the host's Linux kernel. If a containerized app runs as `UID 0 (root)` in default **rootful mode** and suffers a container escape, the attacker gains serious leverage over the host server.  
* **DevSecOps Mitigation:**
  1. Specify a non-root `USER` inside the `Dockerfile` (Least Privilege).
  2. Run containers in **rootless mode** (Docker/Podman), using the `100000–600100000` (`subuid`) range to map container `UID 0` to an unprivileged UID on the host.

---

## 3. Quick Audit & Verification Commands

```bash
grep "^_apt:" /etc/passwd                      # Inspect a Debian dynamic '_' system user entry
cat /etc/subuid                                # View the 100000+ subordinate ID block allocated to users
sudo find /home /tmp -nouser -ls 2>/dev/null   # DevSecOps audit: locate orphaned files with no valid owner
