# 🔧 Jenkins CI/CD - Tự Động Hóa Deployment

> Phiên bản: Jenkins LTS 2.440 | Cập nhật: 2026-04-17

---

## 1. Jenkins là gì?

Jenkins là công cụ automation server mã nguồn mở, dùng để xây dựng **CI/CD pipelines** (Continuous Integration / Continuous Deployment).

### CI/CD Flow

```
Code Push (Git)
      │
      ▼
┌─────────────┐     ┌──────────────┐     ┌──────────────┐
│   Jenkins   │────►│   Build &    │────►│    Test      │
│   Trigger   │     │   Compile    │     │  (Unit/E2E)  │
└─────────────┘     └──────────────┘     └──────┬───────┘
                                                 │
                                          ┌──────▼───────┐
                                          │  Docker Build │
                                          │  & Push       │
                                          └──────┬───────┘
                                                 │
                         ┌───────────────────────┼────────────────┐
                         ▼                       ▼                ▼
                  ┌─────────────┐       ┌──────────────┐  ┌─────────────┐
                  │   Deploy    │       │    Deploy    │  │   Deploy   │
                  │ (Staging)   │       │ (Production) │  │   (K8s)    │
                  └─────────────┘       └──────────────┘  └─────────────┘
```

---

## 2. Cài đặt Jenkins

### 2.1 Cài Jenkins bằng Docker (Khuyên dùng)

```bash
# Tạo volume để dữ liệu Jenkins tồn tại
docker volume create jenkins-data

# Chạy Jenkins
docker run -d \
  --name jenkins \
  --restart unless-stopped \
  -p 8080:8080 \
  -p 50000:50000 \
  -v jenkins-data:/var/jenkins_home \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -e JAVA_OPTS="-Xmx2g -Xms512m" \
  jenkins/jenkins:lts-jdk17

# Port 8080: Web UI
# Port 50000: Jenkins agent connections

# Lấy mật khẩu admin ban đầu
docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
```

### 2.2 Dockerfile Jenkins tùy chỉnh

```dockerfile
# Dockerfile.jenkins
FROM jenkins/jenkins:lts-jdk17

# Cài plugins tự động khi build
COPY plugins.txt /usr/share/jenkins/ref/plugins.txt
RUN jenkins-plugin-cli --plugin-file /usr/share/jenkins/ref/plugins.txt

# Cài Docker CLI trong Jenkins container
USER root
RUN apt-get update && \
    apt-get install -y docker.io docker-compose-plugin && \
    usermod -aG docker jenkins

# Cài kubectl
RUN curl -LO "https://dl.k8s.io/release/stable.txt" && \
    curl -LO "https://dl.k8s.io/release/$(cat stable.txt)/bin/linux/amd64/kubectl" && \
    chmod +x kubectl && \
    mv kubectl /usr/local/bin/

# Cài Node.js
RUN curl -fsSL https://deb.nodesource.com/setup_20.x | bash - && \
    apt-get install -y nodejs

USER jenkins
```

```
# plugins.txt - Danh sách plugins
git
github
docker-workflow
pipeline-stage-view
blueocean
credentials-binding
ssh-agent
kubernetes
slack
email-ext
build-timeout
timestamper
ansicolor
```

### 2.3 Jenkins với Docker Compose

```yaml
# docker-compose.jenkins.yml
services:
  jenkins:
    build:
      context: .
      dockerfile: Dockerfile.jenkins
    container_name: jenkins
    restart: unless-stopped
    ports:
      - "8080:8080"
      - "50000:50000"
    volumes:
      - jenkins-data:/var/jenkins_home
      - /var/run/docker.sock:/var/run/docker.sock
    environment:
      JAVA_OPTS: "-Xmx2g -Xms512m -Djenkins.install.runSetupWizard=false"
      JENKINS_OPTS: "--httpPort=8080"
    networks:
      - jenkins-net

volumes:
  jenkins-data:

networks:
  jenkins-net:
    driver: bridge
```

---

## 3. Jenkinsfile - Pipeline as Code

### 3.1 Cấu trúc Pipeline

