# 🐳 Docker Compose - Multi-Container Management

> Version: Docker Compose v2 | Updated: 2026-04-17

---

## 1. What is Docker Compose?

Docker Compose is a tool for defining and running **multi-container** applications. Instead of running multiple `docker run` commands, you define your entire stack in a single `docker-compose.yml` file.

---

## 2. Parameter Reference (All Fields Explained)

### 2.1 `services.<name>` — Top-level service fields

| Field | Type | Description |
|-------|------|-------------|
| `image` | string | Docker image to use. Format: `image:tag`. If `build` is also set, built image gets this name. |
| `build` | object/string | Build context config. String = path shorthand. Object allows full control. |
| `container_name` | string | Fixed name for the container. Avoid when scaling (`--scale`). |
| `hostname` | string | Hostname inside the container (visible via `hostname` command). |
| `ports` | list | Port mappings. Format: `"HOST:CONTAINER"` or long-form object. |
| `expose` | list | Declare ports **without** publishing to host. Only accessible to linked services. |
| `environment` | map/list | Environment variables injected into the container at runtime. |
| `env_file` | list | Load env vars from one or more `.env` files. Merged in order. |
| `volumes` | list | Mount paths or named volumes. Format: `SOURCE:TARGET[:OPTIONS]`. |
| `networks` | list/map | Networks this service joins. Must be declared in top-level `networks`. |
| `depends_on` | map | Control startup/shutdown order. Does NOT wait for readiness by default. |
| `restart` | string | Restart policy: `no` \| `always` \| `on-failure` \| `unless-stopped`. |
| `healthcheck` | object | Override or define container health check. |
| `deploy` | object | Deployment config (Swarm mode). Ignored by `docker compose up`. |
| `command` | string/list | Override the image's default `CMD`. |
| `entrypoint` | string/list | Override the image's `ENTRYPOINT`. |
| `working_dir` | string | Override the container's working directory (`WORKDIR`). |
| `user` | string | Run as this user. Format: `"uid"` or `"uid:gid"`. |
| `labels` | map | Docker labels (metadata) attached to the container. |
| `logging` | object | Logging driver and options. |
| `security_opt` | list | Security options. E.g. `no-new-privileges:true`. |
| `extra_hosts` | list | Add entries to `/etc/hosts`. Format: `"hostname:ip"`. |
| `dns` | list | Override DNS servers inside the container. |
| `dns_search` | list | DNS search domains. |
| `init` | bool | Run an init process (PID 1) to handle signals and zombie reaping. |
| `stdin_open` | bool | Keep stdin open (`-i` flag). Required for interactive containers. |
| `tty` | bool | Allocate a pseudo-TTY (`-t` flag). Used with `stdin_open: true`. |
| `pid` | string | PID namespace. `"host"` = share host's PID namespace. |
| `network_mode` | string | Override networking: `"host"` \| `"none"` \| `"service:<name>"`. |
| `profiles` | list | Only start this service when specified profile is active. |
| `platform` | string | Target platform. E.g. `linux/amd64`. |
| `pull_policy` | string | When to pull image: `always` \| `never` \| `missing` (default). |
| `stop_grace_period` | duration | Time to wait for graceful shutdown before SIGKILL. Default: `10s`. |
| `stop_signal` | string | Signal to stop the container. Default: `SIGTERM`. |
| `sysctls` | map | Kernel parameters to set inside the container. |
| `ulimits` | map | Override system resource limits (e.g. `nofile`). |
| `tmpfs` | list | Mount temporary filesystems (RAM) into the container. |
| `read_only` | bool | Mount container's root filesystem as read-only. |
| `cap_add` | list | Add Linux capabilities. E.g. `NET_ADMIN`. |
| `cap_drop` | list | Drop Linux capabilities. E.g. `ALL`. |
| `privileged` | bool | Run container with extended privileges (avoid in production). |

---

### 2.2 `build` — Build configuration

