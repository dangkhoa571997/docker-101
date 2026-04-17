# 🐳 Docker Basics - Complete Reference Guide

> Version: Docker 24.x | Updated: 2026-04-17

---

## 1. What is Docker?

Docker is a containerization platform that packages an application and all its dependencies into a **container** — a lightweight, standalone, and executable software unit that runs consistently across any environment.

### VM vs Container Comparison

| Criteria | Virtual Machine | Container |
|----------|----------------|-----------|
| Size | GB | MB |
| Startup time | Minutes | Seconds |
| Isolation | Complete (own OS) | Shared kernel |
| Performance | Lower | Near-native |
| Portability | Medium | High |

---

## 2. Installation

### macOS
```bash
brew install --cask docker
```

### Ubuntu / Debian
```bash
# 1. Update package index
sudo apt-get update

# 2. Install prerequisites
sudo apt-get install -y ca-certificates curl gnupg lsb-release

# 3. Add Docker GPG key
sudo mkdir -m 0755 -p /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | \
    sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg

# 4. Add Docker repository
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
  https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# 5. Install Docker Engine
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io \
    docker-buildx-plugin docker-compose-plugin

# 6. Add user to docker group (no sudo needed)
sudo usermod -aG docker $USER && newgrp docker

# 7. Verify
docker run hello-world
```

---

## 3. Core Concepts

### 3.1 Image
- **Definition**: Read-only template containing filesystem, dependencies, and config
- **Analogy**: A Class in OOP

```bash
# List local images
docker images
docker image ls

# Pull image from registry
docker pull nginx:1.25-alpine

# Inspect image details
docker image inspect nginx:1.25-alpine

# Remove image
docker rmi nginx:1.25-alpine

# Remove all unused images
docker image prune -a
```

### 3.2 Container
- **Definition**: A running instance of an Image
- **Analogy**: An Object instantiated from a Class

```bash
# docker run - all important flags:
# -d, --detach          Run in background
# -p, --publish         Port mapping: HOST:CONTAINER
# --name                Name the container
# -e, --env             Environment variable
# -v, --volume          Volume mount
# --network             Specify network
# --rm                  Auto-remove when stopped
# -it                   Interactive terminal
# --restart             Restart policy: no|always|on-failure|unless-stopped
# --memory, -m          RAM limit: 512m, 1g
# --cpus                CPU limit: 0.5 = 50%
# --user                Run as specific user
# --workdir, -w         Working directory
# --entrypoint          Override image ENTRYPOINT
# --env-file            Load env vars from file

# Full example
docker run \
  -d \
  -p 8080:80 \
  --name my-nginx \
  -e NGINX_HOST=localhost \
  -v $(pwd)/html:/usr/share/nginx/html:ro \
  --network my-network \
  --restart unless-stopped \
  --memory 256m \
  --cpus 0.5 \
  nginx:1.25-alpine

# Container management
docker ps                        # List running containers
docker ps -a                     # List all containers
docker stop my-nginx             # Stop container
docker start my-nginx            # Start stopped container
docker restart my-nginx          # Restart container
docker rm my-nginx               # Remove stopped container
docker rm -f my-nginx            # Force remove running container
docker container prune           # Remove all stopped containers

# Interact with running container
docker exec -it my-nginx sh
docker exec -it my-nginx bash

# View logs
docker logs my-nginx
docker logs -f my-nginx          # Follow real-time
docker logs --tail 100 my-nginx
docker logs --since 1h my-nginx

# Resource stats
docker stats
docker stats my-nginx

# Copy files
docker cp my-nginx:/etc/nginx/nginx.conf ./
docker cp ./nginx.conf my-nginx:/etc/nginx/

# Inspect container details
docker inspect my-nginx
```

### 3.3 Dockerfile

```dockerfile
# =============================================================
# Multi-stage Dockerfile for Node.js application
# =============================================================

# --- Stage 1: Builder ---
# FROM: Base image to start from
# Syntax: FROM <image>[:<tag>] [AS <name>]
FROM node:20-alpine AS builder

# LABEL: Image metadata
LABEL maintainer="dev@example.com"
LABEL version="1.0"

# WORKDIR: Set working directory (creates it if not exists)
WORKDIR /app

# COPY: Copy files from host to image
# Copy package.json first to leverage layer caching
COPY package*.json ./

# RUN: Execute commands during build
# Each RUN creates a new layer → combine with &&
RUN npm ci --only=production && npm cache clean --force

COPY . .
RUN npm run build

# --- Stage 2: Production ---
FROM node:20-alpine AS production

# ARG: Build-time variable (not available at runtime)
ARG NODE_ENV=production
ARG PORT=3000

# ENV: Environment variable (available at runtime)
ENV NODE_ENV=${NODE_ENV}
ENV PORT=${PORT}

# Create non-root user for security
RUN addgroup -S appgroup && adduser -S appuser -G appgroup

WORKDIR /app

# Copy from builder stage (multi-stage build)
COPY --from=builder --chown=appuser:appgroup /app/dist ./dist
COPY --from=builder --chown=appuser:appgroup /app/node_modules ./node_modules
COPY --chown=appuser:appgroup package.json .

# Switch to non-root user
USER appuser

# EXPOSE: Declare port (documentation only, doesn't auto-publish)
EXPOSE ${PORT}

# HEALTHCHECK: Container health monitoring
# --interval: Time between checks (default: 30s)
# --timeout: Max time per check (default: 30s)
# --start-period: Grace period on startup (default: 0s)
# --retries: Consecutive failures before unhealthy (default: 3)
HEALTHCHECK --interval=30s --timeout=10s --start-period=40s --retries=3 \
    CMD wget -qO- http://localhost:${PORT}/health || exit 1

# ENTRYPOINT: Main command (not easily overridden)
ENTRYPOINT ["node"]

# CMD: Default arguments for ENTRYPOINT (can be overridden)
CMD ["dist/main.js"]
```

