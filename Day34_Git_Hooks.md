# 🪝 Day 34: Configure Git Hooks

> **⚠️ Dynamic Environment Warning**
> Please note that the specific details in this guide (IP addresses, Usernames, Passwords, Directory Names, and Port Numbers) are generated dynamically by the lab environment.
> * **Always replace** `/opt/blog.git` with the specific bare repository path requested.
> * **Always replace** `release-YYYY-MM-DD` with today's actual date (e.g., `release-2025-11-28`).

## 📋 Scenario
The **Nautilus** team wants to automate their release process. They want the system to automatically tag a release every time code is pushed to the `master` branch.
You need to write a **Server-Side Hook** script that runs on the storage server immediately after a push is received.

**Task Requirements:**
1.  Access the **Storage Server**.
2.  **Client Side:** Merge the `feature` branch into `master` locally in `/usr/src/kodekloudrepos/blog`.
3.  **Server Side:** Create a `post-update` hook in the bare repository `/opt/blog.git`.
4.  **Script Logic:** The hook must create a git tag named `release-YYYY-MM-DD` (using the current date).
5.  **Trigger:** Push the changes to trigger the hook and verify the tag creation.

## 💻 Infrastructure Details
| Server | Role | Hostname | IP Address | User | Password |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Storage Server** | Git Server | `ststor01` | `172.16.238.15` | `natasha` | `Bl@kW` |



---

## 🛠️ Step-by-Step Implementation

### Step 1: Prepare the Local Repository (Client Side)
First, we prepare the code update that we will eventually push to trigger the hook.

**1. SSH into the server:**
```bash
ssh natasha@172.16.238.15
# Password: Bl@kW
```

**2. Navigate to the clone:**

```bash
cd /usr/src/kodekloudrepos/blog
```

**3. Whitelist the directory:**

```bash
git config --global --add safe.directory /usr/src/kodekloudrepos/blog
```

**4. Merge Feature into Master:**

```bash
git checkout master
git merge feature
```
**Stop!** Do not push yet. We need to install the hook first, or nothing will happen when we push.

### Step 2: Create the Hook Script (Server Side)
We must go to the Bare Repository (`/opt/...`) to install the hook. Hooks are simple shell scripts.

**1. Open the hook file:**

```bash
vi /opt/blog.git/hooks/post-update
```

**2. Add the Script Content:** Copy this script. It dynamically fetches the date and creates a tag.

```bash
#!/bin/bash

# Get current date in YYYY-MM-DD format
DATE=$(date +%Y-%m-%d)

# Create the tag
git tag "release-$DATE"

echo "Success: Release tag created -> release-$DATE"
```

**3. Save and Exit:** (`:wq`)

### Step 3: Set Execution Permissions (CRITICAL)
Git will ignore any hook file that isn't executable. This is the most common reason for failure in this lab.

```bash
chmod +x /opt/blog.git/hooks/post-update
```

### Step 4: Trigger the Automation
Now go back to your local repo and push. The push acts as the "Event" that fires the hook.

```bash
cd /usr/src/kodekloudrepos/blog
git push origin master
```

**Expected Output:** In the push logs, you should see the `remote:` lines echoing your script output:

```plaintext
remote: Success: Release tag created -> release-2025-11-28
To /opt/blog.git
   a1b2c3...d4e5f6  master -> master
```

## ✅ Verification & Troubleshooting
### 1. Verify the Tag Exists
Check the tags on the remote server.

```bash
git ls-remote --tags origin
```
**Success:** You should see `refs/tags/release-2025-11-28` (or today's date).

### 2. Common Errors
*   **Hook didn't run:**
    *   **Cause:** You forgot `chmod +x` on the hook file.
    *   **Fix:** Run `chmod +x /opt/blog.git/hooks/post-update` and try pushing again (you might need to make a dummy commit to push again).

*   **"Tag already exists":**
    *   **Cause:** You ran the script multiple times on the same day.
    *   **Fix:** Git tags must be unique. You would need to delete the old tag first or update the script to include time (HH-MM).

## 🧠 What We Learned
*   **Git Hooks:** These are scripts located in `.git/hooks/` that run on specific events (pre-commit, post-update, pre-push).
*   **Server-Side vs. Client-Side:**
    *   **Client-Side:** Runs on your laptop (e.g., pre-commit to check linting).
    *   **Server-Side:** Runs on the central server (e.g., post-update to deploy code or tag releases).
*   **Automation:** We effectively built a tiny CI/CD pipeline. Pushing code automatically resulted in a new release version without human intervention.