| Field | Type | Description |
|-------|------|-------------|
| `context` | string | Path to the build context (directory sent to Docker daemon). |
| `dockerfile` | string | Relative path to Dockerfile within the context. Default: `Dockerfile`. |
| `dockerfile_inline` | string | Inline Dockerfile content (Compose v2.17+). |
| `target` | string | Build to this specific stage in a multi-stage Dockerfile. |
| `args` | map | Build-time variables (`ARG` in Dockerfile). NOT available at runtime. |
| `labels` | map | Metadata labels applied to the built image. |
| `cache_from` | list | Images to use as cache sources during build. |
| `cache_to` | list | Images to export cache to after build. |
| `no_cache` | bool | Disable build cache entirely. |
| `pull` | bool | Always pull newer version of base image before building. |
| `shm_size` | string | Size of `/dev/shm`. Useful for Chrome/Chromium-based tests. |
| `platform` | string | Target platform for the built image. E.g. `linux/amd64`. |
| `secrets` | list | Secrets exposed to the build process (not stored in image layers). |
| `ssh` | list | SSH agent sockets/keys available during build. |
| `network` | string | Network mode used during build. E.g. `host`. |
| `extra_hosts` | list | Add `/etc/hosts` entries during build. |
| `isolation` | string | Container isolation technology (Windows only). |
| `tags` | list | Additional tags to apply to the built image. |

---

### 2.3 `ports` — Port mapping formats

```yaml
ports:
  # Short form: "HOST:CONTAINER"
  - "8080:80"

  # Bind to specific host interface
  - "127.0.0.1:8080:80"

  # Random host port → container port 80
  - "80"

  # UDP protocol
  - "5353:53/udp"

  # Long form (explicit, recommended)
  - target: 80          # Container port
    published: 8080     # Host port (string or int)
    host_ip: "0.0.0.0"  # Host IP to bind (default: all)
    protocol: tcp       # tcp | udp
    mode: ingress       # ingress (Swarm LB) | host (direct bind)
```

---

### 2.4 `volumes` — Volume mount formats

```yaml
volumes:
  # Short form: SOURCE:TARGET[:OPTIONS]
  - my-volume:/app/data              # named volume
  - ./local/path:/app/config         # bind mount
  - ./file.conf:/app/file.conf:ro    # read-only bind mount
  - /app/node_modules                # anonymous volume

  # Long form
  - type: volume          # volume | bind | tmpfs | npipe
    source: my-volume     # volume name or host path
    target: /app/data     # path inside container
    read_only: false
    volume:
      nocopy: true        # don't copy container data into volume on create
    bind:
      propagation: rprivate  # rprivate | private | rshared | shared | rslave | slave
      create_host_path: true # create host path if it doesn't exist
    tmpfs:
      size: 100m          # max size of tmpfs
```

| Volume option | Meaning |
|--------------|---------|
| `ro` / `read_only` | Read-only — container cannot write |
| `rw` | Read-write (default) |
| `z` | Relabel for shared use by multiple containers (SELinux) |
| `Z` | Relabel for private use by one container (SELinux) |
| `nocopy` | Don't copy existing container data to volume on create |
| `delegated` | macOS performance hint (writes buffered on host) |
| `cached` | macOS performance hint (reads cached on host) |

---

### 2.5 `environment` — Env var formats

```yaml
# Map syntax (preferred)
environment:
  NODE_ENV: production
  PORT: "3000"
  DEBUG: ""              # empty string → set to ""

# List syntax
environment:
  - NODE_ENV=production
  - PORT=3000
  - SECRET                # no value → inherit from shell env
```

---

### 2.6 `depends_on` — Dependency & ordering

```yaml
depends_on:
  db:
    condition: service_healthy    # wait for healthcheck to pass ✅
  redis:
    condition: service_started    # wait for container to start (default)
  migrations:
    condition: service_completed_successfully  # wait for exit 0
  cache:
    restart: true                 # restart this service if dependency restarts
    required: false               # don't fail if dependency is missing (profile)
```

| Condition | Meaning |
|-----------|---------|
| `service_started` | Default. Container is running. |
| `service_healthy` | Container's `healthcheck` must pass. |
| `service_completed_successfully` | Container exited with code `0`. |

---

### 2.7 `restart` — Restart policies

| Policy | Behavior |
|--------|----------|
| `no` | Never restart (default) |
| `always` | Always restart, even on clean exit |
| `on-failure` | Restart only if exit code ≠ 0 |
| `on-failure:3` | Restart on failure, max 3 times |
| `unless-stopped` | Always restart unless manually stopped |

---

### 2.8 `healthcheck` — Health monitoring

```yaml
healthcheck:
  test: ["CMD", "curl", "-f", "http://localhost/health"]
  # OR: test: ["CMD-SHELL", "curl -f http://localhost/health || exit 1"]
  # OR: test: ["NONE"]   # disable inherited healthcheck

  interval: 30s       # time between health checks
  timeout: 10s        # time to wait for each check to complete
  retries: 3          # consecutive failures to be considered unhealthy
  start_period: 40s   # grace period before counting failures (container init)
  start_interval: 5s  # interval during start_period (Compose v2.20+)
  disable: false      # set true to completely disable
```

