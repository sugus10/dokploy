# 🏗️ Dokploy Multi-Node Architecture Guide

## Master-Worker Node Architecture

Yes! Dokploy uses a **Master-Worker** architecture based on **Docker Swarm**. Here's how it works:

---

## 🎯 Architecture Overview

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        DOKPLOY CLUSTER ARCHITECTURE                          │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│    ┌─────────────────────────────────────────────────────────────────┐      │
│    │                    MASTER NODE (Manager)                         │      │
│    │                                                                  │      │
│    │   ┌──────────────┐  ┌──────────────┐  ┌──────────────┐         │      │
│    │   │   Dokploy    │  │  PostgreSQL  │  │    Redis     │         │      │
│    │   │  Dashboard   │  │  (Config DB) │  │   (Queue)    │         │      │
│    │   └──────────────┘  └──────────────┘  └──────────────┘         │      │
│    │                                                                  │      │
│    │   ┌──────────────────────────────────────────────────┐         │      │
│    │   │              Traefik (Load Balancer)              │         │      │
│    │   │         - SSL/TLS Termination                     │         │      │
│    │   │         - Traffic Routing                         │         │      │
│    │   └──────────────────────────────────────────────────┘         │      │
│    │                                                                  │      │
│    │   ┌──────────────────────────────────────────────────┐         │      │
│    │   │            Docker Swarm Manager                   │         │      │
│    │   │         - Orchestrates all nodes                  │         │      │
│    │   │         - Schedules containers                    │         │      │
│    │   └──────────────────────────────────────────────────┘         │      │
│    └─────────────────────────────────────────────────────────────────┘      │
│                                    │                                         │
│                                    │ SSH + Docker Swarm                      │
│                    ┌───────────────┼───────────────┐                        │
│                    │               │               │                         │
│                    ▼               ▼               ▼                         │
│    ┌──────────────────┐ ┌──────────────────┐ ┌──────────────────┐           │
│    │   WORKER NODE 1  │ │   WORKER NODE 2  │ │   WORKER NODE N  │           │
│    │                  │ │                  │ │                  │           │
│    │  ┌────────────┐  │ │  ┌────────────┐  │ │  ┌────────────┐  │           │
│    │  │ App A      │  │ │  │ App B      │  │ │  │ App C      │  │           │
│    │  │ Replica 1  │  │ │  │ Replica 1  │  │ │  │ Replica 1  │  │           │
│    │  └────────────┘  │ │  └────────────┘  │ │  └────────────┘  │           │
│    │  ┌────────────┐  │ │  ┌────────────┐  │ │  ┌────────────┐  │           │
│    │  │ Database   │  │ │  │ App A      │  │ │  │ App B      │  │           │
│    │  │ (MongoDB)  │  │ │  │ Replica 2  │  │ │  │ Replica 2  │  │           │
│    │  └────────────┘  │ │  └────────────┘  │ │  └────────────┘  │           │
│    │                  │ │                  │ │                  │           │
│    │  Docker Engine   │ │  Docker Engine   │ │  Docker Engine   │           │
│    └──────────────────┘ └──────────────────┘ └──────────────────┘           │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 📋 Node Types in Dokploy

### 1️⃣ Master Node (Manager)
- **Role**: Control plane + can also run applications
- **Runs**: Dokploy UI, PostgreSQL, Redis, Traefik
- **Manages**: All worker nodes via Docker Swarm
- **Requirements**: 4GB RAM, 2 CPU, 50GB SSD (recommended)

### 2️⃣ Deployment Workers
- **Role**: Run your containerized applications
- **Features**: 
  - Traefik for traffic routing
  - Handles deployments
  - Stores application data
- **Requirements**: 2GB RAM, 1 CPU, 30GB SSD (minimum)

### 3️⃣ Build Workers (Optional)
- **Role**: Dedicated build servers
- **Features**:
  - Clones repositories
  - Builds Docker images
  - Pushes to Docker registry
- **Use Case**: Separate heavy builds from production servers

---

## 🚀 Step-by-Step: Adding Worker Nodes

### Phase 1: Setup Master Node

```bash
# 1. SSH into your master server
ssh root@master-server-ip

# 2. Install Dokploy (this automatically initializes Docker Swarm)
curl -sSL https://dokploy.com/install.sh | sh

# 3. Access dashboard at http://master-server-ip:3000
# 4. Create admin account
```

### Phase 2: Generate SSH Keys in Dokploy

1. **Navigate to SSH Keys Settings**
   ```
   Dashboard → Settings → SSH Keys
   URL: /dashboard/settings/ssh-keys
   ```

2. **Create New SSH Key**
   - Click **"Add SSH Key"**
   - Choose **"Generate RSA SSH Key"**
   - Enter a name (e.g., "worker-nodes-key")
   - Download both public and private keys
   - Click **"Create"**

### Phase 3: Prepare Worker Server

```bash
# 1. SSH into your NEW worker server
ssh root@worker-server-ip

# 2. Update system
apt update && apt upgrade -y

# 3. Add the Dokploy public key to authorized_keys
nano ~/.ssh/authorized_keys
# Paste the PUBLIC KEY you downloaded from Dokploy

# 4. Ensure SSH config allows root login (if using root)
nano /etc/ssh/sshd_config
# Verify these settings:
#   PermitRootLogin yes
#   PubkeyAuthentication yes

# 5. Restart SSH service
systemctl restart sshd
```

### Phase 4: Add Worker Node in Dokploy

1. **Navigate to Servers**
   ```
   Dashboard → Servers (or Cluster)
   ```

2. **Click "Add Server" or "Add Node"**

