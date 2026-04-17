# ☸️ Kubernetes (K8s) - Container Orchestration

> Phiên bản: Kubernetes 1.29 | Cập nhật: 2026-04-17

---

## 1. Kubernetes là gì?

Kubernetes (K8s) là hệ thống orchestration container mã nguồn mở của Google. So với Docker Swarm, K8s mạnh hơn, phức tạp hơn và phù hợp với hệ thống lớn.

### So sánh: Docker Swarm vs Kubernetes

| Tiêu chí | Docker Swarm | Kubernetes |
|----------|-------------|------------|
| Độ phức tạp | Thấp | Cao |
| Tính năng | Cơ bản | Phong phú |
| Tự động hóa | Giới hạn | Mạnh mẽ |
| Self-healing | Cơ bản | Nâng cao |
| Auto-scaling | Giới hạn | Đầy đủ |
| Rolling updates | Có | Có (nâng cao) |
| Storage | Cơ bản | Phong phú |
| Networking | Overlay | CNI plugins |
| Load balancing | Ingress | Ingress + Service |
| Learning curve | Dễ | Khó |

---

## 2. Kiến trúc Kubernetes

```
┌──────────────────────────────────────────────────────────┐
│                    CONTROL PLANE                          │
│  ┌─────────────┐  ┌──────────┐  ┌──────────────────────┐ │
│  │  API Server │  │   etcd   │  │  Controller Manager   │ │
│  │  (kube-     │  │(database)│  │  (node, replication,  │ │
│  │  apiserver) │  │          │  │   deployment ctrl...)  │ │
│  └─────────────┘  └──────────┘  └──────────────────────┘ │
│  ┌─────────────────────────────────────────────────────┐  │
│  │              Scheduler (kube-scheduler)              │  │
│  └─────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────┘
                          │
              ┌───────────┴───────────┐
              ▼                       ▼
┌─────────────────────┐   ┌─────────────────────┐
│      WORKER NODE 1  │   │      WORKER NODE 2  │
│  ┌───────────────┐  │   │  ┌───────────────┐  │
│  │    kubelet    │  │   │  │    kubelet    │  │
│  ├───────────────┤  │   │  ├───────────────┤  │
│  │   kube-proxy  │  │   │  │   kube-proxy  │  │
│  ├───────────────┤  │   │  ├───────────────┤  │
│  │   Container   │  │   │  │   Container   │  │
│  │   Runtime     │  │   │  │   Runtime     │  │
│  │ (containerd)  │  │   │  │ (containerd)  │  │
│  └───────────────┘  │   │  └───────────────┘  │
│  ┌──────┐ ┌──────┐  │   │  ┌──────┐ ┌──────┐  │
│  │ Pod  │ │ Pod  │  │   │  │ Pod  │ │ Pod  │  │
│  └──────┘ └──────┘  │   │  └──────┘ └──────┘  │
└─────────────────────┘   └─────────────────────┘
```

### Các thành phần Control Plane

| Thành phần | Mô tả |
|-----------|-------|
| **kube-apiserver** | API gateway cho mọi operations |
| **etcd** | Database phân tán lưu trạng thái cluster |
| **kube-scheduler** | Phân công Pods đến Nodes |
| **kube-controller-manager** | Quản lý các controller loops |
| **cloud-controller-manager** | Tích hợp với cloud provider |

### Các thành phần Worker Node

| Thành phần | Mô tả |
|-----------|-------|
| **kubelet** | Agent trên mỗi node, thực thi Pods |
| **kube-proxy** | Network proxy, quản lý Service rules |
| **Container Runtime** | containerd, CRI-O... |

---

## 3. Cài đặt và Setup

### 3.1 Cài kubectl (CLI)

```bash
# macOS
brew install kubectl

# Linux
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
chmod +x kubectl
sudo mv kubectl /usr/local/bin/

# Kiểm tra
kubectl version --client
```

