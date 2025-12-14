# Lab 07: Kubernetes Grundlæggende

**Varighed:** 30 minutter  
**DCA Domæne:** NYT i Study Guide v1.5 (Januar 2025)

---

## 🆕 Nyt i DCA Study Guide v1.5!

Kubernetes emner blev tilføjet i januar 2025:
- Domæne 1: Deploy workloads som pods og deployments
- Domæne 4: Route trafik med Services
- Domæne 6: Provision persistent storage

---

## 🎯 Læringsmål

- Deploye containerized workloads som Kubernetes pods
- Oprette og administrere Deployments
- Konfigurere applikationer med ConfigMaps og Secrets
- Eksponere applikationer med Services (ClusterIP, NodePort)
- Provision persistent storage med PVs og PVCs

---

## 🔬 Lab Øvelser

### Øvelse 7.1: Pods

```bash
kubectl run nginx --image=nginx
kubectl get pods
kubectl describe pod nginx
kubectl logs nginx
kubectl exec -it nginx -- bash
kubectl delete pod nginx
```

### Øvelse 7.2: Deployments

```bash
kubectl apply -f deployment.yaml
kubectl get deployments
kubectl scale deployment nginx-deployment --replicas=5
kubectl set image deployment/nginx-deployment nginx=nginx:1.25
kubectl rollout undo deployment/nginx-deployment
```

### Øvelse 7.3: Services

```bash
kubectl apply -f service.yaml
kubectl get services
# ClusterIP - intern cluster adgang
# NodePort - ekstern adgang på node IP:port
curl http://localhost:30080
```

### Øvelse 7.4: ConfigMaps

```bash
kubectl apply -f configmap.yaml
kubectl get configmaps
kubectl describe configmap app-config
```

### Øvelse 7.5: Persistent Storage

```bash
kubectl apply -f pvc.yaml
kubectl get pv
kubectl get pvc
```

---

## 📝 Vigtige Pointer

| Emne | Nøglepunkt |
|------|------------|
| **Pods** | Mindste deployable unit |
| **Deployments** | Håndterer ReplicaSets, rolling updates |
| **Services** | ClusterIP (intern), NodePort (ekstern) |
| **ConfigMaps** | Ikke-følsom konfiguration |
| **Secrets** | Følsomme data, base64 encoded |
| **PV/PVC** | PV er storage ressource, PVC er krav mod PV |

---

## ➡️ Næste Lab

[Lab 08: Eksamensforberedelse](../lab-08-exam-prep/)
