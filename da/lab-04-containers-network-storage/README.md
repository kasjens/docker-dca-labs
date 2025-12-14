# Lab 04: Containere, Netværk & Storage

**Varighed:** 60 minutter  
**DCA Domæner:** 4 - Networking (15%) + 6 - Storage (10%)  
**Eksamensvægt:** 25% samlet

---

## 🎯 Læringsmål

- Håndtere Docker containere via CLI
- Oprette og administrere Docker netværk
- Bruge docker inspect med --format
- Konfigurere volumes og bind mounts
- Forstå netværksdrivere og deres anvendelser

---

## 🔬 Lab Øvelser

### Del A: Container Håndtering

```bash
docker run -d --name web nginx
docker inspect web --format '{{.NetworkSettings.IPAddress}}'
docker logs web
docker exec -it web bash
```

### Del B: Netværk

```bash
docker network create mynetwork
docker run -d --name app1 --network mynetwork nginx
docker run -d --name app2 --network mynetwork nginx
docker exec app1 ping -c 2 app2  # DNS virker på user-defined networks!
```

**Netværksdrivere:**
- **bridge** - Standard, single host
- **overlay** - Multi-host (Swarm)
- **host** - Bruger host network stack
- **macvlan** - Tildel MAC adresse

### Del C: Storage

```bash
docker volume create mydata
docker run -d -v mydata:/data alpine
docker run -d -v /host/path:/container/path alpine  # Bind mount
docker run -d --tmpfs /tmp alpine  # Hukommelsesbaseret
```

---

## 📝 Vigtige Pointer

| Emne | Nøglepunkt |
|------|------------|
| **Netværksdrivere** | bridge, host, none, overlay, macvlan |
| **User-defined networks** | Aktiverer DNS opløsning mellem containere |
| **Volumes** | Persisterer efter container livscyklus |
| **Bind mounts** | Map host stier direkte |

---

## ➡️ Næste Lab

[Lab 05: Docker Swarm](../lab-05-swarm/) - **25% af eksamen!**
