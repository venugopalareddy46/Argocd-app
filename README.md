# 🚀 Argo CD GitOps Demo

This project demonstrates GitOps deployment using GitHub, Argo CD, Kubernetes, and Nginx.

## Architecture

Developer
↓
GitHub
↓
Argo CD
↓
Kubernetes
↓
Nginx

## Kubernetes Resources

- Deployment
- Service

## Application

Nginx

## GitOps

GitHub acts as the source of truth for the Kubernetes configuration.
Argo CD continuously monitors the repository and synchronizes changes to Kubernetes.