---

### 2.9 `logging` — Log drivers

```yaml
logging:
  driver: json-file        # json-file | syslog | journald | gelf | fluentd | awslogs | splunk | none

  options:
    # json-file options:
    max-size: "10m"        # max log file size before rotation
    max-file: "3"          # number of rotated log files to keep
    compress: "true"       # compress rotated logs

    # syslog options:
    syslog-address: "udp://1.2.3.4:514"
    syslog-facility: daemon
    tag: "myapp"

    # gelf options (Graylog):
    gelf-address: "udp://graylog:12201"

    # fluentd options:
    fluentd-address: "localhost:24224"
    fluentd-async: "true"
```

---

### 2.10 `deploy` — Swarm deployment config

```yaml
deploy:
  mode: replicated          # replicated | global
  replicas: 3               # number of task instances (replicated mode only)
  endpoint_mode: vip        # vip (virtual IP) | dnsrr (DNS round-robin)

  resources:
    limits:
      cpus: "0.5"           # max CPU (0.5 = 50% of 1 core)
      memory: 512M          # max RAM
      pids: 100             # max number of processes
    reservations:
      cpus: "0.25"          # guaranteed CPU
      memory: 256M          # guaranteed RAM

  update_config:
    parallelism: 1          # tasks updated simultaneously
    delay: 10s              # wait between updates
    failure_action: rollback # pause | continue | rollback on update failure
    monitor: 60s            # monitor after update to detect failure
    max_failure_ratio: 0.3  # ratio of failed tasks before rollback
    order: start-first      # start-first | stop-first

  rollback_config:
    parallelism: 1
    delay: 0s
    failure_action: pause
    monitor: 60s
    order: stop-first

  restart_policy:
    condition: on-failure   # none | on-failure | any
    delay: 5s               # wait before restarting
    max_attempts: 3         # max restart attempts (0 = unlimited)
    window: 120s            # time window to evaluate restart policy

  placement:
    constraints:
      - node.role == worker
      - node.labels.region == us-east
    preferences:
      - spread: node.labels.az    # spread replicas across AZ values
    max_replicas_per_node: 1      # limit replicas per node

  labels:                   # labels applied to the SERVICE (not containers)
    - "traefik.enable=true"
```

---

### 2.11 `networks` (top-level) — Network definitions

```yaml
networks:
  frontend:
    driver: bridge          # bridge | overlay | host | none | macvlan
    driver_opts:            # driver-specific options
      com.docker.network.bridge.name: my-bridge
    attachable: true        # allow standalone containers to attach (overlay)
    internal: true          # restrict external access
    external: false         # if true, network must pre-exist
    name: my-custom-name    # override the network name
    labels:
      env: production
    ipam:                   # IP Address Management
      driver: default
      config:
        - subnet: 172.20.0.0/16
          gateway: 172.20.0.1
          ip_range: 172.20.240.0/20
          aux_addresses:
            host1: 172.20.0.100

  # External (pre-existing) network
  existing-net:
    external: true
    name: my-pre-existing-network
```

---

### 2.12 `volumes` (top-level) — Volume definitions

```yaml
volumes:
  db-data:
    driver: local           # local | nfs | etc.
    driver_opts:
      type: nfs
      o: "addr=nfs-server,rw"
      device: ":/exports/data"
    labels:
      backup: "daily"
    external: false         # if true, volume must pre-exist
    name: my-volume-name    # override generated volume name

  # External (pre-existing) volume
  existing-vol:
    external: true
    name: my-pre-existing-volume
```

---

### 2.13 `configs` & `secrets` (Swarm only)

```yaml
configs:
  nginx-config:
    file: ./nginx/nginx.conf     # from file
    external: true               # pre-existing config
    name: my-config

secrets:
  db-password:
    file: ./secrets/db-pass.txt  # from file
    external: true               # pre-existing secret
    name: my-secret

# Usage in service:
services:
  app:
    configs:
      - source: nginx-config     # config name
        target: /etc/nginx/nginx.conf  # path in container
        uid: "1001"
        gid: "1001"
        mode: 0440              # file permissions
    secrets:
      - source: db-password
        target: /run/secrets/db_password
        mode: 0400
```

