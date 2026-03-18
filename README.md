# Kubetest

A minimal Go HTTP server for testing Kubernetes deployment on Hetzner.

## Endpoints

- `GET /` — JSON response with greeting
- `GET /health` — Liveness probe
- `GET /ready` — Readiness probe

## Local development

```bash
go run main.go
# Server runs on http://localhost:8080
```

## Build Docker image

```bash
docker build -t kubetest .
docker run -p 8080:8080 kubetest
```

## Deploy to Hetzner Kubernetes

### Prerequisites

1. **Kubernetes cluster** on Hetzner (e.g. [kube-hetzner](https://github.com/kube-hetzner/terraform-hcloud-kube-hetzner), k3s, or managed K8s)
2. **Ingress controller** (nginx-ingress is common)
3. **Docker Hub** account for container registry

### GitHub Secrets

Add these in **Settings → Secrets and variables → Actions**:

| Secret            | Description                                        |
| ----------------- | -------------------------------------------------- |
| `DOCKER_USERNAME` | Docker Hub username                                |
| `DOCKER_PASSWORD` | Docker Hub password or access token                |
| `KUBE_CONFIG`     | Base64-encoded kubeconfig for your Hetzner cluster |

**Get KUBE_CONFIG:**

```bash
# From your machine with kubectl configured:
cat ~/.kube/config | base64 -w0
# Paste the output as KUBE_CONFIG secret
```

### Configuration

1. **Image name** — In `.github/workflows/deploy.yml`, set `IMAGE_NAME` to your Docker Hub repo (e.g. `youruser/kubetest`).

2. **Ingress** — Edit `k8s/ingress.yaml` and replace `kubetest.example.com` with your domain. Ensure DNS points to your Hetzner server.

3. **Ingress class** — If not using nginx, change `ingressClassName` in `k8s/ingress.yaml`.

### Manual deploy

```bash
# Build and push
docker build -t youruser/kubetest:latest .
docker push youruser/kubetest:latest

# Deploy
kubectl apply -f k8s/
kubectl rollout status deployment/kubetest
```

### Verify

```bash
kubectl get pods -l app=kubetest
kubectl port-forward svc/kubetest 8080:80
# curl http://localhost:8080
```
