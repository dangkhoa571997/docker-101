# 🌐 Docker Swarm Multi-VPS - Production Cluster Setup

> Version: Docker 24.x | Updated: 2026-04-17

---

## 1. Architecture Overview

```
Internet
    │
    ▼
┌───────────────────────────────────────────────────────────┐
│                      VPS 1 (Manager)                       │
│  IP: 45.76.100.10                                          │
│  ┌────────────────┐  ┌──────────────────────────────────┐  │
│  │  Manager Node  │  │  Services (traefik, monitoring)   │  │
│  │  Port 2377     │  └──────────────────────────────────┘  │
│  │  Port 7946     │                                         │
│  │  Port 4789/udp │                                         │
│  └────────────────┘                                         │
└───────────────────────────────────────────────────────────┘
            │
            │ Encrypted overlay network (VXLAN)
            │
┌───────────────────────────────────────────────────────────┐
│                      VPS 2 (Worker)                        │
│  IP: 45.76.100.20                                          │
│  ┌────────────────┐  ┌──────────────────────────────────┐  │
│  │  Worker Node   │  │  Services (api, web, workers...)  │  │
│  └────────────────┘  └──────────────────────────────────┘  │
└───────────────────────────────────────────────────────────┘
```

---

## 2. Required Firewall Ports

| Port | Protocol | Purpose |
|------|----------|---------|
| `2377` | TCP | Swarm cluster management |
| `7946` | TCP + UDP | Container network discovery |
| `4789` | UDP | Overlay network traffic (VXLAN) |
| `22` | TCP | SSH access |
| `80` | TCP | HTTP |
| `443` | TCP | HTTPS |

---

## 3. Step 1: Prepare Both VPS Servers

### Run on BOTH VPS servers:

```bash
# ── 1. Install Docker Engine ──────────────────────────
curl -fsSL https://get.docker.com | sh

sudo usermod -aG docker $USER
sudo systemctl enable docker
sudo systemctl start docker
docker --version

# ── 2. Configure UFW Firewall (Ubuntu) ───────────────
sudo ufw allow 22/tcp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw allow 2377/tcp
sudo ufw allow 7946/tcp
sudo ufw allow 7946/udp
sudo ufw allow 4789/udp
sudo ufw enable
sudo ufw status

# ── For firewalld (CentOS/RHEL) ───────────────────────
sudo firewall-cmd --permanent --add-port=2377/tcp
sudo firewall-cmd --permanent --add-port=7946/tcp
sudo firewall-cmd --permanent --add-port=7946/udp
sudo firewall-cmd --permanent --add-port=4789/udp
sudo firewall-cmd --reload

# ── 3. Configure timezone ─────────────────────────────
sudo timedatectl set-timezone Asia/Ho_Chi_Minh

# ── 4. Kernel network settings ────────────────────────
cat >> /etc/sysctl.conf << EOF
net.ipv4.ip_forward = 1
net.bridge.bridge-nf-call-iptables = 1
net.bridge.bridge-nf-call-ip6tables = 1
EOF
sudo sysctl -p
```

---

## 4. Step 2: Initialize Swarm on VPS 1 (Manager)

```bash
# ── On VPS 1 ──────────────────────────────────────────

# Get the public IP of VPS 1
curl ifconfig.me
# Use private IP if both VPS are on the same internal network
# Use public IP if they are in different datacenters

# Initialize swarm
docker swarm init --advertise-addr 45.76.100.10

# Output:
# Swarm initialized: current node (abc123) is now a manager.
# To add a worker:
#   docker swarm join \
#     --token SWMTKN-1-3pu6hszjas19xyp7gdgk1h... \
#     45.76.100.10:2377

# Get join token for workers
docker swarm join-token worker
# → Copy this command for use on VPS 2

# Label the manager node
docker node update \
  --label-add role=manager \
  --label-add region=primary \
  $(docker node ls -q --filter role=manager)
```

---

## 5. Step 3: Join VPS 2 as Worker

```bash
# ── On VPS 2 ──────────────────────────────────────────

# Run the join command from VPS 1 output
docker swarm join \
  --token SWMTKN-1-3pu6hszjas19xyp7gdgk1h... \
  45.76.100.10:2377

# Output: This node joined a swarm as a worker.
```

```bash
# ── Back on VPS 1: verify cluster ─────────────────────
docker node ls

# Output:
# ID          HOSTNAME    STATUS    AVAILABILITY  MANAGER STATUS
# abc123 *    vps1        Ready     Active        Leader
# xyz456      vps2        Ready     Active

# Label the worker node
docker node update \
  --label-add role=worker \
  --label-add region=secondary \
  xyz456

docker node inspect vps2 --pretty
```

---

## 6. Step 4: Create Overlay Networks

```bash
# ── On VPS 1 (Manager) ──────────────────────────────

# Application network (public-facing services)
docker network create \
  --driver overlay \
  --attachable \
  --opt encrypted \
  --subnet 10.0.10.0/24 \
  app-network

# Database network (internal only)
docker network create \
  --driver overlay \
  --opt encrypted \
  --subnet 10.0.20.0/24 \
  db-network

# Verify
docker network ls --filter driver=overlay
```

---

## 7. Step 5: Deploy Production Stack

### Stack file