---

## 3. Full docker-compose.yml Reference

```yaml
services:

  # ── Application Service ──────────────────────────────
  app:
    # image: Use existing image
    image: node:20-alpine

    # build: Build from Dockerfile
    build:
      context: .
      dockerfile: Dockerfile
      target: production        # Specific stage (multi-stage)
      args:
        NODE_ENV: production
        PORT: 3000
      labels:
        version: "1.0"

    container_name: my-app
    hostname: app-server

    # ports: PORT_MAPPING - HOST:CONTAINER
    ports:
      - "3000:3000"
      - "127.0.0.1:9229:9229"   # Debug port, localhost only

    # environment: Environment variables
    environment:
      NODE_ENV: production
      PORT: 3000
      DATABASE_URL: postgresql://user:pass@db:5432/mydb

    # env_file: Load from .env file
    env_file:
      - .env
      - .env.production

    # volumes: Mount volumes
    volumes:
      - ./src:/app/src              # Bind mount (dev hot-reload)
      - app-logs:/app/logs          # Named volume
      - /app/node_modules           # Anonymous volume (exclude)

    networks:
      - frontend
      - backend

    # depends_on: Start after these services
    depends_on:
      db:
        condition: service_healthy  # Wait for health check to pass
      redis:
        condition: service_started  # Just wait for started

    # restart: Restart policy
    # no | always | on-failure | unless-stopped
    restart: unless-stopped

    # healthcheck
    healthcheck:
      test: ["CMD", "wget", "-qO-", "http://localhost:3000/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 40s

    # deploy: Deployment config (used with Swarm)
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

    command: ["node", "dist/main.js"]
    entrypoint: ["/bin/sh", "-c"]
    working_dir: /app
    user: "1001:1001"

    labels:
      app.version: "1.0"

    # logging driver
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"

    security_opt:
      - no-new-privileges:true

    extra_hosts:
      - "myhost:192.168.1.100"

    dns:
      - 8.8.8.8

    init: true   # Handle zombie processes

    profiles:
      - production

  # ── PostgreSQL ────────────────────────────────────────
  db:
    image: postgres:16-alpine
    container_name: postgres
    environment:
      POSTGRES_DB: mydb
      POSTGRES_USER: admin
      POSTGRES_PASSWORD: ${DB_PASSWORD}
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

  # ── Redis ─────────────────────────────────────────────
  redis:
    image: redis:7-alpine
    command: redis-server --requirepass ${REDIS_PASSWORD}
    volumes:
      - redis-data:/data
    networks:
      - backend
    restart: unless-stopped

  # ── Nginx ─────────────────────────────────────────────
  nginx:
    image: nginx:1.25-alpine
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro
      - ./nginx/ssl:/etc/nginx/ssl:ro
    networks:
      - frontend
    depends_on:
      - app
    restart: unless-stopped

volumes:
  postgres-data:
    driver: local
  redis-data:
    driver: local
  app-logs:
    driver: local

  # External volume (pre-existing)
  external-data:
    external: true
    name: my-existing-volume

networks:
  frontend:
    driver: bridge

  backend:
    driver: bridge
    internal: true

  # External network
  shared-network:
    external: true
    name: my-existing-network
```

---

## 3. Docker Compose CLI — All Flags Explained

### 3.1 Global Flags (apply to every subcommand)

| Flag | Short | Description |
|------|-------|-------------|
| `--file <file>` | `-f` | Compose file to use. **Default**: `docker-compose.yml`. Repeatable to merge multiple files. |
| `--project-name <name>` | `-p` | Project name. **Default**: current directory name. Affects container, network, and volume names. |
| `--profile <profile>` | | Activate one or more profiles. |
| `--env-file <file>` | | Alternate `.env` file. **Default**: `.env` in the current directory. |
| `--project-directory <dir>` | | Override the project root directory. |
| `--verbose` | | Print extra debug information. |
| `--log-level <level>` | | Log level: `DEBUG` \| `INFO` \| `WARNING` \| `ERROR` \| `CRITICAL`. |
| `--no-ansi` | | Disable ANSI color output. |
| `--version` | `-v` | Print Docker Compose version. |

