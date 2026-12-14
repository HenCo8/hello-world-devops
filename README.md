# Hello World DevOps Final Project

## Project Overview

CI/CD and GitOps pipeline for a Flask application using:

- Python and Flask
- Docker
- Jenkins
- Trivy
- Kubernetes
- Helm
- Argo CD

## Application

The Flask application runs on port 5000.

Application endpoint:

/

Expected response:

Hello World!
DevOps Final Project

## Docker Images

The project includes two Dockerfiles:

- Dockerfile: Uses python:3.12-slim
- Dockerfile.alpine: Uses python:3.12-alpine

Both images were built and tested successfully.

## Docker Image Security Comparison – Slim vs Alpine

Both images were scanned using Trivy with:

--scanners vuln
--severity HIGH,CRITICAL

### Scan Results

| Metric | Python Slim | Python Alpine |
|---|---:|---:|
| Base OS | Debian 13.8 | Alpine 3.25 |
| OS packages scanned | 87 | 38 |
| HIGH findings (OS) | 47 | 0 |
| HIGH findings (Python libraries) | 1 | 0 |
| Total HIGH findings | 48 | 0 |
| CRITICAL findings | 0 | 0 |
| Content Size | 48.3 MB | 23.1 MB |
| Runtime validation | Passed | Passed |
| HTTP response | 200 OK | 200 OK |

### Runtime Validation

Both containers returned HTTP 200 OK and the expected Flask application response.

### Security Findings

The latest comparable Trivy scan detected 48 HIGH findings in the Slim image (47 OS and 1 Python library) and zero HIGH or CRITICAL findings in the Alpine image.

These results reflect the Trivy vulnerability database and scan configuration at the time of testing. Individual findings may have different statuses.

### Conclusion

The Alpine image was approximately 52% smaller in content size than the Slim image.

In this comparison, Alpine also had fewer detected HIGH and CRITICAL vulnerabilities.

Both images successfully ran the application.

Alpine is therefore a promising lightweight alternative for this application, based on the current test results.

## Trivy Reports

Security scan reports are stored in the repository for review and comparison.

### Final Trivy Scan Configuration

Both images were scanned on December 14, 2026, using Trivy 0.76.0.

Scan configuration:
- Scanner: vulnerability
- Severity: HIGH, CRITICAL
- Output format: table

Final reports:
- trivy-report-slim-final.txt
- trivy-report-alpine-final.txt

Note: Trivy reported a third-party SBOM warning during the Slim scan.
Results reflect the vulnerability database and scan conditions at the time of testing.
