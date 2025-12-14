# Lab 01: Setup & Verification

**Duration:** 15 minutes  
**DCA Domain:** Foundation (Introduction to containers)

---

## 🎯 Learning Objectives

After this lab you will be able to:

- Verify Docker installation and daemon status
- Understand Docker architecture (daemon, containerd, runc)
- Run your first container
- Explain the difference between containers and VMs

---

## 📋 Prerequisites

- Docker Desktop installed (Windows/Mac) OR Docker Engine (Linux)
- Terminal/command prompt access

---

## 🔬 Lab Exercises

### Exercise 1.1: Verify Docker Installation

```bash
# Check Docker client and server version
docker version

# Expected output shows Client AND Server sections
# If Server shows errors, Docker daemon is not running
```

**What to observe:**
- Client version
- Server version (API version)
- Go version
- OS/Arch

### Exercise 1.2: Docker System Information

```bash
# Get comprehensive system info
docker info

# Look for these important fields:
docker info | grep -E "Server Version|Storage Driver|Logging Driver|Cgroup"
```

**Key information:**
- Storage Driver (should be `overlay2`)
- Logging Driver (default: `json-file`)
- Cgroup Driver (`cgroupfs` or `systemd`)
- Number of containers and images

### Exercise 1.3: Run Your First Container

```bash
# Run hello-world container
docker run hello-world

# What happens:
# 1. Docker checks for image locally
# 2. Downloads image from Docker Hub (if not found)
# 3. Creates container from image
# 4. Runs container and displays output
# 5. Container exits
```

### Exercise 1.4: Run an Interactive Container

```bash
# Run Ubuntu with interactive terminal
docker run -it ubuntu bash

# Inside the container:
cat /etc/os-release
hostname
exit

# Notice: hostname is the container ID
```

### Exercise 1.5: Container vs VM Comparison

```bash
# Start nginx container
docker run -d --name webserver nginx

# Check resource usage
docker stats webserver --no-stream

# Compare:
# - Startup time: seconds (container) vs minutes (VM)
# - Memory: MBs (container) vs GBs (VM)
# - Disk: MBs (container) vs GBs (VM)

# Cleanup
docker rm -f webserver
```

### Exercise 1.6: Explore Docker Architecture

```bash
# List running Docker processes
ps aux | grep -E "dockerd|containerd|runc" 2>/dev/null || echo "Run on Linux to see processes"

# Architecture layers:
# 1. Docker CLI (docker) -> sends commands
# 2. Docker Daemon (dockerd) -> manages containers
# 3. containerd -> container runtime
# 4. runc -> OCI runtime (creates containers)
```

---

## 🧪 Verification

Run these commands to verify your lab completion:

```bash
# 1. Docker is running
docker info > /dev/null && echo "✅ Docker daemon is running"

# 2. You can pull images
docker pull alpine:latest && echo "✅ Can pull images"

# 3. You can run containers
docker run --rm alpine echo "✅ Can run containers"
```

---

## 📝 Key Takeaways

| Topic | Key Point |
|-------|-----------|
| **Architecture** | CLI → dockerd → containerd → runc |
| **Containers vs VMs** | Containers share host kernel, VMs have own kernel |
| **Docker info** | Shows storage driver, logging driver, cgroup driver |
| **First container** | `docker run hello-world` |

---

## 🎯 DCA Exam Relevance

This lab covers foundational knowledge for:
- **Domain 3:** Installation and Configuration (15%)
- Understanding Docker Engine components
- Namespaces and cgroups (container isolation)

---

## ➡️ Next Lab

Continue to [Lab 02: Installation & Configuration](../lab-02-installation/)