**`-f` examples:**
```bash
# Default: reads ./docker-compose.yml
docker compose up -d

# Use a different file
docker compose -f docker-compose.prod.yml up -d

# Merge multiple files (later files override earlier ones)
docker compose -f docker-compose.yml -f docker-compose.dev.yml up -d
#              └── base config ───────┘  └── dev overrides ─────┘
# Result: base config + anything redefined in dev file

# Use a different project name (isolate environments)
docker compose -p myapp-staging -f docker-compose.yml up -d
```

---

### 3.2 `docker compose up` — Start services

```bash
docker compose up [OPTIONS] [SERVICE...]
```

| Flag | Description |
|------|-------------|
| `-d`, `--detach` | Run in background. Without this, logs stream to the terminal. |
| `--build` | Rebuild images before starting, even if already built and config unchanged. |
| `--no-build` | Don't build images; use existing ones. Fails if image doesn't exist. |
| `--pull always\|missing\|never` | Image pull policy. `always` = always pull latest. |
| `--force-recreate` | Recreate containers even if config hasn't changed. |
| `--no-recreate` | Don't recreate existing containers. |
| `--scale SERVICE=N` | Run N replicas of a service (overrides `replicas` in file). |
| `--remove-orphans` | Remove containers for services no longer in the compose file. |
| `--wait` | Wait until all services are healthy before returning. |
| `--wait-timeout <secs>` | Timeout for `--wait`. Default: unlimited. |
| `--timeout <secs>` | `-t` Shutdown timeout in seconds. Default: 10s. |
| `--no-deps` | Don't start `depends_on` dependencies. |
| `--abort-on-container-exit` | Stop all services when any container exits. |
| `--exit-code-from <svc>` | Return exit code from this service (with `--abort-on-container-exit`). |
| `--renew-anon-volumes` | `-V` Recreate anonymous volumes instead of reusing from stopped containers. |
| `--quiet-pull` | Suppress pull progress output. |

```bash
# Start detached, rebuild if changed
docker compose up -d --build

# Start only the "api" service and its dependencies
docker compose up -d api

# Start without starting dependencies
docker compose up -d --no-deps api

# Scale "worker" to 5 replicas
docker compose up -d --scale worker=5

# Wait for health checks to pass (useful in CI/CD)
docker compose up -d --wait --wait-timeout 60

# Remove orphaned containers
docker compose up -d --remove-orphans

# Force recreate all containers
docker compose up -d --force-recreate

# Always pull latest images before starting
docker compose up -d --pull always
```

---

### 3.3 `docker compose down` — Stop and clean up

```bash
docker compose down [OPTIONS]
```

| Flag | Description |
|------|-------------|
| `-v`, `--volumes` | Remove named volumes declared in `volumes:` AND anonymous volumes. |
| `--rmi all\|local` | Remove images: `all` = all images, `local` = only images without custom tags. |
| `--remove-orphans` | Remove containers for services not in the compose file. |
| `-t <secs>`, `--timeout` | Graceful shutdown timeout. Default: 10s. |

```bash
# Stop and remove containers + networks only (keep volumes and images)
docker compose down

# Also remove volumes (DATA WILL BE LOST)
docker compose down -v

# Also remove locally built images
docker compose down --rmi local

# Remove everything
docker compose down -v --rmi all --remove-orphans
```

---

### 3.4 `docker compose logs` — View container logs

```bash
docker compose logs [OPTIONS] [SERVICE...]
```

| Flag | Description |
|------|-------------|
| `-f`, `--follow` | Follow log output in real-time (streaming, stays open). |
| `--tail <n>` | Show only last N lines. `--tail 0` = don't show historical logs. |
| `--since <time>` | Show logs since timestamp. E.g.: `30m`, `2h`, `2024-01-01T00:00:00`. |
| `--until <time>` | Show logs before timestamp. |
| `--no-color` | Disable color output. |
| `--no-log-prefix` | Don't prefix lines with service name. |
| `-t`, `--timestamps` | Show timestamps for each log line. |
| `--index <n>` | When service has multiple replicas, select replica number (1-based). |

```bash
# View logs from ALL services
docker compose logs

# Follow ALL services logs in real-time
docker compose logs -f

# Follow a specific service
docker compose logs -f api

# Follow multiple services simultaneously
docker compose logs -f api worker

# Show last 50 lines from "api"
docker compose logs --tail 50 api

# Follow but start from last 20 lines
docker compose logs -f --tail 20 api

# Show logs from the last 30 minutes
docker compose logs --since 30m api

# Show logs with timestamps
docker compose logs -t api

# View logs for replica #2 (when scaled)
docker compose logs --index 2 api

# Show logs between 9AM and 10AM
docker compose logs --since 09:00 --until 10:00 api

# No service name prefix (useful for piping to grep)
docker compose logs --no-log-prefix api | grep "ERROR"
```

