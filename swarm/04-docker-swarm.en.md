# 🐝 Docker Swarm - Container Orchestration

> Version: Docker 24.x | Updated: 2026-04-17

---

## 1. What is Docker Swarm?

Docker Swarm is the **built-in container orchestration** tool in Docker. It enables managing a **cluster** of multiple Docker hosts as a unified system.

### Architecture

```
┌──────────────────────────────────────────────────────┐
│                   SWARM CLUSTER                       │
│                                                       │
│  ┌──────────────────┐    ┌──────────────────┐         │
│  │   Manager Node   │    │   Manager Node   │         │
│  │   (Leader)       │◄──►│   (Standby)      │         │
│  └────────┬─────────┘    └──────────────────┘         │
│           │ Raft Consensus                             │
│  ┌────────▼────────────────────────────────────┐      │
│  │              Worker Nodes                    │      │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐   │      │
│  │  │ Worker 1 │  │ Worker 2 │  │ Worker 3 │   │      │
│  │  └──────────┘  └──────────┘  └──────────┘   │      │
│  └──────────────────────────────────────────────┘      │
└──────────────────────────────────────────────────────┘
```

### Core Concepts

| Concept | Description |
|---------|-------------|
| **Node** | A Docker host in the cluster |
| **Manager** | Orchestrates the cluster, stores state |
| **Worker** | Executes containers |
| **Service** | Defines what to run (replaces `docker run`) |
| **Task** | A running container within a service |
| **Stack** | Group of services (from docker-compose.yml) |
| **Replica** | Number of copies of a service |

---

## 2. Initialize Swarm (Single Host / Local)

```bash
# Initialize swarm
# --advertise-addr: IP that other nodes use to reach this manager
docker swarm init --advertise-addr 127.0.0.1

# Output:
# Swarm initialized: current node (xyz123...) is now a manager.
# To add a worker to this swarm, run:
#   docker swarm join --token SWMTKN-1-... 127.0.0.1:2377

# View swarm info
docker info | grep -A 20 Swarm

# List nodes
docker node ls

# Inspect current node
docker node inspect self --pretty

# Promote worker to manager
docker node promote <node-id>

# Demote manager to worker
docker node demote <node-id>

# Leave swarm
docker swarm leave             # Worker
docker swarm leave --force     # Manager

# View join tokens
docker swarm join-token worker
docker swarm join-token manager

# Rotate token (security)
docker swarm join-token --rotate worker
```

---

## 3. Services

### 3.1 Create Service

```bash
# Full example with all important flags
docker service create \
  --name my-web \
  --replicas 3 \
  --publish published=80,target=80 \
  --network my-overlay \
  --update-delay 10s \
  --update-parallelism 1 \
  --rollback-parallelism 1 \
  --env NODE_ENV=production \
  --mount type=volume,source=app-data,target=/app/data \
  --limit-cpu 0.5 \
  --limit-memory 256m \
  --reserve-cpu 0.25 \
  --reserve-memory 128m \
  --restart-condition on-failure \
  --restart-delay 5s \
  --restart-max-attempts 3 \
  --constraint 'node.role == worker' \
  --label app=web \
  nginx:1.25-alpine

# Key flags:
# --name                Service name
# --replicas            Number of instances
# --publish/-p          Port mapping (mode: ingress|host)
# --network             Network (must be overlay in swarm)
# --constraint          Node placement constraint
# --mode                replicated (default) | global
# --update-delay        Wait between task updates
# --update-parallelism  Concurrent tasks to update
# --update-failure-action  pause|continue|rollback
# --update-order        stop-first|start-first
# --limit-cpu           CPU limit
# --limit-memory        Memory limit
# --reserve-cpu         CPU reservation
# --reserve-memory      Memory reservation
# --restart-condition   no|on-failure|any
# --secret              Mount secret into service
# --config              Mount config into service

# SERVICE MODES:
# Replicated: Run N replicas distributed across nodes
docker service create --mode replicated --replicas 5 nginx

# Global: Run 1 instance on EVERY node (monitoring, etc.)
docker service create --mode global prom/node-exporter
```

### 3.2 Manage Services

