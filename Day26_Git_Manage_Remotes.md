# 📡 Day 26: Git Manage Remotes

> **⚠️ Dynamic Environment Warning**
> Please note that the specific details in this guide (IP addresses, Usernames, Passwords, Directory Names, and Port Numbers) are generated dynamically by the lab environment.
> * **Always replace** `/usr/src/kodekloudrepos/official` with your current local repository path.
> * **Always replace** `dev_official` with the specific remote name requested.
> * **Always replace** `/opt/xfusioncorp_official.git` with the specific target URL/Path requested.

## 📋 Scenario
The **xFusionCorp** DevOps team has deployed a new Git server (or a new central repository location) to handle specific project updates.
You are working in a local repository (`official`), but you need to push your changes to this **new** destination, not the default `origin`.

**Task Requirements:**
1.  Access the **Storage Server**.
2.  Navigate to the repository `/usr/src/kodekloudrepos/official`.
3.  Add a **New Remote** named `dev_official` pointing to `/opt/xfusioncorp_official.git`.
4.  Copy `/tmp/index.html` to the repo, commit it, and **Push** the master branch to the **new remote**.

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
cd /usr/src/kodekloudrepos/official
```

**Critical Security Fix:** Before running any git commands, whitelist this directory to prevent "Dubious Ownership" errors.

```bash
git config --global --add safe.directory /usr/src/kodekloudrepos/official
```

### Step 2: Add the New Remote
By default, a cloned repo has one remote called `origin`. We are adding a second one.

**Syntax:** `git remote add [nickname] [url_or_path]`

```bash
git remote add dev_official /opt/xfusioncorp_official.git
```

**Verify the addition:**

```bash
git remote -v
```
**Output:** You should see two entries (fetch/push) for `origin` and two entries for `dev_official`.

### Step 3: Simulate Development Work
We need to change some code so we have something to push.

**1. Copy the file:**

```bash
cp /tmp/index.html .
```

**2. Add and Commit:**

```bash
git add index.html
git commit -m "Added index.html for update"
```

### Step 4: Push to the New Remote
This is the most important step. We must explicitly tell Git to push to `dev_official`, NOT `origin`.

**Syntax:** `git push [remote_name] [branch_name]`

```bash
git push dev_official master
```

## ✅ Verification & Troubleshooting
### 1. Verify the Push
Look at the output of the push command.

**Success:**

```plaintext
To /opt/xfusioncorp_official.git
   e234a..f567b  master -> master
```

**Failure:** If it says `Everything up-to-date`, check if you actually committed the `index.html` file.

### 2. Common Errors
*   **"fatal: remote dev_official already exists":**
    *   **Cause:** You ran the command twice or the lab environment was pre-configured.
    *   **Fix:** Check `git remote -v`. If it exists but points to the wrong place, remove it first: `git remote rm dev_official`.

*   **"fatal: does not appear to be a git repository":**
    *   **Cause:** Typo in the path `/opt/xfusioncorp_official.git`.
    *   **Fix:** Double-check the spelling in the instructions.

## 🧠 What We Learned
*   **Remotes are just Aliases:** "Origin" isn't magic; it's just a nickname for a URL. We can create as many nicknames (dev, prod, backup) as we want.
*   **Multi-Target Deployment:** We learned how to push the same code to different servers by simply changing the remote name in the push command.
*   **Local Remotes:** We learned that a "Remote" doesn't have to be a URL (`https://github.com...`); it can also be a file path (`/opt/...`) on the same server.
