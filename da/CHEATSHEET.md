# 📋 Docker DCA Kommando Cheat Sheet

Hurtig reference til Docker Certified Associate (DCA) eksamenskommandoer.

---

## 🔧 Installation & Konfiguration (15%)

### Docker Info & Version

```bash
docker version                        # Client og server versioner
docker info                           # System-wide information
docker system df                      # Diskforbrug
docker system prune -a                # Fjern alt ubrugt data
```

### Daemon Konfiguration

```bash
# Konfigurationsfil placering
/etc/docker/daemon.json

# Genstart daemon
sudo systemctl restart docker

# Vis daemon logs
journalctl -u docker.service
journalctl -fu docker                 # Følg logs
```

### Almindelige daemon.json Indstillinger

```json
{
  "storage-driver": "overlay2",
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  },
  "live-restore": true,
  "default-address-pools": [
    {"base": "172.80.0.0/16", "size": 24}
  ]
}
```

---

## 📦 Images & Dockerfile (20%)

### Image Håndtering

```bash
docker images                         # List images
docker image ls                       # Samme som ovenfor
docker image ls -a                    # Inkluder mellemliggende images
docker pull nginx:latest              # Hent image
docker push myrepo/myimage:tag        # Push image
docker tag source:tag target:tag      # Tag image
docker rmi image_name                 # Fjern image
docker image prune                    # Fjern dangling images
docker image prune -a                 # Fjern alle ubrugte images
```

### Image Inspektion

```bash
docker image inspect nginx            # Fuld inspektion
docker image inspect --format '{{.Os}}' nginx
docker image inspect --format '{{.Config.Env}}' nginx
docker image inspect --format '{{json .Config.Labels}}' nginx | jq
docker image history nginx            # Vis layers
```

### Bygge Images

```bash
docker build -t myimage:v1 .          # Byg fra Dockerfile
docker build -t myimage:v1 -f Dockerfile.prod .
docker build --no-cache -t myimage:v1 .
docker build --build-arg VERSION=1.0 -t myimage:v1 .
```

### Dockerfile Instruktioner

```dockerfile
FROM alpine:3.18                      # Base image
LABEL maintainer="you@example.com"    # Metadata
ENV APP_HOME=/app                     # Environment variabel
ARG VERSION=1.0                       # Build-time variabel
WORKDIR /app                          # Arbejdsmappe
COPY . .                              # Kopier filer
ADD archive.tar.gz /app/              # Kopier + udpak
RUN apk add --no-cache curl           # Udfør kommando
EXPOSE 8080                           # Dokumenter port
VOLUME /data                          # Mount point
USER appuser                          # Kør som bruger
HEALTHCHECK CMD curl -f http://localhost/ || exit 1
ENTRYPOINT ["python", "app.py"]       # Hovedkommando
CMD ["--port", "8080"]                # Standard argumenter
```

### Multi-stage Build

```dockerfile
# Build stage
FROM golang:1.21 AS builder
WORKDIR /app
COPY . .
RUN go build -o myapp

# Production stage
FROM alpine:3.18
COPY --from=builder /app/myapp /usr/local/bin/
CMD ["myapp"]
```

### Flad Image til Enkelt Layer

```bash
docker export container_id | docker import - flat-image:v1
```

### Registry Operationer

```bash
docker login                          # Login til Docker Hub
docker login registry.example.com     # Login til privat registry
docker logout
docker search nginx                   # Søg Docker Hub
docker push myrepo/myimage:tag

# Kør lokal registry
docker run -d -p 5000:5000 --name registry registry:2
docker tag myimage localhost:5000/myimage
docker push localhost:5000/myimage
```

---

## 🐳 Container Håndtering

### Kørsel af Containere

