# 📦 Day 36: Deploy a Docker Container

> **⚠️ Dynamic Environment Warning**
> Please note that the specific details in this guide (IP addresses, Usernames, Passwords, Directory Names, and Port Numbers) are generated dynamically by the lab environment.
> * **Always replace** `172.16.238.12` with your current App Server 3 IP.
> * **Always replace** `nginx_3` with the specific container name requested.

## 📋 Scenario
The **Nautilus** DevOps team is testing lightweight web server deployments.
Your task is to launch a specific **Nginx** container on **App Server 3**. To keep the footprint small, you must use the **Alpine** Linux version of the image.

**Task Requirements:**
1.  Access **App Server 3**.
2.  Pull the `nginx` image with the `alpine` tag.
3.  Run a container named `nginx_3` using that image.
4.  Ensure the container remains in a **Running** state.

## 💻 Infrastructure Details
| Server | Role | Hostname | IP Address | User | Password |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **App Server 3** | Docker Host | `stapp03` | `172.16.238.12` | `banner` | `BigGr33n` |



[Image of Docker container lifecycle]


---

## 🛠️ Step-by-Step Implementation

### Step 1: Access the Server
SSH into App Server 3.

```bash
ssh banner@172.16.238.12
# Password: BigGr33n

# Switch to root (Required for docker commands in this lab)
sudo su -
# Password: BigGr33n
Step 2: Deploy the Container
We use the docker run command to pull the image, create the container, and start it all in one go.

Syntax: docker run -d --name [container_name] [image]:[tag]

Bash

docker run -d --name nginx_3 nginx:alpine
Command Breakdown:

docker run: The command to create and start a container.

-d: Detached Mode. Runs the container in the background so it doesn't lock up your terminal.

--name nginx_3: Assigns the specific name requested in the lab.

nginx:alpine: Specifies the image (nginx) and the specific version tag (alpine).

Step 3: Verify Status
We need to ensure the container didn't crash immediately after starting.

Bash

docker ps
Expected Output:

Plaintext

CONTAINER ID   IMAGE          COMMAND                  STATUS          NAMES
a1b2c3d4e5     nginx:alpine   "/docker-entrypoint.…"   Up 5 seconds    nginx_3
Status: Look for Up .... If it says Exited, the container crashed.

Names: Ensure it exactly matches nginx_3.

✅ Verification & Troubleshooting
1. Check Specifics
If docker ps shows the container is running, you are 99% done. Double-check the name spelling.

2. Common Errors
"Unable to find image...":

Cause: Docker doesn't have the image locally yet.

Fix: Wait a moment. Docker will automatically try to pull it from Docker Hub.

"Conflict. The container name 'nginx_3' is already in use":

Cause: You tried to run the command twice.

Fix: Remove the old broken container first: docker rm -f nginx_3, then run the command again.

"Permission Denied":

Cause: You forgot sudo su -.

Fix: Switch to root or use sudo docker run....

🧠 What We Learned
Image Tags: We learned that nginx is the repository, but adding :alpine tells Docker to fetch a specific, lightweight version (5MB vs 50MB).

Detached Mode: We learned that -d is essential for server processes; otherwise, the web server process would take over our SSH session.

Naming: Naming containers (--name) makes them easier to manage later (e.g., docker stop nginx_3 is easier than typing a random ID)..