#### Dockerfile Instructions Reference

| Instruction | Description | Notes |
|------------|-------------|-------|
| `FROM` | Base image | Required, always first |
| `RUN` | Execute command during build | Creates new layer, combine with `&&` |
| `COPY` | Copy from host to image | Preferred over `ADD` |
| `ADD` | Copy + extract tar/URL | Use only when extraction needed |
| `WORKDIR` | Set working directory | Auto-creates if not exists |
| `ENV` | Runtime environment variable | Persists in running container |
| `ARG` | Build-time variable | Only exists during build |
| `EXPOSE` | Declare port | Documentation only |
| `VOLUME` | Mount point declaration | For persistent data |
| `USER` | User for subsequent commands | Security: use non-root |
| `ENTRYPOINT` | Main command | Hard to override |
| `CMD` | Default command/arguments | Easy to override |
| `HEALTHCHECK` | Health monitoring | Critical for production |
| `LABEL` | Metadata | Key-value pairs |

### 3.4 Building Images

```bash
# Basic syntax
docker build -t <name>:<tag> <build-context-path>

# All important flags:
# -t, --tag          Name and tag
# -f, --file         Path to Dockerfile (default: ./Dockerfile)
# --build-arg        Pass ARG values
# --no-cache         Build without cache
# --target           Build to specific stage (multi-stage)
# --platform         Build for specific platform
# --progress         plain|tty|auto

# Full example
docker build \
  -t my-app:1.0 \
  -f ./docker/Dockerfile \
  --build-arg NODE_ENV=production \
  --build-arg PORT=3000 \
  --no-cache \
  --target production \
  --platform linux/amd64 \
  .

# View build layer history
docker history my-app:1.0
```

---

## 4. Volume Management

### 4.1 Volume Types

| Type | Use Case | Persistence |
|------|----------|-------------|
| Named Volume | Production data | Managed by Docker |
| Bind Mount | Development (live reload) | Host filesystem |
| tmpfs | Temporary/sensitive data | RAM only |

### 4.2 Named Volumes (Recommended for production)

```bash
docker volume create my-data
docker volume ls
docker volume inspect my-data
docker run -v my-data:/app/data nginx
docker volume rm my-data
docker volume prune
```

### 4.3 Bind Mounts (Development)

```bash
# Mount host directory into container
docker run -v $(pwd)/src:/app/src:ro nginx
#                          options: ro = read-only, rw = read-write (default)

# Using --mount (more explicit)
docker run --mount type=bind,source=$(pwd)/src,target=/app/src,readonly nginx
```

---

## 5. .dockerignore

```dockerignore
node_modules
npm-debug.log
.git
.gitignore
.env
.env.*
!.env.example
*.log
dist
coverage
.DS_Store
README.md
docker-compose*.yml
```

---

## 6. Registry & Tagging

```bash
docker login
docker login registry.example.com

# Tag: docker tag <source> <registry>/<repo>:<tag>
docker tag my-app:1.0 username/my-app:1.0
docker tag my-app:1.0 registry.example.com/my-app:1.0

docker push username/my-app:1.0
docker pull username/my-app:1.0
docker logout
```

---

## 7. System Commands

```bash
docker info              # Overall Docker info
docker version           # Version info
docker system df         # Disk usage
docker system prune      # Clean stopped containers, unused networks/images/cache
docker system prune -a --volumes  # Complete cleanup
docker events            # Real-time event stream
```

---

## 8. Best Practices Checklist

- [ ] Use official, minimal base images (alpine, slim)
- [ ] Use multi-stage builds to reduce image size
- [ ] Combine multiple `RUN` commands to minimize layers
- [ ] Copy `package.json` before source code (cache optimization)
- [ ] Always have `.dockerignore`
- [ ] Run as non-root user
- [ ] Pin specific image versions (no `latest` in production)
- [ ] Add `HEALTHCHECK`
- [ ] Never store secrets in Dockerfile or image

---

*Next: [02-docker-networking.en.md](./02-docker-networking.en.md)*
