# 🐳 Docker Compose - Quản Lý Multi-Container

> Phiên bản: Docker Compose v2 | Cập nhật: 2026-04-17

---

## 1. Docker Compose là gì?

Docker Compose là công cụ định nghĩa và chạy **multi-container** applications. Thay vì gõ nhiều lệnh `docker run`, bạn định nghĩa toàn bộ stack trong một file `docker-compose.yml`.

```
docker-compose.yml
       │
       ▼
┌──────────────────────────────────┐
│  ┌────────┐  ┌──────┐  ┌──────┐ │
│  │  App   │  │  DB  │  │Redis │ │
│  └────────┘  └──────┘  └──────┘ │
│              Network             │
└──────────────────────────────────┘
```

---

## 2. Bảng tham chiếu tất cả các tham số

### 2.1 `services.<tên>` — Các trường cấp cao nhất

| Tham số | Kiểu | Mô tả |
|---------|------|-------|
| `image` | string | Image Docker dùng. Định dạng: `image:tag`. Nếu kết hợp `build`, image được build sẽ có tên này. |
| `build` | object/string | Cấu hình build. Dạng string = đường dẫn nhanh. Dạng object cho phép tùy chỉnh đầy đủ. |
| `container_name` | string | Tên cố định cho container. Tránh dùng khi muốn scale (sẽ xung đột tên). |
| `hostname` | string | Hostname bên trong container (hiển thị qua lệnh `hostname`). |
| `ports` | list | Ánh xạ port. Định dạng: `"HOST:CONTAINER"` hoặc dạng object đầy đủ. |
| `expose` | list | Khai báo port **không** publish ra host. Chỉ accessible trong nội bộ services. |
| `environment` | map/list | Biến môi trường inject vào container khi chạy. |
| `env_file` | list | Load biến môi trường từ một hoặc nhiều file `.env`. Merge theo thứ tự. |
| `volumes` | list | Mount path hoặc named volume. Định dạng: `NGUỒN:ĐÍCH[:TÙY-CHỌN]`. |
| `networks` | list/map | Networks service tham gia. Phải khai báo ở mục `networks` cấp cao. |
| `depends_on` | map | Kiểm soát thứ tự khởi động/dừng. Mặc định KHÔNG chờ service sẵn sàng. |
| `restart` | string | Chính sách restart: `no` \| `always` \| `on-failure` \| `unless-stopped`. |
| `healthcheck` | object | Định nghĩa hoặc override health check cho container. |
| `deploy` | object | Cấu hình deployment (chỉ dùng với Swarm). Bị bỏ qua khi `docker compose up`. |
| `command` | string/list | Ghi đè `CMD` mặc định của image. |
| `entrypoint` | string/list | Ghi đè `ENTRYPOINT` của image. |
| `working_dir` | string | Ghi đè thư mục làm việc (`WORKDIR`) của container. |
| `user` | string | Chạy container với user này. Định dạng: `"uid"` hoặc `"uid:gid"`. |
| `labels` | map | Docker labels (metadata) gắn vào container. |
| `logging` | object | Driver và tùy chọn ghi log. |
| `security_opt` | list | Tùy chọn bảo mật. Ví dụ: `no-new-privileges:true`. |
| `extra_hosts` | list | Thêm vào `/etc/hosts`. Định dạng: `"hostname:ip"`. |
| `dns` | list | Override DNS servers bên trong container. |
| `dns_search` | list | DNS search domains. |
| `init` | bool | Chạy init process (PID 1) để xử lý signals và zombie processes. |
| `stdin_open` | bool | Giữ stdin mở (cờ `-i`). Cần thiết cho containers tương tác. |
| `tty` | bool | Cấp pseudo-TTY (cờ `-t`). Dùng cùng với `stdin_open: true`. |
| `pid` | string | PID namespace. `"host"` = chia sẻ PID namespace của host. |
| `network_mode` | string | Override chế độ network: `"host"` \| `"none"` \| `"service:<tên>"`. |
| `profiles` | list | Chỉ khởi động service khi profile được kích hoạt. |
| `platform` | string | Platform mục tiêu. Ví dụ: `linux/amd64`. |
| `pull_policy` | string | Khi nào pull image: `always` \| `never` \| `missing` (mặc định). |
| `stop_grace_period` | duration | Thời gian chờ graceful shutdown trước SIGKILL. Mặc định: `10s`. |
| `stop_signal` | string | Signal để dừng container. Mặc định: `SIGTERM`. |
| `sysctls` | map | Kernel parameters bên trong container. |
| `ulimits` | map | Override system resource limits (ví dụ: `nofile`). |
| `tmpfs` | list | Mount temporary filesystem (RAM) vào container. |
| `read_only` | bool | Mount root filesystem của container dưới dạng read-only. |
| `cap_add` | list | Thêm Linux capabilities. Ví dụ: `NET_ADMIN`. |
| `cap_drop` | list | Bỏ Linux capabilities. Ví dụ: `ALL`. |
| `privileged` | bool | Chạy container với quyền mở rộng (tránh dùng trong production). |

---

### 2.2 `build` — Cấu hình build image