### 3.2 Local Development: minikube

```bash
# Cài minikube
brew install minikube   # macOS
# Linux: curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64

# Khởi động cluster local
minikube start \
  --driver=docker \
  --cpus=4 \
  --memory=8192 \
  --kubernetes-version=v1.29.0 \
  --nodes=2                  # Multi-node cluster

# Xem trạng thái
minikube status

# Dashboard UI
minikube dashboard

# Dừng cluster
minikube stop

# Xóa cluster
minikube delete
```

### 3.3 Local Development: kind (Kubernetes in Docker)

```bash
# Cài kind
brew install kind   # macOS

# Tạo cluster từ config
cat > kind-config.yaml << EOF
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
  - role: worker
  - role: worker
EOF

kind create cluster --name dev --config kind-config.yaml

# Liệt kê clusters
kind get clusters

# Xóa cluster
kind delete cluster --name dev
```

---

## 4. Các Object cơ bản trong Kubernetes

### 4.1 Pod - Đơn vị nhỏ nhất

Pod là wrapper của một hoặc nhiều containers, chia sẻ network và storage.

```yaml
# pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-pod                    # Tên pod
  namespace: default              # Namespace
  labels:                         # Labels (dùng để select)
    app: my-app
    version: v1
    environment: production
  annotations:                    # Annotations (metadata bổ sung)
    description: "My application pod"
    prometheus.io/scrape: "true"
    prometheus.io/port: "9090"
spec:
  # restartPolicy: Always | OnFailure | Never
  restartPolicy: Always

  # Thời gian chờ trước khi force kill
  terminationGracePeriodSeconds: 30

  # serviceAccountName: Service account để RBAC
  serviceAccountName: my-service-account

  # nodeSelector: Chọn node theo labels
  nodeSelector:
    disk-type: ssd

  # nodeName: Chọn node cụ thể (bypass scheduler)
  # nodeName: node1

  # tolerations: Cho phép chạy trên nodes có taints
  tolerations:
    - key: "special"
      operator: "Equal"
      value: "true"
      effect: "NoSchedule"

  # affinity: Quy tắc placement nâng cao
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
          - matchExpressions:
              - key: kubernetes.io/arch
                operator: In
                values:
                  - amd64
    podAntiAffinity:
      preferredDuringSchedulingIgnoredDuringExecution:
        - weight: 100
          podAffinityTerm:
            labelSelector:
              matchExpressions:
                - key: app
                  operator: In
                  values:
                    - my-app
            topologyKey: kubernetes.io/hostname

  # initContainers: Chạy trước containers chính
  initContainers:
    - name: init-db
      image: busybox:1.35
      command: ['sh', '-c', 'until nslookup db; do echo waiting; sleep 2; done']

  # volumes: Định nghĩa volumes
  volumes:
    - name: app-config
      configMap:
        name: my-config
    - name: app-secret
      secret:
        secretName: my-secret
    - name: app-data
      persistentVolumeClaim:
        claimName: my-pvc
    - name: shared-data
      emptyDir: {}       # Temporary, xóa khi pod xóa

  containers:
    - name: app                   # Tên container
      image: my-app:v1.0         # Image
      imagePullPolicy: Always     # Always | IfNotPresent | Never

      # ports: Khai báo ports (documentation only)
      ports:
        - name: http
          containerPort: 3000
          protocol: TCP
        - name: metrics
          containerPort: 9090

      # env: Biến môi trường
      env:
        - name: NODE_ENV
          value: production
        - name: DB_HOST
          valueFrom:
            configMapKeyRef:
              name: my-config
              key: db_host
        - name: DB_PASSWORD
          valueFrom:
            secretKeyRef:
              name: my-secret
              key: password
        - name: POD_NAME
          valueFrom:
            fieldRef:
              fieldPath: metadata.name    # Pod metadata
        - name: CPU_LIMIT
          valueFrom:
            resourceFieldRef:
              containerName: app
              resource: limits.cpu

      # envFrom: Load toàn bộ từ ConfigMap/Secret
      envFrom:
        - configMapRef:
            name: my-config
        - secretRef:
            name: my-secret

      # resources: Resource limits và requests
      resources:
        requests:          # Minimum đảm bảo (scheduler dùng để place pod)
          cpu: "250m"      # 250 millicores = 0.25 CPU
          memory: "128Mi"  # 128 Mebibytes
        limits:            # Maximum cho phép
          cpu: "500m"
          memory: "512Mi"

      # volumeMounts: Mount volumes vào container
      volumeMounts:
        - name: app-config
          mountPath: /app/config
          readOnly: true
        - name: app-secret
          mountPath: /app/secrets
          readOnly: true
        - name: app-data
          mountPath: /app/data
        - name: shared-data
          mountPath: /tmp/shared

      # livenessProbe: Kiểm tra container còn sống không
      # Nếu fail → restart container
      livenessProbe:
        httpGet:
          path: /health/live
          port: http
          httpHeaders:
            - name: X-Custom-Header
              value: Awesome
        initialDelaySeconds: 30  # Chờ 30s trước khi bắt đầu probe
        periodSeconds: 10        # Probe mỗi 10s
        timeoutSeconds: 5        # Timeout mỗi probe
        failureThreshold: 3      # Thất bại 3 lần → restart
        successThreshold: 1      # Thành công 1 lần → live

      # readinessProbe: Kiểm tra container sẵn sàng nhận traffic
      # Nếu fail → remove khỏi Service endpoints
      readinessProbe:
        httpGet:
          path: /health/ready
          port: http
        initialDelaySeconds: 10
        periodSeconds: 5
        timeoutSeconds: 3
        failureThreshold: 3

      # startupProbe: Probe khi container mới khởi động
      # Override livenessProbe trong giai đoạn startup
      startupProbe:
        httpGet:
          path: /health/startup
          port: http
        failureThreshold: 30     # 30 * 10s = 300s max startup time
        periodSeconds: 10

      # lifecycle: Hooks khi container start/stop
      lifecycle:
        postStart:
          exec:
            command: ["/bin/sh", "-c", "echo started > /tmp/started"]
        preStop:
          exec:
            command: ["/bin/sh", "-c", "sleep 5"]   # Graceful shutdown

      # securityContext: Bảo mật container
      securityContext:
        runAsUser: 1001
        runAsGroup: 1001
        runAsNonRoot: true
        readOnlyRootFilesystem: true
        allowPrivilegeEscalation: false
        capabilities:
          drop:
            - ALL
          add:
            - NET_BIND_SERVICE

      # command và args (override ENTRYPOINT và CMD)
      command: ["node"]
      args: ["dist/main.js", "--port=3000"]

      # workingDir
      workingDir: /app

  # securityContext ở cấp Pod
  securityContext:
    fsGroup: 1001              # Group cho volumes
    supplementalGroups: [1001]
    sysctls:
      - name: net.core.somaxconn
        value: "1024"
```