---

### 3.5 `docker compose exec` — Run command in a running container

```bash
docker compose exec [OPTIONS] SERVICE COMMAND [ARGS...]
```

| Flag | Description |
|------|-------------|
| `-it` | Interactive + TTY (combined `-i` and `-t`, use when opening a shell). |
| `-d`, `--detach` | Run command in the background. |
| `--index <n>` | When service has multiple replicas, select which one. |
| `-e KEY=VALUE` | Set additional environment variables. |
| `-u <user>` | Run as a specific user. |
| `-w <dir>` | Working directory inside the container. |
| `-T`, `--no-TTY` | Disable TTY allocation. Use in scripts/CI pipelines. |
| `--privileged` | Run with extended privileges. |

```bash
# Open a shell in the "app" service
docker compose exec app sh
docker compose exec app bash

# Open PostgreSQL prompt
docker compose exec db psql -U admin -d myapp

# Open Redis CLI
docker compose exec redis redis-cli

# Run command without TTY (for scripts)
docker compose exec -T app npm run migrate

# Run as root
docker compose exec -u root app sh

# Target replica #2 when scaled
docker compose exec --index 2 app sh

# View environment variables inside container
docker compose exec app env

# Read a config file
docker compose exec api cat /app/config.json
```

---

### 3.6 `docker compose run` — Run a one-off command in a new container

```bash
docker compose run [OPTIONS] SERVICE [COMMAND] [ARGS...]
```

> **Difference from `exec`**: `run` creates a **new** container; it does NOT use an existing running container.

| Flag | Description |
|------|-------------|
| `--rm` | Remove container after command completes. **Always use this.** |
| `-d`, `--detach` | Run in the background. |
| `-e KEY=VALUE` | Additional environment variable. |
| `-v SOURCE:TARGET` | Additional volume mount. |
| `-p HOST:CONTAINER` | Additional port mapping. |
| `--no-deps` | Don't start `depends_on` services. |
| `--entrypoint <cmd>` | Override entrypoint. |
| `-u <user>` | Run as specific user. |
| `-w <dir>` | Working directory. |
| `-T`, `--no-TTY` | Disable TTY. For scripts/CI. |
| `--name <name>` | Name the temporary container. |
| `--use-aliases` | Use service's network aliases. |

```bash
# Run database migration
docker compose run --rm app npm run migrate

# Run tests
docker compose run --rm app npm test

# Run tests with different env
docker compose run --rm -e NODE_ENV=test app npm test

# Open a temporary shell (without starting dependencies)
docker compose run --rm --no-deps app sh

# Open Django shell
docker compose run --rm web python manage.py shell

# Laravel artisan command
docker compose run --rm php php artisan migrate --seed
```

---

### 3.7 `docker compose ps` — View status

```bash
docker compose ps [OPTIONS] [SERVICE...]
```

| Flag | Description |
|------|-------------|
| `-a`, `--all` | Show stopped containers too. |
| `--services` | Only list service names. |
| `--filter <key=val>` | Filter by state. E.g. `status=running`. |
| `-q`, `--quiet` | Only show container IDs. |
| `--format <format>` | Output format: `table` (default) \| `json`. |

```bash
docker compose ps                     # All services
docker compose ps app                 # Only "app" service
docker compose ps -a                  # Include stopped containers
docker compose ps --format json       # JSON output
docker compose ps -q                  # IDs only
docker compose ps --filter status=running
```

---

### 3.8 `docker compose build` — Build images

```bash
docker compose build [OPTIONS] [SERVICE...]
```

| Flag | Description |
|------|-------------|
| `--no-cache` | Build from scratch, ignore cache. |
| `--pull` | Always pull newer base image before building. |
| `--push` | Push images after building. |
| `--build-arg KEY=VAL` | Pass build argument (overrides `args` in file). |
| `--ssh <id>[=<socket>]` | SSH agent for build. |
| `--progress <type>` | Progress display: `auto` \| `tty` \| `plain` \| `quiet`. |
| `-q`, `--quiet` | Suppress build output. |

```bash
docker compose build                  # Build all
docker compose build app              # Build only "app"
docker compose build --no-cache       # Rebuild from scratch
docker compose build --pull           # Always pull latest base
docker compose build --build-arg NODE_ENV=production
```