3. **Fill in Server Details**:
   | Field      | Value                      |
   | ---------- | -------------------------- |
   | Name       | worker-node-1              |
   | IP Address | 203.0.113.10               |
   | Username   | root                       |
   | SSH Port   | 22                         |
   | SSH Key    | Select the key you created |

4. **Click "Create"**

### Phase 5: Setup & Verify Worker

1. **Test Connection**
   - Click on the server dropdown
   - Select **"Enter Terminal"**
   - Verify you can access the remote terminal

2. **Setup Server**
   - Click **"Setup Server"** button
   - Confirm the setup
   - Wait for Dokploy to install required software
   - Monitor deployment logs

3. **Verify in Cluster**
   ```bash
   # On master node, verify swarm nodes
   docker node ls
   ```

---

## 📊 Scaling Strategy

### When to Add Worker Nodes?

| Scenario                        | Action                 |
| ------------------------------- | ---------------------- |
| CPU consistently > 80%          | Add worker node        |
| Memory consistently > 85%       | Add worker node        |
| Need geographic distribution    | Add node in new region |
| High traffic on specific app    | Add dedicated worker   |
| Separate builds from production | Add build server       |

### Recommended Cluster Sizes

| Team Size   | Applications | Recommended Setup                     |
| ----------- | ------------ | ------------------------------------- |
| Solo/Small  | 1-5 apps     | 1 Master only                         |
| Small Team  | 5-15 apps    | 1 Master + 1-2 Workers                |
| Medium Team | 15-30 apps   | 1 Master + 3-5 Workers                |
| Large Team  | 30+ apps     | 1 Master + 5+ Workers + Build Servers |

---

## 🔧 Complete Setup Commands

### Master Node Setup
```bash
#!/bin/bash
# master-setup.sh

# Update system
apt update && apt upgrade -y
apt install curl -y

# Install Dokploy
curl -sSL https://dokploy.com/install.sh | sh

# Configure firewall
ufw allow 22/tcp
ufw allow 80/tcp
ufw allow 443/tcp
ufw allow 3000/tcp
ufw allow 2377/tcp    # Docker Swarm management
ufw allow 7946/tcp    # Container network discovery
ufw allow 7946/udp
ufw allow 4789/udp    # Overlay network traffic
ufw enable

echo "Master node setup complete!"
echo "Access dashboard at: http://$(curl -s ifconfig.me):3000"
```

### Worker Node Preparation
```bash
#!/bin/bash
# worker-prep.sh

# Update system
apt update && apt upgrade -y

# Create .ssh directory if not exists
mkdir -p ~/.ssh
chmod 700 ~/.ssh

# Add Dokploy public key (replace with your actual key)
echo "YOUR_PUBLIC_KEY_HERE" >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys

# Ensure SSH allows root login
sed -i 's/#PermitRootLogin.*/PermitRootLogin yes/' /etc/ssh/sshd_config
sed -i 's/#PubkeyAuthentication.*/PubkeyAuthentication yes/' /etc/ssh/sshd_config

# Restart SSH
systemctl restart sshd

# Configure firewall
ufw allow 22/tcp
ufw allow 80/tcp
ufw allow 443/tcp
ufw allow 2377/tcp
ufw allow 7946/tcp
ufw allow 7946/udp
ufw allow 4789/udp
ufw enable

echo "Worker node preparation complete!"
```

---

## 🌐 Network Ports Required

### Between Master and Workers

| Port | Protocol | Purpose                     |
| ---- | -------- | --------------------------- |
| 22   | TCP      | SSH access                  |
| 2377 | TCP      | Docker Swarm management     |
| 7946 | TCP/UDP  | Container network discovery |
| 4789 | UDP      | Overlay network traffic     |

### Public Access (On Master/Workers with Traefik)

| Port | Protocol | Purpose                         |
| ---- | -------- | ------------------------------- |
| 80   | TCP      | HTTP traffic                    |
| 443  | TCP      | HTTPS traffic                   |
| 3000 | TCP      | Dokploy dashboard (Master only) |

---

## 📈 Monitoring Your Cluster

### From Dokploy Dashboard
- View all nodes: **Dashboard → Servers**
- Monitor resources per node: **Click on server → Monitoring**
- View logs: **Click on server → Logs**

### From Command Line (Master Node)
```bash
# List all swarm nodes
docker node ls

# Inspect specific node
docker node inspect worker-node-1

# View services across cluster
docker service ls

# View where containers are running
docker service ps <service-name>
```

---

## 🔄 Adding More Workers (Quick Reference)

Once you have the SSH key set up, adding new workers is simple:

1. **Provision new VPS** (any provider: Hetzner, DO, Linode, etc.)
2. **Add Dokploy public key** to `~/.ssh/authorized_keys`
3. **Open required ports** (22, 2377, 7946, 4789)
4. **In Dokploy Dashboard**: Servers → Add Server → Enter details → Setup Server

🎉 **Done!** Your new worker is ready to receive deployments.

---

## 💡 Best Practices

1. **Master Node**: Keep it for management, light workloads
2. **Build Servers**: Use for CI/CD heavy builds
3. **Worker Nodes**: Run production applications
4. **Geographic Distribution**: Place workers near your users
5. **Backup Master**: Consider master node backup regularly
6. **Monitor Resources**: Set up alerts before scaling

---

## 🆘 Troubleshooting

### Worker Not Connecting?
```bash
# Check SSH connectivity from master
ssh -i /path/to/private/key root@worker-ip

# Check Docker Swarm status on worker
docker info | grep Swarm
```

### Node Shows as "Down"?
```bash
# On master, check node status
docker node ls

# If node is unreachable, remove and re-add
docker node rm worker-node-1
```

### Firewall Blocking?
```bash
# Verify ports are open
ufw status
netstat -tulpn | grep -E "(2377|7946|4789)"
```
