# Lab 05: Docker Swarm

**Varighed:** 60 minutter  
**DCA Domæne:** 1 - Orchestration  
**Eksamensvægt:** 25% ⚠️ STØRSTE DOMÆNE

---

## ⚠️ KRITISK: Dette er 25% af din eksamen!

Docker Swarm er det største eksamensdomæne. Du SKAL forstå:
- Swarm initialisering og administration
- Services (replicated vs global)
- Stacks og compose filer
- Quorum og fejltolerance
- Secrets og configs

---

## 🎯 Læringsmål

- Initialisere og administrere en Swarm cluster
- Deploye og skalere services
- Bruge placement constraints
- Deploye stacks med compose filer
- Håndtere secrets og configs
- Forstå quorum og fejltolerance

---

## 🔬 Lab Øvelser

### Øvelse 5.1: Initialiser Swarm

```bash
docker swarm init
docker swarm join-token worker
docker swarm join-token manager
docker node ls
```

### Øvelse 5.2: Node Håndtering

```bash
docker node ls
docker node update --label-add env=prod $(docker node ls -q)
docker node update --availability drain <node-id>
```

### Øvelse 5.3: Opret Services

```bash
docker service create --name web --replicas 3 -p 8080:80 nginx
docker service ls
docker service ps web
docker service scale web=5
```

### Øvelse 5.4: Replicated vs Global Services

```bash
# Replicated: specifikt antal tasks
docker service create --replicas 3 nginx

# Global: én task per node
docker service create --mode global nginx
```

### Øvelse 5.5: Rolling Updates

```bash
docker service update --image nginx:1.25 --update-parallelism 2 --update-delay 10s web
docker service update --rollback web
```

### Øvelse 5.6: Deploy Stack

```bash
docker stack deploy -c docker-stack.yml myapp
docker stack ls
docker stack services myapp
docker stack rm myapp
```

### Øvelse 5.7: Secrets Management

```bash
echo "mypassword" | docker secret create db_password -
docker secret ls
docker service create --secret db_password nginx
# Secrets findes i /run/secrets/<secret_name>
```

### Øvelse 5.8: Quorum Forståelse

```
┌─────────────────────────────────────────────────────────────┐
│              Quorum = (N / 2) + 1                           │
│                                                             │
│  Managers │ Quorum │ Fejltolerance                         │
│     1     │   1    │   0                                   │
│     3     │   2    │   1 manager kan fejle                 │
│     5     │   3    │   2 managers kan fejle                │
│     7     │   4    │   3 managers kan fejle                │
│                                                             │
│  ANBEFALING: Brug ulige tal (3, 5 eller 7 managers)        │
└─────────────────────────────────────────────────────────────┘
```

---

## 📝 Vigtige Pointer

| Emne | Nøglepunkt |
|------|------------|
| **Swarm init** | `docker swarm init --advertise-addr IP` |
| **Replicated vs Global** | Replicated har N tasks, Global har 1 per node |
| **Secrets** | Gemt i `/run/secrets/<n>` i container |
| **Quorum** | (N/2)+1 managers nødvendige for cluster drift |

---

## ➡️ Næste Lab

[Lab 06: Sikkerhed](../lab-06-security/)