```bash
docker run nginx                      # Kør container
docker run -d nginx                   # Detached mode
docker run -it ubuntu bash            # Interaktiv terminal
docker run --rm nginx                 # Fjern efter exit
docker run --name mycontainer nginx   # Navngivet container
docker run -e MY_VAR=value nginx      # Environment variabel
docker run -p 8080:80 nginx           # Port mapping
docker run -v /host:/container nginx  # Volume mount
docker run --network mynet nginx      # Specifikt netværk
```

### Container Livscyklus

```bash
docker ps                             # Kørende containere
docker ps -a                          # Alle containere
docker start container_name
docker stop container_name
docker restart container_name
docker kill container_name            # Tving stop
docker rm container_name
docker rm -f container_name           # Tving fjern
docker container prune                # Fjern stoppede containere
```

### Container Inspektion

```bash
docker inspect container_name
docker inspect --format '{{.NetworkSettings.IPAddress}}' container_name
docker inspect --format '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' container_name
docker logs container_name
docker logs -f container_name         # Følg logs
docker logs --tail 100 container_name
docker top container_name             # Processer
docker stats                          # Ressourceforbrug
docker exec -it container_name bash   # Udfør kommando
docker cp container:/path /local/path # Kopier filer
```

---

## 🌐 Netværk (15%)

### Netværkskommandoer

```bash
docker network ls                     # List netværk
docker network create mynetwork       # Opret bridge netværk
docker network create --driver overlay myoverlay  # Overlay netværk
docker network inspect bridge
docker network connect mynetwork container_name
docker network disconnect mynetwork container_name
docker network rm mynetwork
docker network prune                  # Fjern ubrugte netværk
```

### Netværksdrivere

| Driver | Anvendelse |
|--------|------------|
| **bridge** | Standard, single host kommunikation |
| **host** | Container bruger host network stack |
| **none** | Ingen netværk |
| **overlay** | Multi-host (Swarm) kommunikation |
| **macvlan** | Tildel MAC adresse, fremstå på fysisk netværk |

### Port Publishing

```bash
docker run -p 8080:80 nginx           # host:container
docker run -p 80 nginx                # Tilfældig host port
docker run -P nginx                   # Publish alle EXPOSE porte
docker port container_name            # Vis port mappings
```

---

## 💾 Storage & Volumes (10%)

### Volume Kommandoer

```bash
docker volume ls                      # List volumes
docker volume create myvolume
docker volume inspect myvolume
docker volume rm myvolume
docker volume prune                   # Fjern ubrugte volumes
```

### Mount Typer

```bash
# Named volume
docker run -v myvolume:/data nginx

# Bind mount
docker run -v /host/path:/container/path nginx

# tmpfs mount (kun Linux)
docker run --tmpfs /tmp nginx

# Read-only mount
docker run -v myvolume:/data:ro nginx
```

### Storage Drivere

| Driver | OS | Beskrivelse |
|--------|-----|-------------|
| **overlay2** | Linux | Anbefalet, standard |
| **devicemapper** | Linux | Direct-lvm til produktion |
| **btrfs** | Linux | Btrfs filsystem |
| **zfs** | Linux | ZFS filsystem |

---

## 🐝 Docker Swarm (25%) - STØRSTE DOMÆNE

### Swarm Initialisering

```bash
docker swarm init                     # Initialiser swarm
docker swarm init --advertise-addr 192.168.1.10
docker swarm join-token worker        # Hent worker token
docker swarm join-token manager       # Hent manager token
docker swarm leave                    # Forlad swarm
docker swarm leave --force            # Tving forlad (manager)
```

### Node Håndtering

```bash
docker node ls                        # List nodes
docker node inspect node_name
docker node promote node_name         # Forfrem til manager
docker node demote node_name          # Degrader til worker
docker node update --availability drain node_name
docker node update --availability active node_name
docker node rm node_name
docker node update --label-add env=prod node_name
```

### Service Håndtering

```bash
docker service create --name web nginx
docker service create --name web --replicas 3 nginx
docker service create --name web -p 8080:80 nginx
docker service ls                     # List services
docker service ps web                 # Service tasks
docker service logs web
docker service inspect web
docker service scale web=5            # Skalér service
docker service update --image nginx:latest web
docker service update --replicas 10 web
docker service rm web
```