| Tham số | Kiểu | Mô tả |
|---------|------|-------|
| `context` | string | Đường dẫn build context (thư mục gửi đến Docker daemon). |
| `dockerfile` | string | Đường dẫn tương đối đến Dockerfile trong context. Mặc định: `Dockerfile`. |
| `dockerfile_inline` | string | Nội dung Dockerfile inline trực tiếp (Compose v2.17+). |
| `target` | string | Build đến stage cụ thể trong multi-stage Dockerfile. |
| `args` | map | Biến build-time (tương ứng `ARG` trong Dockerfile). **Không** có khi runtime. |
| `labels` | map | Metadata labels gắn vào image được build. |
| `cache_from` | list | Images dùng làm cache source khi build. |
| `cache_to` | list | Images để export cache sau khi build. |
| `no_cache` | bool | Tắt hoàn toàn build cache. |
| `pull` | bool | Luôn pull phiên bản mới nhất của base image trước khi build. |
| `shm_size` | string | Kích thước `/dev/shm`. Hữu ích cho Chrome/Chromium tests. |
| `platform` | string | Platform mục tiêu cho image được build. Ví dụ: `linux/amd64`. |
| `secrets` | list | Secrets expose vào quá trình build (không lưu trong image layers). |
| `ssh` | list | SSH agent sockets/keys available khi build. |
| `network` | string | Network mode khi build. Ví dụ: `host`. |
| `extra_hosts` | list | Thêm vào `/etc/hosts` trong quá trình build. |
| `tags` | list | Tags bổ sung gắn vào image sau khi build. |

---

### 2.3 `ports` — Định dạng ánh xạ port

```yaml
ports:
  # Dạng ngắn: "HOST:CONTAINER"
  - "8080:80"

  # Bind vào interface cụ thể của host
  - "127.0.0.1:8080:80"

  # Port host ngẫu nhiên → container port 80
  - "80"

  # UDP protocol
  - "5353:53/udp"

  # Dạng đầy đủ (rõ ràng, khuyên dùng)
  - target: 80          # Port của container
    published: 8080     # Port của host (string hoặc int)
    host_ip: "0.0.0.0"  # IP host bind (mặc định: tất cả)
    protocol: tcp       # tcp | udp
    mode: ingress       # ingress (Swarm LB) | host (bind trực tiếp)
```

---

### 2.4 `volumes` — Định dạng mount volume

```yaml
volumes:
  # Dạng ngắn: NGUỒN:ĐÍCH[:TÙY-CHỌN]
  - my-volume:/app/data              # named volume
  - ./local/path:/app/config         # bind mount
  - ./file.conf:/app/file.conf:ro    # bind mount read-only
  - /app/node_modules                # anonymous volume

  # Dạng đầy đủ
  - type: volume          # volume | bind | tmpfs | npipe
    source: my-volume     # tên volume hoặc đường dẫn host
    target: /app/data     # đường dẫn trong container
    read_only: false
    volume:
      nocopy: true        # không copy dữ liệu container vào volume khi tạo
    bind:
      propagation: rprivate  # rprivate | private | rshared | shared | rslave | slave
      create_host_path: true # tạo host path nếu chưa tồn tại
    tmpfs:
      size: 100m          # kích thước tối đa của tmpfs
```

| Tùy chọn volume | Ý nghĩa |
|----------------|---------|
| `ro` / `read_only` | Chỉ đọc — container không thể ghi |
| `rw` | Đọc-ghi (mặc định) |
| `z` | Relabel để chia sẻ giữa nhiều containers (SELinux) |
| `Z` | Relabel chỉ dùng cho 1 container (SELinux) |
| `nocopy` | Không copy dữ liệu container vào volume khi tạo mới |
| `delegated` | macOS: ghi được buffer ở host (hiệu năng tốt hơn) |
| `cached` | macOS: đọc được cache ở host (hiệu năng tốt hơn) |

---

### 2.5 `environment` — Định dạng biến môi trường

```yaml
# Dạng map (ưu tiên dùng)
environment:
  NODE_ENV: production
  PORT: "3000"
  DEBUG: ""              # chuỗi rỗng → set thành ""

# Dạng list
environment:
  - NODE_ENV=production
  - PORT=3000
  - SECRET                # không có value → kế thừa từ shell hiện tại
```

---

### 2.6 `depends_on` — Thứ tự dependency

```yaml
depends_on:
  db:
    condition: service_healthy              # Chờ healthcheck pass ✅
  redis:
    condition: service_started             # Chờ container started (mặc định)
  migrations:
    condition: service_completed_successfully  # Chờ exit code 0
  cache:
    restart: true                          # Restart service này nếu dependency restart
    required: false                        # Không lỗi nếu dependency không có (profile)
```

| Condition | Ý nghĩa |
|-----------|---------|
| `service_started` | Mặc định. Container đang chạy. |
| `service_healthy` | Healthcheck của container phải pass. |
| `service_completed_successfully` | Container đã thoát với exit code `0`. |

---

### 2.7 `restart` — Chính sách restart

| Policy | Hành vi |
|--------|---------|
| `no` | Không bao giờ restart (mặc định) |
| `always` | Luôn restart, kể cả khi exit bình thường |
| `on-failure` | Chỉ restart nếu exit code ≠ 0 |
| `on-failure:3` | Restart khi lỗi, tối đa 3 lần |
| `unless-stopped` | Luôn restart trừ khi bị stop thủ công |

