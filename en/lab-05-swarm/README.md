# Lab 05: Docker Swarm

**Duration:** 60 minutes  
**DCA Domain:** 1 - Orchestration  
**Exam Weight:** 25% ⚠️ LARGEST DOMAIN

---

## ⚠️ CRITICAL: This is 25% of your exam!

Docker Swarm is the single largest exam domain. You MUST understand:
- Swarm initialization and management
- Services (replicated vs global)
- Stacks and compose files
- Quorum and fault tolerance
- Secrets and configs

---

## 🎯 Learning Objectives

After this lab you will be able to:

- Initialize and manage a Swarm cluster
- Deploy and scale services
- Use placement constraints
- Deploy stacks with compose files
- Manage secrets and configs
- Understand quorum and fault tolerance

---

## 📋 DCA Exam Objectives Covered

- ✅ Complete setup of swarm cluster with managers and workers
- ✅ Describe the importance of quorum in a swarm cluster
- ✅ Difference between running a container and running a service
- ✅ Run replicated and global services
- ✅ Apply node labels for placement of tasks
- ✅ Convert application deployment into stack file
- ✅ Demonstrate secrets creation and use

---

## 💻 Lab Environment Options

### Option A: Docker Desktop with Single Node
Works for basic exercises, but limited for multi-node features.

