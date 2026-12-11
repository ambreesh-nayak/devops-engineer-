# DevOps Portfolio: End-to-End Pipeline

![CI/CD](https://github.com/ambreesh-nayak/devops-engineer-/actions/workflows/devops-portfolio.yml/badge.svg)

A small Python service shipped the way production teams ship software: tested, containerised, scanned, deployed to Kubernetes on AWS, and monitored.

```
 Developer ──push──► GitHub Actions ──► lint + tests ──► Terraform/Helm checks
                                     └─► Docker build ──► Trivy scan ──► GHCR
                                                                          │
 Terraform ──► AWS VPC + EKS + ECR                                        ▼
                         ▲                      Argo CD (GitOps) ──► EKS cluster
                         └──────────── Prometheus + Grafana ◄── /metrics
```

## What it shows

| Area | Tools | Where |
|---|---|---|
| Application | Python, Flask, Gunicorn | `app/` |
| Testing | pytest, flake8 | `app/tests/` |
| Containers | Multi-stage Dockerfile, non-root user, healthcheck | `Dockerfile` |
| CI/CD | GitHub Actions, build cache, GHCR | `.github/workflows/ci-cd.yml` |
| Security | Trivy image scan, read-only root filesystem, ECR scan on push | workflow, `k8s/` |
| Infrastructure as Code | Terraform: VPC, EKS, ECR | `terraform/` |
| Kubernetes | Deployment, Service, HPA, Ingress, probes, limits | `k8s/` |
| Packaging | Helm chart | `helm/devops-app/` |
| GitOps | Argo CD Application | `k8s/argocd-application.yaml` |
| Observability | Prometheus metrics, Grafana, alert rules | `monitoring/` |

## Run locally

```bash
cd projects/devops-portfolio
make install
make test
make up          # app :8080, Prometheus :9090, Grafana :3000 (admin/admin)
curl localhost:8080/health
```

## Deploy to AWS

```bash
cd terraform
terraform init
terraform apply                    # creates VPC, EKS and ECR (this costs money)
$(terraform output -raw kubeconfig_command)
cd ..
make helm-install                  # or: make k8s-apply
```

Delete everything afterwards with `terraform destroy` so AWS stops charging.

## Endpoints

| Path | Purpose |
|---|---|
| `/` | Service info and version |
| `/health` | Liveness probe |
| `/ready` | Readiness probe |
| `/metrics` | Prometheus metrics |