---

### 3.9 `docker compose stop` / `start` / `restart`

| Flag | Description |
|------|-------------|
| `-t <secs>` | Graceful shutdown timeout before SIGKILL. Default: 10s. |

```bash
docker compose stop                   # Stop all (keep containers)
docker compose stop app               # Stop "app" service
docker compose stop -t 30 app         # Wait 30s before force kill

docker compose start                  # Restart stopped containers
docker compose start app

docker compose restart                # Stop then start
docker compose restart -t 5 app       # 5s timeout when stopping
```

---

### 3.10 `docker compose pull`

| Flag | Description |
|------|-------------|
| `--ignore-pull-failures` | Ignore pull errors, continue with other services. |
| `--include-deps` | Also pull images for `depends_on` services. |
| `-q`, `--quiet` | Suppress progress output. |

```bash
docker compose pull                   # Pull all images
docker compose pull app db            # Pull specific services
docker compose pull --quiet
```

---

### 3.11 `docker compose config` — Validate and view config

| Flag | Description |
|------|-------------|
| `--services` | List service names only. |
| `--volumes` | List volume names only. |
| `--networks` | List network names only. |
| `--profiles` | List profiles only. |
| `-q`, `--quiet` | Validate only, no output (use in CI to check syntax). |
| `--format json` | Output as JSON instead of YAML. |
| `--resolve-image-digests` | Replace tags with digest hashes (reproducible builds). |
| `--hash <service>` | Print config hash for a specific service. |

```bash
docker compose config                 # View fully resolved config
docker compose config --services      # List service names
docker compose config --volumes       # List volumes
docker compose config -q              # Validate syntax only (exit 0 = OK)
```

---

### 3.12 Other Commands

```bash
# ── docker compose port ────────────────────────────────
# Show host port mapped to container port
docker compose port app 3000
# → 0.0.0.0:8080

# ── docker compose top ────────────────────────────────
# View running processes inside containers
docker compose top
docker compose top app

# ── docker compose events ─────────────────────────────
# Real-time Docker events (start/stop/die...)
docker compose events
docker compose events --json

# ── docker compose images ─────────────────────────────
# List images used by services
docker compose images
docker compose images -q       # IDs only

# ── docker compose cp ─────────────────────────────────
# Copy files between host and container
docker compose cp app:/app/logs ./logs        # Container → host
docker compose cp ./config.json app:/app/     # Host → container

# ── docker compose kill ───────────────────────────────
# Send signal to containers (stronger than stop)
docker compose kill                      # Default: SIGKILL
docker compose kill -s SIGTERM app       # Graceful shutdown signal
docker compose kill -s SIGUSR1 app       # Custom signal

# ── docker compose pause / unpause ────────────────────
# Freeze/unfreeze container (preserves state, stops accepting requests)
docker compose pause app
docker compose unpause app

# ── docker compose create ─────────────────────────────
# Create containers without starting them
docker compose create
docker compose create --no-recreate

# ── docker compose rm ─────────────────────────────────
# Remove stopped containers
docker compose rm                        # Interactive confirmation
docker compose rm -f                     # Force, no prompt
docker compose rm -f -v                  # Also remove anonymous volumes
docker compose rm -f app                 # Only remove "app" service

# ── Scaling (preferred way) ─────────────────────────────
docker compose up -d --scale app=5

---

## 4. Multiple Compose Files (Override Pattern)

```bash
# Apply overrides on top of base
docker compose -f docker-compose.yml -f docker-compose.dev.yml up -d
docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d
```

```yaml
# docker-compose.dev.yml - only overrides what differs
services:
  app:
    build:
      target: development
    volumes:
      - .:/app
      - /app/node_modules
    environment:
      NODE_ENV: development
    ports:
      - "9229:9229"
```

---

## 5. Profiles

```yaml
services:
  app:
    image: my-app
    # No profile = always starts

  swagger:
    image: swaggerapi/swagger-ui
    profiles:
      - dev     # Only with: docker compose --profile dev up

  monitoring:
    image: prom/prometheus
    profiles:
      - monitoring
```

```bash
docker compose --profile dev up -d
COMPOSE_PROFILES=dev,monitoring docker compose up -d
```

---

## 6. Production-Ready Example

```yaml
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

*Next: [../swarm/04-docker-swarm.en.md](../swarm/04-docker-swarm.en.md)*
