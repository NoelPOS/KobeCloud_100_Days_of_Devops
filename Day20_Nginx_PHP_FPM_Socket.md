# ⚡ Day 20: Configure Nginx + PHP-FPM Using Unix Socket

> **⚠️ Dynamic Environment Warning**
> Please note that the specific details in this guide (IP addresses, Usernames, Passwords, Directory Names, and Port Numbers) are generated dynamically by the lab environment.

## 📋 Scenario
The **Nautilus** development team is launching a high-performance PHP application. To maximize speed and reduce network overhead, they have requested that the Web Server (Nginx) communicate with the Application Engine (PHP-FPM) using a **Unix Socket** instead of a TCP port.

**Task Requirements:**
1.  **Server:** specific deployment on **App Server 3**.
2.  **Installation:** Install Nginx and **PHP 8.3** (requires external repositories).
3.  **PHP-FPM Config:** Configure the process manager to listen on a specific socket file: `/var/run/php-fpm/default.sock`.
4.  **Nginx Config:** Configure Nginx to listen on **Port 8098** and forward all `.php` requests to the socket.

## 💻 Infrastructure Details
| Server | Role | Hostname | IP Address | User | Password |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **App Server 3** | App Runtime | `stapp03` | `172.16.238.12` | `banner` | `BigGr33n` |

[Image of Nginx PHP-FPM unix socket architecture]

---

## 🛠️ Step-by-Step Implementation

### Step 1: Access the Server
SSH into App Server 3.

```bash
ssh banner@172.16.238.12
sudo su -
```

### Step 2: Install PHP 8.3 & Nginx
Standard repositories usually contain older PHP versions. To get PHP 8.3, we must enable the Remi Repository.

```bash
# 1. Install EPEL and Remi Repos
dnf install https://rpms.remirepo.net/enterprise/remi-release-9.rpm -y

# 2. Enable PHP 8.3 Stream
dnf module reset php -y
dnf module enable php:remi-8.3 -y

# 3. Install Nginx and PHP-FPM
dnf install nginx php php-fpm -y
```

### Step 3: Configure PHP-FPM (The Backend)
We need to tell the PHP process manager to create a socket file instead of listening on a network port.

**1. Create the Socket Directory:**

```bash
mkdir -p /var/run/php-fpm
chown nginx:nginx /var/run/php-fpm
```

**2. Edit the Config File:**

```bash
vi /etc/php-fpm.d/www.conf
```

**3. Modify these directives:** Find the `listen` directive. It defaults to a local TCP path or a different socket. Change it to:

```ini
; The Socket Path
listen = /var/run/php-fpm/default.sock

; Permissions (CRITICAL: Nginx must be able to read this file)
listen.owner = nginx
listen.group = nginx
listen.mode = 0660

; Process Owner
user = nginx
group = nginx
```

### Step 4: Configure Nginx (The Frontend)
Now we configure Nginx to pass traffic to that specific socket file.

**1. Edit Config:**

```bash
vi /etc/nginx/nginx.conf
```

**2. Update the Server Block:** Ensure your configuration matches the requirements (Port 8098, Document Root `/var/www/html`).

```nginx
    server {
        listen       8098;
        server_name  localhost;
        root         /var/www/html;
        index        index.php index.html;

        # Standard file serving
        location / {
            try_files $uri $uri/ =404;
        }

        # The Bridge to PHP
        location ~ \.php$ {
            fastcgi_pass unix:/var/run/php-fpm/default.sock;
            fastcgi_index index.php;
            fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
            include fastcgi_params;
        }
    }
```

### Step 5: Start Services

```bash
systemctl start php-fpm
systemctl enable php-fpm
systemctl start nginx
systemctl enable nginx
```

## ✅ Verification & Troubleshooting
### 1. Verify Socket Creation
Check if the file actually exists on the disk.

```bash
ls -l /var/run/php-fpm/default.sock
```
**Success:** You see a file starting with `s` (socket) owned by `nginx`.

### 2. Verify Application Response
The lab pre-installed an `index.php` file for you.

```bash
curl http://localhost:8098/index.php
```
**Expected Output:** `Welcome to xFusionCorp Industries!`

### 3. Common Errors
*   **502 Bad Gateway:**
    *   **Cause:** Nginx cannot reach the socket.
    *   **Fix:** Check `listen.owner` in `www.conf`. If it is set to `apache` (default), Nginx cannot read it. Change it to `nginx`.

*   **Raw PHP Code Displayed:**
    *   **Cause:** Nginx isn't passing the request to PHP-FPM; it's serving the file as text.
    *   **Fix:** Check your `location ~ \.php$` block syntax in `nginx.conf`.

## 🧠 What We Learned
*   **Unix Sockets vs. TCP:**
    *   **TCP (127.0.0.1:9000):** Uses network stack. Good for distributed setups (App Server talking to a DB Server).
    *   **Socket (/run/php.sock):** Uses kernel memory. Faster and lower latency. Best for local communication.
*   **Reverse Proxying Dynamic Content:** We learned that Nginx is a "dumb" server (it serves static files). To handle logic (PHP), it requires a gateway interface (FastCGI) to hand off the work.
*   **Repository Management:** We learned how to use third-party repos (Remi) to install specific software versions that differ from the OS defaults.
