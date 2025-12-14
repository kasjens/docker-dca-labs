# Lab 04: Containers, Networking & Storage

**Duration:** 60 minutes  
**DCA Domains:** 4 - Networking (15%) + 6 - Storage (10%)  
**Exam Weight:** 25% combined

---

## 🎯 Learning Objectives

After this lab you will be able to:

- Manage Docker containers using CLI
- Create and manage Docker networks
- Use docker inspect with --format
- Configure volumes and bind mounts
- Understand network drivers and their use cases

---

## 📋 DCA Exam Objectives Covered

### Networking (15%)
- ✅ Describe Container Network Model (CNM)
- ✅ Describe built-in network drivers and use cases
- ✅ Create a Docker bridge network
- ✅ Publish a port so application is accessible externally
- ✅ Configure Docker to use external DNS

### Storage (10%)
- ✅ Identify correct graph drivers for various operating systems
- ✅ Describe volumes for persistent storage
- ✅ Compare object vs. block storage

---

## 🔬 Lab Exercises

### Part A: Container Management

#### Exercise 4.1: Running Containers

```bash
# Run detached container
docker run -d --name web nginx

# Run with environment variables
docker run -d --name web-env -e MY_VAR="Hello" nginx

# Run with auto-remove
docker run --rm alpine echo "I will be removed"

# Run interactively
docker run -it --name interactive ubuntu bash
# Type 'exit' to leave

# Check running containers
docker ps

# Check all containers
docker ps -a
```

#### Exercise 4.2: Container Inspection

```bash
# Full inspection
docker inspect web

# Get IP address
docker inspect web --format '{{.NetworkSettings.IPAddress}}'

# Get all network IPs (for containers on multiple networks)
docker inspect web --format '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}'

# Get environment variables
docker inspect web-env --format '{{json .Config.Env}}'

# Get mount info
docker inspect web --format '{{json .Mounts}}'

# Get port bindings
docker run -d --name web-ports -p 8080:80 nginx
docker inspect web-ports --format '{{json .NetworkSettings.Ports}}'
```

#### Exercise 4.3: Container Operations

```bash
# Execute command in running container
docker exec web ls /usr/share/nginx/html
docker exec -it web bash

# View logs
docker logs web
docker logs -f web --tail 10

# Copy files
echo "Custom page" > /tmp/index.html
docker cp /tmp/index.html web:/usr/share/nginx/html/

# Resource stats
docker stats --no-stream

# Cleanup
docker rm -f web web-env web-ports interactive 2>/dev/null
```

---

### Part B: Networking

#### Exercise 4.4: Default Networks

```bash
# List networks
docker network ls

# Inspect bridge network
docker network inspect bridge

# Run containers and test connectivity
docker run -d --name net1 nginx
docker run -d --name net2 nginx

# Get IPs
IP1=$(docker inspect net1 --format '{{.NetworkSettings.IPAddress}}')
IP2=$(docker inspect net2 --format '{{.NetworkSettings.IPAddress}}')

echo "net1: $IP1"
echo "net2: $IP2"

# Test connectivity (from net1 to net2)
docker exec net1 curl -s http://$IP2 | head -5
```

#### Exercise 4.5: User-Defined Bridge Network

```bash
# Create custom network
docker network create mynetwork

# Run containers on custom network
docker run -d --name app1 --network mynetwork nginx
docker run -d --name app2 --network mynetwork nginx

# Test DNS resolution (works on user-defined networks!)
docker exec app1 ping -c 2 app2

# Containers can resolve each other by name
docker exec app1 curl -s http://app2 | head -5
```

#### Exercise 4.6: Network Drivers

```bash
# Bridge (default) - single host
docker network create --driver bridge bridge-net

# Host - uses host network stack
docker run -d --name host-nginx --network host nginx
# Access via http://localhost:80 (Linux only)

# None - no networking
docker run -d --name no-net --network none alpine sleep infinity
docker exec no-net ip addr  # Only loopback

# Cleanup
docker rm -f host-nginx no-net 2>/dev/null
docker network rm bridge-net 2>/dev/null
```

