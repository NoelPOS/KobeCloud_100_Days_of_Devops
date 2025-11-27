# 🐙 Day 22: Clone Git Repository on Storage Server

> **⚠️ Dynamic Environment Warning**
> Please note that the specific details in this guide (IP addresses, Usernames, Passwords, Directory Names, and Port Numbers) are generated dynamically by the lab environment.

## 📋 Scenario
The **Nautilus** application development team needs a working copy of a central Git repository.
You are tasked with **cloning** an existing bare repository located on the Storage Server to a specific destination directory on the *same* server.

**Task Requirements:**
1.  **Source:** A bare repository located at `/opt/official.git` (or similar).
2.  **Destination:** Clone it into `/usr/src/kodekloudrepos`.
3.  **User Constraint:** Perform the task as user **`natasha`**. Do not use root/sudo unless resolving specific permission errors not related to the clone itself.

## 💻 Infrastructure Details
| Server | Role | Hostname | IP Address | User | Password |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Storage Server** | Git Server | `ststor01` | `172.16.238.15` | `natasha` | `Bl@kW` |

---

## 🛠️ Step-by-Step Implementation

### Step 1: Access the Storage Server
SSH into the server as the requested user.

```bash
ssh natasha@172.16.238.15
# Password: Bl@kW
```
(Do not switch to root. The lab specifically validates file ownership by `natasha`).

### Step 2: Verify the Destination
Before cloning, ensure the target directory exists and is empty.

```bash
ls -ld /usr/src/kodekloudrepos
ls -A /usr/src/kodekloudrepos
```
**Status:** If the directory exists and is empty, proceed.

### Step 3: Clone the Repository
This step is critical. We are cloning from a **Local Path** (`/opt/...`), not a URL (`https://...`).

**Option A: The Explicit Destination (Recommended)**
This command tells Git: "Take the source repo and unpack it directly into the folder `/usr/src/kodekloudrepos`."

```bash
git clone /opt/official.git /usr/src/kodekloudrepos
```
**Result:** The `.git` folder will reside at `/usr/src/kodekloudrepos/.git`.

**Option B: The Sub-directory Method (If Lab Requests it)**
If the lab asks you to clone it *under* the directory (so you see `kodekloudrepos/official`), run this:

```bash
cd /usr/src/kodekloudrepos
git clone /opt/official.git
```

### Step 4: Handle "Dubious Ownership" (Troubleshooting)
If the source repository (`/opt/official.git`) is owned by root but you are running the command as `natasha`, Git might block the operation for security reasons.

If you see: `fatal: detected dubious ownership...`

Run this fix:

```bash
git config --global --add safe.directory /opt/official.git
# Then retry the clone command
```

## ✅ Verification
Navigate to the directory and check the Git status.

```bash
cd /usr/src/kodekloudrepos
git status
```

**Expected Output:**

```plaintext
On branch master
No commits yet
nothing to commit
```
(Seeing "On branch master" confirms that the clone was successful and the folder is now a valid Git repository).

**Directory Structure Check:**

```bash
ls -la
```
You should see a hidden directory named `.git`.

## 🧠 What We Learned
*   **Local Cloning:** Git isn't just for internet sources (GitHub). You can clone from one folder on your hard drive to another using file paths.
*   **Target Arguments:** `git clone [source] [destination]` is a powerful way to rename a repo or place it exactly where you want it, rather than accepting the default folder name.
*   **Permission Management:** We learned to perform Git operations as a standard user (`natasha`) even when interacting with system directories, provided we have the correct write permissions on the destination.
