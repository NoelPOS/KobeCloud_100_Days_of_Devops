# 🐙 Day 44: Deploy Static Website using Docker Compose

> **⚠️ Dynamic Environment Warning**
> Please note that the specific details in this guide (IP addresses, Usernames, Passwords, Directory Names, and Port Numbers) are generated dynamically by the lab environment.
> * **Always replace** `172.16.238.12` with your current App Server 3 IP.
> * **Always replace** `8082` with the specific host port requested.
> * **Always replace** `/opt/sysops` with the specific host volume path requested.

## 📋 Scenario

The **Nautilus** development team wants to simplify their deployment process. Instead of running long `docker run` commands with many flags, they want to define the infrastructure in a code file (**Infrastructure as Code**).
Your task is to create a `docker-compose.yml` file to launch an Apache web server that hosts static content located on the server.

**Task Requirements:**
1. Access **App Server 3**.
2. Create the definition file at `/opt/docker/docker-compose.yml`.
3. **Container Name:** `httpd`.
4. **Image:** `httpd:latest`.
5. **Port Mapping:** Map Host Port **8082** to Container Port **80**.
6. **Volume Mapping:** Mount the host directory `/opt/sysops` (where the HTML files are) to the container's web root `/usr/local/apache2/htdocs`.

## 💻 Infrastructure Details

| Server | Role | Hostname | IP Address | User | Password |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **App Server 3** | Docker Host | `stapp03` | `172.16.238.12` | `banner` | `BigGr33n` |

---

## 🛠️ Step-by-Step Implementation

### Step 1: Access the Server

SSH into App Server 3.

```bash
ssh banner@172.16.238.12
# Password: BigGr33n

# Switch to root
sudo su -
# Password: BigGr33n
```

### Step 2: Create the Directory and File

We need to create the specific folder structure requested.

```bash
mkdir -p /opt/docker
cd /opt/docker
vi docker-compose.yml
```

### Step 3: Define the Service (YAML)

Paste the following configuration into the file. Pay attention to indentation (2 spaces) as YAML is sensitive to it.

```yaml
version: '3'

services:
  web_service:                # Service name (can be anything)
    image: httpd:latest       # Image source
    container_name: httpd     # REQUIRED: Explicit container name
    ports:
      - "8082:80"             # Host_Port:Container_Port
    volumes:
      - /opt/sysops:/usr/local/apache2/htdocs  # Host_Path:Container_Path
    restart: always           # (Optional) Good practice for web servers
```

| Directive | Purpose |
| :--- | :--- |
| `image` | Specifies which Docker image to use |
| `container_name` | Overrides the default naming (which would be `docker_web_service_1`) to strictly `httpd` as requested |
| `ports` | Maps host port to container port (same as `-p` flag) |
| `volumes` | This "Bind Mount" replaces the default Apache "It Works!" page with the files in `/opt/sysops` on the server |
| `restart` | Automatically restart the container if it stops |

**Save and Exit:** (`Esc`, `:wq`, `Enter`)

### Step 4: Launch the Stack

Run the compose command from the directory where the file exists.

```bash
cd /opt/docker
docker compose up -d
```

> **Note:** If `docker compose` (v2) fails, try `docker-compose` (v1).

| Flag | Purpose |
| :--- | :--- |
| `up` | Builds, creates, starts, and attaches to containers for a service |
| `-d` | Detached mode (run in background) |

---

## ✅ Verification & Troubleshooting

### 1. Check Container Status

```bash
docker ps
```

- **Verify Name:** Should be `httpd`
- **Verify Ports:** Should show `0.0.0.0:8082->80/tcp`

### 2. Verify Volume Mapping

The lab puts a specific index file in `/opt/sysops`. Let's test if the web server is serving that file instead of the default.

```bash
curl http://localhost:8082
```

**Success:** You should see custom content (e.g., "Welcome to Nautilus" or similar), NOT the default "It works!".

### 3. Common Errors

| Error | Cause | Fix |
| :--- | :--- | :--- |
| `"yaml: line X: mapping values are not allowed here"` | Indentation error. YAML does not allow tabs, only spaces | Check your spacing in `vi` |
| `"Bind for ... failed: port is already allocated"` | Port 8082 is taken | Check if you already ran the container manually. Run `docker rm -f httpd` and try `docker compose up -d` again |
| `"Directory not found"` | You created the file in `/root/` instead of `/opt/docker/` | Move the file to the correct location |

---

## 🧠 What We Learned

### Declarative Configuration

Instead of remembering a long command:
```bash
docker run -d --name httpd -p 8082:80 -v /opt/sysops:/usr/local/apache2/htdocs httpd:latest
```

We documented the configuration in a file that can be version-controlled (Git).

### Bind Mounts

We learned how to inject host data into a container. This is essential for web development—you edit files on the host, and the container serves them immediately.

### Portability

If we copy this `docker-compose.yml` to another server, we can spin up the exact same environment with a single command (`up`).

### docker-compose Commands Cheatsheet

| Command | Purpose |
| :--- | :--- |
| `docker compose up -d` | Start all services in background |
| `docker compose down` | Stop and remove all containers |
| `docker compose ps` | Show running containers in this stack |
| `docker compose logs` | View logs from all containers |
| `docker compose restart` | Restart all services |
