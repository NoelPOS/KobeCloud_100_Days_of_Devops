# 🔱 Day 32: Git Rebase

> **⚠️ Dynamic Environment Warning**
> Please note that the specific details in this guide (IP addresses, Usernames, Passwords, Directory Names, and Port Numbers) are generated dynamically by the lab environment.
> * **Always replace** `/usr/src/kodekloudrepos/news` with your specific repository path.
> * **Always replace** `feature` and `master` with the specific branches requested.

## 📋 Scenario
The **Nautilus** development team is working on a feature. Changes have been pushed to the `master` branch while the `feature` branch was being worked on.
To keep the history clean and linear (avoiding a messy "Merge Commit"), the developer wants to **Rebase** the `feature` branch on top of `master`.

**Task Requirements:**
1.  Access the **Storage Server**.
2.  Navigate to `/usr/src/kodekloudrepos/news`.
3.  Rebase the `feature` branch onto the `master` branch.
4.  **Force Push** the updated feature branch to origin.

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
cd /usr/src/kodekloudrepos/news
```

**Security Fix:** Whitelist the directory.

```bash
git config --global --add safe.directory /usr/src/kodekloudrepos/news
```

### Step 2: Switch to the Target Branch
You must be "standing on" the branch you want to move.

```bash
git checkout feature
```

### Step 3: Perform the Rebase
This command effectively says: "Unplug my branch from where it started, update my code to match the latest master, and then plug my changes back in on top."

**Syntax:** `git rebase [base_branch]`

```bash
git rebase master
```
**Expected Output:** `Successfully rebased and updated refs/heads/feature.`

### Step 4: Force Push (The Critical Step)
Because `git rebase` rewrites history (it changes the ID/Hash of your commits), the remote server will reject a standard push. You must tell the server to forget the old history and accept the new linear one.

**Syntax:** `git push -f origin [branch_name]`

```bash
git push -f origin feature
```

## ✅ Verification & Troubleshooting
### 1. Verify History
Check the log graph to see the linear history.

```bash
git log --oneline --graph --all
```
**Success:** You should see a straight line where `feature` sits directly on top of `master`, without a "Merge branch..." commit.

### 2. Common Errors
*   **"Updates were rejected":**
    *   **Cause:** You tried to run `git push` without `-f`.
    *   **Fix:** Use `git push -f origin feature`.

*   **"Merge Conflict":**
    *   **Cause:** `master` and `feature` changed the same lines of code.
    *   **Fix:** You would need to manually edit the files, run `git add`, and then `git rebase --continue`. (Note: In this specific lab, conflicts usually don't happen).

## 🧠 What We Learned
*   **Rebase vs. Merge:**
    *   **Merge:** Ties two branches together with a knot (Merge Commit). Preserves exact history.
    *   **Rebase:** Stacks commits on top of each other. Creates a clean, linear history but changes commit IDs.
*   **The Golden Rule of Rebase:** Never rebase a public branch (like `master`) that other people are working off of. Only rebase your own private feature branches.
*   **Force Pushing:** We learned that anytime we rewrite history locally, we must force the remote server to accept the new reality.
