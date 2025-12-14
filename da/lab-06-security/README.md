# Lab 06: Sikkerhed

**Varighed:** 30 minutter  
**DCA Domæne:** 5 - Security  
**Eksamensvægt:** 15%

---

## 🎯 Læringsmål

- Aktivere og bruge Docker Content Trust (DCT)
- Oprette og administrere Swarm secrets
- Forstå MTLS i Swarm
- Anvende container sikkerhedspraksis
- Konfigurere TLS for Docker daemon

---

## 🔬 Lab Øvelser

### Øvelse 6.1: Docker Content Trust (DCT)

```bash
export DOCKER_CONTENT_TRUST=1
docker pull nginx:latest  # Kun signerede images tilladt
export DOCKER_CONTENT_TRUST=0  # Deaktiver
```

### Øvelse 6.2: Container Sikkerhedsindstillinger

```bash
# Kør som non-root bruger
docker run --rm --user 1000:1000 alpine id

# Read-only filsystem
docker run --rm --read-only alpine touch /test  # Fejler

# Fjern capabilities
docker run --rm --cap-drop ALL alpine ping google.com  # Fejler
docker run --rm --cap-drop ALL --cap-add NET_RAW alpine ping -c 1 google.com
```

### Øvelse 6.3: Swarm Secrets

```bash
echo "db_password_123" | docker secret create db_password -
docker secret ls
docker service create --secret db_password alpine cat /run/secrets/db_password
```

### Øvelse 6.4: Swarm Configs

```bash
echo "[app]\nport=8080" | docker config create app.conf -
docker config ls
docker config inspect app.conf --pretty  # Indhold ER synligt (ikke krypteret)
```

### Øvelse 6.5: MTLS i Swarm

```bash
docker swarm ca  # Vis CA certifikat info
# Swarm krypterer automatisk:
# - Control plane trafik
# - Data plane (med --opt encrypted overlay)

docker network create --driver overlay --opt encrypted secure-overlay
```

---

## 📝 Vigtige Pointer

| Emne | Nøglepunkt |
|------|------------|
| **DCT** | `DOCKER_CONTENT_TRUST=1` aktiverer signerede images |
| **Secrets** | Krypteret, gemt i `/run/secrets/`, kun manager |
| **Configs** | IKKE krypteret, synlig i inspect |
| **MTLS** | Automatisk kryptering mellem Swarm nodes |

---

## 🔒 Sikkerhed Tjekliste

```
□ Brug officielle/verificerede base images
□ Aktiver Docker Content Trust
□ Kør containere som non-root
□ Brug read-only filsystemer hvor muligt
□ Fjern unødvendige capabilities
□ Brug secrets til følsomme data (ikke ENV vars)
□ Scan images for sårbarheder
```

---

## ➡️ Næste Lab

[Lab 07: Kubernetes Basics](../lab-07-kubernetes/)
