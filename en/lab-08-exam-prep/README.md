# Lab 08: Exam Preparation

**Duration:** 20 minutes  
**Purpose:** Final review and exam tips

---

## 🎯 You're Ready!

Congratulations! You've completed all the technical labs. This final module prepares you for the exam itself.

---

## 📋 DCA Exam Overview

| Aspect | Details |
|--------|---------|
| **Questions** | 55 |
| **Time** | 90 minutes |
| **Format** | DOMC (Discrete Option Multiple Choice) |
| **Passing Score** | Not publicly disclosed |
| **Cost** | $199 USD |
| **Validity** | 2 years |
| **Proctoring** | Online via Examity |

---

## ⚠️ DOMC Format - Critical to Understand!

DOMC (Discrete Option Multiple Choice) is DIFFERENT from regular multiple choice:

```
┌─────────────────────────────────────────────────────────────┐
│                     DOMC FORMAT                             │
│                                                             │
│  1. Question is displayed                                   │
│  2. Options shown ONE AT A TIME                             │
│  3. You answer YES or NO for each option                    │
│  4. ⚠️ YOU CANNOT GO BACK!                                  │
│  5. Some questions have MULTIPLE correct answers            │
│                                                             │
│  Strategy:                                                  │
│  • Read question carefully BEFORE seeing options            │
│  • Think of the answer BEFORE each option appears          │
│  • Be 100% sure before answering - no undo!                │
└─────────────────────────────────────────────────────────────┘
```

---

## 📊 Domain Weight Review

```
┌─────────────────────────────────────────────────────────────┐
│ Domain 1: Orchestration (Swarm)      ████████████████  25% │
│ Domain 2: Image Creation & Registry  ████████████      20% │
│ Domain 3: Installation & Config      ██████████        15% │
│ Domain 4: Networking                 ██████████        15% │
│ Domain 5: Security                   ██████████        15% │
│ Domain 6: Storage & Volumes          ██████            10% │
└─────────────────────────────────────────────────────────────┘
```

### Focus Priority:
1. **Docker Swarm (25%)** - Largest domain, know it well!
2. **Images (20%)** - Dockerfile, multi-stage, registry
3. **Security (15%)** - DCT, secrets, MTLS
4. **Networking (15%)** - Network drivers, DNS, overlay
5. **Installation (15%)** - daemon.json, logging, storage drivers
6. **Storage (10%)** - Volumes, bind mounts, graph drivers

---

## 🔑 Key Commands to Know

### Domain 1: Orchestration
```bash
docker swarm init
docker swarm join-token worker|manager
docker node ls
docker service create --replicas 3 --name web nginx
docker service scale web=5
docker service update --image nginx:latest web
docker service logs web
docker stack deploy -c compose.yml mystack
docker secret create mysecret -
docker config create myconfig file.conf
```

### Domain 2: Images
```bash
docker build -t image:tag .
docker image inspect --format '{{.Config.Env}}' image
docker image history image
docker tag source target
docker push myrepo/image:tag
docker export container | docker import - flat:tag
```

### Domain 3: Installation
```bash
# daemon.json location: /etc/docker/daemon.json
docker info
journalctl -u docker.service
systemctl restart docker
```

### Domain 4: Networking
```bash
docker network create --driver bridge|overlay mynet
docker network connect mynet container
docker inspect --format '{{.NetworkSettings.IPAddress}}' container
docker run -p 8080:80 nginx
```

### Domain 5: Security
```bash
export DOCKER_CONTENT_TRUST=1
docker trust sign myrepo/image:tag
docker secret create|ls|inspect
docker run --cap-drop ALL --cap-add NET_BIND_SERVICE nginx
docker run --read-only --user 1000:1000 nginx
```

### Domain 6: Storage
```bash
docker volume create|ls|inspect|rm
docker run -v myvolume:/data nginx
docker run -v /host/path:/container/path nginx
docker system prune
```

---

## ❓ Practice Questions

### Question 1: Swarm Quorum
```
How many manager nodes can fail in a 5-node manager cluster 
while maintaining quorum?

Think before revealing answer...
```
<details>
<summary>Show Answer</summary>
<b>2 managers can fail</b>

Quorum = (N/2)+1 = (5/2)+1 = 3
With 5 managers, you need 3 for quorum.
5 - 3 = 2 can fail.
</details>

### Question 2: CMD vs ENTRYPOINT
```
Given this Dockerfile:
FROM alpine
ENTRYPOINT ["echo"]
CMD ["Hello"]

What is the output of: docker run myimage "World"
```
<details>
<summary>Show Answer</summary>
<b>World</b>

ENTRYPOINT is "echo"
CMD provides default argument "Hello"
"World" overrides CMD, so it runs: echo World
</details>

### Question 3: Network Driver
```
Which network driver should you use for multi-host 
container communication in Swarm?
```
<details>
<summary>Show Answer</summary>
<b>overlay</b>

- bridge: single host
- overlay: multi-host (Swarm)
- host: uses host network stack
- macvlan: assigns MAC address
</details>

### Question 4: Secret Location
```
Where are Docker secrets mounted inside a container?
```
<details>
<summary>Show Answer</summary>
<b>/run/secrets/&lt;secret_name&gt;</b>

Secrets are mounted as files in /run/secrets/
They are accessible only to services that have been granted access.
</details>

### Question 5: Storage Driver
```
What is the recommended storage driver for Linux?
```
<details>
<summary>Show Answer</summary>
<b>overlay2</b>

- overlay2: Modern default, efficient, requires no config
- devicemapper: Legacy, needs direct-lvm for production
- btrfs/zfs: Require specific filesystems
</details>

---

## ✅ Pre-Exam Checklist

```
□ Reviewed all 6 domains
□ Practiced commands hands-on (not just read about them)
□ Understand Swarm quorum (25% of exam!)
□ Know CMD vs ENTRYPOINT difference
□ Know network drivers and when to use each
□ Understand secrets vs configs
□ Reviewed Kubernetes basics (new in v1.5)
□ Practiced --format flag with Go templates
□ Know storage drivers (overlay2 for Linux)
□ Tested DOMC practice questions
```

---

## 📅 Exam Day Tips

1. **Environment:** Quiet room, clear desk, good internet
2. **ID:** Have valid government ID ready
3. **Time:** 55 questions in 90 minutes = ~1.6 min per question
4. **DOMC:** Read fully before answering - NO going back!
5. **Flag:** Mark uncertain questions mentally, move on
6. **Focus:** Swarm questions (25%) - most points available

---

## 📚 Additional Resources

- [Mirantis Training](https://training.mirantis.com/)
- [Docker Documentation](https://docs.docker.com/)
- [Evalle/DCA GitHub](https://github.com/Evalle/DCA) - Exam objectives
- [Play with Docker](https://labs.play-with-docker.com/)

---

## 🎉 Good Luck!

You've put in the work. Trust your preparation.

```
┌─────────────────────────────────────────────────────────────┐
│                                                             │
│   🏆 YOU'VE GOT THIS! 🏆                                    │
│                                                             │
│   Remember:                                                 │
│   • Stay calm                                               │
│   • Read questions carefully                                │
│   • Trust your preparation                                  │
│   • Focus on Swarm (25%)                                   │
│                                                             │
│   Good luck on your DCA exam! 🐳                            │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```