### Replicated vs Global Services

```bash
# Replicated (standard): specifikt antal tasks
docker service create --replicas 3 nginx

# Global: én task per node
docker service create --mode global nginx
```

### Rolling Updates

```bash
docker service update --update-parallelism 2 --update-delay 10s web
docker service update --rollback web  # Rollback til tidligere
```

### Placement Constraints

```bash
docker service create --constraint 'node.role==worker' nginx
docker service create --constraint 'node.labels.env==prod' nginx
docker service create --constraint 'node.hostname==node1' nginx
```

### Stacks

```bash
docker stack deploy -c docker-compose.yml mystack
docker stack ls                       # List stacks
docker stack services mystack         # Services i stack
docker stack ps mystack               # Tasks i stack
docker stack rm mystack               # Fjern stack
```

### Secrets & Configs

```bash
# Secrets
echo "mypassword" | docker secret create db_password -
docker secret ls
docker secret inspect db_password
docker service create --secret db_password nginx

# Configs
docker config create nginx.conf ./nginx.conf
docker config ls
docker service create --config source=nginx.conf,target=/etc/nginx/nginx.conf nginx
```

### Quorum & High Availability

| Managers | Quorum | Fejltolerance |
|:--------:|:------:|:-------------:|
| 1 | 1 | 0 |
| 2 | 2 | 0 |
| 3 | 2 | 1 |
| 5 | 3 | 2 |
| 7 | 4 | 3 |

> **Formel:** Quorum = (N/2) + 1

---

## 🔒 Sikkerhed (15%)

### Docker Content Trust (DCT)

```bash
export DOCKER_CONTENT_TRUST=1         # Aktiver DCT
docker trust sign myrepo/myimage:tag
docker trust inspect myrepo/myimage:tag
docker trust revoke myrepo/myimage:tag
```

### Sikkerhedsindstillinger

```bash
# Kør som non-root
docker run --user 1000:1000 nginx

# Read-only filsystem
docker run --read-only nginx

# Fjern capabilities
docker run --cap-drop ALL nginx
docker run --cap-add NET_BIND_SERVICE nginx

# Sikkerhedsprofiler
docker run --security-opt seccomp=profile.json nginx
docker run --security-opt apparmor=docker-default nginx
```

### TLS Konfiguration

```bash
# Daemon TLS (i daemon.json)
{
  "tls": true,
  "tlscacert": "/etc/docker/ca.pem",
  "tlscert": "/etc/docker/server-cert.pem",
  "tlskey": "/etc/docker/server-key.pem",
  "tlsverify": true
}
```

---

## ☸️ Kubernetes Basics (NYT i v1.5)

### Kubectl Kommandoer

```bash
kubectl get pods
kubectl get deployments
kubectl get services
kubectl describe pod pod_name
kubectl logs pod_name
kubectl exec -it pod_name -- /bin/sh
kubectl apply -f manifest.yaml
kubectl delete -f manifest.yaml
```

### Basis Manifests

```yaml
# Deployment
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:latest
        ports:
        - containerPort: 80

---
# Service
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  type: NodePort
  selector:
    app: nginx
  ports:
  - port: 80
    targetPort: 80
    nodePort: 30080
```

---

## 🎯 Eksamentips

1. **DOMC Format**: Options vises én ad gangen, kan ikke gå tilbage
2. **Tidsstyring**: ~1.5 min per spørgsmål (55 spørgsmål, 90 min)
3. **Fokus på Swarm**: 25% af eksamen - kend det godt!
4. **Kend `--format` flags**: Bruges meget til filtrering af output
5. **Forstå forskelle**: CMD vs ENTRYPOINT, ADD vs COPY
6. **Øv kommandoer**: Læs ikke bare, skriv dem!

---

<p align="center">
  <b>Held og lykke! 🍀</b>
</p>
