# 🐳 Docker Cơ Bản - Hướng Dẫn Chi Tiết

> Phiên bản: Docker 24.x | Cập nhật: 2026-04-17

---

## 1. Docker là gì?

Docker là nền tảng containerization cho phép đóng gói ứng dụng và toàn bộ dependencies vào một **container** — đơn vị phần mềm nhẹ, độc lập, chạy nhất quán trên mọi môi trường.

### So sánh: VM vs Container

| Tiêu chí | Virtual Machine | Container |
|----------|----------------|-----------|
| Kích thước | GB | MB |
| Khởi động | Phút | Giây |
| Cách ly | Hoàn toàn (OS riêng) | Chia sẻ kernel |
| Hiệu năng | Thấp hơn | Gần native |
| Tính di động | Trung bình | Cao |

---

## 2. Cài đặt Docker

### macOS
```bash
brew install --cask docker
```

### Ubuntu / Debian
```bash
sudo apt-get update
sudo apt-get install -y ca-certificates curl gnupg lsb-release

sudo mkdir -m 0755 -p /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | \
    sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg

echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
  https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io \
    docker-buildx-plugin docker-compose-plugin

sudo usermod -aG docker $USER && newgrp docker
docker run hello-world
```

---

## 3. Các khái niệm cốt lõi

### 3.1 Image
- **Định nghĩa**: Template read-only chứa filesystem, dependencies, config
- **Tương tự**: Class trong OOP

```bash
docker images                          # Liệt kê images local
docker pull nginx:1.25-alpine          # Pull image từ registry
docker image inspect nginx:1.25-alpine # Xem chi tiết image
docker rmi nginx:1.25-alpine           # Xóa image
docker image prune -a                  # Xóa tất cả image không dùng
```

### 3.2 Container
- **Định nghĩa**: Instance chạy được của một Image
- **Tương tự**: Object được khởi tạo từ Class

```bash
# Tham số quan trọng của `docker run`:
# -d, --detach          Chạy ở background
# -p, --publish         Map port: HOST_PORT:CONTAINER_PORT
# --name                Đặt tên container
# -e, --env             Biến môi trường
# -v, --volume          Mount volume/thư mục
# --network             Chỉ định network
# --rm                  Tự xóa khi container dừng
# -it                   Interactive terminal
# --restart             Chính sách restart: no|always|on-failure|unless-stopped
# --memory, -m          Giới hạn RAM: 512m, 1g
# --cpus                Giới hạn CPU: 0.5 = 50%
# --user                Chạy với user cụ thể
# --workdir, -w         Thư mục làm việc trong container
# --entrypoint          Ghi đè ENTRYPOINT của image
# --env-file            Load biến môi trường từ file

# Ví dụ đầy đủ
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

# Quản lý container
docker ps                     # Containers đang chạy
docker ps -a                  # Tất cả containers
docker stop my-nginx          # Dừng
docker start my-nginx         # Khởi động
docker restart my-nginx       # Khởi động lại
docker rm my-nginx            # Xóa container đã dừng
docker rm -f my-nginx         # Force xóa
docker container prune        # Xóa tất cả containers đã dừng

# Tương tác
docker exec -it my-nginx sh
docker logs -f my-nginx
docker logs --tail 100 my-nginx
docker stats my-nginx
docker inspect my-nginx
docker cp my-nginx:/etc/nginx/nginx.conf ./
```

### 3.3 Dockerfile

```dockerfile
# Multi-stage build cho Node.js
FROM node:20-alpine AS builder

LABEL maintainer="dev@example.com"

# WORKDIR: Đặt thư mục làm việc
WORKDIR /app

# Copy package.json trước để tận dụng layer caching
COPY package*.json ./

# RUN: Gộp nhiều lệnh bằng && để giảm layers
RUN npm ci --only=production && npm cache clean --force

COPY . .
RUN npm run build

# --- Production stage ---
FROM node:20-alpine AS production

# ARG: Biến chỉ có khi build
ARG NODE_ENV=production
ARG PORT=3000

# ENV: Biến môi trường tồn tại trong runtime
ENV NODE_ENV=${NODE_ENV}
ENV PORT=${PORT}

# Tạo user non-root (bảo mật)
RUN addgroup -S appgroup && adduser -S appuser -G appgroup

WORKDIR /app

# Copy từ stage builder
COPY --from=builder --chown=appuser:appgroup /app/dist ./dist
COPY --from=builder --chown=appuser:appgroup /app/node_modules ./node_modules

USER appuser

# EXPOSE: Khai báo port (chỉ để documentation)
EXPOSE ${PORT}

# HEALTHCHECK: Kiểm tra sức khỏe container
# --interval: Khoảng thời gian giữa các lần kiểm tra (mặc định: 30s)
# --timeout: Timeout mỗi lần kiểm tra (mặc định: 30s)
# --start-period: Thời gian grace khi khởi động (mặc định: 0s)
# --retries: Số lần thất bại trước khi unhealthy (mặc định: 3)
HEALTHCHECK --interval=30s --timeout=10s --start-period=40s --retries=3 \
    CMD wget -qO- http://localhost:${PORT}/health || exit 1

ENTRYPOINT ["node"]
CMD ["dist/main.js"]
```

