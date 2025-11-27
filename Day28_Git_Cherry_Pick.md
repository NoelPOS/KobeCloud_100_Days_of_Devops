# 🍒 Day 28: Git Cherry Pick

> **⚠️ Dynamic Environment Warning**
> Please note that the specific details in this guide (IP addresses, Usernames, Passwords, Directory Names, and Port Numbers) are generated dynamically by the lab environment.
> * **Always replace** `/usr/src/kodekloudrepos/games` with your specific repository path.
> * **Always replace** `Update info.txt` with the specific commit message requested.

## 📋 Scenario
The **Nautilus** application development team has two branches: `master` (stable) and `feature` (work in progress).
A developer has fixed a critical bug or updated a file in the `feature` branch, but the rest of the branch isn't ready for release. You need to pull **just that one specific commit** into `master` without merging the unfinished code.

**Task Requirements:**
1.  Access the **Storage Server**.
2.  Navigate to `/usr/src/kodekloudrepos/games`.
3.  Identify the specific commit on the `feature` branch with the message: **"Update info.txt"**.
4.  **Cherry Pick** that commit into the `master` branch.
5.  **Push** the changes to `origin`.

## 💻 Infrastructure Details
| Server | Role | Hostname | IP Address | User | Password |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Storage Server** | Git Server | `ststor01` | `172.16.238.15` | `natasha` | `Bl@kW` |



[Image of git cherry-pick diagram]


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
cd /usr/src/kodekloudrepos/games
```

**Security Fix:** Whitelist the directory to prevent permission errors.

```bash
git config --global --add safe.directory /usr/src/kodekloudrepos/games
```

### Step 2: Find the Target Commit Hash
We cannot merge the whole branch. We need the unique ID (SHA) of the specific commit we want.

**1. Inspect the Feature Branch Log:** You don't need to switch branches to look at their history.

```bash
git log feature
```

**2. Locate the Commit:** Scan the log output for the commit message "Update info.txt". It will look something like this:

```plaintext
commit a1b2c3d4e5...   <-- THIS IS THE HASH
Author: Developer <dev@example.com>
Date:   Mon Nov 27 ...

    Update info.txt
```

**3. Copy the Hash:** Copy the first 7 characters (e.g., `a1b2c3d`) or the whole string. Press `q` to exit the log view.

### Step 3: Perform the Cherry Pick
Now we apply that commit to our current branch (master).

**1. Ensure you are on Master:**

```bash
git checkout master
```

**2. Run the Cherry Pick:** Replace `<commit-hash>` with the ID you found in Step 2.

```bash
git cherry-pick <commit-hash>
```

### Step 4: Push Changes
Sync the updated master branch to the remote server.

```bash
git push origin master
```

## ✅ Verification
To verify the operation was successful, check the log of the master branch.

```bash
git log --oneline
```

**Expected Output:** You should see "Update info.txt" as the most recent commit on master.

> **Note:** The Commit Hash will be different from the one on the feature branch. This is normal (Git creates a new copy of the commit).

## 🧠 What We Learned
*   **Cherry Picking vs. Merging:**
    *   **Merge:** Takes all changes from Branch A and adds them to Branch B.
    *   **Cherry Pick:** Takes one specific commit from Branch A and copy-pastes it onto Branch B.
*   **Commit IDs:** We learned that every save point in Git has a unique fingerprint (SHA). We can reference this fingerprint to move specific changes around.
*   **Selective Deployment:** This technique is critical in production when you need to "Hotfix" a bug in production using code that already exists in a development branch, without releasing unready features.