Jenkins Pipeline có 2 loại:
- **Declarative Pipeline**: Cú pháp đơn giản, có cấu trúc rõ ràng (khuyên dùng)
- **Scripted Pipeline**: Dùng Groovy thuần, linh hoạt hơn

```groovy
// Jenkinsfile - Declarative Pipeline
pipeline {
    // ── AGENT ──────────────────────────────────────────
    // agent: Nơi pipeline chạy
    agent any              // Chạy trên bất kỳ agent nào
    // agent none           // Không có agent mặc định (dùng trong stages)
    // agent {
    //   label 'docker'     // Agent có label cụ thể
    // }
    // agent {
    //   docker {
    //     image 'node:20-alpine'
    //     args '-v /tmp:/tmp'
    //   }
    // }

    // ── OPTIONS ────────────────────────────────────────
    options {
        buildDiscarder(logRotator(numToKeepStr: '10'))    // Giữ 10 builds gần nhất
        timeout(time: 30, unit: 'MINUTES')               // Timeout toàn bộ pipeline
        timestamps()                                      // Thêm timestamp vào logs
        ansiColor('xterm')                               // Màu sắc trong logs
        disableConcurrentBuilds()                        // Không chạy song song
        retry(3)                                          // Retry toàn bộ pipeline
    }

    // ── PARAMETERS ────────────────────────────────────
    parameters {
        string(name: 'BRANCH', defaultValue: 'main', description: 'Branch to build')
        booleanParam(name: 'DEPLOY_PROD', defaultValue: false, description: 'Deploy to production?')
        choice(name: 'ENVIRONMENT', choices: ['staging', 'production'], description: 'Target environment')
        password(name: 'DEPLOY_KEY', defaultValue: '', description: 'Deploy key')
    }

    // ── ENVIRONMENT ────────────────────────────────────
    environment {
        // Biến tĩnh
        APP_NAME = 'my-app'
        DOCKER_REGISTRY = 'registry.example.com'
        K8S_NAMESPACE = 'production'

        // Từ Jenkins Credentials Store
        DOCKER_CREDENTIALS = credentials('docker-registry-creds')
        // → Tự tạo: DOCKER_CREDENTIALS_USR, DOCKER_CREDENTIALS_PSW
        SSH_KEY = credentials('production-ssh-key')
        KUBE_CONFIG = credentials('kube-config')

        // Dynamic (từ git)
        GIT_COMMIT_SHORT = sh(script: "git rev-parse --short HEAD", returnStdout: true).trim()
        IMAGE_TAG = "${APP_NAME}:${GIT_COMMIT_SHORT}-${BUILD_NUMBER}"
    }

    // ── TRIGGERS ───────────────────────────────────────
    triggers {
        pollSCM('H/5 * * * *')    // Poll git mỗi 5 phút
        // cron('0 2 * * *')      // Chạy lúc 2AM hàng ngày
        // githubPush()           // Trigger khi có git push (cần plugin)
    }

    // ── TOOLS ──────────────────────────────────────────
    tools {
        nodejs 'NodeJS-20'         // Tool được cấu hình trong Jenkins
        // maven 'Maven-3.9'
        // jdk 'JDK-17'
    }

    // ── STAGES ─────────────────────────────────────────
    stages {

        stage('🔍 Checkout') {
            steps {
                checkout([
                    $class: 'GitSCM',
                    branches: [[name: "*/${params.BRANCH}"]],
                    extensions: [
                        [$class: 'CleanCheckout'],
                        [$class: 'CloneOption', depth: 1, shallow: true]
                    ],
                    userRemoteConfigs: [[
                        url: 'https://github.com/org/repo.git',
                        credentialsId: 'github-credentials'
                    ]]
                ])

                // Hoặc đơn giản hơn (nếu config trong Jenkins job)
                // checkout scm
            }
        }

        stage('📦 Install Dependencies') {
            steps {
                sh 'npm ci'
            }
        }

        stage('🔎 Code Quality') {
            parallel {
                stage('Lint') {
                    steps {
                        sh 'npm run lint'
                    }
                }
                stage('Type Check') {
                    steps {
                        sh 'npm run type-check'
                    }
                }
                stage('Security Audit') {
                    steps {
                        sh 'npm audit --audit-level=high'
                    }
                }
            }
        }

        stage('🧪 Tests') {
            steps {
                sh 'npm test -- --coverage --ci'
            }
            post {
                always {
                    // Publish test results
                    junit 'coverage/junit.xml'
                    publishHTML([
                        allowMissing: false,
                        alwaysLinkToLastBuild: true,
                        keepAll: true,
                        reportDir: 'coverage',
                        reportFiles: 'index.html',
                        reportName: 'Coverage Report'
                    ])
                }
            }
        }

        stage('🏗️ Build') {
            steps {
                sh 'npm run build'
            }
        }

        stage('🐳 Docker Build & Push') {
            steps {
                script {
                    // Login to registry
                    sh """
                        echo "${DOCKER_CREDENTIALS_PSW}" | \
                        docker login ${DOCKER_REGISTRY} \
                            -u "${DOCKER_CREDENTIALS_USR}" \
                            --password-stdin
                    """

                    // Build image
                    sh """
                        docker build \
                            --build-arg BUILD_NUMBER=${BUILD_NUMBER} \
                            --build-arg GIT_COMMIT=${GIT_COMMIT_SHORT} \
                            --cache-from ${DOCKER_REGISTRY}/${IMAGE_TAG}:latest \
                            -t ${DOCKER_REGISTRY}/${IMAGE_TAG} \
                            -t ${DOCKER_REGISTRY}/${APP_NAME}:latest \
                            .
                    """

                    // Push image
                    sh """
                        docker push ${DOCKER_REGISTRY}/${IMAGE_TAG}
                        docker push ${DOCKER_REGISTRY}/${APP_NAME}:latest
                    """
                }
            }
        }

        stage('🚀 Deploy to Staging') {
            when {
                branch 'develop'       // Chỉ chạy trên branch develop
            }
            steps {
                sshagent(['staging-ssh-key']) {
                    sh """
                        ssh -o StrictHostKeyChecking=no user@staging.server.com \\
                        "cd /opt/my-app && \
                         docker compose pull && \
                         docker compose up -d --no-deps app"
                    """
                }
            }
        }

        stage('🏭 Deploy to Production') {
            when {
                allOf {
                    branch 'main'                          // Branch main
                    expression { params.DEPLOY_PROD }     // Và param DEPLOY_PROD = true
                }
            }

            // Yêu cầu manual approval
            input {
                message "Deploy to PRODUCTION?"
                ok "Yes, deploy!"
                submitter "admin,devops-team"
                parameters {
                    string(name: 'REASON', description: 'Reason for deployment')
                }
            }

            steps {
                script {
                    // Deploy lên Docker Swarm
                    sshagent(['production-ssh-key']) {
                        sh """
                            ssh -o StrictHostKeyChecking=no user@prod.server.com \\
                            "docker service update \\
                                --image ${DOCKER_REGISTRY}/${IMAGE_TAG} \\
                                --update-parallelism 1 \\
                                --update-delay 10s \\
                                my-stack_app"
                        """
                    }

                    // Hoặc deploy lên Kubernetes
                    withKubeConfig([credentialsId: 'kube-config']) {
                        sh """
                            kubectl set image deployment/my-app \
                                app=${DOCKER_REGISTRY}/${IMAGE_TAG} \
                                -n ${K8S_NAMESPACE}

                            kubectl rollout status deployment/my-app \
                                -n ${K8S_NAMESPACE} \
                                --timeout=5m
                        """
                    }
                }
            }
        }

        stage('✅ Smoke Tests') {
            when {
                branch 'main'
            }
            steps {
                sh """
                    sleep 30  # Chờ app khởi động
                    curl -f https://example.com/health || exit 1
                    curl -f https://api.example.com/health || exit 1
                """
            }
        }
    }

    // ── POST ────────────────────────────────────────────
    post {
        always {
            // Luôn chạy dù thành công hay thất bại
            cleanWs()   // Xóa workspace

            // Docker cleanup
            sh 'docker system prune -f --filter "until=24h"'
        }

        success {
            slackSend(
                channel: '#deployments',
                color: 'good',
                message: "✅ *${APP_NAME}* - Build #${BUILD_NUMBER} deployed successfully!\nBranch: `${BRANCH_NAME}`\nImage: `${IMAGE_TAG}`"
            )
            emailext(
                to: 'team@example.com',
                subject: "✅ Build #${BUILD_NUMBER} Success - ${APP_NAME}",
                body: "Deployment successful!"
            )
        }

        failure {
            slackSend(
                channel: '#deployments',
                color: 'danger',
                message: "❌ *${APP_NAME}* - Build #${BUILD_NUMBER} FAILED!\nBranch: `${BRANCH_NAME}`\nCheck: ${BUILD_URL}"
            )
        }

        unstable {
            slackSend(
                channel: '#deployments',
                color: 'warning',
                message: "⚠️ *${APP_NAME}* - Build #${BUILD_NUMBER} is UNSTABLE!"
            )
        }

        changed {
            // Chạy khi trạng thái build thay đổi (fail→success hoặc ngược lại)
            echo "Build status changed!"
        }
    }
}
```