```yaml
# docker-stack.yml
services:
  # ── Traefik (runs on Manager) ─────────────────────
  traefik:
    image: traefik:v3.0
    command:
      - "--api.dashboard=true"
      - "--providers.docker=true"
      - "--providers.docker.swarmMode=true"
      - "--providers.docker.exposedbydefault=false"
      - "--providers.docker.network=app-network"
      - "--entrypoints.web.address=:80"
      - "--entrypoints.websecure.address=:443"
      - "--certificatesresolvers.letsencrypt.acme.email=admin@example.com"
      - "--certificatesresolvers.letsencrypt.acme.storage=/certificates/acme.json"
      - "--certificatesresolvers.letsencrypt.acme.tlschallenge=true"
    ports:
      - target: 80
        published: 80
        mode: host
      - target: 443
        published: 443
        mode: host
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - traefik-certs:/certificates
    networks:
      - app-network
    deploy:
      mode: global
      placement:
        constraints:
          - node.role == manager
      labels:
        - "traefik.enable=true"
        - "traefik.http.routers.traefik.rule=Host(`traefik.example.com`)"
        - "traefik.http.routers.traefik.service=api@internal"

  # ── Web Application (runs on Worker) ─────────────
  web:
    image: registry.example.com/my-web:latest
    networks:
      - app-network
    deploy:
      replicas: 2
      placement:
        constraints:
          - node.role == worker
      update_config:
        parallelism: 1
        delay: 10s
        failure_action: rollback
        order: start-first
      restart_policy:
        condition: on-failure
        max_attempts: 3
      resources:
        limits:
          memory: 256M
        reservations:
          memory: 128M
      labels:
        - "traefik.enable=true"
        - "traefik.http.routers.web.rule=Host(`example.com`)"
        - "traefik.http.routers.web.entrypoints=websecure"
        - "traefik.http.routers.web.tls.certresolver=letsencrypt"
        - "traefik.http.services.web.loadbalancer.server.port=3000"
        - "traefik.http.services.web.loadbalancer.healthcheck.path=/health"

  # ── API Service ────────────────────────────────────
  api:
    image: registry.example.com/my-api:latest
    environment:
      DATABASE_URL: postgresql://app:${DB_PASS}@postgres:5432/appdb
    networks:
      - app-network
      - db-network
    secrets:
      - db-password
    deploy:
      replicas: 2
      placement:
        constraints:
          - node.role == worker
      labels:
        - "traefik.enable=true"
        - "traefik.http.routers.api.rule=Host(`api.example.com`)"
        - "traefik.http.routers.api.entrypoints=websecure"
        - "traefik.http.routers.api.tls.certresolver=letsencrypt"
        - "traefik.http.services.api.loadbalancer.server.port=4000"

  # ── PostgreSQL (Manager, single instance) ─────────
  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: appdb
      POSTGRES_USER: app
      POSTGRES_PASSWORD_FILE: /run/secrets/db-password
    volumes:
      - postgres-data:/var/lib/postgresql/data
    networks:
      - db-network
    secrets:
      - db-password
    deploy:
      replicas: 1
      placement:
        constraints:
          - node.role == manager

  # ── Redis ──────────────────────────────────────────
  redis:
    image: redis:7-alpine
    command: redis-server --requirepass ${REDIS_PASS} --appendonly yes
    volumes:
      - redis-data:/data
    networks:
      - db-network
    deploy:
      replicas: 1
      placement:
        constraints:
          - node.role == manager

  # ── Portainer (Swarm UI) ───────────────────────────
  portainer:
    image: portainer/portainer-ce:latest
    command: -H unix:///var/run/docker.sock
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - portainer-data:/data
    networks:
      - app-network
    deploy:
      replicas: 1
      placement:
        constraints:
          - node.role == manager
      labels:
        - "traefik.enable=true"
        - "traefik.http.routers.portainer.rule=Host(`portainer.example.com`)"
        - "traefik.http.services.portainer.loadbalancer.server.port=9000"

volumes:
  postgres-data:
  redis-data:
  traefik-certs:
  portainer-data:

networks:
  app-network:
    external: true
  db-network:
    external: true

secrets:
  db-password:
    external: true
```

```bash
# Create secret before deploying
echo "super_secure_password_123" | docker secret create db-password -

# Deploy the stack
docker stack deploy \
  -c docker-stack.yml \
  --with-registry-auth \
  my-production

# Verify
docker stack ls
docker stack services my-production
docker stack ps my-production

# Check specific service
docker service ps my-production_web
docker service logs -f my-production_api
```

---

## 8. Rolling Updates & Rollbacks

```bash
# Zero-downtime update
docker service update \
  --image registry.example.com/my-web:v2.0 \
  --update-parallelism 1 \
  --update-delay 10s \
  --update-failure-action rollback \
  my-production_web

# Monitor update progress
watch docker service ps my-production_web

# Rollback if issues
docker service rollback my-production_web

# Force update (recreate containers)
docker service update --force my-production_web
```

---

## 9. Node Maintenance

```bash
# Drain node for maintenance (migrate all tasks)
docker node update --availability drain vps2

# Do maintenance on vps2...

# Bring node back
docker node update --availability active vps2

# Remove node from cluster (must leave first)
docker node rm vps2
```

---

## 10. Monitoring & Troubleshooting

```bash
# Overview
docker node ls
docker service ls
docker stack ps my-stack

# Find failed tasks
docker service ps my-service \
  --filter "desired-state=failed" --no-trunc

# View error messages
docker service ps my-service --no-trunc | grep -i error

# Follow logs
docker service logs -f my-service
docker service logs --since 30m my-service

# Debug network connectivity
docker exec -it $(docker ps -q -f name=my-service) sh
# Inside container:
ping db
curl http://api:4000/health
nslookup postgres
```

---

*Next: [../k8s/06-kubernetes.en.md](../k8s/06-kubernetes.en.md)*
