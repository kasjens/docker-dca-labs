# Lab 01: Setup & Verificering

**Varighed:** 15 minutter  
**DCA Domæne:** Grundlag (Introduktion til containere)

---

## 🎯 Læringsmål

Efter denne lab vil du kunne:

- Verificere Docker installation og daemon status
- Forstå Docker arkitektur (daemon, containerd, runc)
- Køre din første container
- Forklare forskellen mellem containere og VMs

---

## 📋 Forudsætninger

- Docker Desktop installeret (Windows/Mac) ELLER Docker Engine (Linux)
- Terminal/kommandoprompt adgang

---

## 🔬 Lab Øvelser

### Øvelse 1.1: Verificer Docker Installation

```bash
# Tjek Docker client og server version
docker version

# Forventet output viser Client OG Server sektioner
# Hvis Server viser fejl, kører Docker daemon ikke
```

**Hvad du skal observere:**
- Client version
- Server version (API version)
- Go version
- OS/Arch

### Øvelse 1.2: Docker System Information

```bash
# Få omfattende system info
docker info

# Kig efter disse vigtige felter:
docker info | grep -E "Server Version|Storage Driver|Logging Driver|Cgroup"
```

**Nøgleinformation:**
- Storage Driver (bør være `overlay2`)
- Logging Driver (standard: `json-file`)
- Cgroup Driver (`cgroupfs` eller `systemd`)
- Antal containere og images

### Øvelse 1.3: Kør Din Første Container

```bash
# Kør hello-world container
docker run hello-world

# Hvad der sker:
# 1. Docker tjekker for image lokalt
# 2. Downloader image fra Docker Hub (hvis ikke fundet)
# 3. Opretter container fra image
# 4. Kører container og viser output
# 5. Container stopper
```

### Øvelse 1.4: Kør en Interaktiv Container

```bash
# Kør Ubuntu med interaktiv terminal
docker run -it ubuntu bash

# Inde i containeren:
cat /etc/os-release
hostname
exit

# Bemærk: hostname er container ID
```

### Øvelse 1.5: Container vs VM Sammenligning

```bash
# Start nginx container
docker run -d --name webserver nginx

# Tjek ressourceforbrug
docker stats webserver --no-stream

# Sammenlign:
# - Opstartstid: sekunder (container) vs minutter (VM)
# - Hukommelse: MBs (container) vs GBs (VM)
# - Disk: MBs (container) vs GBs (VM)

# Oprydning
docker rm -f webserver
```

### Øvelse 1.6: Udforsk Docker Arkitektur

```bash
# List kørende Docker processer
ps aux | grep -E "dockerd|containerd|runc" 2>/dev/null || echo "Kør på Linux for at se processer"

# Arkitekturlag:
# 1. Docker CLI (docker) -> sender kommandoer
# 2. Docker Daemon (dockerd) -> håndterer containere
# 3. containerd -> container runtime
# 4. runc -> OCI runtime (opretter containere)
```

---

## 🧪 Verificering

Kør disse kommandoer for at verificere din lab gennemførelse:

```bash
# 1. Docker kører
docker info > /dev/null && echo "✅ Docker daemon kører"

# 2. Du kan hente images
docker pull alpine:latest && echo "✅ Kan hente images"

# 3. Du kan køre containere
docker run --rm alpine echo "✅ Kan køre containere"
```

---

## 📝 Vigtige Pointer

| Emne | Nøglepunkt |
|------|------------|
| **Arkitektur** | CLI → dockerd → containerd → runc |
| **Containere vs VMs** | Containere deler host kernel, VMs har egen kernel |
| **Docker info** | Viser storage driver, logging driver, cgroup driver |
| **Første container** | `docker run hello-world` |

---

## 🎯 DCA Eksamen Relevans

Denne lab dækker grundlæggende viden til:
- **Domæne 3:** Installation og Konfiguration (15%)
- Forståelse af Docker Engine komponenter
- Namespaces og cgroups (container isolation)

---

## ➡️ Næste Lab

Fortsæt til [Lab 02: Installation & Konfiguration](../lab-02-installation/)
