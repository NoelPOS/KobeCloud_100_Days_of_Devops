# 💡 Day 18: Configure LAMP Server with Shared Storage

> **⚠️ Dynamic Environment Warning**
> Please note that the specific details in this guide (IP addresses, Usernames, Passwords, Directory Names, and Port Numbers) are generated dynamically by the lab environment.
> * **Always replace** IP addresses with your current server IPs.
> * **Always replace** `kodekloud_db9` and `kodekloud_gem` with the specific database and user names requested.
> * **Always replace** Port `3000` with the specific port requested.

## 📋 Scenario
**xFusionCorp Industries** is hosting a WordPress website. The infrastructure is unique because it uses **Shared Storage**: the directory `/var/www/html` is a network mount shared across all three App Servers.

**Task Requirements:**
1.  **Backend (DB Server):** Install MariaDB, create a database `kodekloud_db9`, and a user `kodekloud_gem` (Password: `B4zNgHA7Ya`) with remote access permissions.
2.  **Frontend (App Servers):** Install Apache (`httpd`) and PHP on all three App Servers.
3.  **Configuration:** Configure Apache to listen on **Port 3000** (instead of 80).
4.  **Integration:** Configure the WordPress application (`wp-config.php`) to connect to the database.

## 💻 Infrastructure Details
| Server | Role | IP Address | User | Password |
| :--- | :--- | :--- | :--- | :--- |
| **DB Server** | MariaDB | `172.16.239.10` | `peter` | `Sp!dy` |
| **App Server 1** | Web/PHP | `172.16.238.10` | `tony` | `Ir0nM@n` |
| **App Server 2** | Web/PHP | `172.16.238.11` | `steve` | `Am3ric@` |
| **App Server 3** | Web/PHP | `172.16.238.12` | `banner` | `BigGr33n` |



---

## 🛠️ Step-by-Step Implementation

### Step 1: Database Setup (The Backend)
We start with the database so the endpoint is ready when the apps try to connect.

**1. SSH into `stdb01`:**
```bash
ssh peter@172.16.239.10
sudo su -
```

**2. Install and Start MariaDB:**

```bash
yum install mariadb-server -y
systemctl start mariadb
systemctl enable mariadb
```

**3. Configure User and Database (SQL):** Log in to MySQL and run the following. Note the `'%'` host wildcard, which allows connections from any IP address (necessary since our App servers are on different IPs).

```bash
mysql -u root
```

```sql
CREATE DATABASE kodekloud_db9;
CREATE USER 'kodekloud_gem'@'%' IDENTIFIED BY 'B4zNgHA7Ya';
GRANT ALL PRIVILEGES ON kodekloud_db9.* TO 'kodekloud_gem'@'%';
FLUSH PRIVILEGES;
EXIT;
```

### Step 2: Application Server Setup (The Frontend)
Perform these steps on `stapp01`, `stapp02`, AND `stapp03`.

**1. Install Packages:** Crucial Note: On CentOS Stream 9, the package `php-mysql` is deprecated. You must use `php-mysqlnd`.

```bash
yum install httpd php php-mysqlnd -y
```

**2. Configure Apache Port:** The requirement is to listen on Port 3000.

```bash
sed -i 's/Listen 80/Listen 3000/g' /etc/httpd/conf/httpd.conf
```

**3. Start Service:**

```bash
systemctl start httpd
systemctl enable httpd
```

### Step 3: Connect App to Database
Because `/var/www/html` is Shared Storage (NFS), you only need to edit the configuration file on **ONE** server, and the changes apply to all three immediately.

**1. SSH into `stapp01` and navigate to the web root:**

```bash
cd /var/www/html
```

**2. Configure `wp-config.php`:** Rename the sample file and edit it.

```bash
mv wp-config-sample.php wp-config.php
vi wp-config.php
```

**3. Update Database Credentials:** Find the DB settings section and update it:

```php
define( 'DB_NAME', 'kodekloud_db9' );
define( 'DB_USER', 'kodekloud_gem' );
define( 'DB_PASSWORD', 'B4zNgHA7Ya' );
define( 'DB_HOST', '172.16.239.10' ); // Do NOT use localhost
```

**4. Save and Exit:** (`:wq`)

## ✅ Verification & Troubleshooting
### 1. Verify Connection
Restart Apache on `stapp01` to ensure the config is loaded, then test.

```bash
curl http://localhost:3000/wp-config.php
# (Or check the provided check-script if available)
```
**Success:** The app loads without a "Database Connection Error".

### 2. Common Pitfalls
*   **Package Error (No match for php-mysql):**
    *   **Cause:** OS repositories changed package names.
    *   **Fix:** Use `php-mysqlnd` (Native Driver).

*   **Database Connection Failed:**
    *   **Cause:** Using `localhost` in `wp-config.php`.
    *   **Fix:** The DB is on a separate server (`172.16.239.10`).
    *   **Cause:** Forgot the `%` wildcard in SQL user creation.
    *   **Fix:** Re-run the `GRANT` command with `'kodekloud_gem'@'%'`.

## 🧠 What We Learned
*   **Shared Storage (NFS):** We saw how editing a file on Server A instantly updated Server B and C. This allows for Stateless Architecture.
*   **Remote Database Access:** We learned that databases default to local-only access. We had to explicitly allow remote connections using the `%` wildcard.
*   **Dependency Hell:** We encountered a real-world package naming issue (`php-mysql` vs `php-mysqlnd`) and learned to adapt based on error logs.
