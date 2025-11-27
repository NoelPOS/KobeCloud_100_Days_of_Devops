# 🧨 Day 30: Git Hard Reset

> **⚠️ Dynamic Environment Warning**
> Please note that the specific details in this guide (IP addresses, Usernames, Passwords, Directory Names, and Port Numbers) are generated dynamically by the lab environment.
> * **Always replace** `/usr/src/kodekloudrepos/apps` with your specific repository path.
> * **Always replace** `add data.txt file` with the specific commit message you need to reset to.

## 📋 Scenario
The **Nautilus** application development team was using a repository for testing. A developer pushed several "junk" commits that need to be removed completely.
They want to clean the repository so that the **HEAD** (the latest state) points back to a specific previous commit, erasing everything that happened after it.

**Task Requirements:**
1.  Access the **Storage Server**.
2.  Navigate to `/usr/src/kodekloudrepos/apps`.
3.  Identify the commit with the message: **"add data.txt file"**.
4.  **Reset** the repository history to that commit (deleting newer commits).
5.  **Force Push** the changes to the remote origin.

## 💻 Infrastructure Details
| Server | Role | Hostname | IP Address | User | Password |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Storage Server** | Git Server | `ststor01` | `172.16.238.15` | `natasha` | `Bl@kW` |



---

## 🛠️ Step-by-Step Implementation

### Step 1: Access and Prepare
SSH into the storage server as the user `natasha`.

```bash
ssh natasha@172.16.238.15
# Password: Bl@kW
```

Navigate to the repository:

```bash
cd /usr/src/kodekloudrepos/apps
```

**Security Fix:** Whitelist the directory.

```bash
git config --global --add safe.directory /usr/src/kodekloudrepos/apps
```

### Step 2: Identify the Target Commit
We need the Commit Hash (SHA) of the point we want to go back to.

```bash
git log --oneline
```

**Output Analysis:**

```plaintext
a1b2c3d (HEAD -> master) junk commit 2
e4f5g6h junk commit 1
9i8j7k6 add data.txt file   <-- TARGET
0p9o8i7 Initial commit
```
**Action:** Copy the hash `9i8j7k6` (or whatever matches your lab output).

### Step 3: Perform the Hard Reset
This command deletes all changes in the Working Directory and the History that happened after the target commit.

**Syntax:** `git reset --hard [commit_hash]`

```bash
git reset --hard 9i8j7k6
```
**Verify:** Run `git log --oneline` again. The "junk" commits should be gone.

### Step 4: Force Push (The Critical Step)
If you try a normal `git push`, the server will reject it because your local history is "shorter" than the server's history. You must force it.

```bash
# Attempt 1: Standard Push (Will Fail)
git push -f origin master
```

**Troubleshooting Permission Errors:** In this specific lab, the "Remote" is actually a folder (`/opt/apps.git`) on the same server, and it is owned by root.

**Error:** `fatal: detected dubious ownership...` or `permission denied`.

**Fix:** Use `sudo` to run the push command.

```bash
# Attempt 2: The Sudo Fix (Success)
sudo git push -f origin master
```

## ✅ Verification
Check the output of the final push command.

**Expected Output:**

```plaintext
To /opt/apps.git
 + a1b2c3d...9i8j7k6 master -> master (forced update)
```
The `(forced update)` message confirms the server accepted your rewritten history.

## 🧠 What We Learned
*   **Reset vs. Revert:**
    *   `Revert`: Adds a new commit to undo changes (Safe).
    *   `Reset --hard`: Deletes commits entirely (Destructive).
*   **Force Pushing:** We learned that when we change history (rebase, reset), we must use the `-f` flag to overwrite the remote server.
*   **Local Remote Permissions:** We encountered a unique edge case where the "Remote" was a local root-owned folder, forcing us to use `sudo` to push code even though we are usually just a standard user.