#### Bảng tham chiếu các Dockerfile instructions

| Instruction | Mô tả | Ghi chú |
|------------|-------|---------|
| `FROM` | Image gốc | Bắt buộc, luôn là lệnh đầu tiên |
| `RUN` | Chạy lệnh khi build | Tạo layer mới, gộp bằng `&&` |
| `COPY` | Copy từ host vào image | Ưu tiên hơn `ADD` |
| `ADD` | Copy + giải nén tar/URL | Chỉ dùng khi cần |
| `WORKDIR` | Thư mục làm việc | Tự tạo nếu chưa có |
| `ENV` | Biến môi trường runtime | Tồn tại khi container chạy |
| `ARG` | Biến khi build | Chỉ tồn tại lúc build |
| `EXPOSE` | Khai báo port | Chỉ để documentation |
| `VOLUME` | Mount point | Dữ liệu persistent |
| `USER` | User chạy lệnh | Dùng non-root cho bảo mật |
| `ENTRYPOINT` | Lệnh chính | Khó override hơn CMD |
| `CMD` | Lệnh/tham số mặc định | Dễ override |
| `HEALTHCHECK` | Kiểm tra sức khỏe | Quan trọng cho production |
| `LABEL` | Metadata | Key-value pairs |

### 3.4 Build Image

```bash
# Cú pháp:
# docker build [OPTIONS] <đường-dẫn-context>

# Tham số quan trọng:
# -t, --tag         Tên và tag
# -f, --file        Đường dẫn Dockerfile (mặc định: ./Dockerfile)
# --build-arg       Truyền ARG vào build
# --no-cache        Không dùng cache
# --target          Build đến stage cụ thể (multi-stage)
# --platform        Build cho platform cụ thể
# --progress        plain|tty|auto

docker build \
  -t my-app:1.0 \
  -f ./docker/Dockerfile \
  --build-arg NODE_ENV=production \
  --no-cache \
  --target production \
  --platform linux/amd64 \
  .

# Xem lịch sử build layers
docker history my-app:1.0
```

---

## 4. Volume - Quản lý dữ liệu

| Loại | Use case | Đặc điểm |
|------|----------|----------|
| Named Volume | Production data | Docker quản lý |
| Bind Mount | Development (hot reload) | Filesystem của host |
| tmpfs | Dữ liệu tạm, nhạy cảm | Chỉ trong RAM |

```bash
# Named Volume (khuyên dùng cho production)
docker volume create my-data
docker volume ls
docker volume inspect my-data
docker run -v my-data:/app/data nginx
docker volume rm my-data
docker volume prune

# Bind Mount (development)
docker run -v $(pwd)/src:/app/src:ro nginx
# :ro = read-only | :rw = read-write (mặc định)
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

## 6. Registry & Tag

```bash
docker login                           # Docker Hub
docker login registry.example.com     # Private registry

docker tag my-app:1.0 username/my-app:1.0
docker push username/my-app:1.0
docker pull username/my-app:1.0
docker logout
```

---

## 7. System Commands

```bash
docker info                      # Thông tin tổng quan Docker
docker version                   # Phiên bản
docker system df                 # Dung lượng sử dụng
docker system prune              # Dọn dẹp cơ bản
docker system prune -a --volumes # Dọn dẹp toàn bộ
docker events                    # Events real-time
```

---

## 8. Checklist Best Practices

- [ ] Dùng image base chính thức, nhỏ (alpine, slim)
- [ ] Dùng multi-stage build để giảm kích thước image
- [ ] Gộp nhiều `RUN` thành một để giảm layers
- [ ] Copy `package.json` trước source code (tối ưu cache)
- [ ] Luôn có `.dockerignore`
- [ ] Dùng user non-root
- [ ] Pin phiên bản image cụ thể (không dùng `latest` ở production)
- [ ] Thêm `HEALTHCHECK`
- [ ] Không lưu secrets trong Dockerfile hay image

---

*Tài liệu tiếp theo: [02-docker-networking.vi.md](./02-docker-networking.vi.md)*
