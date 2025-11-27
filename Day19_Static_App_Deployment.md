# 📦 Day 19: Install and Configure Web Application (Static)

> **⚠️ Dynamic Environment Warning**
> Please note that the specific details in this guide (IP addresses, Usernames, Passwords, Directory Names, and Port Numbers) are generated dynamically by the lab environment.
> * **Always replace** `172.16.238.10` with your current App Server 1 IP.
> * **Always replace** Port `5003` with the specific port requested.
> * **Always replace** `/blog` and `/apps` with the specific directories requested.

## 📋 Scenario
**xFusionCorp Industries** is launching two static websites: a "Blog" and an internal "Apps" portal. The code for these sites currently resides on the **Jump Host**.

**Task Requirements:**
1.  **File Transfer:** Move the website assets from the Jump Host (`/home/thor/blog` and `/home/thor/apps`) to **App Server 1**.
2.  **Installation:** Install Apache (`httpd`) on App Server 1.
3.  **Port Configuration:** Configure Apache to listen on **Port 5003**.
4.  **Deployment:** Serve the sites from sub-directories so they are accessible via:
    * `http://<server-ip>:5003/blog/`
    * `http://<server-ip>:5003/apps/`

## 💻 Infrastructure Details
| Server | Role | IP Address | User | Password |
| :--- | :--- | :--- | :--- | :--- |
| **Jump Host** | Source (Artifacts) | (Local) | `thor` | `mjolnir123` |
| **App Server 1** | Destination (Web) | `172.16.238.10` | `tony` | `Ir0nM@n` |



---

## 🛠️ Step-by-Step Implementation

### Step 1: Secure File Transfer (SCP)
**CRITICAL:** Perform this step from the **Jump Host**. Do not SSH into the app server yet. We need to push the files *to* the server.

```bash
# Syntax: scp -r [Source] [User]@[Destination]:[Target_Path]

# 1. Transfer the Blog directory
scp -r /home/thor/blog tony@172.16.238.10:/tmp/
# Password: Ir0nM@n

# 2. Transfer the Apps directory
scp -r /home/thor/apps tony@172.16.238.10:/tmp/
# Password: Ir0nM@n
```
We copy to `/tmp` because the `tony` user does not have permission to write directly to `/var/www/html` remotely.

### Step 2: Install and Configure Apache
Now, SSH into the App Server to set up the web server.

```bash
ssh tony@172.16.238.10
sudo su -
```

**1. Install Apache:**

```bash
yum install httpd -y
```

**2. Configure Custom Port (5003):** The default port is 80. We need to change the Listen directive.

```bash
sed -i 's/Listen 80/Listen 5003/g' /etc/httpd/conf/httpd.conf
```
(Alternatively, edit `/etc/httpd/conf/httpd.conf` with `vi` manually).

### Step 3: Deploy the Websites
Apache serves files from `/var/www/html`. We need to create the directory structure and move our files from `/tmp`.

```bash
# 1. Create the sub-directories
mkdir -p /var/www/html/blog
mkdir -p /var/www/html/apps

# 2. Move the files
cp -r /tmp/blog/* /var/www/html/blog/
cp -r /tmp/apps/* /var/www/html/apps/

# 3. Set Permissions (Best Practice)
chown -R apache:apache /var/www/html
```

### Step 4: Start the Service

```bash
systemctl start httpd
systemctl enable httpd
```

## ✅ Verification
Run these commands locally on App Server 1 to verify the deployment.

**Test Blog:**

```bash
curl http://localhost:5003/blog/
```

**Test Apps:**

```bash
curl http://localhost:5003/apps/
```

**Expected Output:** Both commands should return HTML content (e.g., `<h1>Welcome to Blog</h1>`). If you see a "404 Not Found", check that you copied the contents of the folders and not just the folder itself.

## 🧠 What We Learned
*   **SCP (Secure Copy Protocol):** We learned how to move files between servers securely over SSH. This is the manual precursor to modern CI/CD pipelines.
*   **Path-Based Routing:** We hosted multiple applications on a single server using sub-directories (`/blog`, `/apps`) rather than needing separate servers for each.
*   **Port Management:** We practiced configuring web servers to listen on non-standard ports (5003), a common requirement in microservices architecture.
