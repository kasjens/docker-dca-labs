# Sample Application

A complete demo application for practicing Docker concepts.

## Components

- **Flask API** - Python web application
- **Nginx** - Reverse proxy
- **Redis** - Optional caching (in stack)

## Quick Start

### Docker Compose (Development)
```bash
docker compose up -d
curl http://localhost:8080
```

### Docker Swarm (Production)
```bash
docker stack deploy -c docker-stack.yml myapp
```

### Kubernetes
```bash
kubectl apply -f k8s/
```
