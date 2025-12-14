# Lab 02: Installation & Configuration

**Duration:** 30 minutes  
**DCA Domain:** 3 - Installation and Configuration  
**Exam Weight:** 15%

---

## 🎯 Learning Objectives

After this lab you will be able to:

- Configure Docker daemon using daemon.json
- Set up logging drivers
- Configure storage drivers
- Troubleshoot Docker installation issues

---

## 📋 DCA Exam Objectives Covered

- ✅ Describe sizing requirements for installation
- ✅ Setup repo, storage driver selection, installation on multiple platforms
- ✅ Configure Docker daemon to start on boot
- ✅ Configuration of logging drivers (splunk, journald, etc.)
- ✅ Describe the use of namespaces, cgroups, and certificate configuration
- ✅ Interpret errors to troubleshoot installation issues

---

## 🔬 Lab Exercises

### Exercise 2.1: Explore Default Configuration

```bash
# Check current daemon configuration
docker info

# Key fields to note:
# - Storage Driver
# - Logging Driver  
# - Cgroup Driver
# - Docker Root Dir

# Check if daemon.json exists
cat /etc/docker/daemon.json 2>/dev/null || echo "No custom daemon.json"
```

### Exercise 2.2: Configure daemon.json

Create or modify `/etc/docker/daemon.json`:

```bash
# Backup existing config (if any)
sudo cp /etc/docker/daemon.json /etc/docker/daemon.json.bak 2>/dev/null

# Create new configuration
sudo tee /etc/docker/daemon.json << 'EOF'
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
EOF

# Validate JSON
cat /etc/docker/daemon.json | python3 -m json.tool
```

### Exercise 2.3: Apply Configuration Changes

```bash
# Reload daemon configuration
sudo systemctl daemon-reload
sudo systemctl restart docker

# Verify changes
docker info | grep -E "Storage Driver|Logging Driver|Live Restore"
```

### Exercise 2.4: Test Logging Configuration

```bash
# Run a container that generates logs
docker run -d --name logtest alpine sh -c "while true; do echo 'Log entry $(date)'; sleep 2; done"

# View logs
docker logs logtest

# Check log file location and size
docker inspect logtest --format '{{.LogPath}}'

# View raw log file (run as root or use sudo)
sudo cat $(docker inspect logtest --format '{{.LogPath}}')

# Cleanup
docker rm -f logtest
```

### Exercise 2.5: Per-Container Logging Override

```bash
# Override default logging driver for specific container
docker run -d --name syslog-test \
  --log-driver=syslog \
  --log-opt syslog-address=udp://localhost:514 \
  alpine sh -c "echo 'Syslog test'" 2>/dev/null || \
  echo "Syslog not available - this is expected in most lab environments"

# Alternative: local driver
docker run -d --name local-log-test \
  --log-driver=local \
  --log-opt max-size=5m \
  alpine sh -c "while true; do echo 'Local log'; sleep 5; done"

# Check driver in use
docker inspect local-log-test --format '{{.HostConfig.LogConfig.Type}}'

# Cleanup
docker rm -f local-log-test syslog-test 2>/dev/null
```

### Exercise 2.6: Docker Daemon Logs

```bash
# View Docker daemon logs (Linux)
sudo journalctl -u docker.service --no-pager | tail -50

# Follow logs in real-time
# sudo journalctl -fu docker.service

# Check daemon status
sudo systemctl status docker
```

### Exercise 2.7: Troubleshoot Common Issues

```bash
# Simulate and fix permission issue
# Try running docker without sudo (should work if user is in docker group)
docker ps

# If permission denied, add user to docker group
sudo usermod -aG docker $USER
# Note: requires logout/login to take effect

# Check docker group membership
groups

# Test connectivity to daemon
docker info > /dev/null && echo "✅ Daemon accessible" || echo "❌ Daemon not accessible"
```

---

## 📄 Configuration Files

### daemon.json (place in lab folder)

```json
{
  "storage-driver": "overlay2",
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  },
  "live-restore": true,
  "debug": false,
  "tls": false,
  "default-address-pools": [
    {"base": "172.80.0.0/16", "size": 24}
  ]
}
```

---

## 🧪 Verification

```bash
# Verify storage driver
docker info --format '{{.Driver}}' | grep -q "overlay2" && echo "✅ Storage driver: overlay2"

# Verify logging driver
docker info --format '{{.LoggingDriver}}' | grep -q "json-file" && echo "✅ Logging driver: json-file"

# Verify live restore
docker info | grep -q "Live Restore Enabled: true" && echo "✅ Live restore enabled"
```

---

## 📝 Key Takeaways

| Configuration | File/Command |
|---------------|--------------|
| **Daemon config** | `/etc/docker/daemon.json` |
| **Restart daemon** | `systemctl restart docker` |
| **Daemon logs** | `journalctl -u docker.service` |
| **Storage driver** | `overlay2` (recommended) |
| **Logging driver** | `json-file` (default) |
| **Live restore** | Keeps containers running during daemon restart |

---

## 🎯 DCA Exam Tips

- **Storage drivers:** Know overlay2 (Linux default), devicemapper (direct-lvm for production)
- **Logging drivers:** json-file (default), syslog, journald, splunk, fluentd
- **Live restore:** Allows containers to keep running when daemon is restarted
- **Troubleshooting:** Check `journalctl -u docker.service` for daemon issues

---

## ➡️ Next Lab

Continue to [Lab 03: Images & Dockerfile](../lab-03-images/)
