# 🔀 Day 29: Manage Git Pull Requests

> **⚠️ Dynamic Environment Warning**
> Please note that the specific details in this guide (IP addresses, Usernames, Passwords, Directory Names, and Port Numbers) are generated dynamically by the lab environment.
> * **Always replace** `story/fox-and-grapes` with the specific feature branch requested.
> * **Always replace** `max` and `tom` with the specific user roles requested.

## 📋 Scenario
The **xFusionCorp** team wants to enforce code quality. Developers are no longer allowed to push directly to the `master` branch. Instead, they must submit a **Pull Request (PR)**, which must be reviewed and merged by a senior member.

**Task Requirements:**
1.  **Role 1 (Developer - `max`):** Access the repository, verify the new code exists on the feature branch (`story/fox-and-grapes`), and create a Pull Request to merge it into `master`. Assign `tom` as the reviewer.
2.  **Role 2 (Reviewer - `tom`):** Log in, review the code, and **Merge** the Pull Request.

## 💻 Infrastructure Details
| Server | Role | Access Method | User | Password |
| :--- | :--- | :--- | :--- | :--- |
| **Storage Server** | Git Backend | SSH (`172.16.238.15`) | `max` | `Max_pass123` |
| **Gitea Server** | Web UI | Click "Gitea UI" Button | `max` / `tom` | `*_pass123` |



---

## 🛠️ Step-by-Step Implementation

### Step 1: Verify Code (CLI - Optional)
The lab often asks you to first confirm the commit exists via SSH.

```bash
ssh max@172.16.238.15
# Password: Max_pass123

cd story-blog
git log
```
(Verify you see commits related to the story, then exit).

### Step 2: Create the Pull Request (As Max)
1.  **Open Gitea UI:** Click the button in the lab interface.
2.  **Login:** User `max`, Password `Max_pass123`.
3.  **Navigate:** Click on the `story-blog` repository.
4.  **Start PR:** Click the **Pull Requests** tab > **New Pull Request**.

**⚠️ CRITICAL STEP: The Dropdown Trap**
Gitea often defaults both dropdowns to `master`. You must change the right-side dropdown.
*   **Base (Left):** `master` (Target)
*   **Compare (Right):** `story/fox-and-grapes` (Source)

**Check:** Look at the file list below the dropdowns. If it says "No changes," you selected the wrong branch.

5.  **Action:** Click **New Pull Request**.
6.  **Finalize:**
    *   **Title:** `Added fox-and-grapes story`
    *   **Assign Reviewer:** On the right sidebar, click **Reviewers** and select `tom`.
    *   Click **Create Pull Request**.

### Step 3: Merge the Pull Request (As Tom)
1.  **Logout:** Click the avatar (top right) > **Sign Out**.
2.  **Login:** User `tom`, Password `Tom_pass123`.
3.  **Navigate:** Click the `story-blog` repository > **Pull Requests**.
4.  **Open PR:** Click on the request titled "Added fox-and-grapes story".
5.  **Review (Optional):** Click "Files Changed" to see the code.
6.  **Merge:**
    *   Click the green **Merge Pull Request** button.
    *   Select **Create Merge Commit**.
    *   Confirm the action.

## ✅ Verification & Troubleshooting
### 1. Verification
*   Look for the Purple "Merged" Badge on the PR page.
*   Go to the **Code** tab of the repository and switch to the `master` branch. You should now see the `story.txt` (or similar) file that was previously only on the feature branch.

### 2. Common Errors
*   **"PR source branch is not..." Error:**
    *   **Cause:** In Step 2, you left the "Compare" dropdown on `master`. You effectively merged master into master (nothing happened).
    *   **Fix:** Close that PR. Create a new one. Explicitly select the feature branch in the right-hand dropdown menu.

## 🧠 What We Learned
*   **The PR Workflow:** We practiced the industry-standard "Fork & Pull" or "Feature Branch" workflow. Code moves from Feature Branch -> Pull Request -> Review -> Master.
*   **Role Separation:** We acted as two different people to understand the interaction between a Requester (Max) and an Approver (Tom).
*   **Branch Comparison:** We learned that a Pull Request is fundamentally just a "Diff" (comparison) between two branches. If the branches are identical (wrong dropdown selection), the PR is empty.