```bash
# Áp dụng file YAML
kubectl apply -f pod.yaml

# Xem pods
kubectl get pods
kubectl get pods -n my-namespace
kubectl get pods --all-namespaces
kubectl get pods -o wide          # Hiện thêm IP, Node
kubectl get pods -o yaml          # Output YAML đầy đủ
kubectl get pods -o json
kubectl get pods -w               # Watch (live update)

# Xem chi tiết pod
kubectl describe pod my-pod

# Xem logs
kubectl logs my-pod
kubectl logs -f my-pod            # Follow
kubectl logs --tail=100 my-pod
kubectl logs -c app my-pod        # Container cụ thể (multi-container pod)
kubectl logs --previous my-pod    # Logs từ container trước (đã restart)

# Exec vào pod
kubectl exec -it my-pod -- bash
kubectl exec -it my-pod -c app -- sh

# Port forwarding (debug)
kubectl port-forward pod/my-pod 3000:3000

# Copy files
kubectl cp my-pod:/app/logs ./logs
kubectl cp ./config.json my-pod:/app/config.json

# Xóa pod
kubectl delete pod my-pod
kubectl delete -f pod.yaml

# Xem events
kubectl get events
kubectl get events --sort-by=.metadata.creationTimestamp
```

### 4.2 Deployment - Quản lý Pods

