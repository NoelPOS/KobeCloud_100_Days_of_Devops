# 🐘 Day 17: Install and Configure PostgreSQL

> **⚠️ Dynamic Environment Warning**
> Please note that the specific details in this guide (IP addresses, Usernames, Passwords, Directory Names, and Port Numbers) are generated dynamically by the lab environment.
> * **Always replace** `172.16.239.10` with your current DB Server IP.
> * **Always replace** `kodekloud_pop` and `kodekloud_db2` with the specific user and database names requested.

## 📋 Scenario
The **Nautilus** application development team is launching a new application that requires a relational database backend. The infrastructure team has already provisioned the server, but the database and user permissions need to be configured.

**Task Requirements:**
1.  Access the Database Server (`stdb01`).
2.  Create a specific database user: `kodekloud_pop` (Password: `TmPcZjtRQx`).
3.  Create a database named: `kodekloud_db2`.
4.  Grant the new user full permissions on the new database.
5.  **Critical Constraint:** Do NOT restart the PostgreSQL service (simulating a production environment where downtime is prohibited).

## 💻 Infrastructure Details
| Server | Role | Hostname | IP Address | User | Password |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **DB Server** | Database | `stdb01` | `172.16.239.10` | `peter` | `Sp!dy` |

---

## 🛠️ Step-by-Step Implementation

### Step 1: Access the Database Server
SSH into the database server using the provided credentials.

```bash
ssh peter@172.16.239.10
# Password: Sp!dy

# Switch to root for easier management (Optional but recommended)
sudo su -
# Password: Sp!dy
```

### Step 2: Access the PostgreSQL Shell
PostgreSQL installs a system user named `postgres` to manage the database engine. You cannot run SQL commands as `root` or `peter` directly; you must switch to the `postgres` user context.

```bash
# Switch to the postgres user and open the psql shell
sudo -u postgres psql
```
**Expected Prompt:** You should see the prompt change to: `postgres=#`

### Step 3: Execute SQL Commands
We are now issuing **Direct Database Commands**. Note that every SQL command must end with a semicolon (`;`).

**1. Create the User:**

```sql
CREATE USER kodekloud_pop WITH PASSWORD 'TmPcZjtRQx';
```

**2. Create the Database:**

```sql
CREATE DATABASE kodekloud_db2;
```

**3. Grant Permissions:** We link the user to the database to ensure they have full control over it.

```sql
GRANT ALL PRIVILEGES ON DATABASE kodekloud_db2 TO kodekloud_pop;
```

**4. Exit the Shell:**

```sql
\q
```

## ✅ Verification & Troubleshooting
### 1. Verification via CLI
The best way to verify is to try logging in as the new user to ensure credentials and permissions are active.

```bash
# syntax: psql -h [host] -d [database] -U [user] -W (prompt for password)
psql -h localhost -d kodekloud_db2 -U kodekloud_pop
```
**Enter Password:** `TmPcZjtRQx`

**Success Indicator:** If you see the prompt `kodekloud_db2=>`, the user works and has access to the database.

### 2. Common Pitfalls
*   **Missing Semicolon (;):** If you type a command and hit enter, but nothing happens (or you just see a new line), you likely forgot the semicolon. Type `;` and hit Enter.
*   **Restarting the Service:** The instructions explicitly forbade `systemctl restart postgresql`. In production, restarting a DB clears the RAM cache and kills active connections, causing outages. We performed "Hot" operations here.

## 🧠 What We Learned
*   **Principle of Least Privilege:** We created a specific user (`kodekloud_pop`) rather than letting the application connect as the superuser (`postgres`). If the app is hacked, the attacker is confined to just one database.
*   **OS User vs. DB User:** We learned that `kodekloud_pop` exists only inside PostgreSQL. You cannot SSH into the server using this user.
*   **Zero-Downtime Operations:** We learned how to provision resources without restarting the service, maintaining 100% uptime.
