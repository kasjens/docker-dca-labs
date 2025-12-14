# 🐳 Docker DCA Laboratorieøvelser

[![Docker](https://img.shields.io/badge/Docker-24.0+-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-1.28+-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)](https://kubernetes.io/)
[![DCA](https://img.shields.io/badge/DCA-Study%20Guide%20v1.5-orange?style=for-the-badge)](https://training.mirantis.com/)

**Hands-on laboratorieøvelser til Docker Certified Associate (DCA) certificering**

Baseret på den officielle DCA Study Guide v1.5 (Januar 2025) med fuld dækning af alle 6 eksamensdomæner, inklusiv de nye Kubernetes-emner.

[🇬🇧 English version →](../en/README.md)

---

## 📖 Om Dette Repository

Dette repository indeholder praktiske lab-øvelser designet til at forberede dig til **Docker Certified Associate (DCA)** eksamen. Øvelserne dækker:

- ✅ Alle 6 officielle DCA eksamensdomæner
- ✅ Nye Kubernetes-emner tilføjet i Study Guide v1.5 (2025)
- ✅ Hands-on øvelser med rigtige Docker kommandoer
- ✅ Docker Compose og Swarm stack eksempler
- ✅ Kubernetes manifests (Deployments, Services, ConfigMaps, PVCs)
- ✅ En komplet sample-applikation til øvelse

---

## 🔧 Forudsætninger

Før du starter, skal du have:

| Krav | Minimum | Anbefalet |
|------|---------|-----------|
| **Docker** | Docker 20.10+ | Docker 24.0+ |
| **RAM** | 4 GB | 8 GB |
| **Disk** | 10 GB fri | 20 GB fri |
| **OS** | Windows 10/11, macOS, Linux | Ubuntu 22.04 LTS |

### Verificer Installation

```bash
# Verificer Docker installation
docker --version
docker compose version

# Verificer at Docker daemon kører
docker info
```

---

## 📚 Lab Oversigt

| Lab | Emne | Tid | Vægt | Beskrivelse |
|:---:|------|:---:|:----:|-------------|
| **01** | [Setup & Verificering](./lab-01-setup/) | 15 min | - | Docker installation og arkitektur |
| **02** | [Installation & Konfiguration](./lab-02-installation/) | 30 min | 15% | daemon.json, logging, storage drivers |
| **03** | [Images & Dockerfile](./lab-03-images/) | 45 min | 20% | Build, multi-stage, registry |
| **04** | [Containere, Netværk & Storage](./lab-04-containers-network-storage/) | 60 min | 25% | Networks, volumes, inspect |
| **05** | [Docker Swarm](./lab-05-swarm/) ⚠️ | 60 min | **25%** | Cluster, services, stacks |
| **06** | [Sikkerhed](./lab-06-security/) | 30 min | 15% | DCT, secrets, MTLS |
| **07** | [Kubernetes Basics](./lab-07-kubernetes/) 🆕 | 30 min | NYT | Pods, deployments, services |
| **08** | [Eksamensforberedelse](./lab-08-exam-prep/) | 20 min | - | DOMC format, tips, mock questions |

> ⚠️ **Vigtigt:** Docker Swarm (Lab 05) udgør **25% af eksamen** - det største domæne!

### Samlet tid: ~5 timer hands-on øvelser

---

## 🚀 Kom i Gang

### 1. Klon Repository

```bash
git clone https://github.com/YOUR_USERNAME/docker-dca-labs.git
cd docker-dca-labs/da
```

### 2. Verificer Docker

```bash
docker version
docker info | grep -E "Storage Driver|Logging Driver"
```

### 3. Start med Lab 01

```bash
cd lab-01-setup
cat README.md
```

### 4. Gennemfør Labs

Gennemfør labs 01 → 08 i rækkefølge. Hver lab bygger på tidligere viden.

---

## 💻 Lab Miljø Muligheder

### Mulighed A: Docker Desktop (Anbefalet til Windows/Mac)

1. Download fra [docker.com/products/docker-desktop](https://www.docker.com/products/docker-desktop)
2. Installer og start Docker Desktop
3. Aktiver Kubernetes i indstillinger (til Lab 07)

### Mulighed B: Play with Docker (Browser-baseret)

1. Besøg [labs.play-with-docker.com](https://labs.play-with-docker.com/)
2. Log ind med Docker Hub konto
3. Opret flere instanser til Swarm labs

### Mulighed C: Linux VM / Cloud

```bash
# Ubuntu/Debian
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER
```

---

## 📝 Eksamensinformation

### DCA Eksamen Oversigt

| Aspekt | Detaljer |
|--------|----------|
| **Antal spørgsmål** | 55 |
| **Tid** | 90 minutter |
| **Format** | DOMC (Discrete Option Multiple Choice) |
| **Administrator** | Mirantis |
| **Gyldighed** | 2 år |
| **Pris** | $199 USD |
| **Proctoring** | Online via Examity |

### Domænevægtning

```
┌─────────────────────────────────────────────────────────────┐
│ Orchestration (Swarm)            ████████████████  25%     │
│ Image Creation & Registry        ████████████      20%     │
│ Installation & Configuration     ██████████        15%     │
│ Networking                       ██████████        15%     │
│ Security                         ██████████        15%     │
│ Storage & Volumes                ██████            10%     │
└─────────────────────────────────────────────────────────────┘
```

### DOMC Format Tips

> ⚠️ **KRITISK:** I DOMC-format vises én option ad gangen. Du skal svare **JA** eller **NEJ** for hver option. **Du kan IKKE gå tilbage og ændre svar!**

1. 📖 Læs spørgsmålet grundigt FØR du ser options
2. 🧠 Tænk på svaret FØR du ser hver option
3. ⚠️ Nogle spørgsmål har FLERE korrekte svar
4. ⏱️ Budget ~1.5 min per spørgsmål
5. 🎯 Vær sikker før du svarer - ingen mulighed for at gå tilbage!

---

## 📖 Ressourcer

### Officiel Dokumentation

- [Docker Dokumentation](https://docs.docker.com/)
- [Mirantis Training](https://training.mirantis.com/)
- [DCA Study Guide v1.5](https://training.mirantis.com/certification/dca-certification-exam/)

### Øvelsesressourcer

- [Evalle/DCA GitHub Repository](https://github.com/Evalle/DCA) - Eksamensmål mapping
- [Play with Docker](https://labs.play-with-docker.com/) - Gratis Docker miljø

---

## 📋 Hurtig Reference

Se [CHEATSHEET.md](./CHEATSHEET.md) for komplet kommandoreference.

---

## 📜 Licens

Dette projekt er licenseret under MIT License.

---

<p align="center">
  <b>Held og lykke med din DCA certificering! 🎯</b>
</p>