```yaml
# deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
  namespace: production
  labels:
    app: my-app
spec:
  # replicas: Số pods muốn chạy
  replicas: 3

  # selector: Pods nào thuộc Deployment này
  selector:
    matchLabels:
      app: my-app

  # strategy: Chiến lược update
  strategy:
    type: RollingUpdate        # RollingUpdate | Recreate
    rollingUpdate:
      maxSurge: 1              # Số pod tối đa vượt quá replicas trong quá trình update
      maxUnavailable: 0        # Số pod tối đa không available trong quá trình update
      # maxSurge: 25%          # Hoặc dùng percentage
      # maxUnavailable: 25%

  # Số revision history giữ lại (để rollback)
  revisionHistoryLimit: 10

  # Thời gian coi là deployment thành công
  progressDeadlineSeconds: 600

  # minReadySeconds: Thời gian pod phải ready trước khi coi là available
  minReadySeconds: 5

  # template: Template cho Pods (giống Pod spec)
  template:
    metadata:
      labels:
        app: my-app
        version: v1.0
    spec:
      containers:
        - name: app
          image: my-app:v1.0
          ports:
            - containerPort: 3000
          resources:
            requests:
              cpu: "100m"
              memory: "128Mi"
            limits:
              cpu: "500m"
              memory: "512Mi"
          readinessProbe:
            httpGet:
              path: /health
              port: 3000
            initialDelaySeconds: 10
            periodSeconds: 5
```

```bash
# Các lệnh Deployment
kubectl apply -f deployment.yaml
kubectl get deployments
kubectl get deploy

# Xem rollout status
kubectl rollout status deployment/my-app

# Xem rollout history
kubectl rollout history deployment/my-app
kubectl rollout history deployment/my-app --revision=3

# Cập nhật image
kubectl set image deployment/my-app app=my-app:v2.0

# Rollback
kubectl rollout undo deployment/my-app
kubectl rollout undo deployment/my-app --to-revision=2

# Scale
kubectl scale deployment my-app --replicas=5

# Pause/Resume rollout
kubectl rollout pause deployment/my-app
kubectl rollout resume deployment/my-app

# Restart pods (rolling restart)
kubectl rollout restart deployment/my-app
```

### 4.3 Service - Expose Pods

```yaml
# service.yaml
apiVersion: v1
kind: Service
metadata:
  name: my-service
  namespace: production
spec:
  # type: ClusterIP | NodePort | LoadBalancer | ExternalName
  type: ClusterIP      # Default, chỉ accessible trong cluster

  # selector: Pods nào nhận traffic từ Service này
  selector:
    app: my-app

  ports:
    - name: http
      port: 80           # Port của Service
      targetPort: 3000   # Port của Container
      protocol: TCP

  # sessionAffinity: None | ClientIP
  sessionAffinity: None
```

```yaml
# NodePort: Expose ra ngoài qua port của Node
apiVersion: v1
kind: Service
metadata:
  name: my-nodeport
spec:
  type: NodePort
  selector:
    app: my-app
  ports:
    - port: 80
      targetPort: 3000
      nodePort: 30080    # Range: 30000-32767 (tự chọn hoặc để K8s tự assign)
```

```yaml
# LoadBalancer: Tích hợp với cloud provider LB
apiVersion: v1
kind: Service
metadata:
  name: my-lb
  annotations:
    service.beta.kubernetes.io/aws-load-balancer-type: nlb
spec:
  type: LoadBalancer
  selector:
    app: my-app
  ports:
    - port: 80
      targetPort: 3000
  loadBalancerIP: ""    # External IP cụ thể (nếu có)
```

