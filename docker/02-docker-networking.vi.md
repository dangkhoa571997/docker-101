# 🐳 Docker Networking - Kết Nối Container

> Phiên bản: Docker 24.x | Cập nhật: 2026-04-17

---

## 1. Tổng quan Docker Networking

Docker network cho phép các container giao tiếp với nhau và với thế giới bên ngoài.

```
Internet
    │
    ▼
┌─────────────────────────────────────────┐
│           Docker Host                    │
│  ┌─────────┐    ┌─────────┐             │
│  │Container│◄──►│Container│             │
│  │   A     │    │   B     │             │
│  └────┬────┘    └────┬────┘             │
│       └──────┬───────┘                  │
│         ┌────▼────┐                     │
│         │ Bridge  │                     │
│         │ Network │                     │
│         └─────────┘                     │
└─────────────────────────────────────────┘
```

---

## 2. Các loại Network Driver

| Driver | Mô tả | Use case |
|--------|-------|----------|
| `bridge` | Mặc định, mạng nội bộ | Containers trên 1 host |
| `host` | Dùng network stack của host | Performance tối đa |
| `overlay` | Span nhiều Docker hosts | Docker Swarm |
| `macvlan` | Container có MAC address riêng | Legacy apps |
| `none` | Không có network | Isolation hoàn toàn |
| `ipvlan` | Container chia sẻ MAC của host | VLAN tagging |

---

## 3. Bridge Network (Mặc định)

### 3.1 Default Bridge Network (`bridge`)

```bash
# Khi chạy container mà không chỉ định network → dùng bridge mặc định
docker run -d --name app1 nginx
docker run -d --name app2 nginx

# app1 và app2 KHÔNG thể giao tiếp bằng tên (chỉ qua IP)
# Xem IP của container
docker inspect app1 | grep IPAddress
# → "IPAddress": "172.17.0.2"
```

> ⚠️ **Hạn chế**: Default bridge không hỗ trợ DNS resolution bằng tên container.

### 3.2 Custom Bridge Network (Khuyên dùng)

```bash
# Tạo network tùy chỉnh
docker network create \
  --driver bridge \
  --subnet 172.20.0.0/16 \
  --ip-range 172.20.240.0/20 \
  --gateway 172.20.0.1 \
  my-network

# Tham số:
# --driver/-d     Driver type (bridge/overlay/host/none)
# --subnet        CIDR subnet cho network
# --ip-range      Range IP cấp phát cho containers
# --gateway       Gateway IP
# --opt/-o        Driver-specific options
# --internal      Không route ra ngoài internet
# --attachable    Cho phép standalone containers attach (dùng với overlay)
# --label         Metadata labels

# Liệt kê networks
docker network ls

# Xem chi tiết network
docker network inspect my-network

# Chạy container trong network tùy chỉnh
docker run -d --name app1 --network my-network nginx
docker run -d --name app2 --network my-network nginx

# app1 và app2 CÓ THỂ giao tiếp bằng tên!
docker exec -it app1 ping app2
# → PING app2 (172.20.240.0): 56 data bytes

# Gán container đang chạy vào network
docker network connect my-network app3

# Ngắt kết nối
docker network disconnect my-network app3

# Xóa network
docker network rm my-network

# Xóa tất cả network không dùng
docker network prune
```

---

## 4. Host Network

```bash
# Container dùng thẳng network stack của host
# Không cần port mapping, nhưng mất cách ly
docker run -d --network host nginx

# Ứng dụng lắng nghe cổng 80 → trực tiếp accessible qua cổng 80 của host
# Chỉ hoạt động trên Linux (không hỗ trợ trên Mac/Windows Docker Desktop)
```

---

## 5. Overlay Network (Cho Swarm - xem chi tiết ở doc Swarm)

```bash
# Overlay network span nhiều hosts
# Chỉ hoạt động trong Swarm mode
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
docker run -p 8080:80 nginx      # localhost:8080 → container:80

# Bind vào interface cụ thể
docker run -p 127.0.0.1:8080:80 nginx   # Chỉ localhost

# Random port
docker run -p 80 nginx           # Docker chọn port ngẫu nhiên

# UDP
docker run -p 5353:53/udp nginx

# Nhiều port
docker run -p 80:80 -p 443:443 nginx

# Xem port mapping
docker port my-nginx
```

---

## 7. DNS trong Docker

```bash
# Custom DNS server cho container
docker run --dns 8.8.8.8 nginx

# Custom DNS search domain
docker run --dns-search example.com nginx

# Thêm hostname mapping (giống /etc/hosts)
docker run --add-host myhost:192.168.1.100 nginx

# Đặt hostname cho container
docker run --hostname mycontainer nginx
```

---

## 8. Ví dụ thực tế: Kết nối App + Database

```bash
# Tạo network riêng
docker network create app-network

# Chạy PostgreSQL
docker run -d \
  --name postgres \
  --network app-network \
  -e POSTGRES_DB=myapp \
  -e POSTGRES_USER=admin \
  -e POSTGRES_PASSWORD=secret123 \
  -v postgres-data:/var/lib/postgresql/data \
  postgres:16-alpine

# Chạy App (kết nối đến postgres bằng tên container)
docker run -d \
  --name myapp \
  --network app-network \
  -p 3000:3000 \
  -e DATABASE_URL=postgresql://admin:secret123@postgres:5432/myapp \
  my-app:latest

# App có thể kết nối đến postgres qua hostname "postgres"
# vì chúng cùng network app-network
```

---

## 9. Network trong Docker Compose

```yaml
# docker-compose.yml
services:
  app:
    image: my-app
    networks:
      - frontend
      - backend

  db:
    image: postgres
    networks:
      - backend    # Chỉ trong mạng backend, không expose ra frontend

  nginx:
    image: nginx
    networks:
      - frontend   # Chỉ trong mạng frontend
    ports:
      - "80:80"

networks:
  frontend:
    driver: bridge
  backend:
    driver: bridge
    internal: true   # Không route ra internet
```

---

*Tài liệu tiếp theo: [03-docker-compose.vi.md](./03-docker-compose.vi.md)*
