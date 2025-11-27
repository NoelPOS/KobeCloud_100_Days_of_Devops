# 📦 Day 31: Git Stash

> **⚠️ Dynamic Environment Warning**
> Please note that the specific details in this guide (IP addresses, Usernames, Passwords, Directory Names, and Port Numbers) are generated dynamically by the lab environment.
> * **Always replace** `/usr/src/kodekloudrepos/ecommerce` with your specific repository path.
> * **Always replace** `stash@{1}` with the specific stash identifier requested.

## 📋 Scenario
The **Nautilus** application development team has some "Work In Progress" (WIP) code in the `ecommerce` repository. A developer saved this work using `git stash` to switch context, but now they need that specific code back.
Your task is to identify the correct stash entry and restore it to the working directory.

**Task Requirements:**
1.  Access the **Storage Server**.
2.  Navigate to `/usr/src/kodekloudrepos/ecommerce`.
3.  Identify the stash with the index `stash@{1}`.
4.  **Restore** (Apply) that stash.
5.  Commit the restored changes and **Push** to origin.

## 💻 Infrastructure Details
| Server | Role | Hostname | IP Address | User | Password |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Storage Server** | Git Server | `ststor01` | `172.16.238.15` | `natasha` | `Bl@kW` |



[Image of git stash workflow diagram]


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
cd /usr/src/kodekloudrepos/ecommerce
```

**Security Fix:** Whitelist the directory.

```bash
git config --global --add safe.directory /usr/src/kodekloudrepos/ecommerce
```

### Step 2: Identify the Stash
Git stacks stashes on top of each other. Index `{0}` is the most recent. The lab asks for `{1}`.

```bash
git stash list
```

**Output Analysis:**

```plaintext
stash@{0}: WIP on master: ...
stash@{1}: WIP on master: ...  <-- TARGET
```

### Step 3: Restore the Stash
We use the `apply` command.

**Syntax:** `git stash apply [stash_id]`

```bash
git stash apply stash@{1}
```
**Note:** We use `apply` instead of `pop`. `pop` restores it AND deletes it from the list. `apply` restores it but keeps a copy in the list (safer).

### Step 4: Commit and Push
The code is now back in your "Working Directory" (files are edited). We need to save it.

```bash
# 1. Stage the files
git add .

# 2. Commit
git commit -m "Restored changes from stash 1"

# 3. Push to Origin
git push origin master
```

## ✅ Verification & Troubleshooting
### 1. Verify Restoration
Check the status after applying the stash.

```bash
git status
```
**Success:** You should see "Changes to be committed" or "Changes not staged for commit". If it says "nothing to commit" immediately after applying, the stash might have been empty or already applied.

### 2. Common Errors
*   **"Conflict" Error:**
    *   **Cause:** The file in the stash conflicts with a file currently in the directory.
    *   **Fix:** You must manually edit the file (like in Day 33) to resolve the conflict, then add/commit.

## 🧠 What We Learned
*   **The Clipboard Concept:** We learned that `git stash` acts like a clipboard for code changes. It's perfect for when you need to switch branches quickly but aren't ready to make a full commit.
*   **Stash Indexing:** We learned that stashes are stored in a stack (0, 1, 2). As you add more stashes, the numbers shift.
*   **Apply vs. Pop:**
    *   `apply`: Restore + Keep (Non-destructive).
    *   `pop`: Restore + Delete (Destructive).
