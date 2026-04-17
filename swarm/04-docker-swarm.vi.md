# 🐝 Docker Swarm - Orchestration Cluster

> Phiên bản: Docker 24.x | Cập nhật: 2026-04-17

---

## 1. Docker Swarm là gì?

Docker Swarm là công cụ **container orchestration** tích hợp sẵn trong Docker. Nó cho phép quản lý một **cluster** nhiều Docker hosts như một hệ thống thống nhất.

### Kiến trúc Swarm

```
┌─────────────────────────────────────────────────────┐
│                   SWARM CLUSTER                      │
│                                                      │
│  ┌──────────────────┐    ┌──────────────────┐        │
│  │   Manager Node   │    │   Manager Node   │        │
│  │   (Leader)       │◄──►│   (Standby)      │        │
│  └────────┬─────────┘    └──────────────────┘        │
│           │ Raft Consensus                            │
│  ┌────────▼──────────────────────────────────┐       │
│  │              Worker Nodes                  │       │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐ │       │
│  │  │ Worker 1 │  │ Worker 2 │  │ Worker 3 │ │       │
│  │  └──────────┘  └──────────┘  └──────────┘ │       │
│  └───────────────────────────────────────────┘       │
└─────────────────────────────────────────────────────┘
```

### Các khái niệm cốt lõi

| Khái niệm | Mô tả |
|-----------|-------|
| **Node** | Một Docker host trong cluster |
| **Manager** | Node điều phối cluster, lưu trữ trạng thái |
| **Worker** | Node chạy containers |
| **Service** | Định nghĩa task cần chạy (thay thế `docker run`) |
| **Task** | Container đang chạy trong service |
| **Stack** | Nhóm services (từ docker-compose.yml) |
| **Replica** | Số bản sao của service |

---

## 2. Khởi tạo Swarm trên Local (1 máy)

```bash
# ── KHỞI TẠO SWARM ────────────────────────────────────
# Tham số:
# --advertise-addr  IP mà các node khác dùng để kết nối đến manager này
#                   Dùng IP interface cụ thể thay vì 0.0.0.0

docker swarm init --advertise-addr 127.0.0.1

# Kết quả:
# Swarm initialized: current node (xyz123...) is now a manager.
# To add a worker to this swarm, run the following command:
#   docker swarm join --token SWMTKN-1-... 127.0.0.1:2377

# Xem trạng thái swarm
docker info | grep -A 20 Swarm

# Xem danh sách nodes
docker node ls

# Xem chi tiết node
docker node inspect self --pretty

# ── ROLE PROMOTION/DEMOTION ────────────────────────────
# Nâng worker lên manager
docker node promote <node-id>

# Hạ manager xuống worker
docker node demote <node-id>

# ── LEAVE SWARM ────────────────────────────────────────
# Worker thoát swarm
docker swarm leave

# Manager thoát swarm (force)
docker swarm leave --force

# ── TOKENS ─────────────────────────────────────────────
# Xem token để join worker
docker swarm join-token worker

# Xem token để join manager
docker swarm join-token manager

# Rotate token (bảo mật)
docker swarm join-token --rotate worker
```

---

## 3. Services - Đơn vị Deploy trong Swarm

### 3.1 Tạo Service

```bash
# Cú pháp cơ bản
docker service create [OPTIONS] IMAGE [COMMAND]

# Ví dụ đầy đủ:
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

# Tham số quan trọng:
# --name              Tên service
# --replicas          Số bản sao (instances)
# --publish/-p        Port mapping (mode: ingress|host)
# --network           Network (phải là overlay trong swarm)
# --env/-e            Biến môi trường
# --mount             Volume mount
# --constraint        Ràng buộc node placement
# --label             Labels
# --mode              replicated (default) | global
# --update-delay      Thời gian chờ giữa các task update
# --update-parallelism   Số task update đồng thời
# --update-failure-action  pause|continue|rollback
# --update-order      stop-first|start-first
# --rollback-parallelism  Số task rollback đồng thời
# --limit-cpu         Giới hạn CPU
# --limit-memory      Giới hạn Memory
# --reserve-cpu       Reserve CPU
# --reserve-memory    Reserve Memory
# --restart-condition no|on-failure|any
# --restart-delay     Thời gian chờ trước khi restart
# --restart-max-attempts  Số lần restart tối đa
# --secret            Mount secret vào service
# --config            Mount config vào service
# --log-driver        Logging driver
# --log-opt           Logging options

# ── SERVICE MODE ──────────────────────────────────────
# Replicated: chạy N replicas phân tán trên nodes
docker service create --mode replicated --replicas 5 nginx

# Global: chạy 1 instance trên MỖI node (monitoring agents, etc.)
docker service create --mode global prom/node-exporter
```

### 3.2 Quản lý Service

```bash
# Liệt kê services
docker service ls

# Xem tasks (containers) của service
docker service ps my-web

# Xem chi tiết service
docker service inspect my-web
docker service inspect --pretty my-web

# ── UPDATE SERVICE ─────────────────────────────────────
# Cập nhật số replicas
docker service scale my-web=5

# Scale nhiều services
docker service scale my-web=3 my-api=5

# Cập nhật image (rolling update)
docker service update \
  --image nginx:1.25-alpine \
  --update-delay 10s \
  --update-parallelism 2 \
  my-web

# Cập nhật env variable
docker service update \
  --env-add NEW_VAR=value \
  --env-rm OLD_VAR \
  my-web

# Cập nhật port
docker service update \
  --publish-add published=443,target=443 \
  --publish-rm 80 \
  my-web

# Cập nhật constraint
docker service update \
  --constraint-add 'node.labels.region==us-east' \
  --constraint-rm 'node.role==worker' \
  my-web

# ── ROLLBACK ───────────────────────────────────────────
# Rollback về version trước
docker service rollback my-web

# ── XÓA SERVICE ────────────────────────────────────────
docker service rm my-web

# Xem logs service
docker service logs my-web
docker service logs -f my-web
docker service logs --tail 100 my-web
```

