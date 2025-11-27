# ⚔️ Day 33: Resolve Git Merge Conflicts

> **⚠️ Dynamic Environment Warning**
> Please note that the specific details in this guide (IP addresses, Usernames, Passwords, Directory Names, and Port Numbers) are generated dynamically by the lab environment.
> * **Always replace** `/home/max/story-blog` with your specific repository path.
> * **Always replace** `Mooose` -> `Mouse` as per the specific typo correction requested.

## 📋 Scenario
Two developers, **Sarah** and **Max**, are working on the same story repository.
Sarah has already pushed changes to the `master` branch. Max has also made changes to the *exact same file* (`story-index.txt`) locally.
When Max tries to push, Git blocks him. He must download Sarah's changes, combine them with his own manually, and fix a specific typo.

**Task Requirements:**
1.  Access the **Storage Server** as user `max`.
2.  Navigate to the `story-blog` repository.
3.  **Pull** the latest changes (triggering the conflict).
4.  **Fix the Conflict** in `story-index.txt`:
    * Keep **ALL 4** story titles (Merge Sarah's and Max's lists).
    * Fix the typo: Change `Mooose` to `Mouse`.
5.  Commit and Push the resolved file.

## 💻 Infrastructure Details
| Server | Role | Hostname | IP Address | User | Password |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Storage Server** | Git Server | `ststor01` | `172.16.238.15` | `max` | `Max_pass123` |



---

## 🛠️ Step-by-Step Implementation

### Step 1: Access and Trigger the Conflict
SSH into the server as `max`.

```bash
ssh max@172.16.238.15
# Password: Max_pass123
```

Navigate to the repo and try to push (to see the error).

```bash
cd /home/max/story-blog
git push origin master
```
**Output:** `! [rejected] ... Updates were rejected because the remote contains work that you do not have locally.`

Now, pull the remote changes. This will force Git to try and merge them, resulting in a conflict.

```bash
git pull origin master
```
**Output:** `CONFLICT (content): Merge conflict in story-index.txt`

### Step 2: Open the Conflicted File
We need to edit the file to remove the conflict markers.

```bash
vi story-index.txt
```

**What you will see (The Conflict):** Git inserts special markers to show you the two competing versions.

```plaintext
<<<<<<< HEAD
The Lion and the Mooose   <-- Max's Version (Local)
The Fox and the Grapes
=======
The Wolf and the Crane    <-- Sarah's Version (Remote)
The Ant and the Grasshopper
>>>>>>> a1b2c3d...
```

### Step 3: Resolve the Conflict
You need to:
1.  Delete the marker lines (`<<<<<<<`, `=======`, `>>>>>>>`).
2.  Combine the text so all 4 stories remain.
3.  Fix the typo (`Mooose` -> `Mouse`).

**What the file should look like after editing:**

```plaintext
The Lion and the Mouse
The Fox and the Grapes
The Wolf and the Crane
The Ant and the Grasshopper
```
**Save and Exit:** Press `Esc`, type `:wq`, and hit `Enter`.

### Step 4: Finalize the Merge
Now that the file is fixed, you must tell Git that the conflict is resolved.

**1. Stage the file:**

```bash
git add story-index.txt
```

**2. Commit the Merge:**

```bash
git commit -m "Fixed merge conflict and corrected typo"
```

**3. Push to Origin:**

```bash
git push origin master
```

## ✅ Verification & Troubleshooting
### 1. Verify the Push
Check the output of the final push command.

**Success:** `master -> master` (No errors).

### 2. Verify Content
You can `cat` the file to make sure you didn't accidentally delete a line.

```bash
cat story-index.txt
```
(Ensure all 4 titles are present and "Mouse" is spelled correctly).

### 3. Common Errors
*   **"Updates were rejected" (Again):**
    *   **Cause:** You didn't commit the merge locally before trying to push again.
    *   **Fix:** Ensure you ran `git commit` after `git add`.

*   **Typo Check Failed:**
    *   **Cause:** You left it as "Mooose".
    *   **Fix:** Edit the file again, fix the spelling, add, commit, and push again.

## 🧠 What We Learned
*   **Anatomy of a Conflict:** We learned how to read the `<<<< HEAD` and `====` markers to understand which code came from where.
*   **Manual Resolution:** We learned that Git cannot read minds; when two people edit the same line, a human must decide the final result.
*   **The Fix Cycle:** Pull (Fail) -> Edit -> Add -> Commit -> Push.