### 4.4 Ingress - HTTP Routing

```yaml
# ingress.yaml (cần Ingress Controller: nginx, traefik, etc.)
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: my-ingress
  annotations:
    kubernetes.io/ingress.class: nginx
    nginx.ingress.kubernetes.io/rewrite-target: /
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
    cert-manager.io/cluster-issuer: letsencrypt-prod
spec:
  tls:
    - hosts:
        - example.com
        - api.example.com
      secretName: my-tls-secret    # TLS cert secret

  rules:
    - host: example.com
      http:
        paths:
          - path: /
            pathType: Prefix       # Prefix | Exact | ImplementationSpecific
            backend:
              service:
                name: my-web-service
                port:
                  number: 80

    - host: api.example.com
      http:
        paths:
          - path: /v1
            pathType: Prefix
            backend:
              service:
                name: my-api-service
                port:
                  number: 80
```

### 4.5 ConfigMap & Secret

```yaml
# configmap.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: my-config
data:
  # Key-value pairs
  db_host: "postgres"
  db_port: "5432"
  app_env: "production"

  # Multi-line values (config files)
  nginx.conf: |
    server {
      listen 80;
      server_name example.com;
      location / {
        proxy_pass http://app:3000;
      }
    }
```

```yaml
# secret.yaml
apiVersion: v1
kind: Secret
metadata:
  name: my-secret
type: Opaque    # Opaque | kubernetes.io/tls | kubernetes.io/dockerconfigjson
data:
  # Phải encode base64: echo -n "password123" | base64
  password: cGFzc3dvcmQxMjM=
  api-key: bXlhcGlrZXkxMjM=
stringData:           # Tự động encode base64
  db-password: "password123"
  api-key: "myapikey123"
```

```bash
# Tạo ConfigMap từ CLI
kubectl create configmap my-config \
  --from-literal=db_host=postgres \
  --from-literal=db_port=5432 \
  --from-file=nginx.conf=./nginx.conf

# Tạo Secret từ CLI
kubectl create secret generic my-secret \
  --from-literal=password=mypassword \
  --from-file=cert=./ssl.crt

# TLS secret
kubectl create secret tls my-tls \
  --cert=./cert.pem \
  --key=./key.pem
```

### 4.6 PersistentVolume & PersistentVolumeClaim

```yaml
# persistent-volume.yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: my-pv
spec:
  capacity:
    storage: 10Gi
  accessModes:
    - ReadWriteOnce      # ReadWriteOnce | ReadOnlyMany | ReadWriteMany
  persistentVolumeReclaimPolicy: Retain  # Retain | Delete | Recycle
  storageClassName: standard
  hostPath:              # Chỉ dùng cho local/dev
    path: /data/my-app

---
# persistent-volume-claim.yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: my-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 5Gi
  storageClassName: standard    # Phải khớp với PV
```

### 4.7 Namespace

```yaml
# namespace.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: production
  labels:
    environment: production
```

```bash
# Tạo namespace
kubectl create namespace staging

# Chạy trong namespace cụ thể
kubectl apply -f deployment.yaml -n staging

# Đặt namespace mặc định
kubectl config set-context --current --namespace=production

# Xem tất cả resources trong namespace
kubectl get all -n production

# Xem all namespaces
kubectl get pods --all-namespaces
kubectl get pods -A
```

---

## 5. HorizontalPodAutoscaler (HPA)

```yaml
# hpa.yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: my-app-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: my-app
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70    # Scale up khi CPU > 70%
    - type: Resource
      resource:
        name: memory
        target:
          type: AverageValue
          averageValue: 400Mi       # Scale up khi memory > 400Mi
```

```bash
# Theo dõi HPA
kubectl get hpa
kubectl describe hpa my-app-hpa
```

