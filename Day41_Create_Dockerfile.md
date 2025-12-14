# 🏗️ Day 41: Create a Dockerfile

> **⚠️ Dynamic Environment Warning**
> Please note that the specific details in this guide (IP addresses, Usernames, Passwords, Directory Names, and Port Numbers) are generated dynamically by the lab environment.
> * **Always replace** `172.16.238.10` with your current App Server 1 IP.
> * **Always replace** `5004` with the specific port requested.
> * **Always replace** `ubuntu:24.04` with the specific base image requested.

## 📋 Scenario

The **Nautilus** development team requires a reproducible custom image for their project. Instead of manually installing software inside a container and committing it (like Day 39/40), you must automate the process using a **Dockerfile**.

**Task Requirements:**
1. Access **App Server 1**.
2. Create a file named `/opt/docker/Dockerfile`.
3. **Base Image:** Use `ubuntu:24.04`.
4. **Install:** Install `apache2`.
5. **Configure:** Change the listening port to **5004**.
6. **Build:** (Implicit) The lab usually verifies the file content, but building it ensures it works.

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

### Step 2: Create the Directory and File

Navigate to the requested path and create the file.

```bash
mkdir -p /opt/docker
cd /opt/docker
vi Dockerfile
```

> **Note:** Make sure the 'D' is capitalized: `Dockerfile`.

### Step 3: Write the Dockerfile Instructions

You need to translate the manual steps from Day 40 (`apt update`, install, `sed` replace) into Docker instructions.

Add the following content to the file:

```dockerfile
# 1. Base Image
FROM ubuntu:24.04

# 2. Prevent interactive prompts during install
ENV DEBIAN_FRONTEND=noninteractive

# 3. Install Apache
# We combine update and install in one RUN to reduce image layers
RUN apt-get update && \
    apt-get install -y apache2 && \
    apt-get clean

# 4. Configure Port 5004
# We use sed to replace port 80 with 5004 in ports.conf
RUN sed -i 's/Listen 80/Listen 5004/g' /etc/apache2/ports.conf

# 5. (Optional but Good Practice) Document the port
EXPOSE 5004

# 6. Start Command
# Run Apache in the foreground so the container doesn't exit
CMD ["apache2ctl", "-D", "FOREGROUND"]
```

**Save and Exit:** (`Esc`, `:wq`, `Enter`)

### Step 4: Verify the Build (Optional but Recommended)

The lab might strictly check the file content, but running a build verifies you didn't make syntax errors.

```bash
docker build -t my-apache-app .
```

- **Success:** If you see `Successfully built ...`, your Dockerfile is valid.
- **Failure:** If it stops with an error (e.g., `apt-get: command not found`), check your `FROM` instruction or typos.

---

## ✅ Verification Checklist

| Check | Question |
| :--- | :--- |
| **File Location** | Is it exactly at `/opt/docker/Dockerfile`? |
| **Base Image** | Did you use `ubuntu:24.04`? |
| **Port Change** | Did you include the `sed` command or a similar way to change `ports.conf`? |
| **Syntax** | Are commands uppercase (`FROM`, `RUN`) and arguments correct? |

---

## 🧠 What We Learned

### Infrastructure as Code (IaC)
A Dockerfile is a recipe. It allows anyone to build the exact same server environment anywhere, eliminating "it works on my machine" issues.

### RUN vs CMD
| Instruction | When it Happens | Purpose |
| :--- | :--- | :--- |
| `RUN` | During the **build** | Installing software, editing files |
| `CMD` | When the container **starts** | Running the actual service |

### Layer Optimization
We learned to chain commands (`update && install`) to keep the image clean and efficient.

### Foreground Processes
Containers exit if the main process stops. We used `-D FOREGROUND` to keep Apache running effectively.