---

### 2.8 `healthcheck` — Kiểm tra sức khỏe

```yaml
healthcheck:
  test: ["CMD", "curl", "-f", "http://localhost/health"]
  # Hoặc: test: ["CMD-SHELL", "curl -f http://localhost/health || exit 1"]
  # Hoặc: test: ["NONE"]   # Tắt hoàn toàn healthcheck kế thừa

  interval: 30s       # Khoảng thời gian giữa các lần kiểm tra
  timeout: 10s        # Timeout mỗi lần kiểm tra
  retries: 3          # Số lần thất bại liên tiếp để coi là unhealthy
  start_period: 40s   # Grace period trước khi bắt đầu đếm failure (khởi động)
  start_interval: 5s  # Interval trong giai đoạn start_period (Compose v2.20+)
  disable: false      # Set true để tắt hoàn toàn
```

---

### 2.9 `logging` — Logging drivers

```yaml
logging:
  driver: json-file   # json-file | syslog | journald | gelf | fluentd | awslogs | splunk | none

  options:
    # json-file options:
    max-size: "10m"   # Kích thước tối đa mỗi file log trước khi rotate
    max-file: "3"     # Số file log giữ lại sau khi rotate
    compress: "true"  # Nén file log đã rotate

    # syslog options:
    syslog-address: "udp://1.2.3.4:514"
    syslog-facility: daemon
    tag: "myapp"

    # gelf (Graylog):
    gelf-address: "udp://graylog:12201"

    # fluentd:
    fluentd-address: "localhost:24224"
    fluentd-async: "true"
```

---

### 2.10 `deploy` — Cấu hình Swarm deployment

```yaml
deploy:
  mode: replicated          # replicated | global
  replicas: 3               # Số task instances (chỉ dùng cho replicated mode)
  endpoint_mode: vip        # vip (Virtual IP) | dnsrr (DNS round-robin)

  resources:
    limits:
      cpus: "0.5"           # CPU tối đa (0.5 = 50% của 1 core)
      memory: 512M          # RAM tối đa
      pids: 100             # Số process tối đa
    reservations:
      cpus: "0.25"          # CPU được đảm bảo
      memory: 256M          # RAM được đảm bảo

  update_config:
    parallelism: 1          # Số tasks được update đồng thời
    delay: 10s              # Thời gian chờ giữa mỗi lần update
    failure_action: rollback # pause | continue | rollback khi update thất bại
    monitor: 60s            # Theo dõi sau update để phát hiện lỗi
    max_failure_ratio: 0.3  # Tỷ lệ task lỗi để trigger rollback
    order: start-first      # start-first (zero-downtime) | stop-first

  rollback_config:
    parallelism: 1
    delay: 0s
    failure_action: pause
    monitor: 60s
    order: stop-first

  restart_policy:
    condition: on-failure   # none | on-failure | any
    delay: 5s               # Thời gian chờ trước khi restart
    max_attempts: 3         # Số lần restart tối đa (0 = không giới hạn)
    window: 120s            # Cửa sổ thời gian để đánh giá restart policy

  placement:
    constraints:
      - node.role == worker
      - node.labels.region == us-east
    preferences:
      - spread: node.labels.az    # Phân tán replicas theo giá trị AZ
    max_replicas_per_node: 1      # Giới hạn replicas trên mỗi node

  labels:                   # Labels gắn vào SERVICE (không phải container)
    - "traefik.enable=true"
```

---

### 2.11 `networks` (cấp cao) — Định nghĩa networks

```yaml
networks:
  frontend:
    driver: bridge          # bridge | overlay | host | none | macvlan
    driver_opts:            # Tùy chọn riêng của driver
      com.docker.network.bridge.name: my-bridge
    attachable: true        # Cho phép containers đơn kết nối (overlay)
    internal: true          # Chặn truy cập ra ngoài internet
    external: false         # Nếu true, network phải tồn tại sẵn
    name: my-custom-name    # Override tên network được generate
    labels:
      env: production
    ipam:                   # Quản lý địa chỉ IP
      driver: default
      config:
        - subnet: 172.20.0.0/16
          gateway: 172.20.0.1
          ip_range: 172.20.240.0/20
          aux_addresses:
            host1: 172.20.0.100

  # Network external (đã tồn tại sẵn)
  existing-net:
    external: true
    name: my-pre-existing-network
```

---

### 2.12 `volumes` (cấp cao) — Định nghĩa volumes

```yaml
volumes:
  db-data:
    driver: local           # local | nfs | v.v.
    driver_opts:
      type: nfs
      o: "addr=nfs-server,rw"
      device: ":/exports/data"
    labels:
      backup: "daily"
    external: false         # Nếu true, volume phải tồn tại sẵn
    name: my-volume-name    # Override tên volume được generate

  # Volume external (đã tồn tại sẵn)
  existing-vol:
    external: true
    name: my-pre-existing-volume
```

---

### 2.13 `configs` & `secrets` (chỉ dùng với Swarm)