---

## 4. Jenkins Credentials Management

```groovy
// Sử dụng credentials trong pipeline

// 1. Username + Password
withCredentials([usernamePassword(
    credentialsId: 'my-credentials',
    usernameVariable: 'USER',
    passwordVariable: 'PASS'
)]) {
    sh 'echo $USER $PASS'   // Giá trị được mask trong logs
}

// 2. Secret text
withCredentials([string(credentialsId: 'api-key', variable: 'API_KEY')]) {
    sh 'curl -H "Authorization: Bearer $API_KEY" https://api.example.com'
}

// 3. SSH Key
sshagent(['my-ssh-key']) {
    sh 'ssh user@server.com "ls"'
}

// 4. File
withCredentials([file(credentialsId: 'kube-config', variable: 'KUBECONFIG')]) {
    sh 'kubectl get pods --kubeconfig=$KUBECONFIG'
}

// 5. Certificate
withCredentials([certificate(
    credentialsId: 'my-cert',
    keystoreVariable: 'KEYSTORE',
    passwordVariable: 'KEYSTORE_PASSWORD'
)]) {
    sh './deploy.sh'
}
```

---

## 5. Shared Library

```
jenkins-shared-library/
├── vars/
│   ├── deployToSwarm.groovy    # Global variable/function
│   └── sendSlack.groovy
├── src/
│   └── org/example/
│       └── GitHelper.groovy    # Groovy classes
└── resources/
    └── scripts/
        └── deploy.sh
```

