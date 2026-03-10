# Kubernetes Multi-Environment Deployment

## Dev & Staging Isolation using Namespaces

### Author

Ahmed Amr
DevOps Engineer

---

# Project Overview

This project demonstrates how Kubernetes namespaces can be used to deploy and isolate multiple environments within a single Kubernetes cluster.

Two environments are deployed:

* **Development (dev)**
* **Staging (staging)**

Each environment runs an independent **two-tier web application** consisting of:

Frontend → Nginx
Backend → Python HTTP API

The frontend communicates with the backend using Kubernetes internal service discovery.

This architecture simulates a real-world DevOps scenario where multiple environments share the same cluster while maintaining logical isolation.

---

# Architecture

```
                    User Browser
                         │
                         │
                kubectl port-forward
                         │
                         ▼
                ┌───────────────────┐
                │   Frontend Pod    │
                │      (Nginx)      │
                └─────────┬─────────┘
                          │
                          │ Service DNS
                          │ backend-service
                          ▼
                ┌───────────────────┐
                │   Backend Pod     │
                │   Python Server   │
                └───────────────────┘


            Kubernetes Cluster
                  │
     ┌────────────┴────────────┐
     │                         │
 Namespace: dev         Namespace: staging
     │                         │
 frontend-pod             frontend-pod
 backend-pod              backend-pod
 backend-service          backend-service
```

---

# Technologies Used

* Kubernetes
* Docker
* Nginx
* Python HTTP Server
* Minikube
* Kubectl

---

# Project Structure

```
Lab-3
│
├── dev-environment.yaml
├── staging-environment.yaml
├── Dockerfile.backend
├── Dockerfile.frontend
├── backend-app.py
├── nginx.conf
├── index.html
├── screenshots
│     ├── dev.png
│     ├── staging.png
│     ├── port-forward.png
│     └── browser.png
└── README.md
```

---

# Build Docker Images

Build backend image

```
docker build -f Dockerfile.backend -t backend-app:latest .
```

Build frontend image

```
docker build -f Dockerfile.frontend -t frontend-app:latest .
```

Load images into Minikube

```
minikube image load backend-app:latest
minikube image load frontend-app:latest
```

---

# Create Kubernetes Namespaces

```
kubectl create namespace dev
kubectl create namespace staging
```

Verify namespaces

```
kubectl get namespaces
```

---

# Deploy Development Environment

```
kubectl apply -f dev-environment.yaml
```

Verify deployment

```
kubectl get pods,svc -n dev
```

---

# Deploy Staging Environment

```
kubectl apply -f staging-environment.yaml
```

Verify deployment

```
kubectl get pods,svc -n staging
```

---

# Access the Application

Forward traffic to the frontend pod

```
kubectl port-forward pod/frontend-pod 8082:80 -n dev
```

Open browser

```
http://localhost:8082
```

The frontend application allows testing backend connectivity using:

* `/`
* `/health`
* `/info`

---

# Screenshots

### Dev Environment

![Dev Environment](screenshots/dev.png)

---

### Staging Environment

![Staging Environment](screenshots/staging.png)

---

### Port Forward

![Port Forward](screenshots/port-forward.png)

---

### Application UI

![Frontend UI](screenshots/browser.png)

---

# Kubernetes Concepts Demonstrated

Namespaces for environment isolation
Pod-based application deployment
ClusterIP services for internal communication
Internal DNS service discovery
Port forwarding for local access
Multi-environment architecture within a single cluster

---

# Future Improvements

Convert Pods to Deployments for scalability
Add Kubernetes Ingress for external access
Implement ConfigMaps and Secrets
Add CI/CD pipeline for automated deployment

---

# Learning Outcome

This project demonstrates core Kubernetes concepts used in real DevOps environments:

* environment isolation
* service-based communication
* containerized microservice deployment
* Kubernetes networking

It provides a practical foundation for deploying multi-environment applications within a shared Kubernetes cluster.

