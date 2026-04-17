# ☸️ Kubernetes (K8s) - Container Orchestration Guide

> Version: Kubernetes 1.29 | Updated: 2026-04-17

---

## 1. What is Kubernetes?

Kubernetes (K8s) is Google's open-source container orchestration system. Compared to Docker Swarm, K8s is more powerful, more complex, and suited for large-scale systems.

### Swarm vs Kubernetes

| Criteria | Docker Swarm | Kubernetes |
|----------|-------------|------------|
| Complexity | Low | High |
| Features | Basic | Rich |
| Automation | Limited | Powerful |
| Self-healing | Basic | Advanced |
| Auto-scaling | Limited | Full HPA/VPA |
| Rolling updates | Yes | Yes (advanced) |
| Storage | Basic | Rich (CSI) |
| Networking | Overlay | CNI plugins |
| Load balancing | Ingress | Ingress + Service types |
| Learning curve | Easy | Steep |

---

## 2. Architecture

```
┌──────────────────────────────────────────────────────────┐
│                    CONTROL PLANE                          │
│  ┌─────────────┐  ┌──────────┐  ┌──────────────────────┐ │
│  │  API Server │  │   etcd   │  │  Controller Manager   │ │
│  └─────────────┘  └──────────┘  └──────────────────────┘ │
│  ┌─────────────────────────────────────────────────────┐  │
│  │                    Scheduler                         │  │
│  └─────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────┘
                          │
         ┌────────────────┴─────────────────┐
         ▼                                  ▼
┌─────────────────────┐          ┌─────────────────────┐
│      WORKER NODE 1  │          │      WORKER NODE 2  │
│  kubelet            │          │  kubelet            │
│  kube-proxy         │          │  kube-proxy         │
│  containerd         │          │  containerd         │
│  ┌──────┐ ┌──────┐  │          │  ┌──────┐ ┌──────┐  │
│  │ Pod  │ │ Pod  │  │          │  │ Pod  │ │ Pod  │  │
│  └──────┘ └──────┘  │          │  └──────┘ └──────┘  │
└─────────────────────┘          └─────────────────────┘
```

### Control Plane Components

| Component | Role |
|-----------|------|
| **kube-apiserver** | API gateway for all operations |
| **etcd** | Distributed key-value store (cluster state) |
| **kube-scheduler** | Assigns Pods to Nodes |
| **kube-controller-manager** | Manages controller loops |
| **cloud-controller-manager** | Cloud provider integration |

### Worker Node Components

| Component | Role |
|-----------|------|
| **kubelet** | Node agent, executes Pods |
| **kube-proxy** | Network proxy, manages Service rules |
| **Container Runtime** | containerd, CRI-O |

---

## 3. Installation & Setup

### kubectl CLI

```bash
# macOS
brew install kubectl

# Linux
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
chmod +x kubectl && sudo mv kubectl /usr/local/bin/

kubectl version --client
```

### Local: minikube

```bash
brew install minikube

minikube start \
  --driver=docker \
  --cpus=4 \
  --memory=8192 \
  --kubernetes-version=v1.29.0 \
  --nodes=2

minikube status
minikube dashboard
minikube stop
minikube delete
```

### Local: kind (Kubernetes in Docker)

```bash
brew install kind

cat > kind-config.yaml << EOF
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
  - role: worker
  - role: worker
EOF

kind create cluster --name dev --config kind-config.yaml
kind get clusters
kind delete cluster --name dev
```

---

## 4. Core Kubernetes Objects

### 4.1 Pod

