# DevOps Portfolio Project

A small but complete pipeline demonstrating core DevOps skills end-to-end:
containerization → CI → image registry → CD → Kubernetes (AKS) → autoscaling → IaC.

## Architecture

```
Developer push → GitHub Actions (CI: lint, test, build, scan)
                → GitHub Container Registry (image storage, free)
                → kubectl apply / ArgoCD (CD to Kubernetes)
                → AKS cluster (provisioned via Terraform)
                → LoadBalancer Service → App (Flask) → HPA autoscaling
```

## Skills demonstrated

| Area | What's shown | Where |
|---|---|---|
| Containers | Multi-stage Dockerfile, non-root user, healthcheck | `Dockerfile` |
| CI/CD | GitHub Actions: lint → test → build → vuln scan → push | `.github/workflows/ci-cd.yml` |
| Kubernetes | Deployment, Service, readiness/liveness probes, HPA | `k8s/deployment.yaml` |
| IaC | Terraform provisioning an AKS cluster | `terraform/main.tf` |
| Scripting | Python app + shell steps in CI | `app/`, workflow file |

## How to run it yourself (all free)

### 1. Run locally with Docker
```bash
docker build -t devops-portfolio-app .
docker run -p 5000:5000 devops-portfolio-app
curl http://localhost:5000
```

### 2. Run on Kubernetes locally (free, no cloud cost) — Minikube or Kind
```bash
minikube start
kubectl apply -f k8s/deployment.yaml
minikube service devops-portfolio-service
```
This is where you get real `kubectl`, manifests, and troubleshooting practice for $0.

### 3. Deploy to real AKS (uses Azure free credit, then destroy)
```bash
cd terraform
terraform init
terraform apply          # spins up a real AKS cluster
az aks get-credentials --resource-group devops-portfolio-rg --name devops-portfolio-aks
kubectl apply -f ../k8s/deployment.yaml
kubectl get service devops-portfolio-service   # note the external IP, take a screenshot

# IMPORTANT — tear down when done demoing to avoid burning your credit:
terraform destroy
```

### 4. CI/CD
Every push to `main` on GitHub automatically lints, tests, builds, scans, and pushes
the image to `ghcr.io` — completely free on public repos.

## Why this project structure
Cloud clusters cost money per hour; this project is deliberately split so the
**CI/CD pipeline runs continuously for free**, while the **AKS deployment is a
documented, on-demand step** you spin up briefly (e.g. for a recruiter demo or
screen recording), capture evidence of (screenshots, `kubectl get pods` output,
a short video), and tear back down.
