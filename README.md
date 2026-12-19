# Hello World – DevOps CI/CD & GitOps Final Project

## Project Overview

This project demonstrates an end-to-end CI/CD and GitOps workflow for a Python Flask application.

The pipeline automates Docker image building, security scanning, image publishing, Helm configuration updates, and Kubernetes deployment through Argo CD.

The main objective is to demonstrate how modern DevOps tools work together to automate application delivery while maintaining security and deployment consistency.

## Technology Stack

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

## Architecture

```mermaid
flowchart TD
    A[GitHub Repository] --> B[Jenkins Pipeline]
    B --> C[Checkout]
    C --> D[Docker Build]
    D --> E[Docker Tag]
    E --> F[Trivy Security Scan]
    F -->|Scan passed| G[Push image to DockerHub]
    F -->|HIGH or CRITICAL found| X[Pipeline fails]
    G --> H[Update Helm image tag]
    H --> I[Commit and push Helm update to GitHub]
    I --> J[Argo CD detects Git change]
    J --> K[Helm renders Kubernetes manifests]
    K --> L[Kubernetes deployment]
    L --> M[Running Flask application]
```

## Application

The project uses a simple Python Flask application.

**Application endpoint:** `/`

**Container port:** `5000`

Expected response:

```html
<h1>Hello World!</h1>
<p>DevOps Final Project</p>
```

Dependency:

- Flask 3.1.3

## Docker Images

Two Docker images were built and tested:

- `Dockerfile` – Python 3.12 Slim
- `Dockerfile.alpine` – Python 3.12 Alpine

The final Jenkins pipeline uses `Dockerfile.alpine`.

The Alpine image includes an operating system package upgrade step:

```dockerfile
RUN apk upgrade --no-cache
```

This helps ensure that available Alpine package security updates are applied during the image build.

## Docker Image Security Comparison – Slim vs Alpine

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

These results reflect the vulnerability database and scan configuration at the time of testing. Vulnerability results may change as new database updates and security advisories become available.

## Jenkins CI/CD Pipeline

The Jenkins pipeline consists of the following stages:

### 1. Checkout

Retrieves the application source code from the GitHub repository.

### 2. Docker Build

Builds a Docker image using `Dockerfile.alpine`.

Each build receives a unique tag based on the Jenkins build number.

### 3. Docker Tag

Creates an additional `latest` tag for the newly built image.

### 4. Trivy Security Scan

Scans the Docker image for vulnerabilities.

The pipeline uses:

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

## DockerHub

Docker image repository:

`henco8/hello-world`

Example versioned image:

`henco8/hello-world:8`

The pipeline also maintains the `latest` tag.

## Kubernetes Deployment

The application is deployed to a local Kubernetes cluster running k3s.

Deployment configuration:

| Setting | Value |
|---|---|
| Namespace | hello-world-dev |
| Deployment | hello-world-dev |
| Replicas | 1 |
| Service type | ClusterIP |
| Service port | 80 |
| Container port | 5000 |
| CPU request | 100m |
| Memory request | 64Mi |
| CPU limit | 500m |
| Memory limit | 256Mi |

## Helm

The Helm chart is located at:

`helm/hello-world`

Helm manages the Kubernetes deployment configuration, including:

- Container image repository and tag
- Replica count
- Service configuration
- Resource requests and limits

The image tag is maintained in `values.yaml` and updated automatically by Jenkins.

## Argo CD – GitOps Deployment

Argo CD continuously monitors the GitHub repository.

Application configuration:

- Application name: `hello-world-dev`
- Repository: `HenCo8/hello-world-devops`
- Branch: `main`
- Helm chart path: `helm/hello-world`
- Kubernetes namespace: `hello-world-dev`

Automated synchronization is enabled with:

- `prune: true`
- `selfHeal: true`
- `CreateNamespace=true`

When Jenkins pushes an updated Helm image tag to GitHub, Argo CD detects the change and synchronizes the desired configuration with the Kubernetes cluster.

## Verification Commands

### Check Kubernetes Pods

```bash
kubectl get pods -n hello-world-dev
```

### Check Deployment

```bash
kubectl get deployment hello-world-dev -n hello-world-dev
```

### Check deployed Docker image

```bash
kubectl get deployment hello-world-dev \
  -n hello-world-dev \
  -o jsonpath='{.spec.template.spec.containers[*].image}{"\n"}'
```

### Check Argo CD Applications

```bash
kubectl get applications -n argocd
```

### Access the application locally

```bash
kubectl port-forward svc/hello-world-dev \
  -n hello-world-dev 8082:80
```

In another terminal:

```bash
curl http://localhost:8082
```

Expected response:

```html
<h1>Hello World!</h1><p>DevOps Final Project</p>
```

## Security Considerations

- Jenkins credentials are stored in the Jenkins Credentials Store.
- DockerHub authentication uses Jenkins credentials binding.
- GitHub authentication uses Jenkins credentials binding.
- Trivy scans images before they are published.
- `.gitignore` excludes environment files, private keys, and Trivy report files.
- `.dockerignore` excludes unnecessary files from the Docker build context.

Credentials and access tokens must never be committed to the Git repository.

## Final Project Result

The project successfully demonstrates an automated application delivery workflow:

1. Source code is managed in GitHub.
2. Jenkins builds and tags the Docker image.
3. Trivy performs vulnerability scanning.
4. DockerHub stores the approved image.
5. Jenkins updates the Helm image tag in GitHub.
6. Argo CD detects the Git change.
7. Kubernetes deploys the updated application.

**Verified deployment image:** `henco8/hello-world:8`

**Argo CD application status:** Synced / Healthy

**Kubernetes Pod status:** Running

**Application HTTP response:** Successfully verified.

---

**Project:** Hello World – DevOps CI/CD & GitOps Final Project

**GitHub:** https://github.com/HenCo8/hello-world-devops

**DockerHub:** https://hub.docker.com/r/henco8/hello-world
