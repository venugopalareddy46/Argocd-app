# 🚀 Argo CD & GitOps Kubernetes Deployment

![Kubernetes](https://img.shields.io/badge/Kubernetes-1.36-326CE5?logo=kubernetes&logoColor=white)
![Argo CD](https://img.shields.io/badge/Argo%20CD-GitOps-EF7B4D?logo=argo&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-Repository-181717?logo=github&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Containerization-2496ED?logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-Web%20Server-009639?logo=nginx&logoColor=white)
![GitOps](https://img.shields.io/badge/GitOps-Enabled-success)
![License](https://img.shields.io/badge/License-MIT-green)

---

# 👨‍💻 Assignment

**Name:** Venu Gopala Reddy Eppala

**Assignment:** Argo CD and GitOps-Based Kubernetes Application Deployment

---

# 📌 Project Overview

This project demonstrates an end-to-end **GitOps deployment workflow using GitHub, Argo CD, Kubernetes, and Nginx**.

Kubernetes manifests are maintained in a GitHub repository, which acts as the **source of truth**.

Argo CD continuously monitors the Git repository and compares the desired state stored in Git with the live state of the Kubernetes cluster.

When changes are committed to Git, Argo CD automatically synchronizes the Kubernetes resources when **Auto Sync** is enabled.

---

# 🎯 Objective

The objective of this assignment is to:

- Learn Argo CD
- Understand GitOps
- Understand Argo CD architecture
- Install Argo CD on Kubernetes
- Create a GitHub repository for Kubernetes manifests
- Create an Argo CD Application
- Deploy an Nginx application using GitOps
- Enable automatic synchronization
- Test application updates through Git
- Test self-healing
- Test application health monitoring
- Test deployment failure
- Perform Git-based rollback

---

# 🏗️ Project Architecture

```text
                         👨‍💻 Developer
                              |
                              | Git Commit
                              ▼
                     ┌─────────────────┐
                     │     GitHub      │
                     │  Source of Truth│
                     └────────┬────────┘
                              |
                       Kubernetes YAML
                              |
                              ▼
                     ┌─────────────────┐
                     │     Argo CD     │
                     │                 │
                     │   Auto Sync     │
                     │   Self Heal     │
                     │   Health Check  │
                     └────────┬────────┘
                              |
                         Synchronization
                              |
                              ▼
                  ┌────────────────────────┐
                  │   Kubernetes Cluster   │
                  │                        │
                  │     nginx-app          │
                  │      Namespace         │
                  └───────────┬────────────┘
                              |
                              ▼
                     ┌─────────────────┐
                     │    Deployment   │
                     │   nginx-app     │
                     │   Replicas: 3   │
                     └────────┬────────┘
                              |
                  ┌───────────┼───────────┐
                  ▼           ▼           ▼
               Nginx Pod   Nginx Pod   Nginx Pod
                  |           |           |
                  └───────────┼───────────┘
                              |
                              ▼
                     ┌─────────────────┐
                     │     Service     │
                     │  nginx-service  │
                     └────────┬────────┘
                              |
                              ▼
                      🌐 Nginx Application
````

---

# 🔄 GitOps Workflow

```text
Developer
    |
    ▼
Modify Kubernetes YAML
    |
    ▼
git commit
    |
    ▼
git push
    |
    ▼
GitHub Repository
    |
    ▼
Argo CD Detects Change
    |
    ▼
Auto Sync
    |
    ▼
Kubernetes Cluster
    |
    ▼
Deployment
    |
    ▼
Nginx Application
```

---

# 🧠 Concepts Learned

## Argo CD

Argo CD is a declarative GitOps continuous delivery tool for Kubernetes.

It uses Git as the source of truth and continuously compares the desired state with the live Kubernetes state.

---

## GitOps

GitOps is a deployment methodology where Git stores the desired state of applications and infrastructure.

```text
Git
 |
 | Desired State
 ▼
Argo CD
 |
 ▼
Kubernetes
```

---

## Source of Truth

The GitHub repository is the source of truth for the Kubernetes configuration.

```text
GitHub
   |
   ├── deployment.yaml
   ├── service.yaml
   └── README.md
```

---

## Application

An Argo CD Application represents a set of Kubernetes resources managed from a Git repository.

Example:

```text
Application Name : nginx-gitops
Repository       : argocd-demo
Path             : .
Branch           : main
Namespace        : nginx-app
```

---

## Project

An Argo CD Project provides organizational and security boundaries for applications.

For this assignment:

```text
Project: default
```

---

## Repository

The Git repository contains Kubernetes manifests.

```text
argocd-demo/
├── deployment.yaml
├── service.yaml
└── README.md
```

---

## Desired State

The desired state is the configuration stored in Git.

Example:

```yaml
replicas: 3
```

---

## Live State

The live state is the actual configuration currently running inside Kubernetes.

Example:

```text
Deployment replicas = 3
```

---

## Sync

Sync makes the live Kubernetes state match the desired state stored in Git.

```text
Git
 ↓
Argo CD
 ↓
Kubernetes
```

---

## Auto Sync

Auto Sync allows Argo CD to automatically apply changes detected in Git.

```text
Git Change
    ↓
Argo CD
    ↓
Auto Sync
    ↓
Kubernetes
```

---

## Manual Sync

With Manual Sync, Argo CD detects the change but the user manually starts synchronization.

```text
Git Change
    ↓
Argo CD
    ↓
OutOfSync
    ↓
Manual Sync
    ↓
Kubernetes
```

---

## Self-Healing

Self-healing allows Argo CD to correct certain changes made directly to the Kubernetes cluster.

```text
Git
replicas: 3
     |
     ▼
Kubernetes
replicas: 1
     |
     ▼
Argo CD detects drift
     |
     ▼
Self-Healing
     |
     ▼
Kubernetes
replicas: 3
```

---

## Health Status

Argo CD monitors the health of application resources.

Common states include:

```text
Healthy
Progressing
Degraded
Suspended
Missing
Unknown
```

Final expected state:

```text
Sync Status   : Synced
Health Status : Healthy
```

---

# ⚖️ Argo CD vs Jenkins

| Feature                | Jenkins        | Argo CD   |
| ---------------------- | -------------- | --------- |
| Continuous Integration | ✅              | ❌         |
| Build Application      | ✅              | ❌         |
| Run Tests              | ✅              | ❌         |
| Docker Image Build     | ✅              | ❌         |
| Kubernetes Deployment  | ✅              | ✅         |
| GitOps                 | ❌              | ✅         |
| Desired State          | Limited        | ✅         |
| Drift Detection        | Limited        | ✅         |
| Auto Synchronization   | Pipeline Based | Git Based |
| Self-Healing           | ❌              | ✅         |
| Kubernetes Native      | ❌              | ✅         |

### Combined CI/CD Architecture

```text
Developer
    |
    ▼
GitHub
    |
    ▼
Jenkins / GitHub Actions
    |
    ├── Build
    ├── Test
    └── Docker Image
    |
    ▼
Container Registry
    |
    ▼
Update Kubernetes Manifest
    |
    ▼
GitHub
    |
    ▼
Argo CD
    |
    ▼
Kubernetes
```

---

# 🧩 Argo CD Architecture

```text
                         Argo CD
                            |
          ┌─────────────────┼─────────────────┐
          |                 |                 |
          ▼                 ▼                 ▼
     API Server       Repository Server   Application
                                           Controller
          |                 |                 |
          └─────────────────┼─────────────────┘
                            |
                            ▼
                     Kubernetes API
                            |
                            ▼
                   Kubernetes Cluster
```

## API Server

Provides access to the Argo CD Web UI, CLI, and API.

---

## Repository Server

Connects to Git repositories and generates Kubernetes manifests.

---

## Application Controller

Compares the desired state from Git with the live Kubernetes state and performs reconciliation.

---

# 🛠️ Technologies Used

| Technology | Purpose                                  |
| ---------- | ---------------------------------------- |
| Kubernetes | Container orchestration                  |
| Argo CD    | GitOps continuous delivery               |
| GitHub     | Source code and configuration repository |
| Git        | Version control                          |
| Docker     | Container platform                       |
| Nginx      | Web application                          |
| kubectl    | Kubernetes CLI                           |

---

# 📋 Requirements

## Infrastructure

* Kubernetes Cluster
* Control Plane Node
* Worker Node(s)

## Software

* Kubernetes
* kubectl
* Git
* GitHub Account
* Argo CD
* Docker
* Nginx

---

# ☸️ Task 1 — Learn Argo CD

## Topics Covered

* What is Argo CD?
* What is GitOps?
* Why use Argo CD?
* Argo CD vs Jenkins
* Argo CD Architecture
* Application
* Project
* Repository
* Desired State
* Live State
* Sync
* Auto Sync
* Manual Sync
* Self-Healing
* Health Status
* Drift Detection
* Rollback

## Outcome

Successfully understood the fundamentals of Argo CD and GitOps-based Kubernetes deployment.

---

# ☸️ Task 2 — Prepare Kubernetes

Verify Kubernetes nodes:

```bash
kubectl get nodes
```

Expected:

```text
NAME              STATUS   ROLES
control-plane     Ready    control-plane
worker-node-1     Ready    <none>
worker-node-2     Ready    <none>
```

Verify all Pods:

```bash
kubectl get pods -A
```

Verify cluster:

```bash
kubectl cluster-info
```

Verify node details:

```bash
kubectl get nodes -o wide
```

## Outcome

Successfully verified that the Kubernetes cluster was operational.

---

# 🚀 Task 3 — Install Argo CD

## Create Namespace

```bash
kubectl create namespace argocd
```

## Install Argo CD

```bash
kubectl apply -n argocd \
-f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

## Verify Argo CD Pods

```bash
kubectl get pods -n argocd
```

## Verify Services

```bash
kubectl get svc -n argocd
```

## Verify All Resources

```bash
kubectl get all -n argocd
```

---

# 🔐 Argo CD Admin Password

Retrieve the initial admin password:

```bash
kubectl -n argocd get secret argocd-initial-admin-secret \
-o jsonpath="{.data.password}" | base64 -d; echo
```

Credentials:

```text
Username: admin
Password: <generated-password>
```

> ⚠️ Never commit the Argo CD admin password to GitHub.

---

# 🌐 Access Argo CD Web UI

Port-forward Argo CD:

```bash
kubectl port-forward svc/argocd-server \
-n argocd 8080:443
```

Then open the Argo CD Web UI through the forwarded port.

Login:

```text
Username: admin
Password: <generated-password>
```

## Outcome

Argo CD was successfully installed and the Web UI was accessed successfully.

---

# 📁 Task 4 — Create GitHub Repository

Repository:

```text
argocd-demo
```

Project structure:

```text
argocd-demo/
│
├── deployment.yaml
├── service.yaml
└── README.md
```

---

# 📦 Nginx Deployment

Create `deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-app
  labels:
    app: nginx

spec:
  replicas: 3

  selector:
    matchLabels:
      app: nginx

  template:
    metadata:
      labels:
        app: nginx

    spec:
      containers:
        - name: nginx
          image: nginx:1.27
          ports:
            - containerPort: 80
```

---

# 🌐 Nginx Service

Create `service.yaml`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-service

spec:
  selector:
    app: nginx

  ports:
    - protocol: TCP
      port: 80
      targetPort: 80

  type: ClusterIP
```

---

# 📤 Push Files to GitHub

Clone repository:

```bash
git clone https://github.com/<USERNAME>/argocd-demo.git
```

Move into repository:

```bash
cd argocd-demo
```

Add files:

```bash
git add .
```

Commit:

```bash
git commit -m "Add Nginx Kubernetes manifests"
```

Push:

```bash
git push origin main
```

## Outcome

Created a GitHub repository containing Kubernetes Deployment and Service manifests.

---

# 🔗 Task 5 — Create Argo CD Application

Create namespace:

```bash
kubectl create namespace nginx-app
```

Create `nginx-gitops-app.yaml`:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application

metadata:
  name: nginx-gitops
  namespace: argocd

spec:
  project: default

  source:
    repoURL: https://github.com/<YOUR-USERNAME>/argocd-demo.git
    targetRevision: main
    path: .

  destination:
    server: https://kubernetes.default.svc
    namespace: nginx-app

  syncPolicy:
    automated:
      prune: true
      selfHeal: true

    syncOptions:
      - CreateNamespace=true
```

Apply:

```bash
kubectl apply -f nginx-gitops-app.yaml
```

Verify:

```bash
kubectl get applications -n argocd
```

Expected:

```text
NAME           SYNC STATUS   HEALTH STATUS
nginx-gitops   Synced        Healthy
```

## Outcome

Successfully connected the GitHub repository to Argo CD.

---

# 🚀 Task 6 — Deploy Using Argo CD

Verify Argo CD Application:

```bash
kubectl get application nginx-gitops -n argocd
```

Verify Pods:

```bash
kubectl get pods -n nginx-app
```

Verify Deployment:

```bash
kubectl get deployment -n nginx-app
```

Verify Service:

```bash
kubectl get service -n nginx-app
```

Verify all resources:

```bash
kubectl get all -n nginx-app
```

Expected:

```text
Application → Synced
Application → Healthy
Deployment  → 3/3
Pods        → Running
Service     → Available
```

---

# 🧪 Test Nginx Application

Run a temporary test Pod:

```bash
kubectl run nginx-test \
  --image=curlimages/curl \
  --rm -it \
  --restart=Never \
  -- curl http://nginx-service.nginx-app.svc.cluster.local
```

Expected:

```text
Welcome to nginx!
```

## Outcome

Successfully deployed and tested the Nginx application through Argo CD.

---

# 🔄 Task 7 — Test GitOps

Modify the Kubernetes configuration in Git.

For example:

```yaml
replicas: 2
```

Change to:

```yaml
replicas: 3
```

Commit:

```bash
git add deployment.yaml
```

```bash
git commit -m "Scale Nginx to three replicas"
```

Push:

```bash
git push origin main
```

Argo CD detects the change.

Check:

```bash
kubectl get application nginx-gitops -n argocd
```

Then:

```bash
kubectl get deployment nginx-app -n nginx-app
```

Expected:

```text
NAME        READY
nginx-app   3/3
```

## Outcome

Successfully demonstrated automatic GitOps synchronization.

---

# ❤️ Test Self-Healing

Manually scale the Deployment:

```bash
kubectl scale deployment nginx-app \
--replicas=1 \
-n nginx-app
```

Check:

```bash
kubectl get deployment nginx-app -n nginx-app
```

Git contains:

```text
replicas: 3
```

Kubernetes temporarily contains:

```text
replicas: 1
```

Argo CD detects the drift.

With:

```yaml
selfHeal: true
```

Argo CD restores the desired state.

Verify:

```bash
kubectl get deployment nginx-app -n nginx-app
```

Expected:

```text
NAME        READY
nginx-app   3/3
```

## Outcome

Successfully demonstrated Argo CD self-healing and drift correction.

---

# ❌ Task 8 — Test Deployment Failure

Change the Nginx image:

```yaml
image: nginx:1.27
```

to:

```yaml
image: nginx:invalid
```

Commit:

```bash
git add deployment.yaml
```

```bash
git commit -m "Test failed Nginx deployment"
```

Push:

```bash
git push origin main
```

---

# 🔍 Observe the Failure

Check Pods:

```bash
kubectl get pods -n nginx-app
```

Possible result:

```text
NAME                         READY   STATUS
nginx-app-xxxxxxxx-xxxxx     1/1     Running
nginx-app-xxxxxxxx-xxxxx     1/1     Running
nginx-app-xxxxxxxx-xxxxx     0/1     ImagePullBackOff
```

Check Pod details:

```bash
kubectl describe pod <POD-NAME> -n nginx-app
```

Look at the `Events` section.

The invalid image causes an image-pull failure.

Argo CD may show:

```text
Sync Status   : Synced
Health Status : Degraded
```

This demonstrates an important concept:

> A successful synchronization does not necessarily mean that the application is healthy.

---

# ↩️ Git-Based Rollback

Restore the previous working image:

```yaml
image: nginx:1.27
```

Commit:

```bash
git add deployment.yaml
```

```bash
git commit -m "Rollback to working Nginx image"
```

Push:

```bash
git push origin main
```

Argo CD detects the Git change and synchronizes the working configuration.

---

# ✅ Verify Rollback

Check Argo CD Application:

```bash
kubectl get application nginx-gitops -n argocd
```

Expected:

```text
NAME           SYNC STATUS   HEALTH STATUS
nginx-gitops   Synced        Healthy
```

Check Pods:

```bash
kubectl get pods -n nginx-app
```

Expected:

```text
Running
Running
Running
```

Check Deployment:

```bash
kubectl get deployment nginx-app -n nginx-app
```

Expected:

```text
NAME        READY
nginx-app   3/3
```

## Outcome

Successfully demonstrated deployment failure detection and Git-based rollback.

---

# 🔁 Rollback Workflow

```text
                Working Version
                       |
                       ▼
                  nginx:1.27
                       |
                       ▼
                  Git Change
                       |
                       ▼
                nginx:invalid
                       |
                       ▼
                ImagePullBackOff
                       |
                       ▼
              Restore Git Version
                       |
                       ▼
                  nginx:1.27
                       |
                       ▼
                   Argo CD
                       |
                       ▼
                     Sync
                       |
                       ▼
                    Healthy
```

---

# 🔥 Auto Sync Workflow

```text
Developer
    |
    ▼
Change YAML
    |
    ▼
Git Commit
    |
    ▼
Git Push
    |
    ▼
GitHub
    |
    ▼
Argo CD
    |
    ▼
Auto Sync
    |
    ▼
Kubernetes
    |
    ▼
Application Updated
```

---

# ❤️ Self-Healing Workflow

```text
Git
replicas: 3
      |
      ▼
Kubernetes
replicas: 1
      |
      ▼
Argo CD
      |
      ▼
Drift Detected
      |
      ▼
Self-Healing
      |
      ▼
Kubernetes
replicas: 3
```

---

# 📊 Final Verification

## Kubernetes Nodes

```bash
kubectl get nodes
```

## Argo CD Pods

```bash
kubectl get pods -n argocd
```

## Argo CD Applications

```bash
kubectl get applications -n argocd
```

## Nginx Pods

```bash
kubectl get pods -n nginx-app
```

## Deployment

```bash
kubectl get deployments -n nginx-app
```

## Service

```bash
kubectl get services -n nginx-app
```

## All Resources

```bash
kubectl get all -n nginx-app
```

---

# 📈 Expected Final State

| Component           | Expected State  |
| ------------------- | --------------- |
| Kubernetes Nodes    | Ready           |
| Argo CD Pods        | Running         |
| Argo CD Application | Synced          |
| Application Health  | Healthy         |
| Nginx Deployment    | 3/3             |
| Nginx Pods          | Running         |
| Nginx Service       | Available       |
| Auto Sync           | Enabled         |
| Self Heal           | Enabled         |
| GitHub              | Source of Truth |
| GitOps Update       | Successful      |
| Rollback            | Successful      |

---

# 📝 Task-Wise Outcomes

| Task   | Description                | Outcome             |
| ------ | -------------------------- | ------------------- |
| Task 1 | Learn Argo CD & GitOps     | Concepts understood |
| Task 2 | Prepare Kubernetes         | Cluster verified    |
| Task 3 | Install Argo CD            | Argo CD installed   |
| Task 4 | Create Git Repository      | Repository created  |
| Task 5 | Create Argo CD Application | GitHub connected    |
| Task 6 | Deploy Application         | Nginx deployed      |
| Task 7 | Test GitOps                | Auto Sync verified  |
| Task 8 | Test Rollback              | Rollback verified   |

---

# 🎯 Overall Outcome

Successfully implemented an **end-to-end GitOps deployment using GitHub, Argo CD, Kubernetes, and Nginx**.

The project demonstrates:

* Git-based Kubernetes configuration
* Git as the source of truth
* Argo CD Application management
* Kubernetes deployment
* Automatic synchronization
* Manual synchronization concepts
* Application health monitoring
* Drift detection
* Self-healing
* Application updates through Git
* Failed deployment detection
* Git-based rollback

---

# 🧠 Key Learnings

1. Git can be used as the source of truth for Kubernetes deployments.
2. Argo CD continuously monitors desired and live state.
3. Auto Sync automatically applies Git changes to Kubernetes.
4. Self-healing can correct certain live-state drift.
5. `Synced` and `Healthy` represent different concepts.
6. An application can be `Synced` while still being `Degraded`.
7. Kubernetes manifests can be managed entirely through Git.
8. Git history provides a clear record of configuration changes.
9. Git-based rollback restores the desired state while keeping Git and Kubernetes aligned.
10. Jenkins and Argo CD can be used together, with Jenkins handling CI and Argo CD handling GitOps-based Kubernetes delivery.

---

# 📂 Project Structure

```text
argocd-demo/
│
├── deployment.yaml
│
├── service.yaml
│
└── README.md
```

---

# 🔐 Security Notes

* Never commit passwords to GitHub.
* Never commit Kubernetes Secrets containing plaintext credentials.
* Use GitHub Secrets for CI/CD credentials.
* Use Kubernetes Secrets or an external secrets-management solution for sensitive data.
* Use private repositories when application configuration contains sensitive information.
* Use RBAC to control Argo CD access.
* Use HTTPS when accessing Argo CD externally.
* Pin production Argo CD versions instead of depending on a moving manifest branch.

---

# 🌐 Production GitOps Architecture

A more complete production architecture can use CI and CD separately:

```text
                       Developer
                           |
                           ▼
                        GitHub
                           |
              ┌────────────┴────────────┐
              |                         |
              ▼                         ▼
        Application Code         Kubernetes Manifests
              |                         |
              ▼                         |
       CI Pipeline                      |
              |                         |
              ▼                         |
       Build & Test                    |
              |                         |
              ▼                         |
       Docker Image                    |
              |                         |
              ▼                         |
     Container Registry                |
              |                         |
              └────────────┬────────────┘
                           |
                           ▼
                        Argo CD
                           |
                      Auto Sync
                           |
                           ▼
                   Kubernetes Cluster
                           |
                           ▼
                     Application
```

---

# 🏆 Project Summary

```text
GitHub
   ↓
Argo CD
   ↓
Kubernetes
   ↓
Deployment
   ↓
Service
   ↓
Nginx
```

### Final Result

```text
✅ GitOps Implemented
✅ Argo CD Installed
✅ GitHub Repository Connected
✅ Kubernetes Application Deployed
✅ Auto Sync Enabled
✅ Self-Healing Tested
✅ Health Monitoring Tested
✅ Git Change Tested
✅ Deployment Failure Tested
✅ Git-Based Rollback Tested
```

---

# 📚 References

* Argo CD Documentation
* Kubernetes Documentation
* Git Documentation
* GitHub Documentation
* Nginx Documentation

---

# 👨‍💻 Author

**Venu Gopala Reddy Eppala**

Cloud & DevOps Engineer | AWS | Kubernetes | Docker | Terraform | Jenkins | Argo CD | GitHub Actions

---

# ⭐ If You Found This Project Useful

Give the repository a ⭐ and feel free to explore the implementation.

**Happy Learning! 🚀**