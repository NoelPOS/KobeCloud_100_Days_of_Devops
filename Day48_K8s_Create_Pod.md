# ☸️ Day 48: Create a Kubernetes Pod

> **⚠️ Dynamic Environment Warning**
> Please note that the specific details in this guide (IP addresses, Usernames, Passwords, Directory Names, and Port Numbers) are generated dynamically by the lab environment.
> * **Always replace** `pod-httpd` with the specific pod name requested.
> * **Always replace** `httpd_app` with the specific label requested.

## 📋 Scenario

The **Nautilus** DevOps team is migrating workloads to Kubernetes. The most basic unit of deployment in Kubernetes is a **Pod**.
Your task is to define and launch a single Pod running the Apache Web Server (`httpd`), ensuring it has specific metadata (labels) and container settings.

**Task Requirements:**
1. Access the **Jump Host**.
2. Create a Pod named `pod-httpd`.
3. **Image:** `httpd:latest`.
4. **Label:** `app` set to `httpd_app`.
5. **Container Name:** `httpd-container`.

## 💻 Infrastructure Details

| Server | Role | Hostname | IP Address | User | Password |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Jump Host** | Kubernetes Client | `jump_host` | `172.16.238.2` | `thor` | `mjolnir123` |

---

## 🛠️ Step-by-Step Implementation

### Step 1: Access the Jump Host

> **Critical:** Perform these steps as user `thor`. Do NOT switch to root — `kubectl` config is only available for `thor`.

```bash
ssh thor@jump_host
# Password: mjolnir123
```

### Step 2: Define the Pod (YAML)

```bash
vi pod.yaml
```

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: pod-httpd          # Pod Name
  labels:
    app: httpd_app         # Label
spec:
  containers:
  - name: httpd-container  # Container Name
    image: httpd:latest    # Image
```

**Save and Exit:** (`Esc`, `:wq`, `Enter`)

### Step 3: Apply the Configuration

```bash
kubectl apply -f pod.yaml
```

**Expected Output:** `pod/pod-httpd created`

---

## ✅ Verification

### Check Pod Status

```bash
kubectl get pods
```

**Success:** Pod status shows `Running`.

### Verify Details

```bash
kubectl describe pod pod-httpd
```

**Look for:**
- `Labels: app=httpd_app`
- `Container ID: ... httpd-container ...`

---

## 🔧 Common Errors

| Error | Cause | Fix |
| :--- | :--- | :--- |
| `server could not find the requested resource` | Ran `kubectl` as root | Log out and log back in as `thor` |
| `ImagePullBackOff` | Typo in image name | Fix `pod.yaml` and run `kubectl apply -f pod.yaml` again |

---

## 🧠 What We Learned

### Pod YAML Structure

```yaml
apiVersion: v1        # API version for this resource type
kind: Pod             # What we're creating
metadata:             # "About" the pod
  name: pod-httpd     #   - Pod's name
  labels:             #   - Key-value tags for organization
    app: httpd_app
spec:                 # "What's inside" the pod
  containers:         #   - List of containers
  - name: httpd-container
    image: httpd:latest
```

### User Context Matters

`kubectl` uses `~/.kube/config` for cluster access. Running as `root` fails because the config doesn't exist in `/root/.kube/`.

### Declarative vs Imperative

| Approach | Command |
| :--- | :--- |
| **Imperative** | `kubectl run pod-httpd --image=httpd:latest` |
| **Declarative** | `kubectl apply -f pod.yaml` |

Declarative (YAML files) is preferred — version-controllable and reproducible.
