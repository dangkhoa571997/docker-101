# 🔧 Jenkins CI/CD - Automation & Pipeline Reference

> Version: Jenkins LTS 2.440 | Updated: 2026-04-17

---

## 1. What is Jenkins?

Jenkins is an open-source automation server used to build **CI/CD pipelines** (Continuous Integration / Continuous Deployment).

### CI/CD Flow

```
Code Push → Trigger → Build → Test → Docker Build → Push → Deploy → Smoke Test
```

---

## 2. Installation

### Using Docker (Recommended)

```bash
docker volume create jenkins-data

docker run -d \
  --name jenkins \
  --restart unless-stopped \
  -p 8080:8080 \
  -p 50000:50000 \
  -v jenkins-data:/var/jenkins_home \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -e JAVA_OPTS="-Xmx2g -Xms512m" \
  jenkins/jenkins:lts-jdk17

# Get initial admin password
docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
```

### Custom Dockerfile

```dockerfile
FROM jenkins/jenkins:lts-jdk17

COPY plugins.txt /usr/share/jenkins/ref/plugins.txt
RUN jenkins-plugin-cli --plugin-file /usr/share/jenkins/ref/plugins.txt

USER root

# Install Docker CLI
RUN apt-get update && \
    apt-get install -y docker.io docker-compose-plugin && \
    usermod -aG docker jenkins

# Install kubectl
RUN curl -LO "https://dl.k8s.io/release/stable.txt" && \
    curl -LO "https://dl.k8s.io/release/$(cat stable.txt)/bin/linux/amd64/kubectl" && \
    chmod +x kubectl && mv kubectl /usr/local/bin/

# Install Node.js
RUN curl -fsSL https://deb.nodesource.com/setup_20.x | bash - && \
    apt-get install -y nodejs

USER jenkins
```

