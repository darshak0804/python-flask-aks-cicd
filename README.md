# python-flask-aks-cicd
End-to-end CI/CD pipeline: Flask → Docker → ACR → AKS using Azure DevOps, with Prometheus &amp; Grafana monitoring
# CI/CD for a Python Flask Application using Azure Kubernetes Service (AKS)

## Project Overview

This project demonstrates a complete CI/CD pipeline for a containerized Python Flask application deployed on Azure Kubernetes Service (AKS).

The solution includes:

- Python Flask web application
- Docker containerization
- Azure Container Registry (ACR)
- Azure Kubernetes Service (AKS)
- Azure DevOps CI/CD Pipeline
- Kubernetes Deployment & Service Manifests
- Azure Monitor Integration
- Prometheus Monitoring
- Grafana Dashboards

---

## Architecture

```text
Developer
    │
    ▼
Azure DevOps Repository
    │
    ▼
Build Pipeline
    ├── Build Docker Image
    └── Push Image to ACR
    │
    ▼
Release Pipeline
    └── Deploy to AKS
            │
            ▼
       Kubernetes Pods
            │
            ▼
 Monitoring Stack
 ├── Azure Monitor
 ├── Prometheus
 └── Grafana
```

---

## Technologies Used

| Technology | Purpose |
|------------|---------|
| Python Flask | Web Application |
| Docker | Containerization |
| Azure DevOps | CI/CD |
| Azure Container Registry | Image Repository |
| Azure Kubernetes Service | Container Orchestration |
| Kubernetes | Deployment Management |
| Azure Monitor | Cloud Monitoring |
| Prometheus | Metrics Collection |
| Grafana | Visualization |

---

## Application Code

### app.py

```python
from flask import Flask

app = Flask(__name__)

@app.route("/")
def home():
    return "Hello from AKS using Flask!"

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
```

### requirements.txt

```text
Flask==3.0.3
gunicorn==22.0.0
```

---

## Docker Configuration

### Dockerfile

```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 5000

CMD ["gunicorn","--bind","0.0.0.0:5000","app:app"]
```

---

## Build and Run Locally

### Build Docker Image

```bash
docker build -t flaskapp:v1 .
```

### Run Container

```bash
docker run -p 5000:5000 flaskapp:v1
```

### Test

```text
http://localhost:5000
```

---

## Azure Container Registry

### Create ACR

```bash
az acr create \
--resource-group pythonaksproject \
--name pythonaksprojacr \
--sku Basic
```

### Login

```bash
az acr login --name pythonaksprojacr
```

### Push Image

```bash
docker tag flaskapp:v1 pythonaksprojacr.azurecr.io/flaskapp:v1

docker push pythonaksprojacr.azurecr.io/flaskapp:v1
```

---

## AKS Deployment

### Create AKS Cluster

```bash
az aks create \
--resource-group pythonaksproject \
--name myAKSCluster \
--node-count 2 \
--generate-ssh-keys \
--attach-acr pythonaksprojacr
```

### Get Credentials

```bash
az aks get-credentials \
--resource-group pythonaksproject \
--name myAKSCluster
```

### Verify

```bash
kubectl get nodes
```

---

## Kubernetes Deployment

### deployment.yaml

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: flaskapp

spec:
  replicas: 2

  selector:
    matchLabels:
      app: flaskapp

  template:
    metadata:
      labels:
        app: flaskapp

    spec:
      containers:
      - name: flaskapp
        image: pythonaksprojacr.azurecr.io/flaskapp:latest

        ports:
        - containerPort: 5000
```

---

## Kubernetes Service

### service.yaml

```yaml
apiVersion: v1
kind: Service

metadata:
  name: flaskapp-service

spec:
  type: LoadBalancer

  selector:
    app: flaskapp

  ports:
  - port: 80
    targetPort: 5000
```

---

## Deployment Commands

```bash
kubectl apply -f k8s/deployment.yaml

kubectl apply -f k8s/service.yaml
```

Verify:

```bash
kubectl get deployments

kubectl get pods

kubectl get svc
```

---

## Azure DevOps Build Pipeline

### Objectives

- Pull code from repository
- Build Docker image
- Push image to Azure Container Registry

### Sample Pipeline

```yaml
trigger:
- main

pool:
  vmImage: ubuntu-latest

steps:

- task: Docker@2
  displayName: Build and Push Image

  inputs:
    command: buildAndPush
    repository: flaskapp
    dockerfile: Dockerfile
    containerRegistry: ACR-ServiceConnection
    tags: |
      $(Build.BuildId)
```

---

## Azure DevOps Release Pipeline

### Objectives

- Retrieve image from ACR
- Deploy application to AKS
- Update deployment automatically

### Deployment Task

```yaml
- task: KubernetesManifest@1
  inputs:
    action: deploy
    kubernetesServiceConnection: AKS-ServiceConnection

    manifests: |
      k8s/deployment.yaml
      k8s/service.yaml
```

---

## Monitoring

### Enable Azure Monitor

```bash
az aks enable-addons \
--addons monitoring \
--resource-group pythonaksproject \
--name myAKSCluster
```

---

## Install Prometheus and Grafana

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts

helm repo update

helm install monitoring prometheus-community/kube-prometheus-stack \
--namespace monitoring \
--create-namespace
```

Verify:

```bash
kubectl get pods -n monitoring
```

---

## Grafana Access

Retrieve Admin Password:

### PowerShell

```powershell
[System.Text.Encoding]::UTF8.GetString(
[System.Convert]::FromBase64String(
(kubectl get secret monitoring-grafana `
-n monitoring `
-o jsonpath="{.data.admin-password}")
))
```

Default Login:

```text
Username: admin
Password: <retrieved-password>
```

---

## Screenshots

Add screenshots demonstrating:

- Successful Build Pipeline
- Successful Release Pipeline
- AKS Nodes
- Running Pods
- Application Deployment
- Grafana Dashboard
- Prometheus Targets

---

## Learning Outcomes

This project demonstrates:

- Containerization with Docker
- Kubernetes Deployments and Services
- Azure Container Registry Usage
- Azure DevOps CI/CD Automation
- AKS Cluster Management
- Monitoring with Azure Monitor
- Prometheus Metrics Collection
- Grafana Visualization

---

## Author

Darshak Rakholiya

Azure | DevOps | Kubernetes | Cloud Engineer