```yaml
configs:
  nginx-config:
    file: ./nginx/nginx.conf   # Từ file
    external: true             # Config đã tạo sẵn
    name: my-config

secrets:
  db-password:
    file: ./secrets/db-pass.txt  # Từ file
    external: true               # Secret đã tạo sẵn
    name: my-secret

# Cách dùng trong service:
services:
  app:
    configs:
      - source: nginx-config        # Tên config
        target: /etc/nginx/nginx.conf  # Đường dẫn trong container
        uid: "1001"
        gid: "1001"
        mode: 0440                  # Quyền truy cập file
    secrets:
      - source: db-password
        target: /run/secrets/db_password
        mode: 0400
```

---

## 3. Cú pháp docker-compose.yml đầy đủ

```yaml
# docker-compose.yml
# version: "3.9"  ← deprecated từ Compose v2, không cần thiết nữa

# ============================================================
# SERVICES: Định nghĩa các containers
# ============================================================
services:

  # ── Service 1: Application ──────────────────────────────
  app:
    # image: Dùng image có sẵn
    image: node:20-alpine

    # build: Build từ Dockerfile thay vì dùng image
    build:
      context: .              # Thư mục build context
      dockerfile: Dockerfile  # Tên Dockerfile (mặc định: Dockerfile)
      target: production      # Stage cụ thể (multi-stage build)
      args:                   # Build arguments (ARG trong Dockerfile)
        NODE_ENV: production
        PORT: 3000
      labels:
        version: "1.0"

    # container_name: Đặt tên cố định (không nên dùng khi scale)
    container_name: my-app

    # hostname: Hostname trong network
    hostname: app-server

    # ports: PORT_MAPPING - HOST:CONTAINER
    ports:
      - "3000:3000"
      - "127.0.0.1:9229:9229"   # Debug port, chỉ localhost

    # environment: Biến môi trường
    environment:
      NODE_ENV: production
      PORT: 3000
      DATABASE_URL: postgresql://user:pass@db:5432/mydb

    # env_file: Load từ file .env
    env_file:
      - .env
      - .env.production

    # volumes: Mount volumes
    volumes:
      - ./src:/app/src              # Bind mount (dev)
      - app-logs:/app/logs          # Named volume
      - /app/node_modules           # Anonymous volume (exclude)

    # networks: Networks để tham gia
    networks:
      - frontend
      - backend

    # depends_on: Khởi động sau services này
    depends_on:
      db:
        condition: service_healthy  # Chờ healthy check pass
      redis:
        condition: service_started  # Chỉ cần started (mặc định)

    # restart: Chính sách restart
    # no | always | on-failure | unless-stopped
    restart: unless-stopped

    # healthcheck: Kiểm tra sức khỏe service
    healthcheck:
      test: ["CMD", "wget", "-qO-", "http://localhost:3000/health"]
      interval: 30s      # Khoảng thời gian giữa các lần kiểm tra
      timeout: 10s       # Timeout mỗi lần kiểm tra
      retries: 3         # Số lần thất bại trước khi unhealthy
      start_period: 40s  # Thời gian grace period khi khởi động

    # deploy: Cấu hình deployment (dùng với Swarm)
    deploy:
      replicas: 2
      resources:
        limits:
          cpus: "0.5"
          memory: 512M
        reservations:
          cpus: "0.25"
          memory: 256M
      restart_policy:
        condition: on-failure
        delay: 5s
        max_attempts: 3

    # command: Ghi đè CMD của image
    command: ["node", "dist/main.js"]

    # entrypoint: Ghi đè ENTRYPOINT của image
    entrypoint: ["/bin/sh", "-c"]

    # working_dir: Thư mục làm việc
    working_dir: /app

    # user: User chạy container
    user: "1001:1001"

    # labels: Metadata
    labels:
      app.version: "1.0"
      app.environment: production

    # logging: Cấu hình logging driver
    logging:
      driver: "json-file"
      options:
        max-size: "10m"    # Kích thước tối đa mỗi file log
        max-file: "3"      # Số file log tối đa

    # security_opt: Tùy chọn bảo mật
    security_opt:
      - no-new-privileges:true

    # extra_hosts: Thêm vào /etc/hosts
    extra_hosts:
      - "myhost:192.168.1.100"

    # dns: Custom DNS
    dns:
      - 8.8.8.8
      - 8.8.4.4

    # sysctls: Kernel parameters
    sysctls:
      net.core.somaxconn: 1024

    # ulimits: System resource limits
    ulimits:
      nofile:
        soft: 65536
        hard: 65536

    # stdin_open: Giữ stdin mở (tương đương -i)
    stdin_open: true

    # tty: Cấp TTY (tương đương -t)
    tty: true

    # init: Chạy init process (xử lý zombie processes)
    init: true

    # pid: PID namespace (host = dùng PID của host)
    # pid: "host"

    # network_mode: Chế độ network
    # network_mode: "host"
    # network_mode: "service:other-service"

    # profiles: Chỉ chạy khi profile được kích hoạt
    profiles:
      - production

  # ── Service 2: PostgreSQL Database ──────────────────────
  db:
    image: postgres:16-alpine
    container_name: postgres
    environment:
      POSTGRES_DB: mydb
      POSTGRES_USER: admin
      POSTGRES_PASSWORD: ${DB_PASSWORD}  # Từ file .env
    volumes:
      - postgres-data:/var/lib/postgresql/data
      - ./init.sql:/docker-entrypoint-initdb.d/init.sql:ro
    networks:
      - backend
    restart: unless-stopped
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U admin -d mydb"]
      interval: 10s
      timeout: 5s
      retries: 5

  # ── Service 3: Redis Cache ───────────────────────────────
  redis:
    image: redis:7-alpine
    command: redis-server --requirepass ${REDIS_PASSWORD}
    volumes:
      - redis-data:/data
    networks:
      - backend
    restart: unless-stopped

  # ── Service 4: Nginx Reverse Proxy ──────────────────────
  nginx:
    image: nginx:1.25-alpine
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro
      - ./nginx/ssl:/etc/nginx/ssl:ro
      - nginx-logs:/var/log/nginx
    networks:
      - frontend
    depends_on:
      - app
    restart: unless-stopped

# ============================================================
# VOLUMES: Định nghĩa named volumes
# ============================================================
volumes:
  postgres-data:
    driver: local
    driver_opts:
      type: none
      device: /mnt/data/postgres  # Mount từ path cụ thể của host
      o: bind

  redis-data:
    driver: local

  app-logs:
    driver: local

  nginx-logs:
    driver: local

  # Volume dùng external (đã tạo sẵn bên ngoài)
  external-data:
    external: true
    name: my-existing-volume

# ============================================================
# NETWORKS: Định nghĩa networks
# ============================================================
networks:
  frontend:
    driver: bridge

  backend:
    driver: bridge
    internal: true  # Không route ra internet

  # Network dùng external (đã tạo sẵn bên ngoài)
  shared-network:
    external: true
    name: my-existing-network

# ============================================================
# CONFIGS: Config files (chỉ dùng trong Swarm mode)
# ============================================================
configs:
  nginx-config:
    file: ./nginx/nginx.conf

# ============================================================
# SECRETS: Secrets (chỉ dùng trong Swarm mode)
# ============================================================
secrets:
  db-password:
    file: ./secrets/db-password.txt
```

