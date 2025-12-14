# 📋 Docker DCA Command Cheat Sheet

Quick reference for Docker Certified Associate (DCA) exam commands.

---

## 🔧 Installation & Configuration (15%)

### Docker Info & Version

```bash
docker version                        # Client and server versions
docker info                           # System-wide information
docker system df                      # Disk usage
docker system prune -a                # Remove all unused data
```

### Daemon Configuration

```bash
# Config file location
/etc/docker/daemon.json

# Restart daemon
sudo systemctl restart docker

# View daemon logs
journalctl -u docker.service
journalctl -fu docker                 # Follow logs
```

### Common daemon.json Settings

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

### Image Management

```bash
docker images                         # List images
docker image ls                       # Same as above
docker image ls -a                    # Include intermediate images
docker pull nginx:latest              # Pull image
docker push myrepo/myimage:tag        # Push image
docker tag source:tag target:tag      # Tag image
docker rmi image_name                 # Remove image
docker image prune                    # Remove dangling images
docker image prune -a                 # Remove all unused images
```

### Image Inspection

```bash
docker image inspect nginx            # Full inspection
docker image inspect --format '{{.Os}}' nginx
docker image inspect --format '{{.Config.Env}}' nginx
docker image inspect --format '{{json .Config.Labels}}' nginx | jq
docker image history nginx            # Show layers
```

### Building Images

```bash
docker build -t myimage:v1 .          # Build from Dockerfile
docker build -t myimage:v1 -f Dockerfile.prod .
docker build --no-cache -t myimage:v1 .
docker build --build-arg VERSION=1.0 -t myimage:v1 .
```

### Dockerfile Instructions

```dockerfile
FROM alpine:3.18                      # Base image
LABEL maintainer="you@example.com"    # Metadata
ENV APP_HOME=/app                     # Environment variable
ARG VERSION=1.0                       # Build-time variable
WORKDIR /app                          # Working directory
COPY . .                              # Copy files
ADD archive.tar.gz /app/              # Copy + extract
RUN apk add --no-cache curl           # Execute command
EXPOSE 8080                           # Document port
VOLUME /data                          # Mount point
USER appuser                          # Run as user
HEALTHCHECK CMD curl -f http://localhost/ || exit 1
ENTRYPOINT ["python", "app.py"]       # Main command
CMD ["--port", "8080"]                # Default arguments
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

### Flatten Image to Single Layer

```bash
docker export container_id | docker import - flat-image:v1
```

### Registry Operations

```bash
docker login                          # Login to Docker Hub
docker login registry.example.com     # Login to private registry
docker logout
docker search nginx                   # Search Docker Hub
docker push myrepo/myimage:tag

# Run local registry
docker run -d -p 5000:5000 --name registry registry:2
docker tag myimage localhost:5000/myimage
docker push localhost:5000/myimage
```

---

## 🐳 Container Management

### Running Containers

```bash
docker run nginx                      # Run container
docker run -d nginx                   # Detached mode
docker run -it ubuntu bash            # Interactive terminal
docker run --rm nginx                 # Remove after exit
docker run --name mycontainer nginx   # Named container
docker run -e MY_VAR=value nginx      # Environment variable
docker run -p 8080:80 nginx           # Port mapping
docker run -v /host:/container nginx  # Volume mount
docker run --network mynet nginx      # Specific network
```

### Container Lifecycle

```bash
docker ps                             # Running containers
docker ps -a                          # All containers
docker start container_name
docker stop container_name
docker restart container_name
docker kill container_name            # Force stop
docker rm container_name
docker rm -f container_name           # Force remove
docker container prune                # Remove stopped containers
```

### Container Inspection

```bash
docker inspect container_name
docker inspect --format '{{.NetworkSettings.IPAddress}}' container_name
docker inspect --format '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' container_name
docker logs container_name
docker logs -f container_name         # Follow logs
docker logs --tail 100 container_name
docker top container_name             # Processes
docker stats                          # Resource usage
docker exec -it container_name bash   # Execute command
docker cp container:/path /local/path # Copy files
```

---

## 🌐 Networking (15%)

### Network Commands

```bash
docker network ls                     # List networks
docker network create mynetwork       # Create bridge network
docker network create --driver overlay myoverlay  # Overlay network
docker network inspect bridge
docker network connect mynetwork container_name
docker network disconnect mynetwork container_name
docker network rm mynetwork
docker network prune                  # Remove unused networks
```

### Network Drivers

| Driver | Use Case |
|--------|----------|
| **bridge** | Default, single host communication |
| **host** | Container uses host network stack |
| **none** | No networking |
| **overlay** | Multi-host (Swarm) communication |
| **macvlan** | Assign MAC address, appear on physical network |

### Port Publishing

```bash
docker run -p 8080:80 nginx           # host:container
docker run -p 80 nginx                # Random host port
docker run -P nginx                   # Publish all EXPOSE ports
docker port container_name            # Show port mappings
```

---

## 💾 Storage & Volumes (10%)

### Volume Commands

```bash
docker volume ls                      # List volumes
docker volume create myvolume
docker volume inspect myvolume
docker volume rm myvolume
docker volume prune                   # Remove unused volumes
```

### Mount Types

```bash
# Named volume
docker run -v myvolume:/data nginx

