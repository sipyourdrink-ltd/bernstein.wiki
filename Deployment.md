# Deployment

This guide covers deploying Bernstein in production: Docker Compose for local/dev clusters, Kubernetes via Helm for production, and TLS termination for remote access.

---

## Prerequisites

- Docker 24+ with Compose v2
- (For K8s) kubectl + Helm 3.12+
- At least one LLM provider API key (e.g., `ANTHROPIC_API_KEY`)

---

## Docker Compose

### Quick start

```bash
# 1. Copy and fill in API keys
cp .env.example .env
$EDITOR .env

# 2. Build and start
docker compose up --build -d

# 3. Verify
curl http://localhost:8052/health
docker compose ps
```

### Scale workers

```bash
docker compose up --scale bernstein-worker=4 -d
```

### Services

| Service | Description | Port |
|---------|-------------|------|
| `bernstein-server` | Task server (shared state coordinator) | 8052 |
| `bernstein-orchestrator` | Reads backlog, decomposes goals | -- |
| `bernstein-worker` | Claims and executes tasks via CLI agents | -- |
| `postgres` | Persistent task store | 5432 |
| `redis` | Distributed locks for multi-node task claiming | 6379 |

### Environment variables

| Variable | Required | Description |
|----------|----------|-------------|
| `BERNSTEIN_AUTH_TOKEN` | Yes | Shared secret for inter-node auth |
| `BERNSTEIN_STORAGE_BACKEND` | No | `memory` (default), `postgres`, or `redis` |
| `BERNSTEIN_DATABASE_URL` | If postgres/redis | PostgreSQL DSN |
| `BERNSTEIN_REDIS_URL` | If redis | Redis URL |
| `ANTHROPIC_API_KEY` | If using Claude | Claude API key |
| `OPENAI_API_KEY` | If using Codex | OpenAI API key |
| `GOOGLE_API_KEY` | If using Gemini | Google AI API key |

### Persistent state

`.sdd/` is mounted as a named volume (`sdd-data`). Back it up:

```bash
docker run --rm -v bernstein_sdd-data:/data -v $(pwd):/backup \
  alpine tar czf /backup/sdd-backup.tar.gz /data
```

---

## Kubernetes (Helm)

### Setup

```bash
# Add Bitnami repo (required for PostgreSQL + Redis sub-charts)
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update

# Create provider keys secret
kubectl create secret generic bernstein-provider-keys \
  --from-literal=ANTHROPIC_API_KEY="sk-ant-..." \
  --from-literal=OPENAI_API_KEY="sk-..." \
  --from-literal=GOOGLE_API_KEY="AIza..."

# Install
helm dependency update ./deploy/helm/bernstein
helm install bernstein ./deploy/helm/bernstein \
  --namespace bernstein \
  --create-namespace \
  --set providerKeys.existingSecret=bernstein-provider-keys
```

### Architecture

```
                      ┌─────────────────┐
                      │  Ingress (opt.)  │
                      └────────┬────────┘
                               │
                ┌──────────────v──────────────┐
                │      bernstein-server        │
                │   Deployment + Service       │
                │   (ClusterIP :8052)          │
                └──┬──────────────────────┬───┘
                   │                      │
     ┌─────────────v─────────┐   ┌────────v────────────┐
     │  bernstein-orchestrat │   │  bernstein-worker    │
     │  Deployment (1 pod)   │   │  StatefulSet (N pods)│
     └───────────────────────┘   └─────────────────────┘
                   │                      │
          ┌────────v────────┐   ┌─────────v──────────┐
          │   PostgreSQL    │   │       Redis          │
          │  (bitnami chart)│   │  (bitnami chart)    │
          └─────────────────┘   └────────────────────┘
```

### Resource sizing

| Role | Replicas | CPU req | Mem req | Notes |
|------|----------|---------|---------|-------|
| server | 1 | 100m | 256Mi | Stateful, single replica |
| orchestrator | 1 | 100m | 128Mi | Reads backlog, no heavy compute |
| worker | 2-20 | 500m | 512Mi | Scale based on task throughput |

Workers make outbound calls to LLM APIs and run CLI binaries. They do not need GPUs.

### Common overrides

```bash
# Scale workers
--set worker.replicaCount=8

# Disable HPA
--set worker.autoscaling.enabled=false

# Enable ingress
--set ingress.enabled=true \
--set ingress.className=nginx \
--set "ingress.hosts[0].host=bernstein.example.com"

# External database (skip sub-charts)
--set postgresql.enabled=false \
--set redis.enabled=false \
--set externalDatabase.url="postgresql://..." \
--set externalRedis.url="redis://..."
```

### Upgrade / Uninstall

```bash
helm upgrade bernstein ./deploy/helm/bernstein --namespace bernstein
helm uninstall bernstein --namespace bernstein
```

---

## TLS Termination

Bernstein's task server speaks plain HTTP. For remote access, terminate TLS at a reverse proxy.

### Nginx

```nginx
server {
    listen 443 ssl http2;
    server_name bernstein.example.com;

    ssl_certificate     /etc/letsencrypt/live/bernstein.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/bernstein.example.com/privkey.pem;
    ssl_protocols       TLSv1.2 TLSv1.3;

    location / {
        proxy_pass         http://127.0.0.1:8052;
        proxy_set_header   Host $host;
        proxy_set_header   X-Real-IP $remote_addr;
        proxy_set_header   X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header   X-Forwarded-Proto $scheme;
        proxy_read_timeout 120s;
    }
}
```

### Caddy (automatic HTTPS)

```caddyfile
bernstein.example.com {
    reverse_proxy 127.0.0.1:8052
}
```

### Worker nodes over TLS

```bash
# Central server
BERNSTEIN_BIND_HOST=0.0.0.0 BERNSTEIN_AUTH_TOKEN=<secret> bernstein run

# Remote worker
BERNSTEIN_SERVER_URL=https://bernstein.example.com \
  BERNSTEIN_AUTH_TOKEN=<secret> \
  bernstein worker
```

---

## Secrets Management

Never put API keys in `values.yaml`. Options:

- **Kubernetes Secrets** (`kubectl create secret`) -- simplest
- **External Secrets Operator** -- sync from AWS Secrets Manager, Vault, GCP
- **Sealed Secrets** -- encrypted secrets committed to git

---

## Health Checks

```bash
# Docker
curl http://localhost:8052/health

# Kubernetes
kubectl exec -n bernstein deploy/bernstein-server -- \
  curl -s http://localhost:8052/health
```

---

## CI/CD Integration

```bash
docker build -t your-registry/bernstein:$GIT_SHA .
docker push your-registry/bernstein:$GIT_SHA

helm upgrade bernstein ./deploy/helm/bernstein \
  --set image.repository=your-registry/bernstein \
  --set image.tag=$GIT_SHA
```