---

## 3. Các lệnh Docker Compose — Giải thích từng flag

### 3.1 Global flags (áp dụng cho mọi lệnh)

| Flag | Viết tắt | Mô tả |
|------|----------|-------|
| `--file <file>` | `-f` | Chỉ định file compose. **Mặc định**: `docker-compose.yml`. Có thể dùng nhiều lần để merge. |
| `--project-name <tên>` | `-p` | Đặt tên project. **Mặc định**: tên thư mục hiện tại. Ảnh hưởng đến tên container, network, volume. |
| `--profile <profile>` | | Kích hoạt một hoặc nhiều profiles. |
| `--env-file <file>` | | Chỉ định file `.env` thay thế. **Mặc định**: `.env` trong thư mục hiện tại. |
| `--project-directory <dir>` | | Override thư mục gốc của project. |
| `--verbose` | | In thêm thông tin debug. |
| `--log-level <level>` | | Mức độ log: `DEBUG` \| `INFO` \| `WARNING` \| `ERROR` \| `CRITICAL`. |
| `--no-ansi` | | Tắt màu ANSI trong output. |
| `--version` | `-v` | In phiên bản Docker Compose. |

**Ví dụ `-f`:**
```bash
# Mặc định đọc ./docker-compose.yml
docker compose up -d

# Chỉ định file khác
docker compose -f docker-compose.prod.yml up -d

# Merge nhiều file (file sau override file trước)
docker compose -f docker-compose.yml -f docker-compose.dev.yml up -d
#              └── base config ──────┘  └── override dev ──────┘
# Kết quả: base config + override những gì khác ở file dev

# Dùng project name khác (tách biệt môi trường)
docker compose -p myapp-staging -f docker-compose.yml up -d
```

---

### 3.2 `docker compose up` — Khởi động services

```bash
docker compose up [OPTIONS] [SERVICE...]
```

| Flag | Mô tả |
|------|-------|
| `-d`, `--detach` | Chạy ở background. Nếu không có flag này, logs hiển thị thẳng ra terminal. |
| `--build` | Build lại images trước khi start, dù image đã tồn tại hay config chưa đổi. |
| `--no-build` | Không build image, chỉ dùng image đã có. Lỗi nếu image chưa tồn tại. |
| `--pull always\|missing\|never` | Chính sách pull image. `always` = luôn pull mới nhất. |
| `--force-recreate` | Tạo lại containers dù config không thay đổi. |
| `--no-recreate` | Không tạo lại container nếu đã tồn tại. |
| `--scale SERVICE=N` | Chạy N replicas của service (ghi đè `replicas` trong file). |
| `--remove-orphans` | Xóa containers của services không còn trong compose file. |
| `--wait` | Chờ cho đến khi tất cả services healthy trước khi trả về. |
| `--wait-timeout <giây>` | Timeout khi dùng `--wait`. Mặc định: không giới hạn. |
| `--timeout <giây>` | `-t` Timeout (giây) khi dừng service. Mặc định: 10s. |
| `--no-deps` | Không khởi động services phụ thuộc (depends_on). |
| `--abort-on-container-exit` | Dừng tất cả services khi có bất kỳ container nào thoát. |
| `--exit-code-from <service>` | Trả về exit code từ service cụ thể khi dùng `--abort-on-container-exit`. |
| `--renew-anon-volumes` | `-V` Tạo lại anonymous volumes thay vì dùng lại từ containers cũ. |
| `--quiet-pull` | Không hiển thị progress khi pull. |

