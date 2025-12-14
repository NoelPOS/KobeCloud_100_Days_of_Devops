# 🐳 Day 46: Deploy LAMP Stack with Docker Compose

> **⚠️ Dynamic Environment Warning**
> Please note that the specific details in this guide (IP addresses, Usernames, Passwords, Directory Names, and Port Numbers) are generated dynamically by the lab environment.
> * **Always replace** `172.16.238.10` with your current App Server 1 IP.
> * **Always replace** `3001` with the specific web port requested.
> * **Always replace** `/opt/dba` with the specific directory requested.

## 📋 Scenario

The **Nautilus** development team has built a PHP application that connects to a database. They want to test the full stack (Web Server + Database) on a single server before going to production.
Your task is to create a `docker-compose.yml` file that orchestrates two services: **Apache/PHP** for the frontend and **MariaDB** for the backend.

**Task Requirements:**
1. Access **App Server 1**.
2. Create the file `/opt/dba/docker-compose.yml`.
3. **Service 1 (Web):**
   - Name: `php_web`
   - Image: `php` (must use an `apache` tag, e.g., `php:8.2-apache`)
   - Port: Map Host `3001` → Container `80`
   - Volume: Map Host `/var/www/html` → Container `/var/www/html`
4. **Service 2 (DB):**
   - Name: `mysql_web`
   - Image: `mariadb:latest`
   - Port: Map Host `3306` → Container `3306`
   - Volume: Map Host `/var/lib/mysql` → Container `/var/lib/mysql`
   - Env Vars: Set `MYSQL_DATABASE=database_web`, plus a custom user and password

## 💻 Infrastructure Details

| Server | Role | Hostname | IP Address | User | Password |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **App Server 1** | Docker Host | `stapp01` | `172.16.238.10` | `tony` | `Ir0nM@n` |

---

## 🛠️ Step-by-Step Implementation

### Step 1: Access the Server

```bash
ssh tony@172.16.238.10
# Password: Ir0nM@n

sudo su -
# Password: Ir0nM@n
```

### Step 2: Prepare the Directory

```bash
mkdir -p /opt/dba
cd /opt/dba
```

### Step 3: Create the Compose File

```bash
vi docker-compose.yml
```

Paste the following content:

```yaml
version: '3.8'

services:
  web_service:
    container_name: php_web
    image: php:8.2-apache        # Must include '-apache' to have a web server
    ports:
      - "3001:80"
    volumes:
      - /var/www/html:/var/www/html
    depends_on:
      - db_service

  db_service:
    container_name: mysql_web
    image: mariadb:latest
    ports:
      - "3306:3306"
    volumes:
      - /var/lib/mysql:/var/lib/mysql
    environment:
      MYSQL_DATABASE: database_web
      MYSQL_USER: kodekloud_user
      MYSQL_PASSWORD: ComplexPassword123!
      MYSQL_ROOT_PASSWORD: RootPassword123!  # Required for container to start
```

> **Note:** `MYSQL_ROOT_PASSWORD` is required — MariaDB containers fail to start without it.

**Save and Exit:** (`Esc`, `:wq`, `Enter`)

### Step 4: Deploy the Stack

```bash
docker compose up -d
```

---

## ✅ Verification

### Check Container Status

```bash
docker ps
```

**Success:** Two containers (`php_web` and `mysql_web`) with status `Up`.

### Verify Web Access

```bash
curl http://localhost:3001
```

---

## 🔧 Common Errors

| Error | Cause | Fix |
| :--- | :--- | :--- |
| Database Connection Failed | PHP tried to connect before DB was ready | Wait 10-20 seconds for MariaDB to initialize |
| MariaDB Container Exited | Missing `MYSQL_ROOT_PASSWORD` | Add the env var and run `docker compose up -d` again |
| Image not found | Used `php` (CLI only) instead of `php:apache` | Update image to `php:8.2-apache` |

---

## 🧠 What We Learned

### Multi-Service Orchestration

We deployed a **Frontend** and a **Backend** simultaneously with a single YAML file:

```
┌─────────────────────────────────────────────────┐
│              docker-compose.yml                  │
│                                                  │
│   ┌──────────────┐      ┌──────────────┐        │
│   │   php_web    │      │  mysql_web   │        │
│   │  (Apache)    │ ───► │  (MariaDB)   │        │
│   │   :3001      │      │   :3306      │        │
│   └──────────────┘      └──────────────┘        │
└─────────────────────────────────────────────────┘
```

### Environment Variables

We passed sensitive data into containers using the `environment` key:

| Variable | Purpose |
| :--- | :--- |
| `MYSQL_DATABASE` | Creates the database on first run |
| `MYSQL_USER` | Creates a non-root user |
| `MYSQL_PASSWORD` | Sets password for custom user |
| `MYSQL_ROOT_PASSWORD` | Sets the root password (required) |

### depends_on

Tells Docker to start `db_service` **before** `web_service`. However, this only waits for the container to start, not for the database to be fully ready — apps still need retry logic.