```bash
# List services
docker service ls

# List tasks (containers) of service
docker service ps my-web

# Inspect service
docker service inspect my-web
docker service inspect --pretty my-web

# Scale replicas
docker service scale my-web=5
docker service scale my-web=3 my-api=5  # Scale multiple

# Update image (rolling update)
docker service update \
  --image nginx:1.25-alpine \
  --update-delay 10s \
  --update-parallelism 2 \
  my-web

# Update environment
docker service update \
  --env-add NEW_VAR=value \
  --env-rm OLD_VAR \
  my-web

# Update ports
docker service update \
  --publish-add published=443,target=443 \
  --publish-rm 80 \
  my-web

# Rollback to previous version
docker service rollback my-web

# Remove service
docker service rm my-web

# View service logs
docker service logs my-web
docker service logs -f my-web
docker service logs --tail 100 my-web
```

---

## 4. Node Constraints & Labels

```bash
# Add labels to node
docker node update --label-add region=us-east node1
docker node update --label-add ssd=true node1

# Constraint syntax: node.id | node.hostname | node.role | node.labels.KEY
docker service create \
  --constraint 'node.role == manager' \
  --name admin-tool myapp

docker service create \
  --constraint 'node.labels.region == us-east' \
  --name us-service myapp

# Soft placement preference (spread across availability zones)
docker service create \
  --placement-pref spread=node.labels.region \
  --replicas 6 \
  myapp
```

---

## 5. Overlay Networking

```bash
# Create overlay network
docker network create \
  --driver overlay \
  --attachable \
  --subnet 10.0.0.0/16 \
  --opt encrypted \   # Encrypt traffic between nodes
  my-overlay

# Services in same overlay network communicate by service name
docker service create --name web --network my-overlay nginx
docker service create --name api --network my-overlay myapi
# web → can reach api via hostname "api"
```

---

## 6. Stacks - Deploy from Compose File

```bash
# Deploy stack
docker stack deploy -c docker-compose.yml my-stack
# --with-registry-auth  Forward credentials to swarm agents
# --prune               Remove services not in compose file

docker stack ls
docker stack services my-stack
docker stack ps my-stack
docker stack rm my-stack
```

### Compose file for Swarm

```yaml
services:
  web:
    image: nginx:1.25-alpine
    ports:
      - target: 80
        published: 80
        protocol: tcp
        mode: ingress        # ingress = load balanced | host = direct
    networks:
      - webnet
    deploy:
      mode: replicated
      replicas: 3
      update_config:
        parallelism: 1
        delay: 10s
        failure_action: rollback
        monitor: 60s
        max_failure_ratio: 0.3
        order: start-first    # New starts before old stops
      rollback_config:
        parallelism: 1
        delay: 0s
        failure_action: pause
        order: stop-first
      restart_policy:
        condition: on-failure
        delay: 5s
        max_attempts: 3
        window: 120s
      placement:
        constraints:
          - node.role == worker
        preferences:
          - spread: node.labels.az
      resources:
        limits:
          cpus: "0.5"
          memory: 512M
        reservations:
          cpus: "0.25"
          memory: 256M

networks:
  webnet:
    driver: overlay

secrets:
  db-password:
    external: true
```

---

## 7. Secrets & Configs

```bash
# SECRETS
echo "my_password" | docker secret create db-password -
docker secret create ssl-cert ./ssl/cert.pem
docker secret ls
docker secret inspect db-password
docker secret rm db-password
# Mounted at: /run/secrets/<secret-name>

# CONFIGS
docker config create nginx-conf ./nginx/nginx.conf
docker config ls
docker config rm nginx-conf
```

---

## 8. Node Maintenance

```bash
# Drain node (stop receiving tasks, migrate existing)
docker node update --availability drain node2

# Bring node back active
docker node update --availability active node2

# Pause node (stop receiving new tasks, keep existing)
docker node update --availability pause node2

# Remove node from cluster
docker node rm node2
```

---

## 9. Troubleshooting

```bash
# Overview
docker node ls
docker service ls
docker stack ps my-stack

# Find failed tasks
docker service ps my-service \
  --filter "desired-state=failed" --no-trunc

# View error reason
docker service ps my-service --no-trunc | grep -i error

# Follow logs
docker service logs -f my-service

# Debug connectivity (exec into container)
docker exec -it $(docker ps -q -f name=my-service) sh
# Inside:
ping db
curl http://api:4000/health
nslookup postgres
```

---

*Next: [05-swarm-multi-vps.en.md](./05-swarm-multi-vps.en.md)*