---

## 6. StatefulSet (cho databases)

```yaml
# statefulset.yaml - Dùng cho apps có state (DB, Kafka...)
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres
spec:
  serviceName: postgres-headless    # Headless service
  replicas: 3
  selector:
    matchLabels:
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
    spec:
      containers:
        - name: postgres
          image: postgres:16-alpine
          env:
            - name: POSTGRES_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: postgres-secret
                  key: password
          volumeMounts:
            - name: data
              mountPath: /var/lib/postgresql/data
  volumeClaimTemplates:           # Mỗi pod có PVC riêng
    - metadata:
        name: data
      spec:
        accessModes: ["ReadWriteOnce"]
        storageClassName: standard
        resources:
          requests:
            storage: 10Gi
```

---

## 7. Helm - Package Manager cho K8s

```bash
# Cài Helm
brew install helm

# Thêm repo
helm repo add stable https://charts.helm.sh/stable
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update

# Tìm kiếm chart
helm search repo nginx

# Cài chart
helm install my-nginx bitnami/nginx

# Cài với custom values
helm install my-app ./my-chart \
  -f values.yaml \
  -f values.prod.yaml \
  --set image.tag=v1.0 \
  --set replicas=3 \
  --namespace production

# Xem releases
helm list
helm list -n production

# Upgrade release
helm upgrade my-app ./my-chart -f values.yaml

# Rollback
helm rollback my-app 1

# Xóa release
helm uninstall my-app

# Xem values của release
helm get values my-app

# Tạo chart mới
helm create my-chart
```

---

## 8. kubectl cheatsheet

```bash
# ── CONTEXT ────────────────────────────────────────────
kubectl config get-contexts
kubectl config use-context my-cluster
kubectl config current-context

# ── GET ─────────────────────────────────────────────────
kubectl get all                        # Tất cả resources
kubectl get pods,svc,deploy            # Nhiều loại cùng lúc
kubectl get pods -l app=my-app         # Filter theo label
kubectl get pods -o wide               # Nhiều thông tin hơn
kubectl get pod my-pod -o yaml         # YAML output
kubectl get pod my-pod -o jsonpath='{.status.podIP}'  # JSONPath

# ── APPLY / CREATE ──────────────────────────────────────
kubectl apply -f manifest.yaml         # Apply (create hoặc update)
kubectl apply -f ./k8s/                # Apply cả thư mục
kubectl apply -k ./kustomize/          # Apply với Kustomize
kubectl create -f manifest.yaml        # Chỉ create (lỗi nếu đã tồn tại)

# ── DELETE ──────────────────────────────────────────────
kubectl delete -f manifest.yaml
kubectl delete pod my-pod
kubectl delete pod my-pod --grace-period=0 --force  # Force delete

# ── DEBUG ───────────────────────────────────────────────
kubectl describe pod my-pod            # Xem events và chi tiết
kubectl logs my-pod -c container-name
kubectl exec -it my-pod -- bash
kubectl port-forward svc/my-service 8080:80
kubectl proxy                          # Proxy đến API server

# ── NODE ────────────────────────────────────────────────
kubectl get nodes
kubectl describe node my-node
kubectl top nodes                      # CPU/Memory usage (cần metrics-server)
kubectl top pods
kubectl cordon my-node                 # Ngừng schedule pods mới
kubectl drain my-node --ignore-daemonsets  # Evacuate pods
kubectl uncordon my-node               # Cho phép schedule lại

# ── RBAC ────────────────────────────────────────────────
kubectl get serviceaccounts
kubectl get roles
kubectl get rolebindings
kubectl get clusterroles
kubectl get clusterrolebindings
kubectl auth can-i create pods
kubectl auth can-i list pods --as user1
```

---

*Tài liệu tiếp theo: [../jenkins/07-jenkins.vi.md](../jenkins/07-jenkins.vi.md)*
