# Lab 06: Security

**Duration:** 30 minutes  
**DCA Domain:** 5 - Security  
**Exam Weight:** 15%

---

## 🎯 Learning Objectives

After this lab you will be able to:

- Enable and use Docker Content Trust (DCT)
- Create and manage Swarm secrets
- Understand MTLS in Swarm
- Apply container security best practices
- Configure TLS for Docker daemon

---

## 📋 DCA Exam Objectives Covered

- ✅ Describe security features in Docker Engine
- ✅ Enable Docker Content Trust
- ✅ Describe the process of signing an image
- ✅ Demonstrate secrets creation and use
- ✅ Describe MTLS in Swarm
- ✅ Describe default engine security

---

## 🔬 Lab Exercises

### Exercise 6.1: Linux Security Foundations

```bash
# View namespaces for a container
docker run -d --name ns-demo alpine sleep infinity

# Check process namespaces (Linux only)
docker inspect ns-demo --format '{{.State.Pid}}'
# ls -la /proc/<PID>/ns/

# View cgroups (resource limits)
docker run -d --name cgroup-demo --memory 100m alpine sleep infinity
docker stats cgroup-demo --no-stream

# Cleanup
docker rm -f ns-demo cgroup-demo
```

### Exercise 6.2: Docker Content Trust (DCT)

```bash
# Enable DCT globally
export DOCKER_CONTENT_TRUST=1

# Try to pull unsigned image (will fail)
docker pull someuser/unsigned-image:latest 2>&1 | head -5 || echo "Failed - DCT requires signed images"

# Pull official signed image
docker pull nginx:latest

# Disable DCT
export DOCKER_CONTENT_TRUST=0

# Sign your own images (requires Docker Hub account)
# export DOCKER_CONTENT_TRUST=1
# docker push yourusername/yourimage:tag
# This creates signing keys on first push
```

### Exercise 6.3: Container Security Options

```bash
# Run as non-root user
docker run --rm --user 1000:1000 alpine id

# Read-only root filesystem
docker run --rm --read-only alpine touch /test 2>&1 || echo "Write failed (expected)"

# Read-only with writable tmpfs
docker run --rm --read-only --tmpfs /tmp alpine touch /tmp/test && echo "Write to /tmp succeeded"

# Drop all capabilities
docker run --rm --cap-drop ALL alpine ping -c 1 google.com 2>&1 || echo "Ping failed (capability dropped)"

# Add specific capability
docker run --rm --cap-drop ALL --cap-add NET_RAW alpine ping -c 1 google.com

# List default capabilities
docker run --rm alpine sh -c 'cat /proc/1/status | grep Cap'
```

### Exercise 6.4: Security Profiles

```bash
# View default seccomp profile
docker info --format '{{.SecurityOptions}}'

# Run with no seccomp (less secure, not recommended)
docker run --rm --security-opt seccomp=unconfined alpine whoami

# AppArmor (if available)
docker run --rm --security-opt apparmor=docker-default alpine whoami
```

### Exercise 6.5: Swarm Secrets

```bash
# Initialize swarm if not already
docker swarm init 2>/dev/null || echo "Already in swarm mode"

# Create secrets
echo "db_password_123" | docker secret create db_password -
echo "api_key_xyz789" | docker secret create api_key -

# List secrets
docker secret ls

# Inspect secret (content is NOT shown)
docker secret inspect db_password

# Create service using secret
docker service create --name secret-demo \
  --secret db_password \
  --secret api_key \
  alpine sh -c "cat /run/secrets/db_password && sleep infinity"

# Verify secret is accessible
sleep 5
docker service logs secret-demo

# Secret file permissions
docker exec $(docker ps -q -f name=secret-demo) ls -la /run/secrets/

# Cleanup
docker service rm secret-demo
docker secret rm db_password api_key
```

### Exercise 6.6: Swarm Configs

```bash
# Create config
cat << 'EOF' | docker config create app.conf -
[app]
debug = false
port = 8080
environment = production
EOF

# List configs
docker config ls

# Inspect config (content IS shown - not encrypted)
docker config inspect app.conf --pretty

# Use config in service
docker service create --name config-demo \
  --config source=app.conf,target=/etc/app/config.conf \
  alpine sh -c "cat /etc/app/config.conf && sleep infinity"

# Verify
sleep 5
docker service logs config-demo

# Cleanup
docker service rm config-demo
docker config rm app.conf
```

### Exercise 6.7: MTLS in Swarm

```bash
# View Swarm CA certificate info
docker swarm ca 2>/dev/null | head -20 || echo "Run on swarm manager"

# Check certificate rotation period (default 90 days)
docker info | grep -A 5 "Swarm" | grep -E "Cert|CA"

# Rotate join token (invalidates old tokens)
docker swarm join-token --rotate worker

# Swarm encrypts:
# - Control plane traffic (manager-to-manager)
# - Data plane traffic (when overlay network uses --opt encrypted)

# Create encrypted overlay network
docker network create --driver overlay --opt encrypted secure-overlay

# Cleanup
docker network rm secure-overlay 2>/dev/null
```

### Exercise 6.8: Daemon TLS Configuration

```bash
# TLS configuration in daemon.json (example - don't run this unless you have certs)
cat << 'EOF'
{
  "tls": true,
  "tlsverify": true,
  "tlscacert": "/etc/docker/ca.pem",
  "tlscert": "/etc/docker/server-cert.pem",
  "tlskey": "/etc/docker/server-key.pem",
  "hosts": ["unix:///var/run/docker.sock", "tcp://0.0.0.0:2376"]
}
EOF

# Client connection with TLS would use:
# docker --tlsverify \
#   --tlscacert=ca.pem \
#   --tlscert=cert.pem \
#   --tlskey=key.pem \
#   -H=hostname:2376 info
```

---

## 📝 Key Takeaways

| Topic | Key Point |
|-------|-----------|
| **DCT** | `DOCKER_CONTENT_TRUST=1` enables signed images |
| **Secrets** | Encrypted, stored in `/run/secrets/`, manager-only |
| **Configs** | NOT encrypted, visible in inspect |
| **MTLS** | Automatic encryption between Swarm nodes |
| **Capabilities** | Use `--cap-drop ALL` and add only what's needed |
| **Read-only** | `--read-only` with `--tmpfs` for writable dirs |

---

## 🔒 Security Best Practices Checklist

```
┌─────────────────────────────────────────────────────────────┐
│ □ Use official/verified base images                        │
│ □ Enable Docker Content Trust                              │
│ □ Run containers as non-root                               │
│ □ Use read-only filesystems where possible                 │
│ □ Drop unnecessary capabilities                            │
│ □ Use secrets for sensitive data (not ENV vars)            │
│ □ Scan images for vulnerabilities                          │
│ □ Use TLS for remote Docker daemon access                  │
│ □ Keep Docker and host OS updated                          │
│ □ Use encrypted overlay networks in Swarm                  │
└─────────────────────────────────────────────────────────────┘
```

---

## 🎯 DCA Exam Tips

- **DCT:** Know how to enable and what it does (image signing/verification)
- **Secrets vs Configs:** Secrets are encrypted at rest, configs are NOT
- **MTLS:** Automatic in Swarm, know that control plane is always encrypted
- **Capabilities:** Know common capabilities (NET_ADMIN, SYS_ADMIN, etc.)
- **daemon.json TLS:** Know the configuration options

---

## ➡️ Next Lab

Continue to [Lab 07: Kubernetes Basics](../lab-07-kubernetes/)