```yaml
# pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-pod
  namespace: default
  labels:
    app: my-app
    version: v1
    environment: production
  annotations:
    description: "My application pod"
    prometheus.io/scrape: "true"
spec:
  restartPolicy: Always           # Always | OnFailure | Never
  terminationGracePeriodSeconds: 30
  serviceAccountName: my-service-account

  # Node selection
  nodeSelector:
    disk-type: ssd

  # Tolerations: allow running on tainted nodes
  tolerations:
    - key: "special"
      operator: "Equal"
      value: "true"
      effect: "NoSchedule"        # NoSchedule | PreferNoSchedule | NoExecute

  # Advanced placement rules
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
          - matchExpressions:
              - key: kubernetes.io/arch
                operator: In
                values: [amd64]
    podAntiAffinity:
      preferredDuringSchedulingIgnoredDuringExecution:
        - weight: 100
          podAffinityTerm:
            labelSelector:
              matchExpressions:
                - key: app
                  operator: In
                  values: [my-app]
            topologyKey: kubernetes.io/hostname

  # Init containers run before main containers
  initContainers:
    - name: init-db
      image: busybox:1.35
      command: ['sh', '-c', 'until nslookup db; do sleep 2; done']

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
      emptyDir: {}

  containers:
    - name: app
      image: my-app:v1.0
      imagePullPolicy: Always     # Always | IfNotPresent | Never

      ports:
        - name: http
          containerPort: 3000
        - name: metrics
          containerPort: 9090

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
              fieldPath: metadata.name   # Downward API

      envFrom:
        - configMapRef:
            name: my-config
        - secretRef:
            name: my-secret

      # Resource management
      resources:
        requests:           # Minimum guaranteed (used by scheduler)
          cpu: "250m"       # 250 millicores = 0.25 CPU
          memory: "128Mi"   # 128 Mebibytes
        limits:             # Maximum allowed
          cpu: "500m"
          memory: "512Mi"

      volumeMounts:
        - name: app-config
          mountPath: /app/config
          readOnly: true
        - name: app-data
          mountPath: /app/data

      # Liveness probe: is container alive?
      # On failure → restart container
      livenessProbe:
        httpGet:
          path: /health/live
          port: http
        initialDelaySeconds: 30   # Wait before first probe
        periodSeconds: 10         # Probe interval
        timeoutSeconds: 5         # Probe timeout
        failureThreshold: 3       # Failures before restart
        successThreshold: 1

      # Readiness probe: is container ready for traffic?
      # On failure → remove from Service endpoints
      readinessProbe:
        httpGet:
          path: /health/ready
          port: http
        initialDelaySeconds: 10
        periodSeconds: 5
        timeoutSeconds: 3
        failureThreshold: 3

      # Startup probe: for slow-starting containers
      # Overrides liveness during startup phase
      startupProbe:
        httpGet:
          path: /health/startup
          port: http
        failureThreshold: 30    # 30 * 10s = 300s max startup
        periodSeconds: 10

      # Container lifecycle hooks
      lifecycle:
        postStart:
          exec:
            command: ["/bin/sh", "-c", "echo started"]
        preStop:
          exec:
            command: ["/bin/sh", "-c", "sleep 5"]  # Graceful drain

      # Container security
      securityContext:
        runAsUser: 1001
        runAsGroup: 1001
        runAsNonRoot: true
        readOnlyRootFilesystem: true
        allowPrivilegeEscalation: false
        capabilities:
          drop: [ALL]
          add: [NET_BIND_SERVICE]

  # Pod-level security
  securityContext:
    fsGroup: 1001
```

```bash
# Pod commands
kubectl apply -f pod.yaml
kubectl get pods
kubectl get pods -n my-namespace
kubectl get pods -A                  # All namespaces
kubectl get pods -o wide             # More details (IP, Node)
kubectl get pods -o yaml
kubectl get pods -w                  # Watch for changes
kubectl describe pod my-pod          # Events + details
kubectl logs my-pod
kubectl logs -f my-pod               # Follow
kubectl logs --tail=100 my-pod
kubectl logs -c app my-pod           # Specific container
kubectl logs --previous my-pod       # Previous container logs
kubectl exec -it my-pod -- bash
kubectl exec -it my-pod -c app -- sh
kubectl port-forward pod/my-pod 3000:3000
kubectl cp my-pod:/app/logs ./logs
kubectl delete pod my-pod
kubectl get events --sort-by=.metadata.creationTimestamp
```

### 4.2 Deployment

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
  replicas: 3

  selector:
    matchLabels:
      app: my-app

  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1           # Max pods above replicas during update
      maxUnavailable: 0     # Max unavailable pods during update

  revisionHistoryLimit: 10
  progressDeadlineSeconds: 600
  minReadySeconds: 5        # Pod must be ready this long to be available

  template:
    metadata:
      labels:
        app: my-app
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
kubectl apply -f deployment.yaml
kubectl get deployments
kubectl rollout status deployment/my-app
kubectl rollout history deployment/my-app
kubectl rollout history deployment/my-app --revision=3
kubectl set image deployment/my-app app=my-app:v2.0
kubectl rollout undo deployment/my-app
kubectl rollout undo deployment/my-app --to-revision=2
kubectl scale deployment my-app --replicas=5
kubectl rollout pause deployment/my-app
kubectl rollout resume deployment/my-app
kubectl rollout restart deployment/my-app
```

### 4.3 Service Types

```yaml
# ClusterIP (default) - internal only
apiVersion: v1
kind: Service
metadata:
  name: my-service
spec:
  type: ClusterIP
  selector:
    app: my-app
  ports:
    - port: 80
      targetPort: 3000

