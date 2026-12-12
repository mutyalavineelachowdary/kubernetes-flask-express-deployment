# Kubernetes Multi-Tier Deployment (Minikube)
**Candidate:** Vineela Mutyala  
**Repository:** https://github.com/mutyalavineelachowdary/kubernetes-flask-express-deployment 
**Local Service URL:** http://127.0.0.1:49559  

This repository contains the full-stack microservices application (Flask API backend + Express frontend) and Kubernetes manifests deployed on a local Minikube cluster.

## Architecture
- **Flask Backend:** Kubernetes Deployment (`flask-backend-deployment`, 2 replicas) exposed via ClusterIP service (`backend-service:5000`).
- **Express Frontend:** Kubernetes Deployment (`express-frontend-deployment`, 2 replicas, `BACKEND_URL=http://backend-service:5000`) exposed via NodePort service (`frontend-service:3000`).
- **Local Ingress:** Minikube service tunnel exposing frontend at `http://127.0.0.1:49559`.

## Project Structure
```
Kubernetes_Vineela/
├── backend/                              # Flask API source code & Dockerfile
├── frontend/                             # Express frontend source code & Dockerfile
├── k8s/                                  # Kubernetes manifests
│   ├── backend.yaml                      # Deployment (2 replicas) + ClusterIP Service (Port 5000)
│   └── frontend.yaml                     # Deployment (2 replicas) + NodePort Service (Port 3000)
├── screenshots/                          # Deployment verification screenshots (Figures 1-6)
├── Kubernetes_Deployment_Report.docx     # Complete Word report with embedded screenshots
├── Kubernetes_Deployment_Report.md       # Markdown submission report
└── README.md
```

## Reproduction Commands (macOS Terminal)
```bash
# 1. Start cluster
minikube start --driver=docker

# 2. Build images directly inside Minikube
minikube image build -t flask-backend:latest ./backend
minikube image build -t express-frontend:latest ./frontend

# 3. Apply manifests
kubectl apply -f k8s/

# 4. Verify pods and services
kubectl get pods -o wide
kubectl get services

# 5. Launch application in browser
minikube service frontend-service
```