### Option B: Play with Docker (Recommended)
1. Visit [labs.play-with-docker.com](https://labs.play-with-docker.com/)
2. Create 3-5 instances for full Swarm testing

### Option C: Multipass VMs (Local)
```bash
# Create 3 VMs
multipass launch -n manager1 docker
multipass launch -n worker1 docker
multipass launch -n worker2 docker
```

---

## 🔬 Lab Exercises

### Exercise 5.1: Initialize Swarm

```bash
# Initialize swarm (run on manager node)
docker swarm init

# If multiple IPs, specify advertise address
docker swarm init --advertise-addr 192.168.1.10

# Get join tokens
docker swarm join-token worker
docker swarm join-token manager

# View swarm info
docker info | grep -A 10 "Swarm"
```

### Exercise 5.2: Node Management

```bash
# List nodes (run on manager)
docker node ls

# Inspect a node
docker node inspect self --pretty

# Add labels to node
docker node update --label-add env=prod $(docker node ls -q)
docker node update --label-add datacenter=eu $(docker node ls -q)

# View labels
docker node inspect --format '{{json .Spec.Labels}}' $(docker node ls -q)

# Node availability states
# active - can receive tasks
# pause - no new tasks, existing continue
# drain - no new tasks, existing moved
docker node update --availability drain <node-id>
docker node update --availability active <node-id>
```

### Exercise 5.3: Create Services

```bash
# Create a simple service
docker service create --name web nginx

# Create with replicas
docker service create --name web-replicas --replicas 3 nginx

# Create with published port
docker service create --name web-port -p 8080:80 --replicas 3 nginx

# List services
docker service ls

# List tasks (containers) for a service
docker service ps web-replicas

# View service logs
docker service logs web-port

# Inspect service
docker service inspect web-port --pretty
```

### Exercise 5.4: Replicated vs Global Services

```bash
# Replicated (default): specific number of tasks
docker service create --name replicated --replicas 3 alpine sleep infinity

# Global: one task per node in the cluster
docker service create --name global --mode global alpine sleep infinity

# Compare
docker service ls
docker service ps replicated
docker service ps global

# Cleanup
docker service rm replicated global
```

### Exercise 5.5: Scaling Services

```bash
# Scale up
docker service scale web-replicas=5

# Scale down
docker service scale web-replicas=2

# Scale multiple services
docker service scale web-port=5 web-replicas=5

# Verify
docker service ls
```

### Exercise 5.6: Rolling Updates

```bash
# Create service with update config
docker service create --name rolling \
  --replicas 5 \
  --update-parallelism 2 \
  --update-delay 10s \
  nginx:1.24

# Update image
docker service update --image nginx:1.25 rolling

# Watch the rolling update
watch docker service ps rolling

# Rollback if needed
docker service update --rollback rolling

# Cleanup
docker service rm rolling
```

### Exercise 5.7: Placement Constraints

```bash
# Add labels to node first
docker node update --label-add env=prod $(docker node ls -q)

# Constraint: only on manager nodes
docker service create --name manager-only \
  --constraint 'node.role==manager' \
  nginx

# Constraint: only on nodes with specific label
docker service create --name prod-only \
  --constraint 'node.labels.env==prod' \
  nginx

# View placement
docker service ps manager-only
docker service ps prod-only

# Cleanup
docker service rm manager-only prod-only
```

### Exercise 5.8: Deploy Stack

Create `docker-stack.yml`:
```yaml
version: '3.8'

services:
  web:
    image: nginx:alpine
    deploy:
      replicas: 3
      update_config:
        parallelism: 2
        delay: 10s
      restart_policy:
        condition: on-failure
    ports:
      - "8080:80"
    networks:
      - frontend

  api:
    image: nginx:alpine
    deploy:
      replicas: 2
      placement:
        constraints:
          - node.role == worker
    networks:
      - frontend
      - backend

  redis:
    image: redis:alpine
    deploy:
      replicas: 1
    networks:
      - backend

networks:
  frontend:
    driver: overlay
  backend:
    driver: overlay
    internal: true
```

Deploy and manage:
```bash
# Deploy stack
docker stack deploy -c docker-stack.yml myapp

# List stacks
docker stack ls

# List services in stack
docker stack services myapp

# List tasks in stack
docker stack ps myapp

# Remove stack
docker stack rm myapp
```

### Exercise 5.9: Secrets Management

```bash
# Create secret from command line
echo "mypassword123" | docker secret create db_password -

# Create secret from file
echo "supersecret" > /tmp/api_key.txt
docker secret create api_key /tmp/api_key.txt
rm /tmp/api_key.txt

# List secrets
docker secret ls

# Use secret in service
docker service create --name secret-test \
  --secret db_password \
  alpine cat /run/secrets/db_password

# Secrets appear in /run/secrets/<secret_name>
docker service logs secret-test

# Cleanup
docker service rm secret-test
docker secret rm db_password api_key
```

### Exercise 5.10: Configs

```bash
# Create config
echo "server { listen 80; }" | docker config create nginx.conf -

# List configs
docker config ls

# Use config in service
docker service create --name config-test \
  --config source=nginx.conf,target=/etc/nginx/conf.d/default.conf \
  nginx

# Cleanup
docker service rm config-test
docker config rm nginx.conf
```

### Exercise 5.11: Quorum Understanding

```
┌─────────────────────────────────────────────────────────────┐
│                    QUORUM FORMULA                           │
│                                                             │
│              Quorum = (N / 2) + 1                           │
│                                                             │
│  Managers  │  Quorum  │  Fault Tolerance                   │
│  ──────────┼──────────┼─────────────────                   │
│     1      │    1     │     0 (no fault tolerance)         │
│     2      │    2     │     0 (AVOID! worse than 1)        │
│     3      │    2     │     1 manager can fail             │
│     5      │    3     │     2 managers can fail            │
│     7      │    4     │     3 managers can fail            │
│                                                             │
│  RECOMMENDATION: Use odd numbers (3, 5, or 7 managers)     │
└─────────────────────────────────────────────────────────────┘
```

---

## 📄 Lab Files

### docker-stack.yml
```yaml
version: '3.8'

services:
  web:
    image: nginx:alpine
    deploy:
      replicas: 3
      update_config:
        parallelism: 2
        delay: 10s
    ports:
      - "8080:80"
    networks:
      - frontend

  api:
    image: nginx:alpine
    deploy:
      replicas: 2
    networks:
      - frontend
      - backend

  redis:
    image: redis:alpine
    deploy:
      replicas: 1
    networks:
      - backend

networks:
  frontend:
    driver: overlay
  backend:
    driver: overlay
    internal: true
```

---

## 📝 Key Takeaways

| Topic | Key Point |
|-------|-----------|
| **Swarm init** | `docker swarm init --advertise-addr IP` |
| **Replicated vs Global** | Replicated has N tasks, Global has 1 per node |
| **Rolling updates** | `--update-parallelism` and `--update-delay` |
| **Secrets** | Stored in `/run/secrets/<name>` in container |
| **Quorum** | (N/2)+1 managers needed for cluster operation |
| **Fault tolerance** | Use 3, 5, or 7 managers (odd numbers!) |

---

## 🎯 DCA Exam Tips

- **Quorum is critical:** Know the formula and fault tolerance numbers!
- **Replicated vs Global:** Be able to identify which mode for given scenarios
- **Stack deploy:** Uses compose v3 format, replaces `docker-compose up`
- **Secrets vs Configs:** Secrets are encrypted, configs are not
- **Node availability:** Know active, pause, drain states

---

## ➡️ Next Lab

Continue to [Lab 06: Security](../lab-06-security/)
