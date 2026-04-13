# Guestbook K8s App

This repository contains a simple Go-based guestbook application designed to be deployed on Kubernetes.

### Key Features
* **Multi-Stage Build:** Optimized Dockerfile to keep the production image lightweight.
* **Kubernetes Ready:** Includes deployment manifests with resource limits and requests.
* **Auto-Scaling:** Configured for Horizontal Pod Autoscaling (HPA) to handle traffic spikes.

### How to Run
1. Build the image: `docker build -t guestbook:v1 .`
2. Apply the deployment: `kubectl apply -f deployment.yml`
