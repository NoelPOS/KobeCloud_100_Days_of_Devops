# 🌐 Day 42: Create Docker Network (MacVLAN)

> **⚠️ Dynamic Environment Warning**
> Please note that the specific details in this guide (IP addresses, Usernames, Passwords, Directory Names, and Port Numbers) are generated dynamically by the lab environment.
> * **Always replace** `172.16.238.10` with your current App Server 1 IP.
> * **Always replace** `official` with the network name requested.
> * **Always replace** `192.168.30.0/24` with the specific subnet requested.

## 📋 Scenario

The **Nautilus** team needs a network configuration where containers are directly connected to the physical network rather than being hidden behind the host's NAT. You are tasked with creating a **MacVLAN** network.

**Task Requirements:**
1. Access **App Server 1**.
2. Create a Docker network named `official`.
3. **Driver:** Use `macvlan`.
4. **Subnet:** `192.168.30.0/24`.
5. **IP Range:** `192.168.30.0/24`.
6. **Parent Interface:** (Critical) You must attach this network to the active physical interface (usually `eth0` or `eth1`).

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

### Step 2: Identify the Parent Interface

MacVLAN networks must piggyback on an existing physical network interface. We need to find the name of the main network card.

```bash
ip addr
```

**Look for:** The interface that has the IP `172.16.238.10`.

**Common Names:** `eth0` or `eth1`. Let's assume it is `eth0` for this guide (but verify it!).

### Step 3: Create the Network

We use the `docker network create` command with specific flags for the subnet and driver.

**Syntax:**

```bash
docker network create -d macvlan \
  --subnet=[Subnet_CIDR] \
  --ip-range=[Range_CIDR] \
  -o parent=[Parent_Interface] \
  [Network_Name]
```

**Command for this Lab:**

```bash
docker network create -d macvlan \
  --subnet=192.168.30.0/24 \
  --ip-range=192.168.30.0/24 \
  -o parent=eth0 \
  official
```

| Flag | Purpose |
| :--- | :--- |
| `-d macvlan` | Sets the driver type |
| `--subnet` | Defines the network's IP range |
| `--ip-range` | Specifies which IPs can be assigned to containers |
| `-o parent=eth0` | Binds the network to the host's `eth0` interface |
| `official` | The name of the network |

---

## ✅ Verification & Troubleshooting

### 1. Verify Network Creation

List the networks and inspect the specific one you created.

```bash
docker network ls
```

> You should see `official` with driver `macvlan`.

```bash
docker network inspect official
```

> Check the `"Subnet"` and `"IPRange"` fields in the output.

### 2. Common Errors

| Error | Cause | Fix |
| :--- | :--- | :--- |
| `"parent interface ... does not exist"` | You assumed the interface was `eth0` but it might be `eth1` | Run `ip addr`, check the correct name, delete the failed network (if created), and retry with the correct parent |
| `"Pool overlaps with other one"` | You already created a network with this subnet | `docker network rm official` and try again |

---

## 🧠 What We Learned

### MacVLAN vs. Bridge

| Network Type | How It Works | Container IP Example |
| :--- | :--- | :--- |
| **Bridge (Default)** | Containers get a private internal IP and talk to the world via NAT through the host | `172.17.x.x` |
| **MacVLAN** | Containers get a "real" IP on the physical network and have their own MAC address. They appear as separate physical servers to the router | `192.168.x.x` |

### Parent Interface

MacVLAN is a sub-interface. It needs a physical "parent" cable to send data out. Think of it as creating virtual network cards that share the same physical cable.

### Use Cases

MacVLAN is used when:
- Legacy applications require a direct connection to the physical network
- Applications need to handle their own DHCP requests
- You need containers to be accessible as if they were physical machines on the LAN
- Network monitoring tools need to see real MAC addresses