```
# plugins.txt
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

---

## 3. Jenkinsfile - Declarative Pipeline Reference

```groovy
pipeline {

    // ── AGENT ───────────────────────────────────────────
    // Where the pipeline runs
    agent any                  // Any available agent
    // agent none               // No default agent
    // agent { label 'docker' } // Specific agent label
    // agent {
    //   docker { image 'node:20-alpine' }
    // }

    // ── OPTIONS ─────────────────────────────────────────
    options {
        buildDiscarder(logRotator(numToKeepStr: '10'))
        timeout(time: 30, unit: 'MINUTES')
        timestamps()
        ansiColor('xterm')
        disableConcurrentBuilds()
        retry(3)
    }

    // ── PARAMETERS ──────────────────────────────────────
    parameters {
        string(name: 'BRANCH', defaultValue: 'main', description: 'Branch to build')
        booleanParam(name: 'DEPLOY_PROD', defaultValue: false, description: 'Deploy to production?')
        choice(name: 'ENVIRONMENT', choices: ['staging', 'production'], description: 'Target environment')
        password(name: 'DEPLOY_KEY', defaultValue: '', description: 'Deploy key')
    }

    // ── ENVIRONMENT ─────────────────────────────────────
    environment {
        APP_NAME = 'my-app'
        DOCKER_REGISTRY = 'registry.example.com'
        K8S_NAMESPACE = 'production'

        // From Jenkins Credentials Store
        DOCKER_CREDENTIALS = credentials('docker-registry-creds')
        // → Creates: DOCKER_CREDENTIALS_USR, DOCKER_CREDENTIALS_PSW
        SSH_KEY = credentials('production-ssh-key')

        // Dynamic values
        GIT_COMMIT_SHORT = sh(script: "git rev-parse --short HEAD", returnStdout: true).trim()
        IMAGE_TAG = "${APP_NAME}:${GIT_COMMIT_SHORT}-${BUILD_NUMBER}"
    }

    // ── TRIGGERS ────────────────────────────────────────
    triggers {
        pollSCM('H/5 * * * *')    // Poll SCM every 5 minutes
        // cron('0 2 * * *')      // Run at 2AM daily
        // githubPush()           // GitHub webhook trigger
    }

    // ── TOOLS ───────────────────────────────────────────
    tools {
        nodejs 'NodeJS-20'         // Tool configured in Jenkins
    }

    // ── STAGES ──────────────────────────────────────────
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
            }
        }

        stage('📦 Install') {
            steps {
                sh 'npm ci'
            }
        }

        stage('🔎 Code Quality') {
            // Run stages in parallel
            parallel {
                stage('Lint') {
                    steps { sh 'npm run lint' }
                }
                stage('Type Check') {
                    steps { sh 'npm run type-check' }
                }
                stage('Security Audit') {
                    steps { sh 'npm audit --audit-level=high' }
                }
            }
        }

        stage('🧪 Tests') {
            steps {
                sh 'npm test -- --coverage --ci'
            }
            post {
                always {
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
                    sh """
                        echo "${DOCKER_CREDENTIALS_PSW}" | \
                        docker login ${DOCKER_REGISTRY} \
                            -u "${DOCKER_CREDENTIALS_USR}" \
                            --password-stdin

                        docker build \
                            --build-arg BUILD_NUMBER=${BUILD_NUMBER} \
                            --build-arg GIT_COMMIT=${GIT_COMMIT_SHORT} \
                            --cache-from ${DOCKER_REGISTRY}/${APP_NAME}:latest \
                            -t ${DOCKER_REGISTRY}/${IMAGE_TAG} \
                            -t ${DOCKER_REGISTRY}/${APP_NAME}:latest \
                            .

                        docker push ${DOCKER_REGISTRY}/${IMAGE_TAG}
                        docker push ${DOCKER_REGISTRY}/${APP_NAME}:latest
                    """
                }
            }
        }

        stage('🚀 Deploy to Staging') {
            when {
                branch 'develop'      // Only on develop branch
            }
            steps {
                sshagent(['staging-ssh-key']) {
                    sh """
                        ssh -o StrictHostKeyChecking=no user@staging.example.com \\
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
                    branch 'main'
                    expression { params.DEPLOY_PROD }
                }
            }

            // Manual approval gate
            input {
                message "Deploy to PRODUCTION?"
                ok "Yes, deploy!"
                submitter "admin,devops-team"
                parameters {
                    string(name: 'REASON', description: 'Deployment reason')
                }
            }

            steps {
                script {
                    // Docker Swarm deploy
                    sshagent(['production-ssh-key']) {
                        sh """
                            ssh -o StrictHostKeyChecking=no user@prod.example.com \\
                            "docker service update \\
                                --image ${DOCKER_REGISTRY}/${IMAGE_TAG} \\
                                --update-parallelism 1 \\
                                --update-delay 10s \\
                                my-stack_app"
                        """
                    }

                    // OR: Kubernetes deploy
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
            when { branch 'main' }
            steps {
                sh """
                    sleep 30
                    curl -f https://example.com/health || exit 1
                    curl -f https://api.example.com/health || exit 1
                """
            }
        }
    }

    // ── POST ────────────────────────────────────────────
    post {
        always {
            cleanWs()
            sh 'docker system prune -f --filter "until=24h"'
        }

        success {
            slackSend(
                channel: '#deployments',
                color: 'good',
                message: "✅ *${APP_NAME}* Build #${BUILD_NUMBER} succeeded!\nImage: `${IMAGE_TAG}`"
            )
        }

        failure {
            slackSend(
                channel: '#deployments',
                color: 'danger',
                message: "❌ *${APP_NAME}* Build #${BUILD_NUMBER} FAILED!\n${BUILD_URL}"
            )
        }

        unstable {
            slackSend(channel: '#deployments', color: 'warning',
                message: "⚠️ Build #${BUILD_NUMBER} is UNSTABLE!")
        }

        changed {
            echo "Build status changed!"
        }
    }
}
```

---

## 4. Credentials Management

```groovy
// Username + Password
withCredentials([usernamePassword(
    credentialsId: 'my-creds',
    usernameVariable: 'USER',
    passwordVariable: 'PASS'
)]) {
    sh 'docker login -u $USER -p $PASS registry.example.com'
}

// Secret text
withCredentials([string(credentialsId: 'api-key', variable: 'API_KEY')]) {
    sh 'curl -H "Authorization: Bearer $API_KEY" https://api.example.com'
}

// SSH Key
sshagent(['my-ssh-key']) {
    sh 'ssh user@server.com "deploy.sh"'
}

// File credential
withCredentials([file(credentialsId: 'kube-config', variable: 'KUBECONFIG')]) {
    sh 'kubectl get pods --kubeconfig=$KUBECONFIG'
}
```

---

## 5. Shared Library

```
jenkins-shared-library/
├── vars/
│   └── deployToSwarm.groovy    # Global function
├── src/
│   └── org/example/
│       └── GitHelper.groovy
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
// Jenkinsfile using Shared Library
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

## 6. Kubernetes Agent (Dynamic Provisioning)

```groovy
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
                    sh 'docker build -t ${IMAGE} . && docker push ${IMAGE}'
                }
            }
        }
        stage('Deploy') {
            steps {
                container('kubectl') {
                    withKubeConfig([credentialsId: 'kube-config']) {
                        sh 'kubectl set image deployment/my-app app=${IMAGE} -n production'
                        sh 'kubectl rollout status deployment/my-app -n production --timeout=5m'
                    }
                }
            }
        }
    }
}
```

---

## 7. Jenkins + Docker Swarm Complete Pipeline

```groovy
// Jenkinsfile.swarm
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
                        scp docker-stack.yml deploy@${MANAGER_HOST}:/tmp/

                        ssh deploy@${MANAGER_HOST} \\
                        "IMAGE=${IMAGE} docker stack deploy \\
                            -c /tmp/docker-stack.yml \\
                            --with-registry-auth \\
                            ${STACK}"

                        ssh deploy@${MANAGER_HOST} \\
                        "timeout 300 bash -c 'until docker service ls --filter name=${STACK}_app | grep -q \" 3/3 \"; do sleep 5; done'"
                    """
                }
            }
        }
    }

    post {
        success { slackSend color: 'good', message: "✅ Deployed ${IMAGE}" }
        failure { slackSend color: 'danger', message: "❌ Deploy failed! Build #${BUILD_NUMBER}" }
        always { cleanWs() }
    }
}
```

---

## 8. Best Practices

### Pipeline as Code
- ✅ Store Jenkinsfile in the source repository
- ✅ Use version control for pipeline definitions
- ✅ Use Shared Libraries for reusable code

### Security
- ✅ Never hardcode credentials in Jenkinsfile
- ✅ Use Jenkins Credentials Store
- ✅ Use `withCredentials` to inject secrets
- ✅ Apply least-privilege principle to agents
- ✅ Enable Matrix-based security

### Performance
- ✅ Use parallel stages when possible
- ✅ Leverage Docker layer caching (`--cache-from`)
- ✅ Use `stash`/`unstash` for artifacts between stages
- ✅ Clean workspace after build

### Reliability
- ✅ Set timeouts for each stage and pipeline
- ✅ Add `retry` logic for flaky operations
- ✅ Always run smoke tests after deployment
- ✅ Have a rollback strategy ready

### Notifications
- ✅ Notify on success, failure, and status changes
- ✅ Include build URL and image tag in messages
- ✅ Different channels for staging vs production

---

*End of documentation. See [README.md](../README.md) for navigation.*
