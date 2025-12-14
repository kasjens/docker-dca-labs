# 🐳 Docker DCA Lab Exercises

[![Docker](https://img.shields.io/badge/Docker-24.0+-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-1.28+-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)](https://kubernetes.io/)
[![DCA](https://img.shields.io/badge/DCA-Study%20Guide%20v1.5-orange?style=for-the-badge)](https://training.mirantis.com/)

**Hands-on lab exercises for Docker Certified Associate (DCA) certification**

Based on the official DCA Study Guide v1.5 (January 2025) with full coverage of all 6 exam domains, including new Kubernetes topics.

[🇩🇰 Dansk version →](../da/README.md)

---

## 📖 About This Repository

This repository contains practical lab exercises designed to prepare you for the **Docker Certified Associate (DCA)** exam. The exercises cover:

- ✅ All 6 official DCA exam domains
- ✅ New Kubernetes topics added in Study Guide v1.5 (2025)
- ✅ Hands-on exercises with real Docker commands
- ✅ Docker Compose and Swarm stack examples
- ✅ Kubernetes manifests (Deployments, Services, ConfigMaps, PVCs)
- ✅ A complete sample application for practice

---

## 🔧 Prerequisites

Before you start, you need:

| Requirement | Minimum | Recommended |
|-------------|---------|-------------|
| **Docker** | Docker 20.10+ | Docker 24.0+ |
| **RAM** | 4 GB | 8 GB |
| **Disk** | 10 GB free | 20 GB free |
| **OS** | Windows 10/11, macOS, Linux | Ubuntu 22.04 LTS |

### Verify Installation

```bash
# Verify Docker installation
docker --version
docker compose version

# Verify Docker daemon is running
docker info
```

---

## 📚 Lab Overview

| Lab | Topic | Time | Weight | Description |
|:---:|-------|:----:|:------:|-------------|
| **01** | [Setup & Verification](./lab-01-setup/) | 15 min | - | Docker installation and architecture |
| **02** | [Installation & Configuration](./lab-02-installation/) | 30 min | 15% | daemon.json, logging, storage drivers |
| **03** | [Images & Dockerfile](./lab-03-images/) | 45 min | 20% | Build, multi-stage, registry |
| **04** | [Containers, Network & Storage](./lab-04-containers-network-storage/) | 60 min | 25% | Networks, volumes, inspect |
| **05** | [Docker Swarm](./lab-05-swarm/) ⚠️ | 60 min | **25%** | Cluster, services, stacks |
| **06** | [Security](./lab-06-security/) | 30 min | 15% | DCT, secrets, MTLS |
| **07** | [Kubernetes Basics](./lab-07-kubernetes/) 🆕 | 30 min | NEW | Pods, deployments, services |
| **08** | [Exam Preparation](./lab-08-exam-prep/) | 20 min | - | DOMC format, tips, mock questions |

> ⚠️ **Critical:** Docker Swarm (Lab 05) accounts for **25% of the exam** - the largest domain!

### Total Time: ~5 hours hands-on exercises

---

## 🚀 Getting Started

### 1. Clone Repository

```bash
git clone https://github.com/YOUR_USERNAME/docker-dca-labs.git
cd docker-dca-labs/en
```

### 2. Verify Docker

```bash
docker version
docker info | grep -E "Storage Driver|Logging Driver"
```

### 3. Start with Lab 01

```bash
cd lab-01-setup
cat README.md
```

### 4. Progress Through Labs

Complete labs 01 → 08 in order. Each lab builds on previous knowledge.

---

## 💻 Lab Environment Options

### Option A: Docker Desktop (Recommended for Windows/Mac)

1. Download from [docker.com/products/docker-desktop](https://www.docker.com/products/docker-desktop)
2. Install and start Docker Desktop
3. Enable Kubernetes in settings (for Lab 07)

### Option B: Play with Docker (Browser-based)

1. Visit [labs.play-with-docker.com](https://labs.play-with-docker.com/)
2. Log in with Docker Hub account
3. Create multiple instances for Swarm labs

### Option C: Linux VM / Cloud

```bash
# Ubuntu/Debian
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER
```

---

## 📝 Exam Information

### DCA Exam Overview

| Aspect | Details |
|--------|---------|
| **Questions** | 55 |
| **Time** | 90 minutes |
| **Format** | DOMC (Discrete Option Multiple Choice) |
| **Administrator** | Mirantis |
| **Validity** | 2 years |
| **Cost** | $199 USD |
| **Proctoring** | Online via Examity |

### Domain Weights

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

> ⚠️ **CRITICAL:** In DOMC format, options are shown one at a time. You must answer **YES** or **NO** for each option. **You CANNOT go back and change answers!**

1. 📖 Read the question carefully BEFORE seeing options
2. 🧠 Think of the answer BEFORE seeing each option
3. ⚠️ Some questions have MULTIPLE correct answers
4. ⏱️ Budget ~1.5 min per question
5. 🎯 Be confident before answering - no way to go back!

---

## 📖 Resources

### Official Documentation

- [Docker Documentation](https://docs.docker.com/)
- [Mirantis Training](https://training.mirantis.com/)
- [DCA Study Guide v1.5](https://training.mirantis.com/certification/dca-certification-exam/)

### Practice Resources

- [Evalle/DCA GitHub Repository](https://github.com/Evalle/DCA) - Exam objectives mapping
- [Play with Docker](https://labs.play-with-docker.com/) - Free Docker environment

---

## 📋 Quick Reference

See [CHEATSHEET.md](./CHEATSHEET.md) for a complete command reference.

---

## 📜 License

This project is licensed under the MIT License.

---

<p align="center">
  <b>Good luck with your DCA certification! 🎯</b>
</p>
