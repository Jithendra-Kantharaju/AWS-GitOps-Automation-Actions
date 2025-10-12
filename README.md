
# GitOps CI/CD Pipeline for a Application on EKS

This repository contains the source code and CI/CD workflow for building, testing, and deploying a containerized application to an Amazon EKS cluster. It is the application half of a two-repository GitOps project.

**Infrastructure Repository:** [AWS-GitOpsAutomation-IaC

## 📐 Project Architecture
This project uses a dual-repository approach to separate application from infrastructure concerns, both automated via GitHub Actions.
<div align="center">
  <img width="1290" height="672" alt="Gitops" src="https://github.com/user-attachments/assets/36c703c5-8077-4cd2-b105-11a08c781e95" />
</div>

## 🚀 Application Workflow (`main.yml`)
The GitHub Actions workflow automates the full lifecycle of the application.

### 1. Testing Job
- Maven Test
- Checkstyle
- SonarQube Scan

### 2. BUILD_AND_PUBLISH Job
- Build Docker Image
- Push to Amazon ECR

### 3. DeployToEKS Job
- Configure AWS & Kubectl
- Create ECR Pull Secret
- Deploy with Helm

## 🛠️ Tools Used
- GitHub Actions
- Maven
- Checkstyle & SonarQube
- Docker
- Amazon ECR
- Helm
- Amazon EKS

## 🚀 Getting Started
1. Ensure infrastructure from IaC repo is deployed.
2. Fork this repository.
3. Configure GitHub Secrets:
   - `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`
   - `REGISTRY`
   - `SONAR_URL`, `SONAR_TOKEN`
4. Trigger workflow via `Actions` tab using `workflow_dispatch`.
