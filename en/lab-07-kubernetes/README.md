# Lab 07: Kubernetes Basics

**Duration:** 30 minutes  
**DCA Domain:** NEW in Study Guide v1.5 (January 2025)  
**Exam Weight:** Part of multiple domains

---

## 🆕 New in DCA Study Guide v1.5!

Kubernetes topics were added in January 2025. These objectives span multiple domains:
- Domain 1: Deploy workloads as pods and deployments
- Domain 4: Route traffic using Services
- Domain 6: Provision persistent storage

---

## 🎯 Learning Objectives

After this lab you will be able to:

- Deploy containerized workloads as Kubernetes pods
- Create and manage Deployments
- Configure applications using ConfigMaps and Secrets
- Expose applications using Services (ClusterIP, NodePort)
- Provision persistent storage with PVs and PVCs

---

## 📋 DCA Exam Objectives Covered

- ✅ Deploy containerized workloads as Kubernetes pods and deployments
- ✅ Provide configuration using ConfigMaps and Secrets
- ✅ Route traffic using ClusterIP and NodePort services
- ✅ Describe Kubernetes container network model
- ✅ Provision persistent storage using PersistentVolumes
- ✅ Describe CSI drivers, StorageClass, PVC relationship

---

## 💻 Prerequisites

Enable Kubernetes in Docker Desktop or use minikube/kind.

```bash
# Verify kubectl is available
kubectl version --client

# Verify Kubernetes is running
kubectl cluster-info

# Check nodes
kubectl get nodes
```

---

## 🔬 Lab Exercises

### Exercise 7.1: Pods

```bash
# Run a simple pod
kubectl run nginx --image=nginx

# List pods
kubectl get pods

# Describe pod
kubectl describe pod nginx

# View pod logs
kubectl logs nginx

# Execute command in pod
kubectl exec -it nginx -- bash
exit

# Delete pod
kubectl delete pod nginx
```

Create `pod.yaml`:
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: demo-pod
  labels:
    app: demo
spec:
  containers:
  - name: nginx
    image: nginx:alpine
    ports:
    - containerPort: 80
```

```bash
kubectl apply -f pod.yaml
kubectl get pods
kubectl delete -f pod.yaml
```

### Exercise 7.2: Deployments

Create `deployment.yaml`:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.24
        ports:
        - containerPort: 80
```

```bash
# Create deployment
kubectl apply -f deployment.yaml

# List deployments
kubectl get deployments

# List pods (3 replicas)
kubectl get pods -l app=nginx

# Scale deployment
kubectl scale deployment nginx-deployment --replicas=5
kubectl get pods -l app=nginx

# Update image (rolling update)
kubectl set image deployment/nginx-deployment nginx=nginx:1.25

# Watch rollout status
kubectl rollout status deployment/nginx-deployment

# Rollback if needed
kubectl rollout undo deployment/nginx-deployment

# View deployment history
kubectl rollout history deployment/nginx-deployment
```

### Exercise 7.3: Services

Create `service.yaml`:
```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  selector:
    app: nginx
  ports:
  - port: 80
    targetPort: 80
  type: ClusterIP
---
apiVersion: v1
kind: Service
metadata:
  name: nginx-nodeport
spec:
  selector:
    app: nginx
  ports:
  - port: 80
    targetPort: 80
    nodePort: 30080
  type: NodePort
```

```bash
# Create services
kubectl apply -f service.yaml

# List services
kubectl get services

# ClusterIP - internal cluster access only
kubectl get svc nginx-service

# NodePort - accessible externally on node IP:30080
kubectl get svc nginx-nodeport

# Test ClusterIP from within cluster
kubectl run test-pod --rm -it --image=alpine -- wget -qO- nginx-service

# Access NodePort (Docker Desktop)
curl http://localhost:30080
```

### Exercise 7.4: ConfigMaps

