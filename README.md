# Wisecow - Kubernetes Deployment with HTTPS

## Project Overview

Wisecow is a containerized web application deployed on Kubernetes with secure HTTPS communication using NGINX Ingress.

The application displays random cow wisdom messages using Fortune and Cowsay.

## Technologies Used

- Ubuntu 24.04
- Docker
- Docker Hub
- Kubernetes
- Minikube
- NGINX Ingress Controller
- TLS/HTTPS
- AWS EC2
- GitHub Actions

## Project Architecture

```text
GitHub Repository
       |
       v
GitHub Actions CI/CD
       |
       v
Docker Hub
       |
       v
AWS EC2 - Ubuntu
       |
       v
Kubernetes (Minikube)
       |
       v
Wisecow Deployment
       |
       v
Kubernetes Service
       |
       v
NGINX Ingress Controller
       |
       v
HTTPS / TLS
       |
       v
Wisecow Application
```

## Docker Setup

Build Docker image:

```bash
docker build -t wisecow .
```

Run container:

```bash
docker run -d -p 4499:4499 wisecow
```

## Kubernetes Deployment

Apply deployment and service:

```bash
kubectl apply -f k8s/wisecow.yaml
```

Apply Ingress:

```bash
kubectl apply -f k8s/ingress.yaml
```

Check pods:

```bash
kubectl get pods -A
```

Check services:

```bash
kubectl get services -A
```

## HTTPS Configuration

- Ingress Controller: NGINX
- Hostname: wisecow.local
- TLS Secret: wisecow-tls
- HTTPS Port: 30443

TLS certificate is stored as a Kubernetes Secret. Private keys are excluded from Git.

## GitHub Actions CI/CD

Workflow:

`.github/workflows/docker-build.yml`

Docker Hub Image:

`janhavi2209/wisecow:latest`

Required GitHub Secrets:

- DOCKER_USERNAME
- DOCKER_PASSWORD

## AWS EC2 Deployment

The application is deployed on an AWS EC2 Ubuntu instance using Minikube and Kubernetes.

## Deployment Verification

The following configurations and tests were performed:

- Kubernetes Deployment configured
- Wisecow application deployed
- Kubernetes Service configured
- NGINX Ingress configured
- TLS certificate configured
- HTTPS response verified
- Wisecow application response verified

## Security

- TLS private keys excluded from Git.
- Docker Hub credentials stored using GitHub Secrets.
- Kubernetes TLS Secret used for HTTPS termination.

## Author

Wisecow DevOps Deployment Project


## External HTTPS Verification

The Wisecow application was successfully accessed externally from Windows PowerShell through the AWS EC2 public IP.

- EC2 Public IP: 18.224.213.87
- HTTPS Port: 30443
- Hostname: wisecow.local
- TCP Connectivity: Successful
- HTTPS Response: HTTP 200 OK

External HTTPS test command:

```powershell
curl.exe -k -I --resolve wisecow.local:30443:18.224.213.87 https://wisecow.local:30443/
```
Result: HTTP 200 OK

Note: The test used -k, which skips certificate trust verification.
