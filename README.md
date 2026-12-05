College Website GitOps

Project Description

This project demonstrates GitOps deployment of a college website using Kubernetes and Argo CD.

Technologies Used

- GitHub
- Kubernetes
- Minikube
- Argo CD
- YAML

Project Files

1. deployment.yaml – Defines the college website deployment.
2. service.yaml – Exposes the college website inside Kubernetes.

Working

GitHub stores the Kubernetes configuration files. Argo CD monitors the GitHub repository and synchronizes the configuration with the Kubernetes cluster.

Objective

To automate application deployment using GitOps principles.