```groovy
// vars/deployToSwarm.groovy
def call(Map config) {
    def serviceName = config.serviceName
    def image = config.image
    def host = config.host
    def sshKey = config.sshKey ?: 'production-ssh-key'

    sshagent([sshKey]) {
        sh """
            ssh -o StrictHostKeyChecking=no deploy@${host} \\
            "docker service update \\
                --image ${image} \\
                --update-parallelism 1 \\
                --update-delay 10s \\
                ${serviceName}"
        """
    }
}
```

```groovy
// Jenkinsfile sử dụng Shared Library
@Library('jenkins-shared-library') _

pipeline {
    agent any
    stages {
        stage('Deploy') {
            steps {
                deployToSwarm(
                    serviceName: 'my-stack_app',
                    image: 'registry.example.com/my-app:v1.0',
                    host: 'prod.example.com'
                )
            }
        }
    }
}
```

---

## 6. Jenkins với Docker Agent (Dynamically Provisioned)

```groovy
// Pipeline chạy trong Docker container
pipeline {
    agent {
        docker {
            image 'node:20-alpine'
            args '-v /tmp:/tmp --network host'
        }
    }
    stages {
        stage('Test') {
            steps {
                sh 'node --version'
                sh 'npm test'
            }
        }
    }
}

// Multi-stage với agent khác nhau
pipeline {
    agent none
    stages {
        stage('Build') {
            agent {
                docker { image 'node:20-alpine' }
            }
            steps {
                sh 'npm ci && npm run build'
                stash includes: 'dist/**', name: 'build-artifacts'
            }
        }
        stage('Docker Build') {
            agent {
                label 'docker-builder'    // Node có Docker
            }
            steps {
                unstash 'build-artifacts'
                sh 'docker build -t my-app .'
            }
        }
    }
}
```

