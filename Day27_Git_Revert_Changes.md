# ↩️ Day 27: Git Revert Some Changes

> **⚠️ Dynamic Environment Warning**
> Please note that the specific details in this guide (IP addresses, Usernames, Passwords, Directory Names, and Port Numbers) are generated dynamically by the lab environment.
> * **Always replace** `/usr/src/kodekloudrepos/media` with your specific repository path.
> * **Always replace** `revert media` with the specific commit message requested in the instructions.

## 📋 Scenario
The **Nautilus** application development team reported an issue with recent commits pushed to the `media` repository. They need to undo the latest change.
However, because this repository is shared with other developers, **you cannot delete history**. You must create a *new* commit that reverses the effects of the bad commit.

**Task Requirements:**
1.  Access the **Storage Server**.
2.  Navigate to `/usr/src/kodekloudrepos/media`.
3.  Revert the latest commit (`HEAD`).
4.  **Constraint:** Use the commit message `revert media` (all lowercase) for the new commit.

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
cd /usr/src/kodekloudrepos/media
```

**Security Fix:** Whitelist the directory to avoid "Dubious Ownership" errors.

```bash
git config --global --add safe.directory /usr/src/kodekloudrepos/media
```

### Step 2: Identify the Bad Commit
Before reverting, it is good practice to see what you are undoing.

```bash
git log --oneline
```
**Output:** You should see the top commit (`HEAD`) and the one below it (likely "Initial commit"). We want to undo `HEAD`.

### Step 3: Perform the Revert
We need to revert `HEAD` and strictly control the commit message. The default `git revert` opens a text editor (vim/nano), which can be annoying in a lab environment.

**The "Two-Step" Method (Recommended):**

1.  **Revert logic only:** Prepare the changes to undo the commit, but do not create the commit record yet (`--no-commit`).
2.  **Commit manually:** Save the changes with the exact required message.

```bash
# 1. Stage the revert
git revert HEAD --no-commit

# 2. Commit with the specific message
git commit -m "revert media"
```

## ✅ Verification
Check the logs again to ensure the history is preserved and the new commit exists.

```bash
git log --oneline
```

**Expected Output:**

```plaintext
a1b2c3d (HEAD -> master) revert media
e4f5g6h (original bad commit) ...
9i8j7k6 Initial commit
```
**Key Check:** The "Bad Commit" is still there. A new commit sits on top of it, canceling it out.

## 🧠 What We Learned
*   **Revert vs. Reset:**
    *   `git reset --hard`: Deletes the commit. History vanishes. (Bad for shared branches).
    *   `git revert`: Adds a new commit that is the exact opposite (Anti-matter) of the bad commit. History grows. (Good for shared branches).
*   **Head Pointer:** We learned that `HEAD` always refers to the snapshot we are currently looking at (the latest commit on the current branch).
*   **Command Control:** We used `--no-commit` to pause the Git automation, allowing us to customize the message before finalizing the action.
