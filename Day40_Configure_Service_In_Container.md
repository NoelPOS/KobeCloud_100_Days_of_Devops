# 🛠️ Day 40: Configure Service Inside a Container

> **⚠️ Dynamic Environment Warning**
> Please note that the specific details in this guide (IP addresses, Usernames, Passwords, Directory Names, and Port Numbers) are generated dynamically by the lab environment.
> * **Always replace** `172.16.238.10` with your current App Server 1 IP.
> * **Always replace** `kkloud` with the specific container name requested.

## 📋 Scenario
A **Nautilus** DevOps engineer is on leave, and you need to finish configuring a specific container named `kkloud` running on **App Server 1**.
The container is running, but it is missing the web server software and requires a custom port configuration.

**Task Requirements:**
1.  Access **App Server 1**.
2.  Log into the running container `kkloud`.
3.  Update repositories and install **Apache2** using `apt`.
4.  Configure Apache to listen on **Port 3000** (Modify `ports.conf`).
5.  Start the Apache service inside the container.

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
Step 2: Enter the Container (Interactive Mode)
To install software inside a container, we need a shell session inside it. We use docker exec with the -it flags (Interactive TTY).

Bash

docker exec -it kkloud bash
Note: Your prompt should change (e.g., root@12a34b56c78:/#). You are now "inside" the container.

Step 3: Install Apache2
Since this is likely a Debian/Ubuntu container (implied by the apt requirement), we must update the package lists first. If you skip the update, the install will fail.

Bash

# 1. Update Repositories
apt-get update

# 2. Install Apache
apt-get install apache2 -y
Step 4: Configure the Custom Port
Apache on Debian/Ubuntu defines its listening ports in /etc/apache2/ports.conf. We need to change 80 to 3000.

Option A: Using sed (Recommended) Since containers often lack text editors like vim or nano, using sed is faster.

Bash

sed -i 's/Listen 80/Listen 3000/g' /etc/apache2/ports.conf
Option B: Using vim (If installed) If you prefer editing manually, you might need to install an editor first:

Bash

apt-get install vim -y
vi /etc/apache2/ports.conf
# Change "Listen 80" to "Listen 3000" -> Save and Exit
Step 5: Start the Service
Containers usually do not have systemd (systemctl). We must use the older service command.

Bash

service apache2 start
Verify Status:

Bash

service apache2 status
Output: [ + ] apache2 is running

Step 6: Exit the Container
Crucial: Do not type exit immediately if it stops the container (though inside exec it usually just disconnects).

Press Ctrl + P, then Ctrl + Q to detach safely, OR just type:

Bash

exit
(This returns you to the Host OS prompt [root@stapp01 ~]#).

✅ Verification & Troubleshooting
1. Verify Port Listening
From the Host Machine (stapp01), you can check if the process inside the container is running.

Bash

docker exec kkloud ps aux | grep apache
Success: You should see multiple apache2 processes running.

2. Common Errors
"Unable to locate package apache2":

Cause: You skipped apt-get update.

Fix: Run the update command and try installing again.

"System has not been booted with systemd":

Cause: You tried systemctl start apache2.

Fix: Use service apache2 start instead.

Container Stopped:

Cause: If the container was designed to exit when the shell closes.

Fix: Ensure the container was started properly (the lab usually handles this). If you need to restart it: docker start kkloud.

🧠 What We Learned
Mutable Containers: We learned that containers act like mini-VMs. We can log in, install tools, and change configs on the fly.

docker exec: The primary tool for debugging running containers.

Process Managers: We learned that containers often lack full init systems (Systemd), forcing us to use legacy commands like service or run binaries directly.

Debian/Ubuntu Configs: We learned that Apache configs differ by OS. On CentOS (yum), it's httpd.conf. On Ubuntu (apt), it's ports.conf.