Create `configmap.yaml`:
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  APP_ENV: production
  APP_DEBUG: "false"
  config.json: |
    {
      "setting1": "value1",
      "setting2": "value2"
    }
```

```bash
# Create ConfigMap
kubectl apply -f configmap.yaml

# View ConfigMap
kubectl get configmaps
kubectl describe configmap app-config

# Use in pod as environment variables
kubectl run config-demo --image=alpine --env-from=configmap/app-config -- env

# Use as volume
cat << 'EOF' | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: configmap-pod
spec:
  containers:
  - name: app
    image: alpine
    command: ["cat", "/config/config.json"]
    volumeMounts:
    - name: config-vol
      mountPath: /config
  volumes:
  - name: config-vol
    configMap:
      name: app-config
EOF

kubectl logs configmap-pod
```

### Exercise 7.5: Kubernetes Secrets

```bash
# Create secret from literal
kubectl create secret generic db-secret \
  --from-literal=username=admin \
  --from-literal=password=secretpass123

# List secrets
kubectl get secrets

# Describe (values are hidden)
kubectl describe secret db-secret

# Decode secret
kubectl get secret db-secret -o jsonpath='{.data.password}' | base64 -d

# Use secret in pod
cat << 'EOF' | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: secret-pod
spec:
  containers:
  - name: app
    image: alpine
    command: ["sh", "-c", "echo $DB_PASSWORD && sleep 10"]
    env:
    - name: DB_PASSWORD
      valueFrom:
        secretKeyRef:
          name: db-secret
          key: password
EOF

kubectl logs secret-pod
```

### Exercise 7.6: Persistent Storage

Create `pv-pvc.yaml`:
```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: local-pv
spec:
  capacity:
    storage: 1Gi
  accessModes:
    - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain
  storageClassName: local-storage
  hostPath:
    path: /tmp/k8s-data
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: local-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 500Mi
  storageClassName: local-storage
```

```bash
# Create PV and PVC
kubectl apply -f pv-pvc.yaml

# Check status
kubectl get pv
kubectl get pvc

# Use PVC in pod
cat << 'EOF' | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: storage-pod
spec:
  containers:
  - name: app
    image: alpine
    command: ["sh", "-c", "echo 'Hello PV!' > /data/test.txt && cat /data/test.txt && sleep 60"]
    volumeMounts:
    - name: data
      mountPath: /data
  volumes:
  - name: data
    persistentVolumeClaim:
      claimName: local-pvc
EOF

kubectl logs storage-pod
```

---

## 📄 Lab Files

### deployment.yaml
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:alpine
        ports:
        - containerPort: 80
```

### service.yaml
```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  type: NodePort
  selector:
    app: nginx
  ports:
  - port: 80
    targetPort: 80
    nodePort: 30080
```

### configmap.yaml
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  APP_ENV: production
  APP_DEBUG: "false"
```

### pvc.yaml
```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: app-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
```

---

## 📝 Key Takeaways

| Topic | Key Point |
|-------|-----------|
| **Pods** | Smallest deployable unit, can have multiple containers |
| **Deployments** | Manage ReplicaSets, enable rolling updates |
| **Services** | ClusterIP (internal), NodePort (external), LoadBalancer (cloud) |
| **ConfigMaps** | Non-sensitive configuration |
| **Secrets** | Sensitive data, base64 encoded |
| **PV/PVC** | PV is storage resource, PVC is claim against PV |

---

## 🎯 DCA Exam Tips

- **Pods vs Deployments:** Pods are ephemeral, use Deployments for production
- **Service types:** Know ClusterIP vs NodePort vs LoadBalancer
- **ConfigMaps vs Secrets:** ConfigMaps for config, Secrets for sensitive data
- **Storage:** Know the PV → StorageClass → PVC relationship
- **CSI:** Container Storage Interface - plugin system for storage providers

---

## ➡️ Next Lab

Continue to [Lab 08: Exam Preparation](../lab-08-exam-prep/)
