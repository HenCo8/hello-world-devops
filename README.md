# Hello World – DevOps CI/CD & GitOps Final Project

## 1. Project Overview

This project demonstrates an end-to-end CI/CD and GitOps workflow for a Python Flask application.

The pipeline automates:

- Source code checkout from GitHub.
- Docker image building.
- Container vulnerability scanning with Trivy.
- Docker image publishing to DockerHub.
- Automatic Helm image tag updates.
- Kubernetes deployment through Argo CD.

The project demonstrates how modern DevOps tools work together to deliver applications securely and consistently.

## 2. Technology Stack

| Technology | Purpose |
|---|---|
| Python | Application development |
| Flask | Web application framework |
| Docker | Containerization |
| Jenkins | CI/CD automation |
| Trivy | Container vulnerability scanning |
| DockerHub | Container image registry |
| Kubernetes (k3s) | Container orchestration |
| Helm | Kubernetes package management |
| Argo CD | GitOps continuous delivery |
| GitHub | Source code and configuration management |

## 3. Architecture

```mermaid
flowchart TD
    A[GitHub Repository] -->|Manual Build Now| B[Jenkins Pipeline]
    B --> C[Checkout]
    C --> D[Docker Build]
    D --> E[Docker Tag]
    E --> F[Trivy Security Scan]
    F -->|Scan passed| G[Push image to DockerHub]
    F -->|HIGH or CRITICAL found| X[Pipeline fails]
    G --> H[Update Helm image tag]
    H --> I[Commit and push Helm update]
    I --> J[Argo CD detects Git change]
    J --> K[Helm renders Kubernetes manifests]
    K --> L[Kubernetes Deployment]
    L --> M[Running Flask Application]
```

**Pipeline trigger:** Jenkins builds are currently started manually using Build Now. Argo CD automated synchronization remains enabled.

## 4. Application

The project uses a simple Python Flask application.

- Application endpoint: `/`
- Container port: `5000`
- Framework: Flask 3.1.3

Expected response:

```html
<h1>Hello World!</h1>
<p>DevOps Final Project</p>
```

Application source files:

- `app/app.py`
- `app/requirements.txt`

## 5. Docker Images

Two Docker images were built and tested:

- `Dockerfile` – Python 3.12 Slim.
- `Dockerfile.alpine` – Python 3.12 Alpine.

The final Jenkins pipeline uses `Dockerfile.alpine`.

The Alpine image includes an operating system package upgrade step:

```dockerfile
RUN apk upgrade --no-cache
```

This helps apply available Alpine package security updates during the image build.

## 6. Docker Image Security Comparison – Slim vs Alpine

Both images were scanned using Trivy 0.76.0.

Scan configuration:

```bash
trivy image \
  --scanners vuln \
  --exit-code 1 \
  --severity HIGH,CRITICAL \
  IMAGE_NAME
```

### Scan Results

| Metric | Python Slim | Python Alpine |
|---|---:|---:|
| Base OS | Debian 13.8 | Alpine 3.25 |
| OS packages scanned | 87 | 38 |
| HIGH findings (OS) | 47 | 0 |
| HIGH findings (Python libraries) | 1 | 0 |
| Total HIGH findings | 48 | 0 |
| CRITICAL findings | 0 | 0 |
| Content size | 48.3 MB | 23.1 MB |
| Runtime validation | Passed | Passed |
| HTTP response | 200 OK | 200 OK |

### Security Conclusion

Based on the recorded scans, the Alpine image was approximately 52% smaller than the Slim image.

The Alpine image also had fewer detected HIGH and CRITICAL vulnerabilities in this comparison.

These results reflect the vulnerability database and scan configuration at the time of testing. They do not guarantee that the images are free of all vulnerabilities.

## 7. Jenkins CI/CD Pipeline

The Jenkins pipeline consists of seven stages:

### 1. Checkout

Retrieves the application source code from GitHub.

### 2. Docker Build

Builds the Docker image using `Dockerfile.alpine`.

Each build receives a unique tag based on the Jenkins build number.

### 3. Docker Tag

Creates an additional `latest` tag for the newly built image.

### 4. Trivy Security Scan

Scans the Docker image for vulnerabilities.

Configuration:

- Scanner: `vuln`
- Severity: `HIGH,CRITICAL`
- Exit code: `1`

If HIGH or CRITICAL vulnerabilities are detected, the pipeline fails and does not proceed to DockerHub publishing.

### 5. DockerHub Push

Authenticates using Jenkins credentials and pushes the versioned image and `latest` tag to DockerHub.

### 6. Update Helm Image Tag

