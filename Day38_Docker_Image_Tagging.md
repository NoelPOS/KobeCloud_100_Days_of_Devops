# 🏷️ Day 38: Manage Docker Image Tags

> **⚠️ Dynamic Environment Warning**
> Please note that the specific details in this guide (IP addresses, Usernames, Passwords, Directory Names, and Port Numbers) are generated dynamically by the lab environment.
> * **Always replace** `172.16.238.10` with your current App Server 1 IP.
> * **Always replace** `busybox:musl` with the specific source image requested.
> * **Always replace** `busybox:blog` with the specific target tag requested.

## 📋 Scenario
The **Nautilus** development team is setting up a testing environment. They need specific versions of container images available locally on the server.
Your task is to download a specific image variant and create a custom **Tag** (alias) for it so the developers can reference it easily as `blog`.

**Task Requirements:**
1.  Access **App Server 1**.
2.  **Pull** the image `busybox` with the tag `musl`.
3.  **Re-tag** this image to create a new alias: `busybox:blog`.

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
Step 2: Pull the Source Image
First, we need to download the base image from Docker Hub.

Syntax: docker pull [image_name]:[tag]

Bash

docker pull busybox:musl
Note: musl is a specific variant of BusyBox (using the musl libc library).

Step 3: Create the New Tag
We are not creating a copy of the image data. We are simply adding a new "nametag" that points to the same Image ID.

Syntax: docker tag [source_image]:[source_tag] [target_image]:[target_tag]

Bash

docker tag busybox:musl busybox:blog
✅ Verification & Troubleshooting
1. Check Image List
List all images on the system to verify both tags exist.

Bash

docker images
Expected Output: You should see two lines. Notice that the IMAGE ID is identical for both. This proves they are the same actual file.

Plaintext

REPOSITORY   TAG       IMAGE ID       CREATED       SIZE
busybox      blog      beae173ccac6   2 weeks ago   1.24MB
busybox      musl      beae173ccac6   2 weeks ago   1.24MB
2. Common Errors
"No such image":

Cause: You tried to run the tag command before running the pull command. Docker cannot tag an image it doesn't have yet.

Fix: Run docker pull busybox:musl first.

Typo in Tag:

Cause: Created busybox:blogs instead of busybox:blog.

Fix: You can delete the wrong tag with docker rmi busybox:blogs and run the tag command again.

🧠 What We Learned
Tagging Logic: We learned that a Docker Tag is just an alias. busybox:musl and busybox:blog are just two different pointers to the exact same hash (Image ID).

Image Variants: We learned that images often come in flavors (alpine, musl, latest). Specifying the correct tag ensures your application runs in a consistent environment.

Local vs. Remote: docker tag is a local operation. It creates the alias on your server, but it does not automatically push that new tag to Docker Hub.
