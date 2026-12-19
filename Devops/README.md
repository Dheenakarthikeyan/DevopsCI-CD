# Alpha — CI/CD for Microservices with Jenkins, Docker & Argo CD on EKS

![Jenkins](https://img.shields.io/badge/CI-Jenkins-D24939?logo=jenkins&logoColor=white)
![Docker](https://img.shields.io/badge/Container-Docker-2496ED?logo=docker&logoColor=white)
![SonarQube](https://img.shields.io/badge/Quality-SonarQube-4E9BCD?logo=sonarqube&logoColor=white)
![Trivy](https://img.shields.io/badge/Security-Trivy-1904DA)
![Argo CD](https://img.shields.io/badge/CD-Argo%20CD-EF7B4D?logo=argo&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Runtime-EKS-326CE5?logo=kubernetes&logoColor=white)

A hands-on, end-to-end CI/CD and GitOps pipeline. A commit to this repo triggers Jenkins, which scans, builds and pushes a Docker image to AWS ECR, then updates a separate **deployment repo**. Argo CD watches that repo and rolls the change out to an Amazon EKS cluster.

> 📺 **Prefer video?** Follow along with the [full tutorial on YouTube](https://youtu.be/IV0ndga0Oq4).

---

## Table of Contents

- [What You'll Learn](#what-youll-learn)
- [Architecture](#architecture)
- [Repositories](#repositories)
- [Tech Stack](#tech-stack)
- [Prerequisites](#prerequisites)
- [Quick Start](#quick-start)
- [Server Setup](#server-setup)
- [The Jenkins Pipeline](#the-jenkins-pipeline)
- [Argo CD Setup](#argo-cd-setup)
- [Verify the Deployment](#verify-the-deployment)
- [Try It: Ship a New Feature](#try-it-ship-a-new-feature)
- [Troubleshooting](#troubleshooting)
- [Security Notes](#security-notes)
- [Community & Contact](#community--contact)

---

## What You'll Learn

- Build a Jenkins declarative pipeline that runs on every commit
- Run static analysis (SonarQube) and image vulnerability scans (Trivy) in CI
- Build and push Docker images to AWS ECR
- Structure a **two-repo GitOps model** (source repo + deployment repo)
- Configure Argo CD to sync Kubernetes manifests from Git to EKS
- See a real feature go from `git push` to production with no manual deploy step

## Architecture

```mermaid
flowchart LR
    Dev([Developer]) -->|git push| Src[(Source Repo)]
    Src -->|webhook / poll| Jenkins
    subgraph CI [Jenkins CI]
        direction TB
        S1[Checkout] --> S2[Tag image] --> S3[SonarQube scan] --> S4[Docker build] --> S5[Trivy scan] --> S6[Push to ECR]
    end
    Jenkins --> CI
    S6 --> ECR[(AWS ECR)]
    CI -->|update image tag| Dep[(Deployment Repo)]
    Dep -->|watched by| Argo[Argo CD]
    Argo -->|sync| EKS[[Amazon EKS]]
    ECR -.->|image pull| EKS
```

**Step by step**

1. Developer pushes code to the **source repo**
2. Jenkins checks out the code and sets the image tag to `<build-number>-<short-sha>`
3. SonarQube analyzes code quality
4. Docker image is built
5. Trivy scans the image for vulnerabilities
6. Image is pushed to AWS ECR
7. Jenkins updates the image tag in `deployment.yaml` and commits it to the **deployment repo**
8. Argo CD detects the commit and syncs it to EKS
9. The new version is live 🎉

## Repositories

This project uses **two repos**, which keeps application code and deployment state separate.

| Repo | Purpose | Contents |
|------|---------|----------|
| **[LWM-SourceCodeRepo](https://github.com/Iam-mithran/LWM-SourceCodeRepo)** (this repo) | Application + CI | `main.py`, `form.html`, `output.html`, `Dockerfile`, `requirements.txt`, `sonar-project.properties` |
| **[LWM-DeploymentRepo](https://github.com/Iam-mithran/LWM-DeploymentRepo)** | Desired cluster state (watched by Argo CD) | `k8s/deployment.yaml`, `k8s/service.yaml` |

## Tech Stack

| Layer | Tool |
|-------|------|
| App | FastAPI (Python 3.9), Jinja2 templates |
| CI | Jenkins |
| Code quality | SonarQube + Sonar Scanner |
| Image security | Trivy |
| Container registry | AWS ECR |
| CD / GitOps | Argo CD (installed with Helm) |
| Runtime | Amazon EKS |

## Prerequisites

- An AWS account with an **EKS cluster** and an **ECR repository** (`lwm-alpha` in this guide)
- An Ubuntu EC2 server for Jenkins, Docker and SonarQube with **at least 8 GB RAM and 4 vCPUs** (e.g. `t3.xlarge` or `m5.xlarge`). SonarQube alone needs ~2 GB free RAM, and Jenkins, Docker builds and Trivy run alongside it. Open ports `8080` (Jenkins) and `9000` (SonarQube) in the security group
- A GitHub account and a personal access token for Jenkins
- Basic comfort with Git, Docker and `kubectl`

## Quick Start

Run the app locally before wiring up the pipeline:

```bash
git clone https://github.com/Iam-mithran/LWM-SourceCodeRepo.git
cd LWM-SourceCodeRepo
docker build -t alphaimage .
docker run -p 8080:80 alphaimage
```

Open <http://localhost:8080/> to see the welcome page, and <http://localhost:8080/output> for the deployment output page.

Without Docker:

```bash
pip install -r requirements.txt
uvicorn main:app --reload
```

> The app loads templates from `/code` (see `main.py`). When running outside Docker, change `Jinja2Templates(directory="/code")` to `directory="."`.

## Server Setup

Install these on the Jenkins server **before** creating the pipeline job.

### 1. Jenkins

```bash
sudo apt update
sudo apt install -y fontconfig openjdk-21-jre
java -version

sudo wget -O /etc/apt/keyrings/jenkins-keyring.asc \
  https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key
echo "deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc] https://pkg.jenkins.io/debian-stable binary/" \
  | sudo tee /etc/apt/sources.list.d/jenkins.list > /dev/null

sudo apt update
sudo apt install -y jenkins
sudo systemctl enable --now jenkins
```

### 2. Docker

```bash
sudo apt install -y docker.io
sudo usermod -aG docker jenkins
sudo systemctl restart jenkins
```

### 3. SonarQube

Uses the latest **SonarQube Community Build (26.11)**. SonarQube embeds Elasticsearch, so the host needs these kernel settings first:

```bash
sudo sysctl -w vm.max_map_count=524288
sudo sysctl -w fs.file-max=131072
# make them persistent across reboots
echo "vm.max_map_count=524288" | sudo tee -a /etc/sysctl.conf
echo "fs.file-max=131072"      | sudo tee -a /etc/sysctl.conf
```

```bash
docker run -d --name sonarqube \
  -p 9000:9000 \
  -v sonarqube_data:/opt/sonarqube/data \
  -v sonarqube_extensions:/opt/sonarqube/extensions \
  -v sonarqube_logs:/opt/sonarqube/logs \
  sonarqube:26.11.0.134175-community
```

The volumes keep your projects and tokens if the container is recreated. Default login is `admin` / `admin`; you'll be asked to change the password on first sign-in. Now log in at `http://<server-ip>:9000`, generate a token under **My Account → Security**, and add it in Jenkins as a credential. Then register the server under **Manage Jenkins → System → SonarQube servers** with the name `SonarQubeServer`.

> ⚠️ Never commit tokens to Git. Store them in the Jenkins credentials store.

### 4. Sonar Scanner

```bash
sudo apt install -y unzip
wget https://binaries.sonarsource.com/Distribution/sonar-scanner-cli/sonar-scanner-cli-8.5.0.16571-linux-x64.zip
unzip sonar-scanner-cli-8.5.0.16571-linux-x64.zip
sudo mv sonar-scanner-8.5.0.16571-linux-x64 /opt/sonar-scanner
export PATH=$PATH:/opt/sonar-scanner/bin
sonar-scanner --version
```

This is Sonar Scanner CLI **8.5** (the `linux-x64` build bundles its own Java runtime). The `export` only lasts for your shell session; the Jenkinsfile already adds `/opt/sonar-scanner/bin` to `PATH`.

### 5. Trivy

```bash
sudo apt-get install -y wget gnupg lsb-release
wget -qO - https://aquasecurity.github.io/trivy-repo/deb/public.key \
  | sudo gpg --dearmor -o /usr/share/keyrings/trivy.gpg
echo "deb [signed-by=/usr/share/keyrings/trivy.gpg] https://aquasecurity.github.io/trivy-repo/deb $(lsb_release -sc) main" \
  | sudo tee /etc/apt/sources.list.d/trivy.list

sudo apt-get update
sudo apt-get install -y trivy

sudo mkdir -p /var/lib/jenkins/.cache/trivy/db
sudo chown -R jenkins:jenkins /var/lib/jenkins/.cache/trivy
```

### 6. AWS CLI, kubectl and Helm

```bash
# AWS CLI
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o awscliv2.zip
unzip awscliv2.zip && sudo ./aws/install
aws configure

# kubectl
curl -o kubectl https://s3.us-west-2.amazonaws.com/amazon-eks/1.29.0/2024-01-04/bin/linux/amd64/kubectl
chmod +x kubectl && sudo mv kubectl /usr/local/bin/
kubectl version --client

# Helm 3
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
helm version
```

### 7. Connect to EKS

```bash
aws eks update-kubeconfig --name <cluster-name> --region <region>
kubectl get nodes        # nodes should be Ready
```

### 8. Jenkins credentials

Create these in **Manage Jenkins → Credentials**:

| ID | Type | Used for |
|----|------|----------|
| `git-cred` | Username + token | Checkout and pushing to the deployment repo |
| `aws-cred` | AWS credentials | ECR login and push |

## The Jenkins Pipeline

The pipeline is defined as a declarative `Jenkinsfile`. Paste it into your Jenkins Pipeline job (or commit it to the root of this repo and use *Pipeline script from SCM*). Update the `environment` block for your account.

<details>
<summary><strong>Jenkinsfile</strong></summary>

```groovy
pipeline {
    agent any
    environment {
        SONARQUBE_SERVER = 'SonarQubeServer'
        PATH = "/opt/sonar-scanner/bin:$PATH"
        IMAGE_NAME = 'alphaimage'   
        ECR_REPO = '<aws-account-id>.dkr.ecr.<region>.amazonaws.com/lwm-alpha'
        AWS_REGION = '<region>'
        DEPLOYMENT_REPO = 'https://github.com/Iam-mithran/LWM-DeploymentRepo.git'
    }
    stages {
        stage ("Checkout") {
            steps {
                git credentialsId: 'git-cred', url: 'https://github.com/Iam-mithran/LWM-SourceCodeRepo.git'
            }
        }
        stage('Set Image Tag') {
            steps {
                script {
                    def shortHash = sh(
                        script: "git rev-parse --short HEAD",
                        returnStdout: true
                    ).trim()
                    env.IMAGE_TAG = "${BUILD_NUMBER}-${shortHash}"
                    echo "Using image tag: ${env.IMAGE_TAG}"
                }
            }
        }
        stage('SonarQube Analysis') {
            // Add sonarqube scanner manually
            steps {
                withSonarQubeEnv("${SONARQUBE_SERVER}") {
                    sh 'sonar-scanner'
                }
            }
        }
        stage('Build the Docker image') {
            steps {
                echo "Using updated Image tag ${IMAGE_NAME}:${IMAGE_TAG}"
                sh 'docker build -t ${IMAGE_NAME}:${IMAGE_TAG} .'
                sh 'docker tag ${IMAGE_NAME}:${IMAGE_TAG} ${IMAGE_NAME}:latest'
            }
        }
        stage('Image Scan') {
            steps {
                sh 'trivy image ${IMAGE_NAME}:${IMAGE_TAG} > report.txt'
            }
        }
        stage('Push to ECR') {
            steps {
                withCredentials([[$class: 'AmazonWebServicesCredentialsBinding', credentialsId: 'aws-cred']]) {
                    sh '''
                        aws ecr get-login-password --region $AWS_REGION | docker login --username AWS --password-stdin $ECR_REPO
                        docker tag $IMAGE_NAME:$IMAGE_TAG $ECR_REPO:$IMAGE_TAG
                        docker push $ECR_REPO:$IMAGE_TAG

                        docker tag $IMAGE_NAME:$IMAGE_TAG $ECR_REPO:latest
                        docker push $ECR_REPO:latest
                    '''
                }
            }
        }
        stage('Update GitOps Repo') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'git-cred',
                    usernameVariable: 'GIT_USERNAME',
                    passwordVariable: 'GIT_PASSWORD'
                )]) {
                    sh '''
                        rm -rf gitops-repo
                        git clone https://$GIT_USERNAME:$GIT_PASSWORD@github.com/Iam-mithran/LWM-DeploymentRepo.git gitops-repo

                        cd gitops-repo/k8s || exit 1

                        echo "Before update:"
                        grep image deployment.yaml

                        sed -i "s#image: ${ECR_REPO}:.*#image: ${ECR_REPO}:${IMAGE_TAG}#g" deployment.yaml

                        echo "After update:"
                        grep image deployment.yaml

                        git config user.email "jenkins@local"
                        git config user.name "Jenkins"

                        git add deployment.yaml
                        git commit -m "Update image tag to ${IMAGE_TAG} (Build ${BUILD_NUMBER})" || echo "No changes to commit"
                        git push origin main
                    '''
                }
            }
        }
    }
}
```

</details>

| Stage | What it does |
|-------|--------------|
| Checkout | Pulls this repo |
| Set Image Tag | Builds a unique tag: `<build-number>-<short-sha>` |
| SonarQube Analysis | Runs `sonar-scanner` using [`sonar-project.properties`](https://github.com/Iam-mithran/LWM-SourceCodeRepo/blob/master/sonar-project.properties) |
| Build the Docker image | Builds and tags the image |
| Image Scan | Runs Trivy and writes `report.txt` |
| Push to ECR | Logs in to ECR and pushes the versioned tag and `latest` |
| Update GitOps Repo | Clones the deployment repo, rewrites the image tag in `deployment.yaml`, commits and pushes |

Create a **Pipeline** job in Jenkins using the script above, and (optionally) add a GitHub webhook to trigger it on push.

## Argo CD Setup

### Install with Helm

```bash
kubectl create namespace argocd
helm repo add argo https://argoproj.github.io/argo-helm
helm repo update
```

Save this as `values.yaml` (lab setup, exposes the UI over HTTP on a NodePort):

```yaml
server:
  service:
    type: NodePort
    nodePortHttp: 30080
    nodePortHttps: 30443
  ingress:
    enabled: false
  extraArgs:
    - --insecure

configs:
  cm:
    server.insecure: "true"

redis:
  enabled: true
```

```bash
helm upgrade --install argocd argo/argo-cd -n argocd -f values.yaml
kubectl get pods -n argocd
```

### Open the UI

1. Allow port **30080** in the worker node's security group
2. Browse to `http://<node-public-ip>:30080`
3. Get the initial admin password:

```bash
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 --decode; echo
```

4. Log in as `admin` with that password

### Create the Application

Point Argo CD at the deployment repo (UI: **New App**, or apply this manifest):

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: lwm-alpha
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/Iam-mithran/LWM-DeploymentRepo.git
    targetRevision: main
    path: k8s
  destination:
    server: https://kubernetes.default.svc
    namespace: default
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

<details>
<summary><strong>Deployment repo manifests</strong> (<code>k8s/deployment.yaml</code> and <code>k8s/service.yaml</code>)</summary>

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: lwm-alpha
  labels:
    app: lwm-alpha
spec:
  replicas: 3
  selector:
    matchLabels:
      app: lwm-alpha
  template:
    metadata:
      labels:
        app: lwm-alpha
    spec:
      containers:
        - name: cont1
          image: <aws-account-id>.dkr.ecr.<region>.amazonaws.com/lwm-alpha:latest
          imagePullPolicy: IfNotPresent
          ports:
            - containerPort: 80
          resources:
            requests: { cpu: "100m", memory: "128Mi" }
            limits:   { cpu: "500m", memory: "256Mi" }
          env:
            - name: ENV
              value: "dev"
---
apiVersion: v1
kind: Service
metadata:
  name: lwm-alpha-svc
  labels:
    app: lwm-alpha
spec:
  type: LoadBalancer
  selector:
    app: lwm-alpha
  ports:
    - name: http
      protocol: TCP
      port: 80
      targetPort: 80
```

</details>

## Verify the Deployment

```bash
kubectl get svc lwm-alpha-svc      # note the EXTERNAL-IP
```

Open `http://<EXTERNAL-IP>/`. You should see **"Welcome to Learn With Mithran"**.

## Try It: Ship a New Feature

The app includes an `/output` page, added after the first release to show how a change flows through the pipeline:

1. Add the route in `main.py`:

   ```python
   @app.get("/output")
   def output_page(request: Request):
       return templates.TemplateResponse("output.html", context={"request": request})
   ```

2. Add [`output.html`](https://github.com/Iam-mithran/LWM-SourceCodeRepo/blob/master/output.html), a dark-themed page for deployment logs and metadata
3. Copy it into the image in the `Dockerfile`:

   ```dockerfile
   COPY ./output.html /code/output.html
   ```

4. `git push`. Jenkins builds a new image, updates the deployment repo, and Argo CD rolls it out. No manual deploy.

Visit `http://<EXTERNAL-IP>/output` to confirm.

## Troubleshooting

| Symptom | Likely cause / fix |
|---------|--------------------|
| `permission denied` on Docker in Jenkins | Add `jenkins` to the `docker` group and restart Jenkins |
| SonarQube stage fails to connect | Check the server name matches `SonarQubeServer` and the token is valid |
| ECR push is denied | Verify `aws-cred` permissions and that the ECR repo exists in `AWS_REGION` |
| Pipeline can't push to deployment repo | Check the branch name in the Jenkinsfile matches the repo's default branch |
| Argo CD stays `OutOfSync` | Confirm the app's `path` and `targetRevision` match the deployment repo |
| Argo CD UI unreachable | Open NodePort 30080 in the worker node security group |
| Pods in `ImagePullBackOff` | Ensure the EKS node role can pull from ECR |

## Security Notes

This is a **learning lab**. Before using anything like it in production:

- Keep tokens and keys in Jenkins credentials or a secrets manager, never in the repo
- Serve Argo CD over HTTPS (Ingress + TLS) instead of insecure NodePort
- Pin image tags instead of relying on `latest`
- Pin dependency versions to currently supported releases (the versions in `requirements.txt` are old)
- Fail the pipeline on high/critical Trivy findings

## Community & Contact

- 📺 YouTube: [Learn With Mithran](https://www.youtube.com/@LearnWithMithran)
- 💬 Discord: [Join the community](https://discord.gg/N7GBNHBdqw)
- 📞 Phone: [+91 91500 87745](tel:+919150087745)

*Powered by Greens Technologies.*