```bash
# Các ví dụ thực tế

# Start detached, build lại image nếu có thay đổi
docker compose up -d --build

# Start chỉ service "api" và các dependencies của nó
docker compose up -d api

# Start nhưng KHÔNG start dependencies
docker compose up -d --no-deps api

# Scale service "worker" lên 5 instances
docker compose up -d --scale worker=5

# Chờ health check pass rồi mới trả về (dùng trong CI/CD)
docker compose up -d --wait --wait-timeout 60

# Xóa containers của services đã bị xóa khỏi compose file
docker compose up -d --remove-orphans

# Force tạo lại containers dù không có gì thay đổi
docker compose up -d --force-recreate

# Pull image mới nhất từ registry
docker compose up -d --pull always
```

---

### 3.3 `docker compose down` — Dừng và dọn dẹp

```bash
docker compose down [OPTIONS]
```

| Flag | Mô tả |
|------|-------|
| `-v`, `--volumes` | Xóa named volumes khai báo trong `volumes:` VÀ anonymous volumes. |
| `--rmi all\|local` | Xóa images: `all` = tất cả, `local` = chỉ images không có custom tag. |
| `--remove-orphans` | Xóa containers của services không còn trong compose file. |
| `-t <giây>`, `--timeout` | Timeout graceful shutdown. Mặc định: 10s. |

```bash
# Chỉ dừng và xóa containers + networks (giữ volumes và images)
docker compose down

# Xóa cả volumes (dữ liệu sẽ MẤT)
docker compose down -v

# Xóa cả images được build local
docker compose down --rmi local

# Xóa hoàn toàn mọi thứ
docker compose down -v --rmi all --remove-orphans
```

---

### 3.4 `docker compose logs` — Xem logs container

```bash
docker compose logs [OPTIONS] [SERVICE...]
```

| Flag | Mô tả |
|------|-------|
| `-f`, `--follow` | Theo dõi logs real-time (giữ kết nối, hiển thị logs mới liên tục). |
| `--tail <số>` | Chỉ hiển thị N dòng cuối. `--tail 0` = không hiển thị logs cũ. |
| `--since <thời-gian>` | Logs từ thời điểm cụ thể. Ví dụ: `30m`, `2h`, `2024-01-01T00:00:00`. |
| `--until <thời-gian>` | Logs đến thời điểm cụ thể. |
| `--no-color` | Tắt màu sắc trong output. |
| `--no-log-prefix` | Không in tên service ở đầu mỗi dòng. |
| `-t`, `--timestamps` | Hiển thị timestamp cho mỗi dòng log. |
| `--index <số>` | Khi service có nhiều replicas, chọn replica cụ thể (bắt đầu từ 1). |

```bash
# Xem logs của TẤT CẢ services
docker compose logs

# Xem và follow logs real-time của TẤT CẢ services
docker compose logs -f

# Follow logs của một service cụ thể
docker compose logs -f api

# Follow logs của nhiều services cùng lúc
docker compose logs -f api worker

# Xem 50 dòng cuối của service "api"
docker compose logs --tail 50 api

# Follow và chỉ xem 20 dòng cuối (bắt đầu từ tail, rồi follow)
docker compose logs -f --tail 20 api

# Xem logs trong 30 phút qua
docker compose logs --since 30m api

# Xem logs với timestamp
docker compose logs -t api

# Xem logs của replica số 2 (khi scale)
docker compose logs --index 2 api

# Xem logs từ 9h sáng đến 10h sáng
docker compose logs --since 09:00 --until 10:00 api

# Không có prefix tên service (dùng khi pipe sang grep)
docker compose logs --no-log-prefix api | grep "ERROR"
```

---

### 3.5 `docker compose exec` — Chạy lệnh trong container đang chạy

```bash
docker compose exec [OPTIONS] SERVICE COMMAND [ARGS...]
```

| Flag | Mô tả |
|------|-------|
| `-it` | Interactive + TTY (kết hợp `-i` và `-t`, dùng khi vào shell). |
| `-d`, `--detach` | Chạy lệnh ở background. |
| `--index <số>` | Khi service có nhiều replicas, chọn replica cụ thể. |
| `-e KEY=VALUE` | Biến môi trường bổ sung khi chạy lệnh. |
| `-u <user>` | Chạy lệnh với user cụ thể. |
| `-w <dir>` | Working directory trong container. |
| `--no-TTY` | `-T` Tắt TTY allocation. Dùng khi chạy trong script/CI. |
| `--privileged` | Chạy với quyền privileged. |

```bash
# Vào shell của service "app"
docker compose exec app sh
docker compose exec app bash

# Vào PostgreSQL
docker compose exec db psql -U admin -d myapp

# Vào Redis CLI
docker compose exec redis redis-cli

# Chạy lệnh không cần TTY (dùng trong script)
docker compose exec -T app npm run migrate

# Chạy với user cụ thể
docker compose exec -u root app sh

# Chạy lệnh trong replica số 2
docker compose exec --index 2 app sh

# Xem biến môi trường trong container
docker compose exec app env

# Đọc nội dung file cấu hình
docker compose exec api cat /app/config.json
```