---
# NodePort - expose externally via node port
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
      nodePort: 30080    # Range: 30000-32767

---
# LoadBalancer - cloud provider LB
apiVersion: v1
kind: Service
metadata:
  name: my-lb
spec:
  type: LoadBalancer
  selector:
    app: my-app
  ports:
    - port: 80
      targetPort: 3000
```

### 4.4 Ingress

```yaml
# ingress.yaml (requires Ingress Controller)
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: my-ingress
  annotations:
    kubernetes.io/ingress.class: nginx
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
    cert-manager.io/cluster-issuer: letsencrypt-prod
spec:
  tls:
    - hosts:
        - example.com
        - api.example.com
      secretName: my-tls-secret

  rules:
    - host: example.com
      http:
        paths:
          - path: /
            pathType: Prefix      # Prefix | Exact | ImplementationSpecific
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
  db_host: "postgres"
  db_port: "5432"
  nginx.conf: |
    server {
      listen 80;
      location / { proxy_pass http://app:3000; }
    }

---
# secret.yaml
apiVersion: v1
kind: Secret
metadata:
  name: my-secret
type: Opaque
stringData:           # Auto base64-encoded
  db-password: "password123"
  api-key: "myapikey123"
```

```bash
# Create from CLI
kubectl create configmap my-config \
  --from-literal=db_host=postgres \
  --from-file=nginx.conf=./nginx.conf

kubectl create secret generic my-secret \
  --from-literal=password=mypassword

kubectl create secret tls my-tls \
  --cert=./cert.pem \
  --key=./key.pem
```

### 4.6 PersistentVolume & PersistentVolumeClaim

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: my-pv
spec:
  capacity:
    storage: 10Gi
  accessModes:
    - ReadWriteOnce        # ReadWriteOnce | ReadOnlyMany | ReadWriteMany
  persistentVolumeReclaimPolicy: Retain  # Retain | Delete | Recycle
  storageClassName: standard
  hostPath:
    path: /data/my-app     # Local/dev only

---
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
  storageClassName: standard
```

---

## 5. HorizontalPodAutoscaler (HPA)

```yaml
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
          averageUtilization: 70    # Scale up when CPU > 70%
    - type: Resource
      resource:
        name: memory
        target:
          type: AverageValue
          averageValue: 400Mi
```

---

## 6. StatefulSet (for Databases)

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres
spec:
  serviceName: postgres-headless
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
  volumeClaimTemplates:      # Each pod gets its own PVC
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

## 7. Helm Package Manager

```bash
brew install helm

# Add repos
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update

# Install chart
helm install my-nginx bitnami/nginx

# Install with custom values
helm install my-app ./my-chart \
  -f values.yaml \
  -f values.prod.yaml \
  --set image.tag=v1.0 \
  --set replicas=3 \
  --namespace production

helm list
helm upgrade my-app ./my-chart -f values.yaml
helm rollback my-app 1
helm uninstall my-app
helm get values my-app
helm create my-chart
```

---

## 8. kubectl Cheatsheet

```bash
# Context
kubectl config get-contexts
kubectl config use-context my-cluster
kubectl config current-context

# Get resources
kubectl get all
kubectl get pods,svc,deploy
kubectl get pods -l app=my-app
kubectl get pods -o wide
kubectl get pod my-pod -o yaml
kubectl get pod my-pod -o jsonpath='{.status.podIP}'

# Apply / Create
kubectl apply -f manifest.yaml
kubectl apply -f ./k8s/
kubectl apply -k ./kustomize/

# Delete
kubectl delete -f manifest.yaml
kubectl delete pod my-pod
kubectl delete pod my-pod --grace-period=0 --force

# Debug
kubectl describe pod my-pod
kubectl logs my-pod -c container-name
kubectl exec -it my-pod -- bash
kubectl port-forward svc/my-service 8080:80

# Node management
kubectl get nodes
kubectl describe node my-node
kubectl top nodes              # Requires metrics-server
kubectl top pods
kubectl cordon my-node         # Stop scheduling new pods
kubectl drain my-node --ignore-daemonsets  # Evacuate pods
kubectl uncordon my-node       # Re-enable scheduling

# RBAC
kubectl get serviceaccounts
kubectl get roles,rolebindings
kubectl get clusterroles,clusterrolebindings
kubectl auth can-i create pods
kubectl auth can-i list pods --as user1

# Namespace
kubectl create namespace staging
kubectl apply -f deployment.yaml -n staging
kubectl config set-context --current --namespace=production
kubectl get all -n production
kubectl get pods -A
```

---

*Next: [../jenkins/07-jenkins.en.md](../jenkins/07-jenkins.en.md)*
