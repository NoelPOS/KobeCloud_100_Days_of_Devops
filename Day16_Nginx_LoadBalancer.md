# ⚖️ Day 16: Install and Configure Nginx as a Load Balancer (LBR)

> **⚠️ Dynamic Environment Warning**
> Please note that the specific details in this guide (IP addresses, Usernames, Passwords, Directory Names, and Port Numbers) are generated dynamically by the lab environment.
> * **Always replace** IP addresses with your current server IPs.
> * **Always replace** Port `5002` with the specific backend port discovered in your lab.

## 📋 Scenario
**xFusionCorp Industries** is experiencing high traffic on their legacy application. To improve performance and reliability (High Availability), the team has deployed three application servers.

**Your Task:**
Deploy a **Layer 7 Load Balancer** using Nginx on the dedicated LBR server (`stlb01`).
1.  **Backend:** Ensure the 3 App Servers (`stapp01`, `stapp02`, `stapp03`) are running their Apache web services.
2.  **Frontend:** Install Nginx on `stlb01`.
3.  **Routing:** Configure Nginx to distribute incoming traffic on **Port 80** to all three app servers on their specific listening port.
4.  **Constraint:** Do not modify the App Server configuration or ports.

## 💻 Infrastructure Details
| Server | Role | Hostname | IP Address | User | Password |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Load Balancer** | LBR | `stlb01` | `172.16.238.14` | `loki` | `Mischi3f` |
| **App Server 1** | Backend | `stapp01` | `172.16.238.10` | `tony` | `Ir0nM@n` |
| **App Server 2** | Backend | `stapp02` | `172.16.238.11` | `steve` | `Am3ric@` |
| **App Server 3** | Backend | `stapp03` | `172.16.238.12` | `banner` | `BigGr33n` |

---

## 🛠️ Step-by-Step Implementation

### Step 1: Pre-Flight Check (The Discovery Phase)
Before configuring the Load Balancer, we must identify **where** the backend servers are listening. Never assume the port is 80.

**1. SSH into App Server 1:**
```bash
ssh tony@172.16.238.10
sudo su -
```

**2. Check the Listening Port:** We use `ss` (Socket Statistics) because `netstat` is often deprecated.

```bash
ss -tulnp | grep httpd
```

**Output Analysis:**

```plaintext
tcp    LISTEN     0      511    0.0.0.0:5002    0.0.0.0:* users:(("httpd",pid=1668,fd=3))
```

**Result:** The server is listening on **Port 5002**.

> **Note:** If we had configured the LBR to point to port 80 or 8080, the lab would fail with a "502 Bad Gateway".

**3. Repeat this check for `stapp02` and `stapp03` to ensure they match.**

### Step 2: Install Nginx on the Load Balancer
Now, switch to the LBR server.

**1. SSH into `stlb01`:**

```bash
ssh loki@172.16.238.14
sudo su -
```

**2. Install Nginx:**

```bash
yum install nginx -y

# Start the service
systemctl start nginx
systemctl enable nginx
```

### Step 3: Configure Upstreams (nginx.conf)
We will overwrite the default config to create a Load Balancing group.

**1. Open the config file:**

```bash
vi /etc/nginx/nginx.conf
```
(Pro Tip: Delete existing content using `dG` in vi).

**2. Add the Load Balancer Configuration:** This config defines an upstream group named `myapp` containing our 3 backends on the discovered port (5002).

```nginx
events {
    worker_connections 1024;
}

http {
    # Define the group of backend servers
    upstream myapp {
        server 172.16.238.10:5002;
        server 172.16.238.11:5002;
        server 172.16.238.12:5002;
    }

    server {
        listen 80;
        server_name localhost;

        location / {
            # Forward traffic to the upstream group
            proxy_pass http://myapp;
        }
    }
}
```

**3. Save and Restart:**

```bash
nginx -t
systemctl restart nginx
```

## ✅ Verification & Troubleshooting
### 1. Check Functionality
Run `curl` locally on the Load Balancer.

```bash
curl -I http://localhost
```

**Expected Output:**

```plaintext
HTTP/1.1 200 OK
Server: nginx/1.20.1
...
```
(If you remove the `-I` flag, you should see the HTML content from the App Servers).

### 2. Common Errors (Troubleshooting)
*   **502 Bad Gateway:**
    *   **Cause:** Nginx cannot talk to the App Servers.
    *   **Fix:** Check if you used the wrong port in upstream (did you use 80 instead of 5002?). Check if `httpd` is running on the app servers (`systemctl status httpd`).

*   **403 Forbidden:**
    *   **Cause:** Nginx is trying to serve a local file instead of proxying.
    *   **Fix:** Ensure the `proxy_pass http://myapp;` line exists in the config.

## 🧠 What We Learned
*   **Upstreams:** How to group multiple distinct servers into a single logical entity (`upstream myapp`).
*   **Reverse Proxying:** Using `proxy_pass` to hide backend servers behind a single entry point.
*   **Port Mapping:** The importance of verifying listening ports (`ss -tulnp`) rather than assuming defaults.
*   **Distributed Logging:** Learning that `access.log` on the LBR only shows the client connecting to the LBR, not which backend served the request.
