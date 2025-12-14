# 🔧 Day 45: Fix Broken Dockerfile

> **⚠️ Dynamic Environment Warning**
> Please note that the specific details in this guide (IP addresses, Usernames, Passwords, Directory Names, and Port Numbers) are generated dynamically by the lab environment.
> * **Always replace** `172.16.238.11` with your current App Server 2 IP.

## 📋 Scenario

The **Nautilus** development team is trying to build a new image, but the build process is failing. The `Dockerfile` has been pushed to **App Server 2**, but it contains syntax errors or invalid instructions.
Your task is to analyze the build error, edit the file, and ensure the image builds successfully without altering the core requirements (base image, index.html, etc.).

**Task Requirements:**
1. Access **App Server 2**.
2. Navigate to `/opt/docker`.
3. Attempt to build the image to identify the error.
4. **Fix the Dockerfile** so the build succeeds.

## 💻 Infrastructure Details

| Server | Role | Hostname | IP Address | User | Password |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **App Server 2** | Docker Host | `stapp02` | `172.16.238.11` | `steve` | `Am3ric@` |

---

## 🛠️ Step-by-Step Implementation

### Step 1: Access the Server

SSH into App Server 2.

```bash
ssh steve@172.16.238.11
# Password: Am3ric@

# Switch to root
sudo su -
# Password: Am3ric@
```

### Step 2: Analyze the Failure

Before you can fix it, you must know what is broken. Navigate to the directory and try to build.

```bash
cd /opt/docker
docker build -t my-test-image .
```

**Common Error Types to Look For:**

| Error Type | Example |
| :--- | :--- |
| Unknown Instruction | `CP` instead of `COPY` |
| Missing Arguments | `COPY index.html` (missing destination path) |
| Wrong Package Manager | Using `yum` on Ubuntu (needs `apt`) or `apt` on CentOS (needs `yum`) |
| Syntax Errors | Missing quotes or invalid JSON arrays in `CMD` |

### Step 3: Edit and Fix

Open the file to correct the specific error you found.

```bash
vi Dockerfile
```

---

## 🔍 Common Fix Scenarios

### Scenario A: The "COPY" Error (Most Common)

If the build failed with `requires at least two arguments`, check the `COPY` line.

**Broken:**
```dockerfile
COPY index.html
```

**Fixed:** You must provide a destination path.
```dockerfile
COPY index.html /var/www/html/
```

---

### Scenario B: The "Package Manager" Error

If the build failed with `command not found`, the package manager doesn't match the base image OS.

**Broken (on Ubuntu base):**
```dockerfile
RUN yum install -y httpd
```

**Fixed:** Ubuntu uses `apt`.
```dockerfile
RUN apt-get update && apt-get install -y apache2
```

> **Important:** Do NOT change the Base Image `FROM` line. Adapt the commands to match the OS.

---

### Scenario C: The "RUN vs CMD" Error

If the build works but the container crashes immediately, check if the startup command uses `RUN` instead of `CMD`.

**Broken:**
```dockerfile
RUN apachectl -D FOREGROUND
```

**Fixed:** Use `CMD` for runtime commands.
```dockerfile
CMD ["apachectl", "-D", "FOREGROUND"]
```

---

### Step 4: Verify the Build

Once you have saved your changes (`:wq`), try the build command again.

```bash
docker build -t fixed-image .
```

**Expected Output:**
```
Sending build context to Docker daemon...
Step 1/X : FROM ...
...
Successfully built [Image_ID]
```

---

## ✅ Verification Checklist

| Check | Requirement |
| :--- | :--- |
| Build Success | `docker build .` finishes with "Successfully built" |
| Base Image | Did NOT change the `FROM` image |
| Content | Did NOT delete or modify `index.html` |

---

## 🧠 What We Learned

### Read the Error Logs
Docker build errors are usually very specific (e.g., `Step 3/5 : COPY ... failed: arguments`). The error message tells you exactly which line failed.

### OS-Specific Commands
You cannot copy-paste commands between different Linux distros:

| Base Image | Package Manager |
| :--- | :--- |
| Ubuntu / Debian | `apt-get` |
| CentOS / RHEL / Fedora | `yum` or `dnf` |
| Alpine | `apk` |

### RUN vs CMD

| Instruction | When It Executes | Purpose |
| :--- | :--- | :--- |
| `RUN` | During **build** | Install software, configure files |
| `CMD` | When container **starts** | Run the main application |
