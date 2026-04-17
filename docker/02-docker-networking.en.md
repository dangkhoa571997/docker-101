# 🐳 Docker Networking - Complete Reference Guide

> Version: Docker 24.x | Updated: 2026-04-17

---

## 1. Overview

Docker networking enables containers to communicate with each other and the outside world.

---

## 2. Network Drivers

| Driver | Description | Use Case |
|--------|-------------|----------|
| `bridge` | Default, internal virtual network | Containers on single host |
| `host` | Uses host network stack directly | Maximum performance |
| `overlay` | Spans multiple Docker hosts | Docker Swarm |
| `macvlan` | Container gets own MAC address | Legacy applications |
| `none` | No networking | Complete isolation |
| `ipvlan` | Shares host MAC address | VLAN tagging |

---

## 3. Bridge Network

### 3.1 Default Bridge (`bridge`)

```bash
# Containers without --network flag join default bridge
docker run -d --name app1 nginx
docker run -d --name app2 nginx

# app1 and app2 CANNOT communicate by name (only by IP)
docker inspect app1 | grep IPAddress
# → "IPAddress": "172.17.0.2"
```

> ⚠️ **Limitation**: Default bridge does NOT support DNS resolution by container name.

### 3.2 Custom Bridge Network (Recommended)

```bash
# Create custom network
docker network create \
  --driver bridge \
  --subnet 172.20.0.0/16 \
  --ip-range 172.20.240.0/20 \
  --gateway 172.20.0.1 \
  my-network

# All flags:
# --driver/-d     Driver type
# --subnet        CIDR subnet for the network
# --ip-range      IP range for container allocation
# --gateway       Gateway IP address
# --opt/-o        Driver-specific options
# --internal      Restrict external access
# --attachable    Allow standalone containers to attach (overlay)
# --label         Metadata labels

# Run containers in custom network
docker run -d --name app1 --network my-network nginx
docker run -d --name app2 --network my-network nginx

# app1 and app2 CAN communicate by name!
docker exec -it app1 ping app2

# Connect running container to network
docker network connect my-network app3

# Disconnect
docker network disconnect my-network app3

# List networks
docker network ls

# Inspect network
docker network inspect my-network

# Remove network
docker network rm my-network

# Remove unused networks
docker network prune
```

---

## 4. Host Network

```bash
# Container uses host network stack directly
# No port mapping needed, but loses network isolation
docker run -d --network host nginx

# App listening on port 80 → directly accessible on host port 80
# Only works on Linux (not supported on Mac/Windows Docker Desktop)
```

---

## 5. Overlay Network (Swarm - see Swarm docs)

```bash
# Spans multiple hosts, only works in Swarm mode
docker network create \
  --driver overlay \
  --attachable \
  --subnet 10.0.0.0/24 \
  my-overlay
```

---

## 6. Port Mapping

```bash
# -p HOST_PORT:CONTAINER_PORT
docker run -p 8080:80 nginx          # localhost:8080 → container:80

# Bind to specific interface only
docker run -p 127.0.0.1:8080:80 nginx

# Random host port
docker run -p 80 nginx

# UDP protocol
docker run -p 5353:53/udp nginx

# Multiple ports
docker run -p 80:80 -p 443:443 nginx

# View port mappings
docker port my-nginx
```

---

## 7. DNS Configuration

```bash
# Custom DNS server
docker run --dns 8.8.8.8 nginx

# Custom DNS search domain
docker run --dns-search example.com nginx

# Custom /etc/hosts entry
docker run --add-host myhost:192.168.1.100 nginx

# Set container hostname
docker run --hostname mycontainer nginx
```

---

## 8. Real-World Example: App + Database

```bash
# Create isolated network
docker network create app-network

# Run PostgreSQL
docker run -d \
  --name postgres \
  --network app-network \
  -e POSTGRES_DB=myapp \
  -e POSTGRES_USER=admin \
  -e POSTGRES_PASSWORD=secret123 \
  -v postgres-data:/var/lib/postgresql/data \
  postgres:16-alpine

# Run App (connect to postgres by container name)
docker run -d \
  --name myapp \
  --network app-network \
  -p 3000:3000 \
  -e DATABASE_URL=postgresql://admin:secret123@postgres:5432/myapp \
  my-app:latest
```

---

## 9. Networks in Docker Compose

```yaml
services:
  app:
    image: my-app
    networks:
      - frontend
      - backend

  db:
    image: postgres
    networks:
      - backend    # Not accessible from frontend network

  nginx:
    image: nginx
    networks:
      - frontend
    ports:
      - "80:80"

networks:
  frontend:
    driver: bridge
  backend:
    driver: bridge
    internal: true   # No internet routing
```

---

*Next: [03-docker-compose.en.md](./03-docker-compose.en.md)*
