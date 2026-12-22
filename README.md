# 🚀 DevOps & Cloud Engineering Portfolio

A hands-on collection of DevOps, Cloud Engineering, Kubernetes, Infrastructure as Code, and Progressive Delivery projects focused on modern cloud-native application deployment and infrastructure automation.

## 🛠️ Technology Stack

![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=for-the-badge&logo=terraform&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white)
![Argo](https://img.shields.io/badge/Argo_Rollouts-EF7B4D?style=for-the-badge&logo=argo&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![Helm](https://img.shields.io/badge/Helm-0F1689?style=for-the-badge&logo=helm&logoColor=white)

## 📌 Project Overview

| Project | Technologies | Status |
|---|---|---|
| [Online Boutique Microservices](./online-boutique-microservices) | Kubernetes, Docker, Redis, Kind | Deployment Pending |
| [OpenAI Chatbot on AWS EKS](./openai-chatbot-eks) | AWS EKS, Terraform, Jenkins, Next.js | Deployment Pending |
| [Progressive Delivery Home Lab](./project-54-progressive-delivery-home-lab) | Kubernetes, Kind, Argo Rollouts | Initial Deployment Verified |

## 📂 Repository Structure

```text
Devops-Project/
│
├── online-boutique-microservices/
│   ├── deploy/
│   │   ├── adservice.yaml
│   │   ├── cartservice.yaml
│   │   ├── checkoutservice.yaml
│   │   ├── currencyservice.yaml
│   │   ├── emailservice.yaml
│   │   ├── frontend.yaml
│   │   ├── frontend-external.yaml
│   │   ├── paymentservice.yaml
│   │   ├── productcatalogservice.yaml
│   │   ├── recommendationservice.yaml
│   │   ├── redis-cart.yaml
│   │   └── shippingservice.yaml
│   ├── kind-config/
│   │   └── config.yaml
│   ├── media/
│   ├── test/
│   │   ├── loadgenerator.yaml
│   │   └── loadgenerator-output.txt
│   ├── project.yaml
│   ├── SOLUTION.md
│   └── README.md
│
├── openai-chatbot-eks/
│   ├── Chatbot-UI/
│   │   ├── EKS-TF/
│   │   │   ├── backend.tf
│   │   │   ├── eks-cluster.tf
│   │   │   ├── eks-node-group.tf
│   │   │   ├── iam-policy.tf
│   │   │   ├── iam-role.tf
│   │   │   ├── provider.tf
│   │   │   ├── variables.tf
│   │   │   ├── vpc.tf
│   │   │   └── terraform.tfvars.example
│   │   ├── JenkinsFile/
│   │   │   ├── Chatbot-Jenkinsfile
│   │   │   └── EKS-Jenkinsfile
│   │   ├── k8s/
│   │   │   └── chatbot-ui.yaml
│   │   ├── components/
│   │   ├── pages/
│   │   ├── public/
│   │   ├── utils/
│   │   ├── styles/
│   │   ├── Dockerfile
│   │   ├── docker-compose.yml
│   │   ├── .env.example
│   │   └── package.json
│   ├── docs/
│   ├── project.yaml
│   └── README.md
│
├── project-54-progressive-delivery-home-lab/
│   ├── rollouts/
│   │   ├── namespace.yaml
│   │   ├── rollout.yaml
│   │   └── service.yaml
│   ├── Makefile
│   ├── project.yaml
│   └── README.md
│
├── .gitignore
└── README.md
```

## 01. Online Boutique Microservices

A cloud-native e-commerce application demonstrating the deployment and orchestration of distributed microservices using Kubernetes.

### Key Features

- Microservices-based application architecture
- Kubernetes deployments and services
- Container orchestration
- Redis-based cart storage
- Internal service discovery
- Application load testing
- Local Kubernetes infrastructure using Kind

### Architecture

```mermaid
flowchart TD
    U[User] --> F[Frontend Service]
    F --> P[Product Catalog]
    F --> C[Cart Service]
    F --> R[Recommendation Service]
    F --> A[Ad Service]
    F --> CU[Currency Service]
    F --> CH[Checkout Service]
    C --> DB[(Redis)]
    CH --> PAY[Payment Service]
    CH --> S[Shipping Service]
    CH --> E[Email Service]
    CH --> C
    CH --> P
```

### Deployment

```bash
cd online-boutique-microservices

kind create cluster --name boutique --config kind-config/config.yaml

kubectl apply -f deploy/

kubectl get pods

kubectl get services
```

Refer to the individual project documentation for complete deployment instructions.

## 02. OpenAI Chatbot on AWS EKS

A cloud deployment project designed to demonstrate automated infrastructure provisioning, containerized AI application deployment, and CI/CD workflows using AWS Elastic Kubernetes Service.

### Key Features

- Infrastructure provisioning using Terraform
- Amazon EKS cluster configuration
- VPC and IAM configuration
- Dockerized Next.js application
- Jenkins CI/CD pipelines
- Kubernetes application deployment
- Environment-based API configuration

### Target Architecture

```mermaid
flowchart TD
    D[Developer] --> G[Git Repository]
    G --> J[Jenkins CI/CD]
    J --> B[Docker Build]
    B --> CR[Container Registry]
    J --> K[AWS EKS]
    CR --> K
    T[Terraform] --> V[AWS VPC]
    T --> I[IAM Roles]
    T --> K
    K --> N[Worker Nodes]
    N --> P[Chatbot Pods]
    U[User] --> S[Kubernetes Service]
    S --> P
    P --> AI[OpenAI API]
```

### Infrastructure Setup

```bash
cd openai-chatbot-eks/Chatbot-UI/EKS-TF

terraform init

terraform validate

terraform plan
```

Review the Terraform plan, AWS credentials, backend configuration, and estimated infrastructure costs before provisioning.

### Technologies

AWS EKS · Terraform · Jenkins · Docker · Kubernetes · Next.js · TypeScript · OpenAI API

## 03. Progressive Delivery Home Lab

A local Kubernetes experimentation environment for learning progressive delivery, controlled application releases, canary deployment strategies, and rollback mechanisms using Argo Rollouts.

### Key Features

- Local Kubernetes cluster using Kind
- Argo Rollouts controller
- Declarative Kubernetes manifests
- Canary deployment strategy
- Incremental replica replacement
- Rollout monitoring
- Rollback experimentation

### Canary Release Strategy

```mermaid
flowchart LR
    A[Stable Version] --> B[25% Canary]
    B --> C[Pause 30s]
    C --> D[50% Canary]
    D --> E[Pause 30s]
    E --> F[100% New Version]
    B -. Manual Abort .-> A
    D -. Manual Abort .-> A
```

The configured canary strategy progressively replaces application replicas. Exact traffic percentages require appropriate traffic-routing integration.

### Local Deployment

```bash
kind create cluster --name rollout-lab --image kindest/node:v1.34.0 --wait 5m

kubectl create namespace argo-rollouts

kubectl apply --server-side -n argo-rollouts -f https://github.com/argoproj/argo-rollouts/releases/latest/download/install.yaml

cd project-54-progressive-delivery-home-lab

kubectl apply -f rollouts/

kubectl get pods -n progressive-delivery

kubectl port-forward svc/demo-rollout 9090:80 -n progressive-delivery
```

Access the application at:

**http://localhost:9090**

### Verified Implementation

- [x] Docker Desktop environment configured
- [x] WSL environment upgraded
- [x] Kind Kubernetes cluster created
- [x] Kubernetes node readiness verified
- [x] Argo Rollouts controller installed
- [x] Custom Resource Definitions installed
- [x] Application replicas deployed
- [x] Kubernetes service configured
- [x] Application accessed through port forwarding
- [ ] Canary release validation
- [ ] Rollback validation
- [ ] Automated metric-based analysis

## ⚙️ Prerequisites

| Tool | Purpose |
|---|---|
| Docker Desktop | Container runtime |
| Kubernetes CLI | Cluster management |
| Kind | Local Kubernetes clusters |
| Terraform | Infrastructure as Code |
| AWS CLI | AWS resource management |
| Jenkins | CI/CD automation |
| Helm | Kubernetes package management |
| Git | Version control |
| WSL 2 | Linux environment on Windows |

## 🚀 Getting Started

Clone the repository:

```bash
git clone https://github.com/ankitmodanwall/Devops-Project.git

cd Devops-Project
```

Verify the local environment:

```bash
docker --version
kubectl version --client
kind version
terraform version
aws --version
helm version
```

Navigate to the desired project directory and follow its individual README.

## 🔐 Security Practices

- Keep API keys and cloud credentials outside source control.
- Use environment variables for sensitive configuration.
- Exclude Terraform state files from Git.
- Review IAM policies before provisioning infrastructure.
- Apply least-privilege access principles.
- Validate infrastructure changes before deployment.
- Review container images and dependencies for vulnerabilities.

## 🎯 Learning Objectives

This repository focuses on developing practical skills in:

- Cloud-native application architecture
- Containerization and orchestration
- Kubernetes resource management
- Infrastructure as Code
- Continuous Integration and Continuous Delivery
- Progressive delivery strategies
- Cloud infrastructure provisioning
- Infrastructure troubleshooting
- DevSecOps fundamentals

## 🗺️ Project Roadmap

- [x] Repository initialization
- [x] Local DevOps environment setup
- [x] Initial progressive delivery deployment
- [ ] Complete microservices deployment
- [ ] Validate AWS EKS infrastructure
- [ ] Execute Jenkins CI/CD pipelines
- [ ] Test canary deployments and rollbacks
- [ ] Add Prometheus and Grafana monitoring
- [ ] Implement automated security scanning
- [ ] Add original deployment screenshots
- [ ] Document performance and reliability testing

## 👨‍💻 Maintainer

**Ankit Modanwal**

B.Tech – Information Technology

Interests: DevOps, Cloud Engineering, Artificial Intelligence, Distributed Systems and Software Engineering.

- GitHub: [ankitmodanwall](https://github.com/ankitmodanwall)
- Portfolio: [Personal Portfolio](https://ankitm-portfolio.netlify.app/)

## 🤝 Acknowledgements

This learning portfolio is based on projects and resources from:

- [DevCloudNinjas – DevOps Projects](https://github.com/DevCloudNinjas/DevOps-Projects)
- Kubernetes
- Argo Rollouts
- HashiCorp Terraform
- AWS
- Original application contributors

Original source code and third-party components remain subject to their respective licenses. This repository documents hands-on learning, deployment experiments, troubleshooting, and infrastructure engineering practice.

---

⭐ If you find this repository useful, consider giving it a star.

**Build • Automate • Deploy • Monitor • Improve**