# Bind mount
docker run -v /host/path:/container/path nginx

# tmpfs mount (Linux only)
docker run --tmpfs /tmp nginx

# Read-only mount
docker run -v myvolume:/data:ro nginx
```

### Storage Drivers

| Driver | OS | Description |
|--------|-----|-------------|
| **overlay2** | Linux | Recommended, default |
| **devicemapper** | Linux | Direct-lvm for production |
| **btrfs** | Linux | Btrfs filesystem |
| **zfs** | Linux | ZFS filesystem |

---

## 🐝 Docker Swarm (25%) - LARGEST DOMAIN

### Swarm Initialization

```bash
docker swarm init                     # Initialize swarm
docker swarm init --advertise-addr 192.168.1.10
docker swarm join-token worker        # Get worker token
docker swarm join-token manager       # Get manager token
docker swarm leave                    # Leave swarm
docker swarm leave --force            # Force leave (manager)
```

### Node Management

```bash
docker node ls                        # List nodes
docker node inspect node_name
docker node promote node_name         # Promote to manager
docker node demote node_name          # Demote to worker
docker node update --availability drain node_name
docker node update --availability active node_name
docker node rm node_name
docker node update --label-add env=prod node_name
```

### Service Management

```bash
docker service create --name web nginx
docker service create --name web --replicas 3 nginx
docker service create --name web -p 8080:80 nginx
docker service ls                     # List services
docker service ps web                 # Service tasks
docker service logs web
docker service inspect web
docker service scale web=5            # Scale service
docker service update --image nginx:latest web
docker service update --replicas 10 web
docker service rm web
```

### Replicated vs Global Services

```bash
# Replicated (default): specific number of tasks
docker service create --replicas 3 nginx

# Global: one task per node
docker service create --mode global nginx
```

### Rolling Updates

```bash
docker service update --update-parallelism 2 --update-delay 10s web
docker service update --rollback web  # Rollback to previous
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
docker stack services mystack         # Services in stack
docker stack ps mystack               # Tasks in stack
docker stack rm mystack               # Remove stack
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

| Managers | Quorum | Fault Tolerance |
|:--------:|:------:|:---------------:|
| 1 | 1 | 0 |
| 2 | 2 | 0 |
| 3 | 2 | 1 |
| 5 | 3 | 2 |
| 7 | 4 | 3 |

> **Formula:** Quorum = (N/2) + 1

---

## 🔒 Security (15%)

### Docker Content Trust (DCT)

```bash
export DOCKER_CONTENT_TRUST=1         # Enable DCT
docker trust sign myrepo/myimage:tag
docker trust inspect myrepo/myimage:tag
docker trust revoke myrepo/myimage:tag
```

### Security Options

```bash
# Run as non-root
docker run --user 1000:1000 nginx

# Read-only filesystem
docker run --read-only nginx

# Drop capabilities
docker run --cap-drop ALL nginx
docker run --cap-add NET_BIND_SERVICE nginx

# Security profiles
docker run --security-opt seccomp=profile.json nginx
docker run --security-opt apparmor=docker-default nginx
```

### TLS Configuration

```bash
# Daemon TLS (in daemon.json)
{
  "tls": true,
  "tlscacert": "/etc/docker/ca.pem",
  "tlscert": "/etc/docker/server-cert.pem",
  "tlskey": "/etc/docker/server-key.pem",
  "tlsverify": true
}
```

---

## ☸️ Kubernetes Basics (NEW in v1.5)

### Kubectl Commands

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

### Basic Manifests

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

## 🎯 Exam Tips

1. **DOMC Format**: Options shown one at a time, can't go back
2. **Time Management**: ~1.5 min per question (55 questions, 90 min)
3. **Focus on Swarm**: 25% of exam - know it well!
4. **Know `--format` flags**: Used heavily for filtering output
5. **Understand differences**: CMD vs ENTRYPOINT, ADD vs COPY
6. **Practice commands**: Don't just read, type them!

---

<p align="center">
  <b>Good luck! 🍀</b>
</p>