---

## 4. Constraints & Labels - Điều phối Node Placement

```bash
# Thêm label cho node
docker node update --label-add region=us-east node1
docker node update --label-add region=eu-west node2
docker node update --label-add ssd=true node1

# Constraint operators: == | !=
# Sources: node.id | node.hostname | node.role | node.labels.KEY
#          engine.labels.KEY

# Chạy service chỉ trên node manager
docker service create \
  --constraint 'node.role == manager' \
  --name management-tool \
  myapp

# Chạy service trên node có label cụ thể
docker service create \
  --constraint 'node.labels.region == us-east' \
  --name us-service \
  myapp

# Dùng preferences để phân tán (soft constraint)
docker service create \
  --placement-pref spread=node.labels.region \
  --replicas 6 \
  myapp
  # → 3 replicas ở us-east, 3 ở eu-west
```

---

## 5. Overlay Network trong Swarm

```bash
# Tạo overlay network
docker network create \
  --driver overlay \
  --attachable \           # Cho phép containers đơn kết nối
  --subnet 10.0.0.0/16 \
  --opt encrypted \        # Mã hóa traffic giữa nodes
  my-overlay

# Services trong cùng overlay network có thể giao tiếp bằng tên service
docker service create --name web --network my-overlay nginx
docker service create --name api --network my-overlay myapi
# → web có thể kết nối đến api bằng hostname "api"

# Ingress network (tự động tạo)
# → Load balancing tự động cho published ports
# → Mọi node đều nhận traffic dù không có task đang chạy
```

---

## 6. Stacks - Deploy với Docker Compose

```bash
# Deploy stack từ compose file
docker stack deploy -c docker-compose.yml my-stack

# Tham số:
# -c, --compose-file    File compose (có thể nhiều file)
# --with-registry-auth  Forward registry credentials đến swarm nodes
# --prune               Xóa services không còn trong compose file

# Liệt kê stacks
docker stack ls

# Liệt kê services trong stack
docker stack services my-stack

# Liệt kê tasks trong stack
docker stack ps my-stack

# Xóa stack (và toàn bộ services)
docker stack rm my-stack
```

### Compose file cho Swarm (docker-compose.swarm.yml)

```yaml
services:
  web:
    image: nginx:1.25-alpine
    ports:
      - target: 80
        published: 80
        protocol: tcp
        mode: ingress       # ingress = load balanced | host = direct
    networks:
      - webnet
    deploy:
      mode: replicated
      replicas: 3
      update_config:
        parallelism: 1      # Cập nhật 1 task mỗi lần
        delay: 10s          # Chờ 10s giữa mỗi lần
        failure_action: rollback
        monitor: 60s        # Monitor 60s sau update
        max_failure_ratio: 0.3
        order: start-first  # Khởi động mới trước khi xóa cũ
      rollback_config:
        parallelism: 1
        delay: 0s
        failure_action: pause
        monitor: 60s
        order: stop-first
      restart_policy:
        condition: on-failure
        delay: 5s
        max_attempts: 3
        window: 120s
      placement:
        constraints:
          - node.role == worker
          - node.labels.region == us-east
        preferences:
          - spread: node.labels.az    # Phân tán theo AZ
      resources:
        limits:
          cpus: "0.5"
          memory: 512M
        reservations:
          cpus: "0.25"
          memory: 256M
      labels:
        - "traefik.enable=true"
        - "traefik.http.routers.web.rule=Host(`example.com`)"

  api:
    image: my-api:latest
    networks:
      - webnet
      - internal
    deploy:
      replicas: 2
      resources:
        limits:
          memory: 256M
    secrets:
      - db-password
    configs:
      - source: api-config
        target: /app/config.json
        mode: 0440

networks:
  webnet:
    driver: overlay
  internal:
    driver: overlay
    internal: true

secrets:
  db-password:
    external: true   # Phải tạo trước bằng docker secret create

configs:
  api-config:
    file: ./config/api.json
```

---

## 7. Secrets & Configs trong Swarm

```bash
# ── SECRETS ─────────────────────────────────────────────
# Tạo secret từ stdin
echo "my_super_secret_password" | docker secret create db-password -

# Tạo secret từ file
docker secret create ssl-cert ./ssl/cert.pem

# Liệt kê secrets
docker secret ls

# Xem chi tiết secret (không hiển thị value)
docker secret inspect db-password

# Xóa secret
docker secret rm db-password

# Secret được mount tại /run/secrets/<secret-name> trong container
# Ví dụ đọc trong app:
# const password = fs.readFileSync('/run/secrets/db-password', 'utf-8').trim()

# ── CONFIGS ─────────────────────────────────────────────
# Tạo config từ file
docker config create nginx-conf ./nginx/nginx.conf

# Liệt kê configs
docker config ls

# Xóa config
docker config rm nginx-conf

# Config được mount tại path chỉ định trong service
```

---

## 8. Monitoring Swarm

```bash
# Xem nodes và trạng thái
docker node ls

# Xem services và replicas
docker service ls

# Xem tasks đang chạy/lỗi
docker service ps my-service --filter "desired-state=running"
docker service ps my-service --filter "desired-state=failed"

# Xem logs service
docker service logs -f my-service

# Xem thống kê tài nguyên (trên từng node)
docker stats
```

---

*Tài liệu tiếp theo: [05-swarm-multi-vps.vi.md](./05-swarm-multi-vps.vi.md)*
