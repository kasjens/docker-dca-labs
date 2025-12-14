# Lab 03: Images & Dockerfile

**Duration:** 45 minutes  
**DCA Domain:** 2 - Image Creation, Management & Registry  
**Exam Weight:** 20%

---

## 🎯 Learning Objectives

After this lab you will be able to:

- Build images using Dockerfile
- Use multi-stage builds for smaller images
- Understand CMD vs ENTRYPOINT
- Work with Docker registries
- Inspect and analyze image layers

---

## 📋 DCA Exam Objectives Covered

- ✅ Use CLI commands to manage images: list, delete, prune, rmi
- ✅ Inspect images and report attributes using filter and format
- ✅ Tag an image
- ✅ Display layers of a Docker image
- ✅ Describe the use of Dockerfile
- ✅ Describe options: ADD, COPY, VOLUME, EXPOSE, ENTRYPOINT
- ✅ Create an efficient image via Dockerfile
- ✅ Modify an image to a single layer
- ✅ Deploy, log into, push/pull from a registry

---

## 🔬 Lab Exercises

### Exercise 3.1: Image Management Commands

```bash
# List images
docker images
docker image ls

# Pull an image
docker pull nginx:alpine
docker pull python:3.11-slim

# Inspect image details
docker image inspect nginx:alpine

# Use --format for specific info
docker image inspect nginx:alpine --format '{{.Os}}'
docker image inspect nginx:alpine --format '{{.Architecture}}'
docker image inspect nginx:alpine --format '{{.Config.ExposedPorts}}'
docker image inspect nginx:alpine --format '{{json .Config.Env}}'

# Show image history (layers)
docker image history nginx:alpine
docker image history nginx:alpine --no-trunc

# Tag an image
docker tag nginx:alpine myrepo/nginx:v1.0
docker images | grep myrepo
```

### Exercise 3.2: Build a Simple Dockerfile

Create `app.py`:
```python
from flask import Flask
app = Flask(__name__)

@app.route('/')
def hello():
    return "Hello from Docker!"

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
```

Create `requirements.txt`:
```
flask==3.0.0
```

Create `Dockerfile`:
```dockerfile
FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY app.py .

EXPOSE 5000

CMD ["python", "app.py"]
```

Build and run:
```bash
docker build -t myflask:v1 .
docker run -d -p 5000:5000 --name flask-app myflask:v1
curl http://localhost:5000
docker rm -f flask-app
```

### Exercise 3.3: CMD vs ENTRYPOINT

Create `Dockerfile.cmd`:
```dockerfile
FROM alpine
CMD ["echo", "Hello from CMD"]
```

Create `Dockerfile.entrypoint`:
```dockerfile
FROM alpine
ENTRYPOINT ["echo"]
CMD ["Hello from default"]
```

Test the difference:
```bash
# CMD can be overridden completely
docker build -t cmd-test -f Dockerfile.cmd .
docker run cmd-test                    # Output: Hello from CMD
docker run cmd-test echo "Override!"   # Output: Override!

# ENTRYPOINT + CMD
docker build -t entry-test -f Dockerfile.entrypoint .
docker run entry-test                  # Output: Hello from default
docker run entry-test "Custom message" # Output: Custom message
```

### Exercise 3.4: Multi-Stage Build

Create `main.go`:
```go
package main

import (
    "fmt"
    "net/http"
)

func main() {
    http.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
        fmt.Fprintf(w, "Hello from Go!")
    })
    http.ListenAndServe(":8080", nil)
}
```

Create `Dockerfile.multistage`:
```dockerfile
# Build stage
FROM golang:1.21-alpine AS builder
WORKDIR /app
COPY main.go .
RUN go build -o server main.go

# Production stage
FROM alpine:3.18
WORKDIR /app
COPY --from=builder /app/server .
EXPOSE 8080
CMD ["./server"]
```

Build and compare sizes:
```bash
# Single-stage (large)
docker build -t go-single -f - . << 'EOF'
FROM golang:1.21-alpine
WORKDIR /app
COPY main.go .
RUN go build -o server main.go
CMD ["./server"]
EOF

# Multi-stage (small)
docker build -t go-multi -f Dockerfile.multistage .

# Compare sizes
docker images | grep -E "go-single|go-multi"
# go-single will be ~300MB, go-multi ~15MB!
```

### Exercise 3.5: Flatten Image to Single Layer

```bash
# Create a container from multi-layer image
docker run -d --name to-flatten myflask:v1 sleep infinity

# Export and import (flattens to single layer)
docker export to-flatten | docker import - myflask:flat

# Compare layers
echo "Original layers:"
docker history myflask:v1 | wc -l

echo "Flattened layers:"
docker history myflask:flat | wc -l

# Cleanup
docker rm -f to-flatten
```

### Exercise 3.6: Local Registry

```bash
# Run local registry
docker run -d -p 5000:5000 --name registry registry:2

# Tag and push image
docker tag myflask:v1 localhost:5000/myflask:v1
docker push localhost:5000/myflask:v1

# List images in registry
curl http://localhost:5000/v2/_catalog

# Pull from local registry
docker rmi localhost:5000/myflask:v1
docker pull localhost:5000/myflask:v1

# Cleanup
docker rm -f registry
```

### Exercise 3.7: Image Cleanup

```bash
# Remove specific image
docker rmi myflask:flat

# Remove dangling images (untagged)
docker image prune

# Remove all unused images
docker image prune -a

# System-wide cleanup
docker system prune
docker system df
```

---

## 📄 Lab Files

### app.py
```python
from flask import Flask
app = Flask(__name__)

@app.route('/')
def hello():
    return "Hello from Docker!"

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
```

### requirements.txt
```
flask==3.0.0
```

### Dockerfile
```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app.py .
EXPOSE 5000
CMD ["python", "app.py"]
```

### Dockerfile.multistage
```dockerfile
FROM golang:1.21-alpine AS builder
WORKDIR /app
COPY main.go .
RUN go build -o server main.go

FROM alpine:3.18
WORKDIR /app
COPY --from=builder /app/server .
EXPOSE 8080
CMD ["./server"]
```

---

## 📝 Key Takeaways

| Topic | Key Point |
|-------|-----------|
| **CMD vs ENTRYPOINT** | CMD can be overridden, ENTRYPOINT is fixed |
| **Multi-stage builds** | Reduce image size dramatically |
| **Flatten image** | `docker export` \| `docker import` |
| **--format flag** | Extract specific data from inspect |
| **Layer history** | `docker image history` |

---

## 🎯 DCA Exam Tips

- **Know COPY vs ADD:** COPY is preferred, ADD can extract archives and fetch URLs
- **Multi-stage builds:** Critical for exam - know the `--from=builder` syntax
- **--format flag:** Practice Go template syntax for filtering
- **Flatten images:** Know the export/import technique

---

## ➡️ Next Lab

Continue to [Lab 04: Containers, Network & Storage](../lab-04-containers-network-storage/)
