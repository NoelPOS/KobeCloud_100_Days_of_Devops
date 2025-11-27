# 🐙 Day 21: Set Up Git Repository on Storage Server

> **⚠️ Dynamic Environment Warning**
> Please note that the specific details in this guide (IP addresses, Usernames, Passwords, Directory Names, and Port Numbers) are generated dynamically by the lab environment.

## 📋 Scenario
The **Nautilus** application development team requires a centralized version control system. You are tasked with establishing a **Git Repository** on the Storage Server in the Stratos Datacenter.

**Task Requirements:**
1.  Install `git` on the **Storage Server**.
2.  Create a **Bare Repository** at the specific path `/opt/demo.git`.
3.  Ensure the directory name matches the requirement exactly.

## 💻 Infrastructure Details
| Server | Role | Hostname | IP Address | User | Password |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Storage Server** | Git Server | `ststor01` | `172.16.238.15` | `natasha` | `Bl@kW` |

---

## 🛠️ Step-by-Step Implementation

### Step 1: Access the Storage Server
SSH into the server where the repository will be hosted.

```bash
ssh natasha@172.16.238.15
# Password: Bl@kW

# Switch to root (Required for creating directories in /opt)
sudo su -
# Password: Bl@kW
```

### Step 2: Install Git
We use yum to install the package.

```bash
yum install git -y

# Verify installation
git --version
```

### Step 3: Initialize the Bare Repository
This is the critical step. A "Bare" repository is different from a standard one. It has no working directory (no editable files) and is used purely as a central point for pushing/pulling code.

**1. Create the Directory:**

```bash
mkdir -p /opt/demo.git
```

**2. Navigate into it:**

```bash
cd /opt/demo.git
```

**3. Initialize:** Use the `--bare` flag.

```bash
git init --bare
```

## ✅ Verification
Run the list command inside the directory.

```bash
ls -F
```

**Expected Output:** You should not see project files (like index.html). Instead, you should see the Git database structure:

```plaintext
HEAD
config
description
hooks/
info/
objects/
refs/
```

## 🧠 What We Learned
*   **Bare vs. Non-Bare Repositories:**
    *   **Non-Bare:** Created with `git init`. Contains a `.git` folder and your actual code. Used by developers on their laptops to edit files.
    *   **Bare:** Created with `git init --bare`. Contains only the contents of the `.git` folder. Used on servers to share code between multiple developers.
*   **Server-Side Git:** We learned how to set up the "Server" side of a Git workflow manually, without using a UI like GitHub or GitLab.
