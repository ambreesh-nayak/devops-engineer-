# Kubernetes Microservices on Kind

Three services on a local multi-node Kubernetes cluster. CI creates a real cluster on every push, deploys everything and smoke-tests it.

```
 browser ──► web (nginx, 2 pods) ──/api──► api (Flask, 2 pods) ──► redis (StatefulSet + volume)
             NodePort 30080                ClusterIP               ClusterIP
```

## Run it

Requirements: Docker, [kind](https://kind.sigs.k8s.io/) and kubectl.

```bash
./deploy.sh                  # creates the cluster, builds, deploys and smoke-tests
open http://localhost:8080
kind delete cluster --name k8s-demo
```

## What it shows

| Concept | Where |
|---|---|
| Deployments with readiness and liveness probes, requests and limits | `k8s/api.yaml`, `k8s/web.yaml` |
| StatefulSet with a persistent volume | `k8s/redis.yaml` |
| ConfigMap for configuration | `k8s/api.yaml` |
| Service discovery through ClusterIP DNS | `nginx.conf` → `api`, `app.py` → `redis` |
| NetworkPolicy: only web→api and api→redis allowed | `k8s/network-policy.yaml` |
| Kustomize | `k8s/kustomization.yaml` |
| Non-root container images | both Dockerfiles |
| CI with a real cluster | `.github/workflows/k8s-microservices-kind.yml` |
| Jenkins pipeline: build, scan, push, deploy | `Jenkinsfile` |
