# Class 04: Shell Scripting & Linux Permissions
**Topic of Study:** Automation, File Security, and Scripting Best Practices

---

## 1. Linux File Permissions Model
Linux follows the **Principle of Least Privilege**. Every file has an Owner, a Group, and a set of bits for Everyone Else.

### 1.1 The bitmask (`rwx`)
Permissions are defined by 3 bits:
*   **Read (r = 4):** Can open and view the file.
*   **Write (w = 2):** Can modify or delete content.
*   **Execute (x = 1):** Can run the file as a program/script.

| Binary | Decimal | Permission |
| :--- | :--- | :--- |
| `111` | 7 | `rwx` (Read, Write, Execute) |
| `101` | 5 | `r-x` (Read, Execute) |
| `100` | 4 | `r--` (Read Only) |

### 1.2 Changing Permissions (`chmod`)
*   **Numeric Mode:** `chmod 755 script.sh`
    *   `7` (Owner): `rwx`
    *   `5` (Group): `r-x`
    *   `5` (Others): `r-x`
*   **Symbolic Mode:** `chmod +x script.sh` (Add execute to all).

### 1.3 Access Control Lists (ACLs)
Standard permissions are limited (only one owner, one group).
*   **Problem:** I want User A to read, User B to write, and User C to have no access.
*   **Solution (ACL):** `setfacl` (Set File ACL).
    ```bash
    setfacl -m u:john:rw file.txt
    ```

---

## 2. Shell Scripting Fundamentals
A **Shell Script** is a program written for the command line interpreter (Bash). It automates tasks you would otherwise type manually.

### 2.1 The Shebang (`#!`)
The first line tells the kernel *which interpreter* to use.
```bash
#!/bin/bash
```
*   If missing, it typically defaults to the user's current shell, which might be `zsh` or `sh`, causing incompatibility.

### 2.2 Variables
*   **Definition:** `NAME="DevOps"` (No spaces around `=`).
*   **Access:** `echo $NAME` or `echo ${NAME}`.
*   **Environment Variables:** Global variables like `$PATH`, `$USER`, `$HOME`.

### 2.3 Special Variables (Arguments)
When you run `./script.sh arg1 arg2`:
*   `$0`: The script name (`./script.sh`).
*   `$1`: First argument (`arg1`).
*   `$#`: Total count of arguments.
*   `$?`: Exit status of the *last* command (0 = Success, Non-zero = Failure).

---

## 3. Control Flow & Logic

### 3.1 Conditional Statements (`if-else`)
```bash
if [ -f "/etc/passwd" ]; then
    echo "File exists."
else
    echo "File missing!"
fi
```
**Common Checks:**
*   `-f`: File exists.
*   `-d`: Directory exists.
*   `-z`: String is empty.
*   `-eq`: Numbers are equal.

### 3.2 Loops
**For Loop (Iterate over items):**
```bash
for server in web1 web2 db1; do
    ping -c 1 $server
done
```

**While Loop (Keep going until false):**
```bash
count=1
while [ $count -le 5 ]; do
    echo "Attempt $count"
    ((count++))
done
```

---

## 4. Industry Context: Scripting Best Practices
1.  **Strict Mode:** Always start scripts with `set -euo pipefail`.
    *   `-e`: Exit immediately if a command fails (prevents snowballing errors).
    *   `-u`: Treat unset variables as an error (prevents `rm -rf /$UNSET_VAR`).
    *   `-o pipefail`: Return the exit code of the *failed* command in a pipe, not the last one.
2.  **Idempotency:** Scripts should handle being run multiple times safely.
    *   *Bad:* `mkdir /tmp/logs` (Fails if exists).
    *   *Good:* `mkdir -p /tmp/logs` (Succeeds silently if exists).
3.  **Logging:** Don't just `echo`. Use timestamps.
    ```bash
    log() { echo "$(date +'%Y-%m-%d %H:%M:%S') - $1"; }
    log "Backup started."
    ```

---

## 5. Lab: Automating User Setup
**Scenario:** Create a script to onboard a new developer.
1.  Check if running as `root`.
2.  Create user.
3.  Add to `dev` group.
4.  Set default password.
5.  Force password change on login.

```bash
#!/bin/bash
set -euo pipefail

if [[ $EUID -ne 0 ]]; then
   echo "This script must be run as root"
   exit 1
fi

USERNAME=$1

if id "$USERNAME" &>/dev/null; then
    echo "User $USERNAME already exists."
else
    useradd -m -s /bin/bash "$USERNAME"
    echo "$USERNAME:TemporaryPass123" | chpasswd
    passwd -e "$USERNAME"
    echo "User $USERNAME created."
fi
```
