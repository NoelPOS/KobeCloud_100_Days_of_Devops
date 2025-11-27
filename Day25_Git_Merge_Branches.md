# Day 25: Git Merge Branches

> **Dynamic Environment Warning**
> Please note that the specific details in this guide (IP addresses, Usernames, Passwords, Directory Names, and Port Numbers) are generated dynamically by the lab environment.
> * **Always replace** `/usr/src/kodekloudrepos/news` with the specific repository path requested.
> * **Always replace** `xfusion` with the specific branch name requested.
> * **Always replace** `/tmp/index.html` with the specific source file requested.

## Scenario
The **Nautilus** development team is implementing a new update. The workflow requires you to simulate a developer's lifecycle:
1.  Create a separate **Feature Branch** (`xfusion`) to work safely.
2.  Add a new file (`index.html`) to this branch.
3.  **Merge** the changes back into the `master` branch.
4.  **Push** both branches to the central repository (`origin`).

**Task Requirements:**
1.  Access the **Storage Server**.
2.  Navigate to the repository (e.g., `/usr/src/kodekloudrepos/news`).
3.  Create branch `xfusion` from `master`.
4.  Copy `/tmp/index.html` to the repo, add, and commit it.
5.  Merge `xfusion` into `master`.
6.  Push changes for **both** branches to `origin`.

## Infrastructure Details
| Server | Role | Hostname | IP Address | User | Password |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Storage Server** | Git Server | `ststor01` | `172.16.238.15` | `natasha` | `Bl@kW` |

[Image of git merge workflow diagram]

---

## Step-by-Step Implementation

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

**Critical Security Fix:** Because the repository is likely owned by root, Git will prevent `natasha` from running commands. Whitelist the directory immediately:

```bash
git config --global --add safe.directory /usr/src/kodekloudrepos/news
```

### Step 2: Create and Switch to Feature Branch
We use the `checkout` command with the `-b` flag to create and switch in one step.

```bash
git checkout -b xfusion master
```
**Status Check:** Run `git branch` to confirm the asterisk `*` is next to `xfusion`.

### Step 3: Simulate Development Work
Now we perform the "coding" part of the task by copying the file.

**Copy the file:**

```bash
cp /tmp/index.html .
```
(If you get "Permission Denied", use `sudo cp /tmp/index.html .`)

**Stage the file:**

```bash
git add index.html
```

**Commit the file:**

```bash
git commit -m "Added index.html feature"
```
(Note: If Git complains about "Identity", run `git config user.email "you@example.com"` and `git config user.name "You"` then try committing again).

### Step 4: Push the Feature Branch
The instructions usually ask to push both branches. Let's push the new one first.

```bash
git push origin xfusion
```

### Step 5: Merge into Master
Now we bring the changes from `xfusion` into the main code line.

**Switch to Master:**

```bash
git checkout master
```

**Perform the Merge:**

```bash
git merge xfusion
```
**Expected Output:** You should see a "Fast-forward" merge update indicating `index.html` was added.

### Step 6: Push Master
Finally, sync the updated master branch to the remote server.

```bash
git push origin master
```

## Verification
To verify everything is correct, you can check the logs and remote references.

**Verify Commits:**

```bash
git log --oneline
```
(You should see your "Added index.html" commit at the top).

**Verify Remote Sync:**

```bash
git branch -r
```
(You should see `origin/master` and `origin/xfusion`).

## What We Learned
*   **The Git Workflow:** We executed the standard cycle: Checkout -b -> Add/Commit -> Merge -> Push.
*   **Fast-Forward Merges:** Since no changes happened on master while we were working on `xfusion`, Git simply moved the master pointer forward. This is the cleanest type of merge.
*   **Remote Syncing:** We learned that creating a branch locally does not automatically create it on the server; we must explicitly `git push origin <branch_name>`.
