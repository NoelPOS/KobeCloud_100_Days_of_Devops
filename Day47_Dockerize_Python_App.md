# 🐍 Day 47: Dockerize a Python Application

> **⚠️ Dynamic Environment Warning**
> Please note that the specific details in this guide (IP addresses, Usernames, Passwords, Directory Names, and Port Numbers) are generated dynamically by the lab environment.
> * **Always replace** `172.16.238.10` with your current App Server 1 IP.
> * **Always replace** `8095` with the specific host port requested.
> * **Always replace** `nautilus/python-app` with the specific image name requested.

## 📋 Scenario

The **Nautilus** development team has a Python web application that is currently just a collection of scripts. To streamline deployment, they want this app packaged into a Docker container.
The source code and a dependency list (`requirements.txt`) are already present on the server. Your task is to write a `Dockerfile` to install these dependencies and run the app.

**Task Requirements:**
1. Access **App Server 1**.
2. Navigate to `/python_app`.
3. **Create Dockerfile:**
   - Base Image: Any `python` image
   - Install: Dependencies from `/python_app/src/requirements.txt`
   - Expose: Port `3000`
   - Command: Run `server.py`
4. **Build:** Create an image named `nautilus/python-app`.
5. **Run:** Launch a container named `pythonapp_nautilus` mapping Host Port **8095** → Container Port **3000**.

## 💻 Infrastructure Details

| Server | Role | Hostname | IP Address | User | Password |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **App Server 1** | Docker Host | `stapp01` | `172.16.238.10` | `tony` | `Ir0nM@n` |

---

## 🛠️ Step-by-Step Implementation

### Step 1: Access the Server

```bash
ssh tony@172.16.238.10
# Password: Ir0nM@n

sudo su -
# Password: Ir0nM@n
```

### Step 2: Inspect the Application

```bash
cd /python_app
ls -R
```

**Expected Structure:**
```
/python_app/
├── Dockerfile        # You will create this
└── src/
    ├── server.py
    └── requirements.txt
```

### Step 3: Create the Dockerfile

```bash
vi Dockerfile
```

```dockerfile
# 1. Base Image
FROM python:3.9-slim

# 2. Set Working Directory inside container
WORKDIR /app

# 3. Copy Source Code
COPY src/ /app/

# 4. Install Dependencies
RUN pip install --no-cache-dir -r requirements.txt

# 5. Expose the internal port
EXPOSE 3000

# 6. Start the Application
CMD ["python", "server.py"]
```

**Save and Exit:** (`Esc`, `:wq`, `Enter`)

### Step 4: Build the Image

```bash
docker build -t nautilus/python-app .
```

> Don't forget the `.` at the end (means "current directory").

### Step 5: Run the Container

```bash
docker run -d -p 8095:3000 --name pythonapp_nautilus nautilus/python-app
```

---

## ✅ Verification

```bash
curl http://localhost:8095/
```

**Success:** You should see "Hello World" or "Welcome to Nautilus".

---

## 🔧 Common Errors

| Error | Cause | Fix |
| :--- | :--- | :--- |
| `COPY failed: requirements.txt not found` | Wrong path in COPY instruction | Check file location; if in `src/`, use `COPY src/ /app/` |
| `Connection Refused` | Ports mapped backward | Verify it's `-p 8095:3000` not `-p 3000:8095` |

---

## 🧠 What We Learned

### Standard Dockerfile Pattern for Apps

```dockerfile
FROM language:version     # Base image with runtime
WORKDIR /app              # Set working directory
COPY source/ /app/        # Copy application code
RUN install dependencies  # Install packages
EXPOSE port               # Document the port
CMD ["run", "app"]        # Start command
```

### WORKDIR

Sets the default directory for all subsequent commands (`RUN`, `CMD`, `COPY`). Cleaner than doing `cd /app` repeatedly.

### Port Translation

| Layer | Port | Who Defines It |
| :--- | :--- | :--- |
| Application | `3000` | Python code (`server.py`) |
| Container | `EXPOSE 3000` | Dockerfile (documentation) |
| Host | `8095` | Docker run command (`-p 8095:3000`) |

This decouples the code from the deployment environment.