#### Exercise 4.7: Port Publishing

```bash
# Specific port mapping
docker run -d --name p1 -p 8080:80 nginx

# Random host port
docker run -d --name p2 -p 80 nginx

# Show port mappings
docker port p1
docker port p2

# Test access
curl -s http://localhost:8080 | head -5

# Cleanup
docker rm -f p1 p2
```

---

### Part C: Storage & Volumes

#### Exercise 4.8: Volume Operations

```bash
# Create volume
docker volume create mydata

# List volumes
docker volume ls

# Inspect volume
docker volume inspect mydata

# Use volume in container
docker run -d --name vol-test -v mydata:/data alpine sh -c "echo 'Hello' > /data/test.txt && sleep infinity"

# Verify data persists
docker exec vol-test cat /data/test.txt

# Stop and remove container
docker rm -f vol-test

# Data still exists in volume - create new container
docker run --rm -v mydata:/data alpine cat /data/test.txt
```

#### Exercise 4.9: Bind Mounts

```bash
# Create local directory
mkdir -p /tmp/bind-test
echo "Host file content" > /tmp/bind-test/file.txt

# Mount to container
docker run -d --name bind-test -v /tmp/bind-test:/data alpine sleep infinity

# Read from container
docker exec bind-test cat /data/file.txt

# Write from container
docker exec bind-test sh -c "echo 'Container wrote this' >> /data/file.txt"

# Verify on host
cat /tmp/bind-test/file.txt

# Cleanup
docker rm -f bind-test
```

#### Exercise 4.10: Read-Only Mounts

```bash
# Mount as read-only
docker run -d --name ro-test -v mydata:/data:ro alpine sleep infinity

# Try to write (will fail)
docker exec ro-test sh -c "echo 'test' > /data/newfile.txt" || echo "Write failed (expected)"

# Cleanup
docker rm -f ro-test
docker volume rm mydata
```

#### Exercise 4.11: tmpfs Mount

```bash
# Create container with tmpfs mount (memory-based, not persisted)
docker run -d --name tmpfs-test --tmpfs /tmp:rw,size=100m alpine sleep infinity

# Write to tmpfs
docker exec tmpfs-test sh -c "echo 'Temporary data' > /tmp/temp.txt"
docker exec tmpfs-test cat /tmp/temp.txt

# Inspect mounts
docker inspect tmpfs-test --format '{{json .Mounts}}'

# Cleanup
docker rm -f tmpfs-test
```

---

## 📄 Lab Files

### docker-compose.yml (Network Example)
```yaml
version: '3.8'

services:
  web:
    image: nginx:alpine
    ports:
      - "8080:80"
    networks:
      - frontend

  api:
    image: nginx:alpine
    networks:
      - frontend
      - backend

  db:
    image: alpine
    command: sleep infinity
    networks:
      - backend

networks:
  frontend:
    driver: bridge
  backend:
    driver: bridge
    internal: true  # No external access
```

---

## 📝 Key Takeaways

| Topic | Key Point |
|-------|-----------|
| **Network drivers** | bridge (default), host, none, overlay, macvlan |
| **User-defined networks** | Enable DNS resolution between containers |
| **--format flag** | Go templates for extracting specific data |
| **Volumes** | Persist beyond container lifecycle |
| **Bind mounts** | Map host paths directly |
| **tmpfs** | In-memory, not persisted |

---

## 🎯 DCA Exam Tips

- **CNM:** Network, Endpoint, Sandbox
- **Bridge vs overlay:** Bridge is single-host, overlay is multi-host (Swarm)
- **DNS:** Only works on user-defined networks, not default bridge
- **Storage drivers:** overlay2 (Linux default), devicemapper for production
- **Volume vs bind mount:** Volumes are managed by Docker, bind mounts are host paths

---

## ➡️ Next Lab

Continue to [Lab 05: Docker Swarm](../lab-05-swarm/) - **25% of exam!**
