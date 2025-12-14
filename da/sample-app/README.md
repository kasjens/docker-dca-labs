# Sample Applikation

En komplet demo applikation til øvelse af Docker koncepter.

## Komponenter

- **Flask API** - Python webapplikation
- **Nginx** - Reverse proxy
- **Redis** - Valgfri caching (i stack)

## Hurtig Start

### Docker Compose (Udvikling)
```bash
docker compose up -d
curl http://localhost:8080
```

### Docker Swarm (Produktion)
```bash
docker stack deploy -c docker-stack.yml myapp
```

### Kubernetes
```bash
kubectl apply -f k8s/
```
