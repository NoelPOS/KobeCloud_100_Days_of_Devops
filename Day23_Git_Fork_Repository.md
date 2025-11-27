# 🍴 Day 23: Fork a Git Repository

> **⚠️ Dynamic Environment Warning**
> Please note that the specific details in this guide (IP addresses, Usernames, Passwords, Directory Names, and Port Numbers) are generated dynamically by the lab environment.

## 📋 Scenario
The **Nautilus** development team uses a self-hosted Git server (Gitea). A new developer named **Jon** needs to begin working on a project currently owned by **Sarah**.

To work safely without altering the original project immediately, Jon needs to create a personal copy of the repository.

**Task Requirements:**
1.  Access the **Gitea Web Interface**.
2.  Login as user `jon` (Password: `Jon_pass123`).
3.  Locate the repository `sarah/story-blog`.
4.  **Fork** the repository into Jon's account.

## 💻 Infrastructure Details
| Server | Role | Access Method | User | Password |
| :--- | :--- | :--- | :--- | :--- |
| **Gitea Server** | Git Web UI | Click "Gitea UI" Button | `jon` | `Jon_pass123` |



---

## 🛠️ Step-by-Step Implementation

### Step 1: Access the Gitea Portal
Unlike previous labs, this is entirely browser-based.

1.  Look for the **Gitea UI** button (usually on the top bar of the lab interface).
2.  Click it to open the Gitea homepage in a new tab.

### Step 2: Login
1.  Click **Sign In** (top right corner).
2.  **Username:** `jon`
3.  **Password:** `Jon_pass123`
4.  Click the green **Sign In** button.

### Step 3: Locate the Target Repository
We need to find the project owned by Sarah.

1.  Click the **Explore** tab (often a compass icon or text link at the top).
2.  In the search bar, type: `story-blog`.
3.  Look for the result titled **sarah/story-blog**.
4.  Click the title to enter the repository.

### Step 4: Perform the Fork
This action creates a copy of the repo under your own namespace.

1.  Look at the **Top Right** corner of the repository page.
2.  Find the button labeled **Fork** (icon looks like a pitchfork or branching lines).
3.  Click **Fork**.
4.  Gitea will ask for confirmation (Target Owner: `jon`).
5.  Click the green **Fork Repository** button.

---

## ✅ Verification
After clicking the final button, the page will refresh. Check the top header of the repository.

* **Before:** `sarah / story-blog`
* **After:** `jon / story-blog`
* **Subtitle:** It should say "forked from sarah/story-blog" underneath the title.

If you see `jon / story-blog`, you have successfully created your own copy and can submit the lab.

---

## 🧠 What We Learned
1.  **Fork vs. Clone:**
    * **Clone:** Makes a copy on your *local machine* (Laptop/Server).
    * **Fork:** Makes a copy on the *remote server* (GitHub/Gitea) under your account.
2.  **The Open Source Workflow:** Forking is the standard way to contribute to open source. You Fork a project, make changes to your copy, and later submit a "Pull Request" to the original owner.
3.  **Namespace Management:** We learned that `jon/repo` and `sarah/repo` areare two completely distinct projects that happen to share a common history.