Automatically updates the image tag in:

`helm/hello-world/values.yaml`

The image tag is updated to match the current Jenkins build number.

### 7. Push Helm Update to GitHub

Jenkins commits and pushes the updated Helm configuration to the `main` branch.

Argo CD detects the Git change and synchronizes the Kubernetes deployment.

**Note:** Jenkins Poll SCM is currently disabled. Builds are started manually from Jenkins using Build Now. This does not disable Argo CD automated synchronization.

## 8. Jenkins Pipeline Screenshot

The following screenshot shows a successful Jenkins CI/CD pipeline execution (Build #9).

![Jenkins Successful Pipeline](docs/screenshots/jenkins-success.png)

## 9. DockerHub

Docker image repository:

https://hub.docker.com/r/henco8/hello-world

Repository name:

`henco8/hello-world`

Latest verified versioned image:

`henco8/hello-world:11`

The pipeline also maintains the `latest` tag.

## 10. Kubernetes Deployment

The application is deployed to a local Kubernetes cluster running k3s.

### Deployment Configuration

| Setting | Value |
|---|---|
| Namespace | hello-world-dev |
| Deployment | hello-world-dev |
| Replicas | 2 |
| Image | henco8/hello-world:11 |
| Service type | NodePort |
| Service port | 80 |
| NodePort | 30080 |
| Container port | 5000 |
| CPU request | 100m |
| Memory request | 64Mi |
| CPU limit | 500m |
| Memory limit | 256Mi |

### Kubernetes Manifests

The project also includes standalone Kubernetes manifests:

- `k8s/deployment.yaml`
- `k8s/service.yaml`

These manifests provide an alternative plain Kubernetes configuration.

The active deployment is managed through Argo CD and Helm. Do not apply the standalone manifests over the Argo CD-managed resources.

## 11. Helm

The Helm chart is located at:

`helm/hello-world`

Chart structure:

```text
helm/
└── hello-world/
    ├── Chart.yaml
    ├── values.yaml
    └── templates/
        ├── deployment.yaml
        └── service.yaml
```

Helm manages:

- Container image repository and tag.
- Replica count.
- Service configuration.
- Resource requests and limits.
- Readiness and liveness probes.

Validate the chart:

```bash
helm lint helm/hello-world
```

Preview the generated Kubernetes manifests:

```bash
helm template hello-world-dev helm/hello-world
```

## 12. Multi-Environment Configuration

The project includes separate Helm values files for three environments:

```text
environments/
├── dev/
│   └── values.yaml
├── stage/
│   └── values.yaml
└── prod/
    └── values.yaml
```

### Environment Configuration

| Environment | Image Tag | Replicas | Service Type |
|---|---:|---:|---|
| Dev | 11 | 2 | NodePort |
| Stage | 10 | 2 | ClusterIP |
| Prod | 9 | 3 | ClusterIP |

These files provide environment-specific configuration overrides.

**Important:** Dev is the currently deployed environment. Stage and Prod configurations are prepared and validated using Helm templates, but are not currently deployed to Kubernetes.

### Validate Environment Configurations

Dev:

```bash
helm template hello-world-dev helm/hello-world \
  -f environments/dev/values.yaml
```

Stage:

```bash
helm template hello-world-stage helm/hello-world \
  -f environments/stage/values.yaml
```

Prod:

```bash
helm template hello-world-prod helm/hello-world \
  -f environments/prod/values.yaml
```

## 13. Argo CD – GitOps Deployment

Argo CD continuously monitors the GitHub repository.

Application configuration:

- Application name: `hello-world-dev`
- Repository: `HenCo8/hello-world-devops`
- Branch: `main`
- Helm chart path: `helm/hello-world`
- Kubernetes namespace: `hello-world-dev`

Application manifest:

`argocd/hello-world-dev.yaml`

Automated synchronization is enabled with:

- `prune: true`
- `selfHeal: true`
- `CreateNamespace=true`

When Jenkins pushes an updated Helm image tag to GitHub, Argo CD detects the change and synchronizes the desired configuration with Kubernetes.

### Argo CD Application Status

The application was verified as:

- Sync Status: Synced
- Health Status: Healthy

## 14. Deployment Instructions

### Prerequisites

The following tools and components are required:

- Git
- Docker
- Jenkins
- DockerHub account
- Kubernetes cluster (k3s or equivalent)
- Helm
- Argo CD
- Trivy (installed locally or executed as a container)

Argo Rollouts is an additional Kubernetes progressive delivery tool mentioned in the project requirements. It is not currently implemented in this project.

### Clone the Repository

```bash
git clone https://github.com/HenCo8/hello-world-devops.git
cd hello-world-devops
```

### Validate the Helm Chart

```bash
helm lint helm/hello-world
```

### Deploy Through Argo CD

Ensure Argo CD is installed and connected to the Kubernetes cluster.

Apply the Argo CD Application manifest:

```bash
kubectl apply -f argocd/hello-world-dev.yaml
```

Check the application:

```bash
kubectl get applications -n argocd
```

Check the deployed resources:

```bash
kubectl get pods -n hello-world-dev
kubectl get deployment -n hello-world-dev
kubectl get svc -n hello-world-dev
```

### Access the Application

The application is exposed through NodePort 30080.

Open in a browser:

```text
http://localhost:30080
```

From another machine that can reach the Kubernetes node:

```text
http://NODE_IP:30080
```

Verify using curl:

```bash
curl -i http://localhost:30080
```

Expected HTTP status:

`200 OK`

## 15. Verification Commands

### Check Kubernetes Pods

```bash
kubectl get pods -n hello-world-dev
```

### Check Deployment

```bash
kubectl get deployment hello-world-dev -n hello-world-dev
```

### Check Deployed Docker Image

```bash
kubectl get deployment hello-world-dev \
  -n hello-world-dev \
  -o jsonpath='{.spec.template.spec.containers[*].image}{"\n"}'
```

### Check Kubernetes Service

```bash
kubectl get svc hello-world-dev -n hello-world-dev
```

### Check Argo CD Applications

```bash
kubectl get applications -n argocd
```

### Check Helm Releases

```bash
helm list -n hello-world-dev
```

### Access the Application

```bash
curl -i http://localhost:30080
```

## 16. Troubleshooting

### Jenkins Pipeline Failure

Check the failed stage in Jenkins Console Output.

```bash
docker ps
docker logs jenkins-docker
```

Verify that Docker is accessible from the Jenkins container and that the required Jenkins credentials are configured.

### Docker Image Build Failure

Check the Dockerfile and application dependencies.

```bash
docker build -f Dockerfile.alpine -t henco8/hello-world:test .
```

### Trivy Scan Failure

Run a local scan:

```bash
trivy image --scanners vuln --severity HIGH,CRITICAL henco8/hello-world:11
```

Review the reported vulnerabilities and update affected packages when necessary.

### Kubernetes Pods Not Running

Check pod status:

```bash
kubectl get pods -n hello-world-dev
```

Inspect pod events:

```bash
kubectl describe pods -n hello-world-dev
```

Check application logs:

```bash
kubectl logs -n hello-world-dev deployment/hello-world-dev
```

### Argo CD OutOfSync

Check the application:

```bash
kubectl get application hello-world-dev -n argocd
```

Review the application status and synchronization details in the Argo CD UI.

### Application Not Accessible

Check the service:

```bash
kubectl get svc hello-world-dev -n hello-world-dev
```

Check whether the application responds:

```bash
curl -i http://localhost:30080
```

Verify that the Kubernetes pods are Running and that the NodePort is configured correctly.

## 17. Security Considerations

- Jenkins credentials are stored in the Jenkins Credentials Store.
- DockerHub authentication uses Jenkins credentials binding.
- GitHub authentication uses Jenkins credentials binding.
- Trivy scans images before they are published.
- The pipeline fails when HIGH or CRITICAL findings are detected.
- `.gitignore` excludes environment files, private keys, and Trivy report files.
- `.dockerignore` excludes unnecessary files from the Docker build context.
- Credentials and access tokens must never be committed to the Git repository.

## 18. Final Project Result

The project successfully demonstrates an application delivery workflow combining CI/CD and GitOps:

1. Source code is managed in GitHub.
2. Jenkins builds and tags the Docker image.
3. Trivy performs vulnerability scanning.
4. DockerHub stores the approved image.
5. Jenkins updates the Helm image tag in GitHub.
6. Argo CD detects the Git change.
7. Kubernetes deploys the updated application.

### Verified Deployment

| Component | Verified Result |
|---|---|
| Docker image | henco8/hello-world:11 |
| Jenkins pipeline | Successful |
| Trivy scan | 0 HIGH / 0 CRITICAL findings in the recorded scan |
| Argo CD | Synced / Healthy |
| Kubernetes replicas | 2/2 Running |
| Kubernetes Service | NodePort 30080 |
| Application HTTP response | 200 OK |

---

**Project:** Hello World – DevOps CI/CD & GitOps Final Project

**GitHub:** https://github.com/HenCo8/hello-world-devops

**DockerHub:** https://hub.docker.com/r/henco8/hello-world
