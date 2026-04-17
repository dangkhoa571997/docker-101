# 🌐 Docker Swarm Multi-VPS - Cluster Thực Tế

> Phiên bản: Docker 24.x | Cập nhật: 2026-04-17

---

## 1. Kiến trúc Multi-VPS

```
Internet
    │
    ▼
┌───────────────────────────────────────────────────────────┐
│                      VPS 1 (Manager)                       │
│  IP: 45.76.100.10                                          │
│  ┌────────────────┐  ┌──────────────────────────────────┐  │
│  │  Manager Node  │  │  Services chạy trên Manager       │  │
│  │  Port 2377     │  │  (traefik, monitoring, admin...)   │  │
│  │  Port 7946     │  └──────────────────────────────────┘  │
│  │  Port 4789/udp │                                         │
│  └────────────────┘                                         │
└───────────────────────────────────────────────────────────┘
            │
            │ Encrypted overlay network
            │
┌───────────────────────────────────────────────────────────┐
│                      VPS 2 (Worker)                        │
│  IP: 45.76.100.20                                          │
│  ┌────────────────┐  ┌──────────────────────────────────┐  │
│  │  Worker Node   │  │  Services (api, web, workers...)  │  │
│  │                │  └──────────────────────────────────┘  │
│  └────────────────┘                                         │
└───────────────────────────────────────────────────────────┘
```

---

## 2. Các Port Cần Mở (Firewall)

| Port | Protocol | Mục đích |
|------|----------|----------|
| `2377` | TCP | Swarm management (cluster management) |
| `7946` | TCP + UDP | Node communication (container network discovery) |
| `4789` | UDP | Overlay network traffic (VXLAN) |
| `22` | TCP | SSH |
| `80` | TCP | HTTP |
| `443` | TCP | HTTPS |

---

## 3. Bước 1: Chuẩn bị cả 2 VPS

### Trên CẢ 2 VPS (thực hiện với root hoặc sudo):

```bash
# ── 1. Cài Docker Engine ──────────────────────────────
curl -fsSL https://get.docker.com | sh

# Thêm user vào group docker
sudo usermod -aG docker $USER

# Bật Docker tự khởi động
sudo systemctl enable docker
sudo systemctl start docker

# Kiểm tra
docker --version

# ── 2. Cấu hình Firewall UFW (Ubuntu) ────────────────
sudo ufw allow 22/tcp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw allow 2377/tcp        # Swarm management
sudo ufw allow 7946/tcp        # Node communication
sudo ufw allow 7946/udp
sudo ufw allow 4789/udp        # Overlay network
sudo ufw enable
sudo ufw status

# ── Với firewalld (CentOS/RHEL) ───────────────────────
sudo firewall-cmd --permanent --add-port=2377/tcp
sudo firewall-cmd --permanent --add-port=7946/tcp
sudo firewall-cmd --permanent --add-port=7946/udp
sudo firewall-cmd --permanent --add-port=4789/udp
sudo firewall-cmd --reload

# ── 3. Cấu hình timezone ─────────────────────────────
sudo timedatectl set-timezone Asia/Ho_Chi_Minh

# ── 4. Tối ưu kernel cho container networking ─────────
cat >> /etc/sysctl.conf << EOF
net.ipv4.ip_forward = 1
net.bridge.bridge-nf-call-iptables = 1
net.bridge.bridge-nf-call-ip6tables = 1
EOF
sudo sysctl -p
```

---

## 4. Bước 2: Khởi tạo Swarm trên VPS 1 (Manager)

```bash
# ── Trên VPS 1 ────────────────────────────────────────

# Xác định IP public/private của VPS 1
# Dùng IP private nếu 2 VPS cùng network nội bộ
# Dùng IP public nếu 2 VPS khác nhau (khác datacenter)
ip addr show
# hoặc
curl ifconfig.me

# Khởi tạo swarm với IP public của VPS 1
docker swarm init --advertise-addr 45.76.100.10

# → Output:
# Swarm initialized: current node (abc123) is now a manager.
#
# To add a worker to this swarm, run the following command:
#   docker swarm join \
#     --token SWMTKN-1-3pu6hszjas19xyp7gdgk1h... \
#     45.76.100.10:2377
#
# To add a manager to this swarm, run:
#   docker swarm join-token manager

# Lưu token để dùng ở VPS 2
docker swarm join-token worker
# → Copy lệnh `docker swarm join ...` đó

# Thêm label cho manager node
docker node update --label-add role=manager \
                   --label-add region=primary \
                   $(docker node ls -q --filter role=manager)
```

---

## 5. Bước 3: Join VPS 2 vào Swarm (Worker)

```bash
# ── Trên VPS 2 ────────────────────────────────────────

# Chạy lệnh join (copy từ kết quả ở VPS 1)
docker swarm join \
  --token SWMTKN-1-3pu6hszjas19xyp7gdgk1h... \
  45.76.100.10:2377

# → Output: This node joined a swarm as a worker.
```

```bash
# ── Quay lại VPS 1, kiểm tra cluster ─────────────────
docker node ls

# → Output:
# ID          HOSTNAME    STATUS    AVAILABILITY  MANAGER STATUS
# abc123 *    vps1        Ready     Active        Leader
# xyz456      vps2        Ready     Active
#
# (*) = node hiện tại

# Thêm label cho worker node
docker node update --label-add role=worker \
                   --label-add region=secondary \
                   xyz456   # ID của worker node

# Xem chi tiết node
docker node inspect vps2 --pretty
```

