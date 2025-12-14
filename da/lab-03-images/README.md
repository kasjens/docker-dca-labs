# Lab 03: Images & Dockerfile

**Varighed:** 45 minutter  
**DCA Domæne:** 2 - Image Creation, Management & Registry  
**Eksamensvægt:** 20%

---

## 🎯 Læringsmål

- Bygge images ved hjælp af Dockerfile
- Bruge multi-stage builds til mindre images
- Forstå CMD vs ENTRYPOINT
- Arbejde med Docker registries
- Inspicere og analysere image layers

---

## 📋 DCA Eksamensmål Dækket

- ✅ Use CLI commands to manage images: list, delete, prune, rmi
- ✅ Inspect images and report attributes using filter and format
- ✅ Tag an image / Display layers of a Docker image
- ✅ Describe the use of Dockerfile
- ✅ Create an efficient image via Dockerfile
- ✅ Modify an image to a single layer

---

## 🔬 Lab Øvelser

### Øvelse 3.1: Image Management Kommandoer

```bash
docker images
docker pull nginx:alpine
docker image inspect nginx:alpine --format '{{.Os}}'
docker image history nginx:alpine
docker tag nginx:alpine myrepo/nginx:v1.0
```

### Øvelse 3.2: Byg et Simpelt Dockerfile

Se `Dockerfile` og `app.py` filer i denne mappe.

```bash
docker build -t myflask:v1 .
docker run -d -p 5000:5000 --name flask-app myflask:v1
curl http://localhost:5000
docker rm -f flask-app
```

### Øvelse 3.3: CMD vs ENTRYPOINT

```bash
# CMD kan overskrives fuldstændigt
docker run cmd-test echo "Override!"

# ENTRYPOINT + CMD
docker run entry-test "Custom message"
```

### Øvelse 3.4: Multi-Stage Build

Se `Dockerfile.multistage` - reducerer image størrelse dramatisk!

### Øvelse 3.5: Flad Image til Enkelt Layer

```bash
docker export container_id | docker import - flat-image:v1
```

---

## 📝 Vigtige Pointer

| Emne | Nøglepunkt |
|------|------------|
| **CMD vs ENTRYPOINT** | CMD kan overskrives, ENTRYPOINT er fast |
| **Multi-stage builds** | Reducerer image størrelse dramatisk |
| **Flad image** | `docker export` \| `docker import` |

---

## ➡️ Næste Lab

[Lab 04: Containere, Netværk & Storage](../lab-04-containers-network-storage/)