---

### 3.6 `docker compose run` — Chạy lệnh trong container mới (one-off)

```bash
docker compose run [OPTIONS] SERVICE [COMMAND] [ARGS...]
```

> **Khác với `exec`**: `run` tạo container **mới**, không dùng container đang chạy.

| Flag | Mô tả |
|------|-------|
| `--rm` | Tự xóa container sau khi lệnh chạy xong. **Nên luôn dùng flag này.** |
| `-d`, `--detach` | Chạy ở background. |
| `-e KEY=VALUE` | Biến môi trường bổ sung. |
| `-v SOURCE:TARGET` | Volume mount bổ sung. |
| `-p HOST:CONTAINER` | Port mapping bổ sung. |
| `--no-deps` | Không khởi động services phụ thuộc (depends_on). |
| `--entrypoint <cmd>` | Override entrypoint. |
| `-u <user>` | Chạy với user cụ thể. |
| `-w <dir>` | Working directory. |
| `-T`, `--no-TTY` | Tắt TTY. Dùng trong script/CI. |
| `-l KEY=VALUE` | Label cho container tạm thời. |
| `--name <tên>` | Đặt tên cho container tạm thời. |
| `--use-aliases` | Dùng network aliases của service. |

```bash
# Chạy migration (xóa container sau khi xong)
docker compose run --rm app npm run migrate

# Chạy test
docker compose run --rm app npm test

# Chạy lệnh one-off với env khác
docker compose run --rm -e NODE_ENV=test app npm test

# Chạy shell tạm (không start dependencies)
docker compose run --rm --no-deps app sh

# Mở Django shell
docker compose run --rm web python manage.py shell

# Chạy artisan command (Laravel)
docker compose run --rm php php artisan migrate --seed
```

---

### 3.7 `docker compose ps` — Xem trạng thái

```bash
docker compose ps [OPTIONS] [SERVICE...]
```

| Flag | Mô tả |
|------|-------|
| `-a`, `--all` | Hiển thị cả containers đã dừng. |
| `--services` | Chỉ hiển thị tên services (không có chi tiết). |
| `--filter <key=val>` | Lọc theo trạng thái. Ví dụ: `status=running`. |
| `-q`, `--quiet` | Chỉ hiển thị container IDs. |
| `--format <format>` | Format output: `table` (mặc định) \| `json`. |

```bash
docker compose ps                     # Xem tất cả
docker compose ps app                 # Chỉ service "app"
docker compose ps -a                  # Bao gồm containers đã dừng
docker compose ps --format json       # Output JSON
docker compose ps -q                  # Chỉ IDs
docker compose ps --filter status=running
```

---

### 3.8 `docker compose build` — Build images

```bash
docker compose build [OPTIONS] [SERVICE...]
```

| Flag | Mô tả |
|------|-------|
| `--no-cache` | Build từ đầu, không dùng cache. |
| `--pull` | Luôn pull base image mới nhất trước khi build. |
| `--push` | Push images sau khi build. |
| `--build-arg KEY=VAL` | Truyền build argument (override `args` trong file). |
| `--ssh <id>[=<socket>]` | SSH agent để build. |
| `--progress <type>` | Kiểu hiển thị progress: `auto` \| `tty` \| `plain` \| `quiet`. |
| `-q`, `--quiet` | Không hiển thị output của build. |

```bash
docker compose build                  # Build tất cả
docker compose build app              # Chỉ build service "app"
docker compose build --no-cache       # Build lại từ đầu
docker compose build --pull           # Luôn lấy base image mới nhất
docker compose build --build-arg NODE_ENV=production
```

---

### 3.9 `docker compose stop` / `start` / `restart`

```bash
docker compose stop [OPTIONS] [SERVICE...]
```

| Flag | Mô tả |
|------|-------|
| `-t <giây>` | Timeout graceful shutdown trước khi SIGKILL. Mặc định: 10s. |

```bash
docker compose stop                   # Dừng tất cả (giữ containers)
docker compose stop app               # Dừng service "app"
docker compose stop -t 30 app         # Chờ 30s trước khi force kill

docker compose start                  # Khởi động lại containers đã dừng
docker compose start app

docker compose restart                # Stop rồi Start
docker compose restart -t 5 app       # Timeout 5s khi stop
```

---

### 3.10 `docker compose pull` — Kéo images

```bash
docker compose pull [OPTIONS] [SERVICE...]
```

| Flag | Mô tả |
|------|-------|
| `--ignore-pull-failures` | Bỏ qua lỗi khi pull (tiếp tục với các services khác). |
| `--include-deps` | Pull cả images của services phụ thuộc. |
| `-q`, `--quiet` | Không hiển thị progress. |

```bash
docker compose pull                   # Pull tất cả images
docker compose pull app db            # Chỉ pull một số services
docker compose pull --quiet           # Pull im lặng
```

---

### 3.11 `docker compose config` — Xem/validate config

```bash
docker compose config [OPTIONS]
```

