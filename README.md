# 2048 Game Deployment on AWS EKS using Kubernetes

##  Project Overview
This project demonstrates deployment of the 2048 game on AWS EKS using Kubernetes with Ingress Controller (AWS ALB).

---

## Technologies Used
- AWS EKS
- Kubernetes
- kubectl
- AWS Load Balancer Controller (ALB)
- Docker image (2048 game)

---

##  Components
- Namespace
- Deployment (3 replicas)
- Service (NodePort)
- Ingress (ALB)

---

##  Files
- namespace.yaml
- deployment.yaml
- service.yaml
- ingress.yaml

---

##  Deployment Steps

### 1. Create namespace
```bash
kubectl apply -f namespace.yaml
