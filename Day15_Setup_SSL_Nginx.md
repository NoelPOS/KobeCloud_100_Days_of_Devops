# 🔒 Day 15: Setup SSL for Nginx

> **⚠️ Dynamic Environment Warning**
> Please note that the specific details in this guide (IP addresses, Usernames, Passwords, Directory Names, and Port Numbers) are generated dynamically by the lab environment.
> * **Always replace** `172.16.238.10` with your current App Server 1 IP.
> * **Always replace** `/tmp/nautilus.crt` and `/tmp/nautilus.key` with the specific certificate names provided.

## 📋 Scenario
The system admins team of **xFusionCorp Industries** needs to deploy a new application on **App Server 1** in Stratos Datacenter. They have specific security requirements to prepare the server for application deployment using HTTPS.

**Task Requirements:**
1.  Install and configure **Nginx** on App Server 1.
2.  Deploy existing self-signed SSL certificates (`nautilus.crt` and `nautilus.key`) located in `/tmp`.
3.  Configure Nginx to listen on **Port 443** (HTTPS) using these certificates.
4.  Create an `index.html` file with the content "Welcome!".
5.  Verify access using `curl`.

## 💻 Infrastructure Details
| Server | Hostname | IP Address | User | Password |
| :--- | :--- | :--- | :--- | :--- |
| **App Server 1** | `stapp01` | `172.16.238.10` | `tony` | `Ir0nM@n` |
| **Jump Host** | `jump_host` | (Dynamic) | `thor` | `mjolnir123` |

---

## 🛠️ Step-by-Step Implementation

### Step 1: Access the Server
SSH into App Server 1 from the Jump Host.

```bash
ssh tony@172.16.238.10
# Password: Ir0nM@n

# Switch to root for installation privileges
sudo su -
# Password: Ir0nM@n
```

### Step 2: Install Nginx
We need to install the EPEL repository first, as standard CentOS repos might not contain Nginx.

```bash
yum install epel-release -y
yum install nginx -y

# Start and Enable the service
systemctl start nginx
systemctl enable nginx
```

### Step 3: Configure SSL Certificates
The certificates are currently in a temporary folder (`/tmp`). We must move them to a secure configuration directory standard for Nginx.

```bash
# Create the directory
mkdir -p /etc/nginx/ssl

# Move the keys
mv /tmp/nautilus.crt /etc/nginx/ssl/
mv /tmp/nautilus.key /etc/nginx/ssl/
```

### Step 4: Configure Nginx (nginx.conf)
We need to edit the main configuration file to define a server block that listens on port 443 and points to our certificates.

**Command:**

```bash
vi /etc/nginx/nginx.conf
```

**Configuration to Add/Modify:** Ensure the `http` block contains a server block like this:

```nginx
    server {
        listen       443 ssl;
        server_name  stapp01.stratos.xfusioncorp.com;
        root         /usr/share/nginx/html;

        ssl_certificate "/etc/nginx/ssl/nautilus.crt";
        ssl_certificate_key "/etc/nginx/ssl/nautilus.key";

        include /etc/nginx/default.d/*.conf;

        location / {
        }
    }
```

**Save and Exit:** Press `Esc`, type `:wq`, and hit `Enter`.

### Step 5: Create the Web Page
Create the index file with the specific content required.

```bash
echo "Welcome!" > /usr/share/nginx/html/index.html
```

### Step 6: Validate and Restart
Always check configuration syntax before restarting to avoid crashing the web server.

```bash
# Check syntax
nginx -t

# Restart service to apply changes
systemctl restart nginx
```

## ✅ Verification
To verify the setup, we use `curl` from the Jump Host (or locally). We use the `-k` flag to ignore the "Self-Signed Certificate" warning.

**Command:**

```bash
curl -Ik https://172.16.238.10
```

**Expected Output:**

```plaintext
HTTP/1.1 200 OK
Server: nginx/1.20.1
Date: Thu, 27 Nov 2025 06:30:00 GMT
Content-Type: text/html
Content-Length: 9
Last-Modified: Thu, 27 Nov 2025 06:28:00 GMT
Connection: keep-alive
Accept-Ranges: bytes
```

## 🧠 What We Learned
*   **SSL/TLS Termination:** We learned how to secure web traffic by configuring Nginx to handle encryption keys (`.crt` and `.key`).
*   **File Standards:** We practiced moving sensitive security files from insecure locations (`/tmp`) to secure system directories (`/etc/nginx/ssl`).
*   **Nginx Contexts:** We worked with the server block to map a specific port (443) to a specific document root.
