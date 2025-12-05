# 📂 Day 37: Copy File to Docker Container

> **⚠️ Dynamic Environment Warning**
> Please note that the specific details in this guide (IP addresses, Usernames, Passwords, Directory Names, and Port Numbers) are generated dynamically by the lab environment.
> * **Always replace** `172.16.238.10` with your current App Server 1 IP.
> * **Always replace** `ubuntu_latest` with the specific container name requested.

## 📋 Scenario
The **Nautilus** DevOps team needs to securely transfer confidential data into an isolated environment.
There is a container named `ubuntu_latest` running on **App Server 1**. Your task is to copy an encrypted file from the **Docker Host** (the server itself) into the file system of that **running container**.

**Task Requirements:**
1.  Access **App Server 1**.
2.  Locate the source file: `/tmp/nautilus.txt.gpg`.
3.  Copy this file into the `ubuntu_latest` container at the path `/home/`.
4.  **Constraint:** Do not modify the file content.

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
Step 2: Verify Source and Destination
Before running commands, it's good practice to ensure the environment matches the requirements.

1. Check the Source File:

Bash

ls -l /tmp/nautilus.txt.gpg
(Ensure the file actually exists).

2. Check the Container:

Bash

docker ps
(Verify a container named ubuntu_latest is listed and status is Up).

Step 3: Copy the File
We use the docker cp command. This works exactly like the standard Linux cp or scp, but it knows how to reach inside containers.

Syntax: docker cp [Host_Path] [Container_Name]:[Container_Path]

Bash

docker cp /tmp/nautilus.txt.gpg ubuntu_latest:/home/
/tmp/nautilus.txt.gpg: Where the file is NOW (on the host).

ubuntu_latest:/home/: Where we want it to GO (inside the container).

✅ Verification & Troubleshooting
1. Verify the File is Inside
You can list files inside a container without entering it by using docker exec.

Bash

docker exec ubuntu_latest ls -l /home/
Expected Output: You should see nautilus.txt.gpg listed in the output.

2. Common Errors
"No such container":

Cause: Typo in ubuntu_latest.

Fix: Run docker ps to copy the exact name.

"No such file or directory":

Cause: The source file /tmp/nautilus.txt.gpg doesn't exist on the host.

Fix: Double-check the instructions; sometimes the file is in /home/tony instead of /tmp.

"Path not found":

Cause: The destination directory /home/ doesn't exist inside the container.

Fix: Ubuntu containers have /home by default. If using a custom image, you might need to use /tmp or /root.

🧠 What We Learned
docker cp: The bridge between the Host OS and the Container OS. It works both ways (Host -> Container AND Container -> Host).

Ephemerality: We learned that while we can copy files into a container, if that container is deleted and recreated, this file will disappear. (For permanent data, we would use Volumes, which we will likely cover in future labs).

Non-Interactive Management: We performed an operation inside the container without attaching a shell (docker exec or ssh), keeping the workflow clean..
