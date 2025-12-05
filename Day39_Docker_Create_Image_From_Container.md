# 📸 Day 39: Create a Docker Image from a Container

> **⚠️ Dynamic Environment Warning**
> Please note that the specific details in this guide (IP addresses, Usernames, Passwords, Directory Names, and Port Numbers) are generated dynamically by the lab environment.
> * **Always replace** `172.16.238.12` with your current App Server 3 IP.
> * **Always replace** `ubuntu_latest` with the specific source container name.
> * **Always replace** `apps:xfusion` with the specific target image name requested.

## 📋 Scenario
A **Nautilus** developer has made manual changes inside a running container (`ubuntu_latest`) and wants to save those changes.
Containers are **ephemeral**—if you delete the container, the changes are lost. To back up this work, you need to snapshot the container's current state into a new **Docker Image**.

**Task Requirements:**
1.  Access **App Server 3**.
2.  Identify the running container named `ubuntu_latest`.
3.  Create a new image named `apps` with the tag `xfusion` derived from that container.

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
Step 2: Verify the Source Container
Before snapping the image, ensure the container is actually running and you have the correct name.

Bash

docker ps
Check: Look for ubuntu_latest in the NAMES column.

Step 3: Create the Image (Commit)
The docker commit command takes a "snapshot" of the container's file system and saves it as a new image.

Syntax: docker commit [container_name] [new_image_name]:[new_tag]

Bash

docker commit ubuntu_latest apps:xfusion
ubuntu_latest: The active container (Source).

apps:xfusion: The repository and tag to create (Destination).

✅ Verification & Troubleshooting
1. Check the Image List
Verify that your new image exists in the local library.

Bash

docker images
Expected Output: You should see the new entry at the top of the list.

Plaintext

REPOSITORY   TAG       IMAGE ID       CREATED          SIZE
apps         xfusion   a1b2c3d4e5f6   10 seconds ago   72.8MB
ubuntu       latest    ...            ...              ...
2. Common Errors
"No such container":

Cause: Typo in the container name.

Fix: Copy the name exactly from the docker ps output.

"Repository name must be lowercase":

Cause: You tried to name the image Apps:xfusion.

Fix: Docker repositories must be lowercase (apps).

Container Pausing:

Note: By default, docker commit pauses the container for a split second to ensure data consistency. This is normal.

🧠 What We Learned
Container Persistence: We learned that while containers are temporary, we can save their state permanently by converting them into images.

docker commit: This command is the manual way to build images. (In modern DevOps, we prefer using a Dockerfile for automation, but commit is useful for quick debugging or backups).

Image Layers: The new image apps:xfusion consists of the base Ubuntu layer PLUS a new layer containing the developer's specific changes.
