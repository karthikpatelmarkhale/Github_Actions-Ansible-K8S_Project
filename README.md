# Github_Actions-Ansible-K8S_Project

## Project Overview

This project demonstrates how to automate the build and deployment of a Java application to an AWS EKS cluster using GitHub Actions and Ansible.

The pipeline builds the application using Maven, performs code analysis with SonarQube, creates a Docker image, and pushes it to Docker Hub. It then updates the Kubernetes deployment manifest in GitHub and uses Ansible to deploy the latest image to the EKS cluster.

The main goal of this project is to reduce manual deployment work and make the application deployment process consistent and repeatable.

## Tools and Technologies

- **Cloud:** AWS (EC2, EKS, IAM)
- **CI/CD:** GitHub Actions
- **Build Tool:** Maven
- **Code Quality:** SonarQube
- **Containerization:** Docker
- **Container Registry:** Docker Hub
- **Container Orchestration:** Kubernetes (EKS)
- **Configuration Management:** Ansible
- **Scripting:** Shell Script, YAML
- **Version Control:** Git and GitHub

## Project Architecture

```text
Developer
    |
    v
GitHub Repository
    |
    v
GitHub Actions
    |
    v
Checkout Source Code
    |
    v
Maven Build
    |
    v
SonarQube Code Analysis
    |
    v
Docker Image Build
    |
    v
Trivy Image Scan (Optional)
    |
    v
Push Image to Docker Hub
    |
    v
Update Kubernetes Manifest
    |
    v
Commit and Push Changes to GitHub
    |
    v
Ansible Playbook
    |
    v
AWS EKS Cluster
    |
    v
Application Deployment
```

## Repository Structure

```text
.
├── Application/
│   ├── pom.xml
│   └── src/
│
├── Ansible/
│   ├── Ansible_K8s_deploy_playbook.yaml
│   ├── K8s_deployment.yaml
│   └── Deploy_docker.yaml
│
└── .github/
    └── workflows/
        └── cicd.yaml
```

## Prerequisites

Before running the pipeline, make sure you have:

1. An AWS EKS cluster with worker nodes.
2. An IAM user with the required EKS access permissions.
3. A GitHub repository containing the application source code.
4. A Docker Hub account.
5. A SonarQube server.
6. Kubernetes deployment manifests.
7. Ansible and kubectl configured in the GitHub Actions runner.

## GitHub Secrets Configuration

Add the following secrets under:

**GitHub Repository → Settings → Secrets and variables → Actions**

| Secret Name | Description |
|---|---|
| `AWS_ACCESS_KEY_ID` | AWS access key |
| `AWS_SECRET_ACCESS_KEY` | AWS secret access key |
| `DOCKER_USERNAME` | Docker Hub username |
| `DOCKER_PASSWORD` | Docker Hub password or access token |
| `SONAR_HOST_URL` | SonarQube server URL |
| `SONAR_TOKEN` | SonarQube authentication token |

GitHub Actions provides `GITHUB_TOKEN` automatically. The workflow uses the required repository permissions to push manifest changes.

## Pipeline Implementation

### 1. Source Code Checkout

GitHub Actions checks out the source code from the repository whenever changes are pushed to the main branch.

### 2. Build Application Using Maven

Maven is used to compile the Java application and generate the JAR file.

```bash
cd Application
mvn clean package -DskipTests
```

### 3. SonarQube Code Analysis

SonarQube scans the application source code to identify code quality issues and potential bugs.

The SonarQube server URL and authentication token are configured through GitHub Secrets.

### 4. Build Docker Image

After the Maven build, Docker creates an image containing the application.

```bash
docker build -t karthikpatelmarkhale/k8s_ansible:<BUILD_NUMBER> .
```

### 5. Docker Image Scanning

Trivy can be used to scan the Docker image for vulnerabilities before pushing it to Docker Hub.

### 6. Push Image to Docker Hub

GitHub Actions authenticates with Docker Hub and pushes the newly created image.

```bash
docker push karthikpatelmarkhale/k8s_ansible:<BUILD_NUMBER>
```

### 7. Update Kubernetes Deployment Manifest

The pipeline updates the Docker image tag in the Kubernetes deployment YAML file using the GitHub Actions run number.

It then commits and pushes the updated manifest to the GitHub repository.

This ensures that the deployment manifest always references the latest image version.

### 8. Configure AWS and Kubernetes Access

The workflow configures AWS credentials and connects to the EKS cluster.

```bash
aws eks update-kubeconfig --region us-east-1 --name mkp
```

Verify cluster connectivity:

```bash
kubectl get nodes
```

### 9. Deploy Application Using Ansible

Ansible executes the Kubernetes deployment manifest using kubectl.

```bash
ansible-playbook Ansible/Ansible_k8s_deploy_playbook.yaml
```

The playbook applies the updated deployment configuration to the EKS cluster.

### 10. Verify Deployment

Check whether the application deployment and pods are running successfully.

```bash
kubectl get deployments
kubectl get pods
kubectl get services
```

## Troubleshooting

**1. No inventory was parsed**

This warning is expected when Ansible runs against localhost without a separate inventory file. Use:

```yaml
hosts: localhost
connection: local
```

**2. Kubernetes connection refused**

Check AWS credentials and verify that kubeconfig is configured correctly.

```bash
aws sts get-caller-identity
kubectl config current-context
kubectl get nodes
```

**3. Manifest file not found**

Check the actual filename and capitalization. Linux is case-sensitive.

Use the following path in the Ansible playbook:

```yaml
command: kubectl apply -f "{{ playbook_dir }}/K8s_deployment.yaml"
```

**4. GitHub push rejected**

Make sure the workflow has write permission:

```yaml
permissions:
  contents: write
```

Also use full Git history and pull the latest changes before pushing.

**5. Docker Hub authentication failed**

Verify the `DOCKER_USERNAME` and `DOCKER_PASSWORD` secrets.

## Project Outcome

By completing this project, I implemented an automated CI/CD pipeline that:

- Builds a Java application using Maven.
- Performs source code analysis using SonarQube.
- Builds and pushes Docker images to Docker Hub.
- Supports Docker image vulnerability scanning using Trivy.
- Automatically updates Kubernetes deployment manifests.
- Uses Ansible to apply Kubernetes configurations.
- Deploys the application to AWS EKS.
- Reduces manual steps involved in application deployment.