---

## 7. Jenkins + Docker Swarm CI/CD Workflow

```groovy
// Jenkinsfile.swarm - Complete CI/CD cho Swarm
pipeline {
    agent any

    environment {
        REGISTRY = 'registry.example.com'
        APP = 'my-app'
        STACK = 'production'
        MANAGER_HOST = 'manager.example.com'
        IMAGE = "${REGISTRY}/${APP}:${BUILD_NUMBER}"
    }

    stages {
        stage('Build & Test') {
            steps {
                sh 'docker build -t ${IMAGE} --target test .'
                sh 'docker run --rm ${IMAGE} npm test'
            }
        }

        stage('Build Production Image') {
            steps {
                sh 'docker build -t ${IMAGE} --target production .'
                sh 'docker push ${IMAGE}'
            }
        }

        stage('Deploy to Swarm') {
            steps {
                sshagent(['swarm-manager-key']) {
                    sh """
                        # Copy stack file lên manager
                        scp docker-stack.yml deploy@${MANAGER_HOST}:/tmp/

                        # Deploy stack
                        ssh deploy@${MANAGER_HOST} \\
                        "IMAGE=${IMAGE} docker stack deploy \\
                            -c /tmp/docker-stack.yml \\
                            --with-registry-auth \\
                            ${STACK}"

                        # Chờ và kiểm tra deployment
                        ssh deploy@${MANAGER_HOST} \\
                        "timeout 300 bash -c 'until docker service ls --filter name=${STACK}_app | grep -q \" 3/3 \"; do sleep 5; done'"
                    """
                }
            }
        }
    }
}
```

---

## 8. Jenkins + Kubernetes CI/CD

```groovy
// Jenkinsfile.k8s - Complete CI/CD cho K8s
pipeline {
    agent {
        kubernetes {
            label 'jenkins-agent'
            yaml """
apiVersion: v1
kind: Pod
spec:
  containers:
    - name: docker
      image: docker:24-dind
      securityContext:
        privileged: true
    - name: kubectl
      image: bitnami/kubectl:latest
      command: ['cat']
      tty: true
    - name: node
      image: node:20-alpine
      command: ['cat']
      tty: true
"""
        }
    }

    stages {
        stage('Test') {
            steps {
                container('node') {
                    sh 'npm ci && npm test'
                }
            }
        }

        stage('Build & Push') {
            steps {
                container('docker') {
                    sh '''
                        docker build -t ${IMAGE} .
                        docker push ${IMAGE}
                    '''
                }
            }
        }

        stage('Deploy') {
            steps {
                container('kubectl') {
                    withKubeConfig([credentialsId: 'kube-config']) {
                        sh '''
                            kubectl set image deployment/my-app app=${IMAGE} -n production
                            kubectl rollout status deployment/my-app -n production --timeout=5m
                        '''
                    }
                }
            }
        }
    }
}
```

---

## 9. Best Practices

### Pipeline as Code
- ✅ Luôn lưu Jenkinsfile trong source code repository
- ✅ Dùng version control cho pipeline definitions
- ✅ Sử dụng Shared Library cho code tái sử dụng

### Security
- ✅ Không hardcode credentials trong Jenkinsfile
- ✅ Dùng Jenkins Credentials Store
- ✅ Dùng `withCredentials` để inject secrets
- ✅ Giới hạn permissions cho Jenkins agents
- ✅ Bật Matrix-based security

### Performance
- ✅ Dùng parallel stages khi có thể
- ✅ Sử dụng Docker layer caching
- ✅ Stash/unstash artifacts giữa stages
- ✅ Dọn dẹp workspace sau build

### Reliability
- ✅ Đặt timeout cho mỗi stage và toàn bộ pipeline
- ✅ Thêm retry logic cho flaky tests
- ✅ Smoke tests sau deployment
- ✅ Có rollback strategy

---

*Kết thúc bộ tài liệu. Xem [README.md](../README.md) để điều hướng.*