---

## 6. Bước 4: Tạo Overlay Network

```bash
# ── Trên VPS 1 (Manager) ──────────────────────────────

# Tạo overlay network cho services
docker network create \
  --driver overlay \
  --attachable \
  --opt encrypted \
  --subnet 10.0.10.0/24 \
  app-network

# Tạo network riêng cho databases (internal)
docker network create \
  --driver overlay \
  --opt encrypted \
  --subnet 10.0.20.0/24 \
  db-network

# Kiểm tra networks
docker network ls --filter driver=overlay
```

---

## 7. Bước 5: Deploy Stack

### File cấu hình

```yaml
# docker-stack.yml
services:
  # ── Traefik Reverse Proxy (chạy trên Manager) ────────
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
        - "traefik.http.routers.traefik.middlewares=auth"
        - "traefik.http.middlewares.auth.basicauth.users=admin:$$apr1$$..."
        - "traefik.http.services.traefik.loadbalancer.server.port=8080"

  # ── Web Application ────────────────────────────────
  web:
    image: registry.example.com/my-web:latest
    networks:
      - app-network
    deploy:
      replicas: 2
      placement:
        constraints:
          - node.role == worker    # Chạy trên worker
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
        - "traefik.http.services.web.loadbalancer.healthcheck.interval=30s"

  # ── API Service ─────────────────────────────────────
  api:
    image: registry.example.com/my-api:latest
    environment:
      DATABASE_URL: postgresql://app:${DB_PASS}@postgres:5432/appdb
      REDIS_URL: redis://:${REDIS_PASS}@redis:6379
    networks:
      - app-network
      - db-network
    secrets:
      - db-password
    depends_on:
      - postgres
      - redis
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

  # ── PostgreSQL (chạy trên Manager, 1 instance) ──────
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
          - node.labels.role == manager
      restart_policy:
        condition: any

  # ── Redis ────────────────────────────────────────────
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

  # ── Portainer (UI quản lý Swarm) ─────────────────────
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
    driver: local
  redis-data:
    driver: local
  traefik-certs:
    driver: local
  portainer-data:
    driver: local

networks:
  app-network:
    external: true   # Đã tạo trước bằng docker network create
  db-network:
    external: true

secrets:
  db-password:
    external: true
```

```bash
# Tạo secrets trước khi deploy
echo "super_secure_password_123" | docker secret create db-password -

# Deploy stack
docker stack deploy \
  -c docker-stack.yml \
  --with-registry-auth \
  my-production

# Kiểm tra stack
docker stack ls
docker stack services my-production
docker stack ps my-production

# Kiểm tra service cụ thể
docker service ps my-production_web
docker service logs -f my-production_api
```

---

## 8. Bước 6: Private Registry

```bash
# ── Tạo private registry ──────────────────────────────
docker run -d \
  -p 5000:5000 \
  --name registry \
  --restart unless-stopped \
  -v registry-data:/var/lib/registry \
  registry:2

# Push image lên private registry
docker tag my-app:latest localhost:5000/my-app:latest
docker push localhost:5000/my-app:latest

# Pull từ private registry
docker pull localhost:5000/my-app:latest

# ── Dùng Docker Hub với authentication ───────────────
docker login

# Deploy stack với registry auth
docker stack deploy \
  -c docker-stack.yml \
  --with-registry-auth \
  my-stack
```

---

## 9. Rolling Updates & Rollbacks

```bash
# Update image của service (zero-downtime)
docker service update \
  --image registry.example.com/my-web:v2.0 \
  --update-parallelism 1 \
  --update-delay 10s \
  --update-failure-action rollback \
  my-production_web

# Theo dõi quá trình update
watch docker service ps my-production_web

# Rollback nếu có vấn đề
docker service rollback my-production_web

# Force update (tái tạo containers)
docker service update --force my-production_web
```

---

## 10. Drain & Maintain Node

```bash
# Drain node (ngừng nhận tasks mới, migrate tasks hiện tại)
# Dùng khi cần bảo trì node
docker node update --availability drain vps2

# Sau khi bảo trì, đưa node trở lại
docker node update --availability active vps2

# Pause node (dừng nhận tasks mới, giữ tasks hiện tại)
docker node update --availability pause vps2

# Xóa node khỏi cluster
# (Node phải đã leave swarm trước)
docker node rm vps2
```

---

## 11. Monitoring & Troubleshooting

```bash
# ── Kiểm tra tổng quan ────────────────────────────────
docker node ls                    # Trạng thái nodes
docker service ls                 # Trạng thái services
docker stack ps my-stack          # Tasks trong stack

# ── Tìm tasks lỗi ─────────────────────────────────────
docker service ps my-service \
  --filter "desired-state=failed" \
  --no-trunc

# ── Xem lý do lỗi ─────────────────────────────────────
docker service ps my-service --no-trunc | grep -i error

# ── Xem logs ──────────────────────────────────────────
docker service logs -f my-service
docker service logs --since 30m my-service
docker service logs --tail 50 my-service

# ── Debug connectivity ─────────────────────────────────
# Vào container đang chạy và test network
docker exec -it $(docker ps -q -f name=my-service) sh
# Bên trong:
ping db              # Test DNS resolution
curl http://api:4000/health
nslookup postgres
```

---

*Tài liệu tiếp theo: [../k8s/06-kubernetes.vi.md](../k8s/06-kubernetes.vi.md)*
