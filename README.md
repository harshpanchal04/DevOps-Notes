# DevOps Field Guide 🚀

Welcome to the **DevOps Field Guide**. This repository contains comprehensive, industry-standard notes and practical examples covering the entire DevOps lifecycle—from Linux fundamentals to Advanced Kubernetes and Infrastructure as Code.

## 📚 Modules Overview

### **Module 1: Foundations**
| Class | Topic | Description |
| :--- | :--- | :--- |
| **01** | [Microservices Intro](Class01_Microservices_Intro_27Oct.md) | Monolith vs Microservices, Scalability. |
| **02** | [DevOps Intro](Class02_DevOps_Intro_29Oct.md) | Culture, SDLC, SRE vs DevOps. |
| **03** | [Linux Refresher](Class03_Linux_Refresher_31Oct.md) | Kernel, Shell, File System Hierarchy. |
| **04** | [Shell Scripting](Class04_Shell_Scripting_03Nov.md) | Automation, Loops, Permissions. |
| **04b**| [Git Refresher](Class04b_Git_Refresher_07Nov.md) | Branching, Merging, Collaboration. |

### **Module 2: Containerization (Docker)**
| Class | Topic | Description |
| :--- | :--- | :--- |
| **05** | [Docker Intro](Class05_Docker_Intro_07Nov.md) | Virtualization vs Containerization. |
| **06** | [Docker Images](Class06_Docker_Images_10Nov.md) | Image Layers, Registry, Architecture. |
| **07** | [Optimizing Images](Class07_Docker_Images_Part2_12Nov.md) | Multi-stage builds, Distroless images. |
| **08** | [Containers](Class08_Docker_Containers_14Nov.md) | Lifecycle Management (`run`, `exec`, `stop`). |
| **09** | [Volumes](Class09_Docker_Volumes_17Nov.md) | Data Persistence, Bind Mounts. |
| **10** | [Networking](Class10_Docker_Networking_19Nov.md) | Bridge, Host, Overlay Networks. |

### **Module 3: Orchestration (Kubernetes)**
| Class | Topic | Description |
| :--- | :--- | :--- |
| **11** | [K8s Introduction](Class11_K8s_Intro_24Nov.md) | Control Plane, Worker Nodes, API Server. |
| **12** | [Pods Deep Dive](Class12_K8s_Pods_DeepDive_01Dec.md) | Pod Lifecycle, InitContainers, Sidecars. |
| **13** | [ReplicaSets](Class13_K8s_ReplicaSets.md) | Self-healing, Labels & Selectors. |
| **14** | [Deployments](Class14_K8s_Deployments.md) | Rollout Strategies (Rolling Update, Recreate). |
| **15** | [Services](Class15_K8s_Services.md) | ClusterIP, NodePort, LoadBalancer. |
| **18** | [Networking Deep Dive](Class18_K8s_Networking_DeepDive.md) | CNI, CoreDNS, Ingress, iptables. |
| **19** | [Scaling (HPA)](Class19_K8s_HPA_Scaling.md) | Horizontal Pod Autoscaler, Metrics Server. |

### **Module 4: Infrastructure as Code (Terraform)**
| Class | Topic | Description |
| :--- | :--- | :--- |
| **16** | [Terraform Basics](Class16_Terraform_Fundamentals.md) | HCL Syntax, Providers, Resources. |
| **17** | [State & Modules](Class17_Terraform_State_Modules.md) | Remote State (S3), State Locking, Modules. |
| **24** | [AWS Capstone](Class24_Terraform_AWS_Project.md) | Full VPC Stack (Subnets, IGW, EC2) from scratch. |

### **Module 5: CI/CD & DevSecOps**
| Class | Topic | Description |
| :--- | :--- | :--- |
| **20** | [CI/CD Principles](Class20_CICD_Principles.md) | Pipelines, Deployment Strategies (Blue/Green). |
| **21** | [GitHub Actions](Class21_GitHub_Actions.md) | Workflows, Jobs, Steps, Actions Marketplace. |
| **22** | [DevSecOps](Class22_DevSecOps.md) | Security Integration (SAST, SCA, Image Scanning). |
| **23** | [Self-Hosted Runners](Class23_CI_Agents.md) | CD Agents, Deploying to Private Networks. |

---

## 🛠️ Technology Stack
*   **OS:** Linux (Ubuntu)
*   **Containerization:** Docker
*   **Orchestration:** Kubernetes (K8s)
*   **IaC:** Terraform
*   **CI/CD:** GitHub Actions
*   **Cloud:** AWS

## 🚀 Getting Started
Each file is a self-contained "Field Guide" designed to be read as a standalone topic or as part of the sequence.

1.  Clone the repository:
    ```bash
    git clone https://github.com/harshpanchal04/DevOps-Notes.git
    ```
2.  Navigate to a topic and start building!

---
*Created by Harsh Panchal*
