# 🚀 Creating EKS, VPC & Remote Backend Resources on AWS using Terraform

![Terraform](https://img.shields.io/badge/Terraform-IaC-5C4EE5?logo=terraform&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-Cloud-FF9900?logo=amazon-aws&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-EKS-326CE5?logo=kubernetes&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-CI%2FCD-2088FF?logo=github-actions&logoColor=white)
![S3](https://img.shields.io/badge/AWS-S3-569A31?logo=amazons3&logoColor=white)
![DynamoDB](https://img.shields.io/badge/AWS-DynamoDB-4053D6?logo=amazon-dynamodb&logoColor=white)

---

## 📖 Overview  
This repository contains **Infrastructure as Code (IaC)** for deploying the **Ultimate DevOps Project Demo** application on AWS.  
It provisions S3, DynamoDB, EKS Cluster and VPC.


---

## 📦 What’s Included  

## 🗄️ S3 storing state file
- Stores Terraform state remotely in an S3 bucket for better collaboration.

## 🔒 DynamoDB for state locking
- State locking to avoid race conditions while applying changes.
- Ensures safe parallel execution of Terraform.

## ☸️ EKS
- Creates an Amazon EKS cluster for secure deployment.

## 🌐 VPC
- Creates a secure VPC with network isolation using public/private subnets, route tables, and network connections.



---

## 🏗️ Project Structure  

```bash
Terraform/
│── main.tf               # Root module: entry point for Terraform execution
│── variables.tf          # Input variable definitions for the root module
│── outputs.tf            # Output values from the root module
│
├── backend/              # Backend configuration & state management
│   ├── main.tf           # Defines backend (S3 + DynamoDB for state & locking)
│   ├── outputs.tf        # Backend-related outputs
│   ├── terraform.tfstate # Current Terraform state file
│   ├── terraform.tfstate.backup # Backup of the state file
│
├── modules/              # Reusable infrastructure modules
│   │
│   ├── eks/              # Amazon EKS (Kubernetes) module
│   │   ├── main.tf       # Resources for EKS cluster (nodes, roles, etc.)
│   │   ├── variables.tf  # Inputs required for EKS
│   │   ├── outputs.tf    # Outputs from EKS (endpoint, kubeconfig)
│   │
│   └── vpc/              # Amazon VPC networking module
│       ├── main.tf       # Resources for VPC (subnets, IGW, NAT, etc.)
│       ├── variables.tf  # Inputs required for VPC
│       ├── outputs.tf    # Outputs from VPC (VPC ID, subnet IDs)
