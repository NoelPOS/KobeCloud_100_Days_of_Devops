# 🐳 Day 35: Install Docker and Docker Compose

> **⚠️ Dynamic Environment Warning**
> Please note that the specific details in this guide (IP addresses, Usernames, Passwords, Directory Names, and Port Numbers) are generated dynamically by the lab environment.
> * **Always replace** `172.16.238.11` with your current App Server 2 IP.

## 📋 Scenario
The **Nautilus** DevOps team is moving towards containerization. Before deploying applications, the infrastructure must be ready.
Your task is to provision **App Server 2** with the Docker Engine and the Docker Compose plugin to allow for container orchestration.

**Task Requirements:**
1.  Access **App Server 2**.
2.  Install the **`docker-ce`** (Community Edition) package.
3.  Install the **`docker compose`** package (Modern V2 plugin).
4.  Start and Enable the **Docker Service**.

## 💻 Infrastructure Details
| Server | Role | Hostname | IP Address | User | Password |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **App Server 2** | Docker Host | `stapp02` | `172.16.238.11` | `steve` | `Am3ric@` |



[Image of Docker architecture]


---

## 🛠️ Step-by-Step Implementation

### Step 1: Access the Server
SSH into App Server 2.

```bash
ssh steve@172.16.238.11
# Password: Am3ric@

# Switch to root (Required for installing packages)
sudo su -
# Password: Am3ric@
Step 2: Set up the Repository
The standard CentOS/RedHat repositories do not contain the latest Docker Community Edition (docker-ce). We must add the official Docker repository first.

1. Install utilities (if missing):

Bash

yum install -y yum-utils
2. Add the Docker Repo:

Bash

yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo

Step 3: Install Docker Packages
Now that the system knows where to look, install the engine and the compose plugin.

Bash

yum install docker-ce docker-compose-plugin -y
Note: In older labs, you might see docker-compose (with a hyphen). Modern standards use docker-compose-plugin which allows the command docker compose (space).

Step 4: Start the Service
Just installing the package doesn't turn it on.

Bash

systemctl start docker
systemctl enable docker
✅ Verification & Troubleshooting
1. Verify Docker Engine
Check if the service is active and the version is correct.

Bash

systemctl status docker
docker --version
Expected: Active: active (running) and Docker version 24.x.x (or newer).

2. Verify Docker Compose
Check if the compose subcommand works.

Bash

docker compose version
Expected: Docker Compose version v2.x.x.

3. Common Errors
"Package docker-ce not found":

Cause: You skipped Step 2 (Adding the repo).

Fix: Run the yum-config-manager command.

"Permission Denied" on socket:

Cause: Trying to run docker as steve without adding him to the docker group.

Fix: For this lab, running verification as root is fine. In production, run usermod -aG docker steve.

🧠 What We Learned
Repo Management: We learned that enterprise software (like Docker) often lives in its own repository, distinct from the OS default repository.

Docker vs. Docker Compose:

Docker (dockerd): The engine that runs the containers.

Docker Compose: A tool to define multi-container applications (using YAML).

Service Lifecycle: Installing a binary does not auto.
