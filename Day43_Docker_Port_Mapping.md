# 🔌 Day 43: Deploy Container with Port Mapping

> **⚠️ Dynamic Environment Warning**
> Please note that the specific details in this guide (IP addresses, Usernames, Passwords, Directory Names, and Port Numbers) are generated dynamically by the lab environment.
> * **Always replace** `172.16.238.10` with your current App Server 1 IP.
> * **Always replace** `8087` with the specific host port requested.
> * **Always replace** `media` with the specific container name requested.

## 📋 Scenario

The **Nautilus** DevOps team is deploying a web application. By default, containers are isolated; their network ports are not accessible from the host server.
To allow traffic to reach the Nginx web server inside the container, you must **map** a port on the Host Machine to the listening port inside the Container.

**Task Requirements:**
1. Access **App Server 1**.
2. Pull the image `nginx:stable`.
3. Create a container named `media`.
4. **Port Binding:** Map Host Port **8087** to Container Port **80**.
5. Ensure the container remains in a **Running** state.

## 💻 Infrastructure Details

| Server | Role | Hostname | IP Address | User | Password |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **App Server 1** | Docker Host | `stapp01` | `172.16.238.10` | `tony` | `Ir0nM@n` |

---

## 🛠️ Step-by-Step Implementation

### Step 1: Access the Server

SSH into App Server 1.

```bash
ssh tony@172.16.238.10
# Password: Ir0nM@n

# Switch to root
sudo su -
# Password: Ir0nM@n
```

### Step 2: Pull the Image

It is good practice to pull the image explicitly first to ensure you have the correct tag.

```bash
docker pull nginx:stable
```

### Step 3: Run with Port Mapping

We use the `-p` (lowercase) flag to publish ports.

**Syntax:**

```bash
docker run -d -p [Host_Port]:[Container_Port] --name [Name] [Image]
```

**Command for this Lab:**

```bash
docker run -d -p 8087:80 --name media nginx:stable
```

| Flag | Purpose |
| :--- | :--- |
| `-d` | Detached mode (runs in background) |
| `-p 8087:80` | Traffic hitting port 8087 on the Server (`stapp01`) will be forwarded to port 80 inside the container (`media`) |
| `--name media` | The required container name |
| `nginx:stable` | The image to use |

---

## ✅ Verification & Troubleshooting

### 1. Check Container Status

Run `docker ps` to see the mapping visually.

```bash
docker ps
```

**Expected Output:** Look at the `PORTS` column:

```
CONTAINER ID   IMAGE          ...   PORTS                  NAMES
a1b2c3d4e5     nginx:stable   ...   0.0.0.0:8087->80/tcp   media
```

> This confirms that `0.0.0.0:8087` (Host) points to `80/tcp` (Container).

### 2. Check Connectivity

Since we mapped the port, we should be able to reach the website via curl on the host's localhost IP.

```bash
curl http://localhost:8087
```

**Success:** You will see the HTML code for "Welcome to nginx!".

### 3. Common Errors

| Error | Cause | Fix |
| :--- | :--- | :--- |
| `"Bind for 0.0.0.0:8087 failed: port is already allocated"` | Another service or container is already using port 8087 | Check `netstat -tulnp \| grep 8087` to see what is using it, or remove the old container occupying that port |
| `"Connection Refused"` | The container crashed or you mapped the ports backward (e.g., `-p 80:8087` implies the container listens on 8087, which Nginx does not) | Check `docker logs media` and verify port order |

---

## 🧠 What We Learned

### Port Publishing (`-p`)

This is the bridge that allows external users to access internal container services. Without it, the Nginx server would be running but unreachable.

### Host vs. Container Port

| Position | Port | Description |
| :--- | :--- | :--- |
| **Left Side** | `8087` | The "Public" port (Host). This is what you change to avoid conflicts |
| **Right Side** | `80` | The "Private" port (Container). This is fixed by the application configuration (Nginx listens on 80 by default) |

### Port Conflicts

Multiple containers can all listen on port 80 internally, as long as they are mapped to different ports on the host:

```bash
docker run -d -p 8087:80 --name web1 nginx:stable
docker run -d -p 8088:80 --name web2 nginx:stable
docker run -d -p 8089:80 --name web3 nginx:stable
```

All three Nginx containers listen on port 80, but they're accessible via different host ports!