| Flag | Mô tả |
|------|-------|
| `--services` | Chỉ liệt kê tên services. |
| `--volumes` | Chỉ liệt kê tên volumes. |
| `--networks` | Chỉ liệt kê tên networks. |
| `--profiles` | Chỉ liệt kê profiles. |
| `-q`, `--quiet` | Chỉ validate, không in output (dùng trong CI để check syntax). |
| `--format json` | Output JSON thay vì YAML. |
| `--resolve-image-digests` | Thay tag bằng digest hash cụ thể (reproducible builds). |
| `--hash <service>` | In hash của config cho service cụ thể. |

```bash
docker compose config                 # Xem config đã được resolve (merge + substitute env vars)
docker compose config --services      # Liệt kê tên services
docker compose config --volumes       # Liệt kê volumes
docker compose config -q              # Chỉ validate syntax (exit 0 = OK)
```

---

### 3.12 Một số lệnh khác

```bash
# ── docker compose port ────────────────────────────────
# Xem host port được map với container port
docker compose port app 3000
# → 0.0.0.0:8080

# ── docker compose top ────────────────────────────────
# Xem processes đang chạy trong containers
docker compose top
docker compose top app

# ── docker compose events ─────────────────────────────
# Xem Docker events real-time (container start/stop/die...)
docker compose events
docker compose events --json   # Output JSON format

# ── docker compose images ─────────────────────────────
# Liệt kê images được dùng bởi services
docker compose images
docker compose images -q       # Chỉ IDs

# ── docker compose cp ─────────────────────────────────
# Copy file giữa host và container (Docker Compose v2.x)
# Copy từ container ra host
docker compose cp app:/app/logs ./logs

# Copy từ host vào container
docker compose cp ./config.json app:/app/config.json

# ── docker compose kill ───────────────────────────────
# Gửi signal đến containers (mạnh hơn stop)
docker compose kill                      # SIGKILL mặc định
docker compose kill -s SIGTERM app       # SIGTERM
docker compose kill -s SIGUSR1 app       # custom signal

# ── docker compose pause / unpause ────────────────────
# Freeze/Unfreeze container (giữ state, không nhận request)
docker compose pause app
docker compose unpause app

# ── docker compose create ─────────────────────────────
# Tạo containers nhưng không start
docker compose create
docker compose create --no-recreate      # Không tạo lại nếu đã tồn tại

# ── docker compose rm ─────────────────────────────────
# Xóa containers đã dừng
docker compose rm                        # Hỏi xác nhận
docker compose rm -f                     # Force, không hỏi
docker compose rm -f -v                  # Kèm xóa anonymous volumes
docker compose rm -f app                 # Chỉ xóa service "app"

# ── docker compose scale (deprecated, dùng up --scale) ──
docker compose up -d --scale app=5
```

---

## 4. Multiple Compose Files (Override)

```bash
# Base config
docker compose -f docker-compose.yml up -d

# Override cho development
docker compose -f docker-compose.yml -f docker-compose.dev.yml up -d

# Override cho production
docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d
```

```yaml
# docker-compose.dev.yml - chỉ override những gì khác
services:
  app:
    build:
      target: development
    volumes:
      - .:/app              # Hot reload
      - /app/node_modules
    environment:
      NODE_ENV: development
    ports:
      - "9229:9229"         # Debug port
```

---

## 5. Profiles (Nhóm services tùy chọn)

```yaml
services:
  app:
    image: my-app
    # Không có profile → luôn chạy

  swagger:
    image: swaggerapi/swagger-ui
    profiles:
      - dev                 # Chỉ chạy khi: docker compose --profile dev up

  monitoring:
    image: prom/prometheus
    profiles:
      - monitoring          # Chỉ chạy khi: docker compose --profile monitoring up
```

```bash
# Kích hoạt profiles
docker compose --profile dev up -d
docker compose --profile dev --profile monitoring up -d

# Biến môi trường
COMPOSE_PROFILES=dev,monitoring docker compose up -d
```

---

## 6. Ví dụ thực tế: Full-Stack App

```yaml
# docker-compose.yml - Production ready
services:
  nginx:
    image: nginx:1.25-alpine
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro
      - certbot-data:/var/www/certbot:ro
      - certbot-certs:/etc/letsencrypt:ro
    depends_on:
      - api
    restart: unless-stopped
    networks:
      - public

  api:
    build:
      context: ./backend
      target: production
    environment:
      DATABASE_URL: postgresql://app:${DB_PASS}@postgres:5432/appdb
      REDIS_URL: redis://:${REDIS_PASS}@redis:6379
      JWT_SECRET: ${JWT_SECRET}
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_started
    restart: unless-stopped
    networks:
      - public
      - internal

  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: appdb
      POSTGRES_USER: app
      POSTGRES_PASSWORD: ${DB_PASS}
    volumes:
      - pg-data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app -d appdb"]
      interval: 10s
      timeout: 5s
      retries: 5
    restart: unless-stopped
    networks:
      - internal

  redis:
    image: redis:7-alpine
    command: redis-server --requirepass ${REDIS_PASS} --appendonly yes
    volumes:
      - redis-data:/data
    restart: unless-stopped
    networks:
      - internal

volumes:
  pg-data:
  redis-data:
  certbot-data:
  certbot-certs:

networks:
  public:
    driver: bridge
  internal:
    driver: bridge
    internal: true
```

---

*Tài liệu tiếp theo: [../swarm/04-docker-swarm.vi.md](../swarm/04-docker-swarm.vi.md)*
