# Day 24: Git Create Branches

> **Dynamic Environment Warning**
> Please note that the specific details in this guide (IP addresses, Usernames, Passwords, Directory Names, and Port Numbers) are generated dynamically by the lab environment.
> * **Always replace** `/usr/src/kodekloudrepos/beta` with the specific repository path requested.
> * **Always replace** `xfusioncorp_beta` with the specific branch name requested.

## Scenario
The **Nautilus** application development team is starting work on a new feature. To maintain stability, they need to isolate their changes from the production code.

**Task Requirements:**
1.  Access the **Storage Server**.
2.  Navigate to the existing repository located at `/usr/src/kodekloudrepos/beta` (or similar).
3.  Create a new branch named `xfusioncorp_beta` derived from the `master` branch.
4.  **Constraint:** Do not modify any existing code.

## Infrastructure Details
| Server | Role | Hostname | IP Address | User | Password |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Storage Server** | Git Server | `ststor01` | `172.16.238.15` | `natasha` | `Bl@kW` |

[Image of git branching diagram]

---

## Step-by-Step Implementation

### Step 1: Access the Server
SSH into the storage server as the user `natasha`.

```bash
ssh natasha@172.16.238.15
# Password: Bl@kW
```

### Step 2: Navigate to the Repository
Move to the directory specified in the instructions.

```bash
cd /usr/src/kodekloudrepos/beta
```

### Step 3: Handle Permission and Ownership Issues
This is the most common failure point in this lab.

*   **Dubious Ownership:** The repository is likely owned by root, but you are logged in as `natasha`. Git will block commands for security.
*   **Write Permissions:** Even if you fix the ownership warning, `natasha` usually cannot write the new branch file into the `.git` directory because it is read-only for non-root users.

**The Fix:** We use `sudo` to run the git command. This solves both issues simultaneously (runs as root, so ownership matches and write permissions are granted).

### Step 4: Create the Branch
Run the following command to create the branch.

**Syntax:** `sudo git branch [New_Branch_Name] [Source_Branch_Name]`

```bash
sudo git branch xfusioncorp_beta master
```

*   `xfusioncorp_beta`: The name of the new branch you are creating.
*   `master`: The source you are copying from. Specifying this ensures the branch is created correctly regardless of which branch is currently checked out.

## Verification
To verify the branch was created successfully, list all branches in the repository.

```bash
git branch
```

**Expected Output:** You should see the new branch in the list. The asterisk (*) will likely still be next to master or another branch, which is fine.

```plaintext
  xfusioncorp_beta
* master
```

## What We Learned
*   **Feature Branching:** We learned the importance of creating separate branches for new features to avoid destabilizing the master (production) code.
*   **Git with Sudo:** We learned that when working on system-level directories (`/usr/src/...`) owned by root, we must elevate privileges using `sudo` to perform Git write operations.
*   **Explicit Branching:** We practiced `git branch <new> <source>` to explicitly define where a branch starts from, ensuring accuracy.
