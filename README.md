# Kubernetes-Practice
# 🚀 Kubernetes Deployment: Flask Backend + Express Frontend

This project demonstrates deploying a **Flask backend (Python)** and **Express frontend (Node.js)** on a **local Kubernetes cluster** using **Minikube** and Docker.

---

## 📌 Prerequisites

Before starting, make sure you have the following installed on your system (Ubuntu / WSL2):

- [Docker](https://docs.docker.com/get-docker/)  
- [kubectl](https://kubernetes.io/docs/tasks/tools/)  
- [Minikube](https://minikube.sigs.k8s.io/docs/start/)

Check versions:

```bash
docker --version
kubectl version --client
minikube version
```

## 1. Step-1 Prereqs (install tools on WSL / Ubuntu)
```bash
# update
sudo apt-get update -y

# 1) kubectl
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
kubectl version --client --short

# 2) minikube
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube
minikube version

# 3) Docker: if you already have Docker Desktop running on Windows and WSL integration enabled, you're fine.
# If not, install server-side Docker (skip if Docker Desktop is managing Docker):
sudo apt-get install -y docker.io
docker --version
```

## 2. Step-2 Start minikube (create local k8s cluster)

#### start with docker driver, adjust cpus/memory if needed
```
minikube start --driver=docker --cpus=2 --memory=4096
```
#### Confirm cluster is ready:
```
kubectl get nodes
```
#### Build Docker images inside minikube (so K8s can use them directly)
```
eval $(minikube -p minikube docker-env)
# confirm docker now talks to minikube:
docker info | head -n 10
```
#### From your project root (same repo you used before, with frontend/ and backend/ folders), run:
```
# in repo root
docker build -t frontend:latest ./frontend
docker build -t backend:latest  ./backend

# quick check
docker images | grep -E 'frontend|backend'
```
## 3. Step-3 Create Kubernetes manifests
#### k8s/backend-deployment.yaml
```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend
spec:
  replicas: 1
  selector:
    matchLabels:
      app: backend
  template:
    metadata:
      labels:
        app: backend
    spec:
      containers:
      - name: backend
        image: backend:latest
        imagePullPolicy: Never
        ports:
        - containerPort: 5000
        # optional readinessProbe:
        # readinessProbe:
        #   httpGet:
        #     path: /  # adjust if your app exposes health route
        #     port: 5000
        #   initialDelaySeconds: 3
        #   periodSeconds: 5

```
#### k8s/backend-service.yaml
```
apiVersion: v1
kind: Service
metadata:
  name: backend
spec:
  selector:
    app: backend
  ports:
  - port: 5000
    targetPort: 5000
  type: ClusterIP
```
## k8s/frontend-deployment.yaml
```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend
spec:
  replicas: 1
  selector:
    matchLabels:
      app: frontend
  template:
    metadata:
      labels:
        app: frontend
    spec:
      containers:
      - name: frontend
        image: frontend:latest
        imagePullPolicy: Never
        ports:
        - containerPort: 3000

```
## k8s/frontend-service.yaml
```
apiVersion: v1
kind: Service
metadata:
  name: frontend
spec:
  selector:
    app: frontend
  ports:
  - port: 3000
    targetPort: 3000
    # nodePort below is optional; minikube service will expose whichever port
    # nodePort: 30080
  type: NodePort

```
## 4. Step-4 Apply manifests & start the apps
#### From project root:
```
kubectl apply -f k8s/backend-deployment.yaml
kubectl apply -f k8s/backend-service.yaml
kubectl apply -f k8s/frontend-deployment.yaml
kubectl apply -f k8s/frontend-service.yaml
```
#### Check status:
```
kubectl get deployments
kubectl get pods -o wide
kubectl get svc
```
## 5. Step-5 Access the frontend (two options)
#### Option A — minikube service (recommended)
```
minikube service frontend --url
# Copy the URL and open in your browser. It will open something like:
# http://127.0.0.1:xxxxx  (minikube handles the routing)
```
#### Or to open automatically:
```
minikube service frontend
```
#### Option B — NodePort direct
```
minikube ip
kubectl get svc frontend -o yaml   # see nodePort
```
#### Option C — port-forward (quick, local)
```
kubectl port-forward svc/frontend 3000:3000
then open http://localhost:3000
```
## 6. Step-6 Cleanup when you’re done (free / avoid charges)
```
# stop cluster (keeps VM)
minikube stop

# delete cluster completely
minikube delete

# optionally unset docker-env
eval $(minikube -p minikube docker-env --unset)
```

## Quick complete script (copy/paste) — runs everything
```
# start minikube
minikube start --driver=docker --cpus=2 --memory=4096

# use minikube's docker
eval $(minikube -p minikube docker-env)

# build images
docker build -t frontend:latest ./frontend
docker build -t backend:latest ./backend

# create k8s directory and files (if you want - or use your editor)
mkdir -p k8s
# (paste the YAMLs from the earlier section into the files)

# apply manifests
kubectl apply -f k8s/

# check
kubectl get pods -o wide
kubectl get svc

# open frontend
minikube service frontend
```

## Output
![Image 1](<Screenshot 2025-09-13 155505.png>)

![Image 2](<Screenshot 2025-09-13 155512.png>)