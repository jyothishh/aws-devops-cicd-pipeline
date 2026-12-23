# End-to-End DevOps CI/CD Pipeline on AWS

## Project Overview

This project demonstrates an end-to-end DevOps CI/CD pipeline built using AWS, Jenkins, Docker, Kubernetes, Terraform, and GitHub.

The pipeline automates the application delivery process, from source code changes in GitHub to Docker image creation, storage in Amazon Elastic Container Registry (ECR), and deployment to a Kubernetes cluster running on AWS EC2.

The primary objective is to demonstrate practical experience with CI/CD automation, containerization, cloud infrastructure, and Kubernetes deployment.

## Architecture

```text
              Developer
                  |
                  | Push Code
                  v
              GitHub
                  |
                  | Webhook Trigger
                  v
             Jenkins on EC2
                  |
           +------+------+
           |             |
           v             v
      Git Checkout   Validate Code
                         |
                         v
                  Build Docker Image
                         |
                         v
                  Amazon ECR
                         |
                         v
                Refresh ECR Secret
                         |
                         v
                Kubernetes (K3s)
                         |
                         v
                 Application Pod
                         |
                         v
                  NodePort Service
                         |
                         v
                  Web Application
```

## Technologies Used

| Technology | Purpose |
|---|---|
| AWS EC2 | Hosts Jenkins and Kubernetes |
| AWS IAM | Provides role-based AWS permissions |
| Amazon ECR | Stores Docker images |
| Jenkins | Automates CI/CD pipeline |
| Git & GitHub | Source code management and webhook integration |
| Docker | Application containerization |
| Kubernetes (K3s) | Container orchestration |
| Terraform | Infrastructure as Code |
| Linux (Ubuntu) | Server operating system |
| AWS CloudWatch | EC2 monitoring and metrics |

## Project Implementation

### 1. Application Development

- Created a simple Nginx-based web application.
- Developed a custom HTML application page.
- Organized application source code in GitHub.
- Created a Dockerfile to containerize the application.

### 2. Docker Containerization

- Built a Docker image using the Nginx base image.
- Copied application files into the container.
- Exposed port 80 for HTTP traffic.
- Verified the application by running the Docker container.

### 3. Jenkins Configuration

- Installed and configured Jenkins on AWS EC2.
- Configured Jenkins to retrieve source code from GitHub.
- Created a Jenkins Pipeline job.
- Integrated GitHub webhook to trigger pipeline execution following code pushes.
- Configured Jenkins to execute pipeline stages automatically.

### 4. Amazon ECR Integration

- Created a private Amazon ECR repository named `aws-devops-app`.
- Configured an EC2 IAM role for ECR authentication and image operations.
- Integrated Docker image tagging and pushing into Jenkins.
- Pushed images using both Jenkins build-number tags and the `latest` tag.
- Avoided hardcoded AWS access keys by using the EC2 IAM role.

### 5. Kubernetes Deployment

- Installed K3s Kubernetes on the AWS EC2 instance.
- Configured Kubernetes access for Jenkins.
- Created a Kubernetes Deployment with one application replica.
- Created a NodePort Service to expose the application.
- Configured an image pull secret for private Amazon ECR access.
- Automated Kubernetes image updates through Jenkins.
- Added rollout and deployment verification stages.

### 6. Terraform Infrastructure as Code

- Installed Terraform on the EC2 instance.
- Configured the AWS provider for the Sydney region (`ap-southeast-2`).
- Imported the existing Amazon ECR repository into Terraform state.
- Validated Terraform configuration.
- Executed Terraform plan and apply.
- Verified that Terraform reported no infrastructure changes after importing the repository.

**Note:** Terraform currently manages the existing ECR repository. The EC2 instance was pre-provisioned and is not managed by Terraform in this project.

### 7. Monitoring

- Used AWS CloudWatch to inspect EC2 monitoring metrics.
- Reviewed instance-level health and performance information.
- Verified Kubernetes pod and deployment status using `kubectl`.

The CloudWatch Agent was not installed; monitoring uses available EC2 basic metrics.

## Project Screenshots

The following screenshots provide evidence of the project's implementation and successful deployment.

<details>
<summary><b>1. Application and Docker</b></summary>

![Application Source Code](screenshots/application-source-code.png.png)

![Dockerfile](screenshots/dockerfile.png.png)

![Docker Image Build](screenshots/docker-image-build.png.png)

![Running Container](screenshots/running-container.png.png)

![Application in Browser](screenshots/application-browser.png.png)

</details>

<details>
<summary><b>2. Git and GitHub Integration</b></summary>

![Git Initialization](screenshots/git-initialization.png.png)

![Git Configuration](screenshots/git-configuration.png.png)

![Git Initial Commit](screenshots/git-initial-commit.png.png)

![Git Diff](screenshots/git-diff.png.png)

![GitHub Repository](screenshots/github-repository-access.png.png)

![GitHub Remote Connection](screenshots/github-remote-connection.png.png)

![GitHub Project Files](screenshots/github-project-files.png.png)

![GitHub Version Update](screenshots/github-version-update.png.png)

![GitHub Webhook Configuration](screenshots/github-webhook-configuration.png.png)

</details>

<details>
<summary><b>3. Jenkins CI/CD Pipeline</b></summary>

![Jenkins Plugins](screenshots/jenkins-installed-plugins.png.png)

![Jenkins SCM Configuration](screenshots/jenkins-github-scm-configuration.png.png)

![Jenkins Pipeline Execution](screenshots/jenkins-pipeline-execution.png.png)

![Jenkins Pipeline Success](screenshots/jenkins-pipeline-success.png.png)

![Jenkins Pipeline Execution Success](screenshots/jenkins-pipeline-execution-success.png.png)

</details>

<details>
<summary><b>4. Amazon ECR Integration</b></summary>

![ECR Repository](screenshots/aws-ecr-repository.png.png)

![Docker ECR Authentication](screenshots/docker-ecr-authentication.png.png)

![Jenkins Automated ECR Push](screenshots/jenkins-automated-ecr-push.png.png)

</details>

<details>
<summary><b>5. Kubernetes Deployment</b></summary>

![K3s Cluster Ready](screenshots/-k3s-cluster-ready.png.png)

![CI/CD Live Application](screenshots/cicd-live-application.png.png)

</details>

<details>
<summary><b>6. Terraform Infrastructure as Code</b></summary>

![Terraform Configuration on GitHub](screenshots/terraform-configuration-pushed-github.png.png)

</details>

## Jenkins Pipeline Stages

The Jenkinsfile automates the following stages:

1. **Checkout** – Retrieves application source code from GitHub.
2. **Validate** – Performs basic project validation.
3. **Build Docker Image** – Builds the application image.
4. **Verify Docker Image** – Checks the generated image.
5. **Push to Amazon ECR** – Authenticates with ECR and pushes versioned and latest image tags.
6. **Refresh Kubernetes ECR Secret** – Updates Kubernetes registry authentication.
7. **Deploy to Kubernetes** – Updates the Kubernetes Deployment with the newly built image.
8. **Verify Kubernetes Deployment** – Checks deployment, pod, and service status.

The pipeline also includes post-build success and failure handling.

## Project Structure

```text
aws-devops-cicd-pipeline/
│
├── app/
│   └── index.html
│
├── terraform/
│   ├── main.tf
│   ├── .terraform.lock.hcl
│   └── .gitignore
│
├── screenshots/
│
├── Dockerfile
├── .dockerignore
├── Jenkinsfile
└── README.md
```

## Deployment Verification

The following checks were performed successfully:

- Jenkins pipeline completed successfully.
- Docker image was built and pushed to Amazon ECR.
- Kubernetes Deployment successfully rolled out.
- Application pod reached the Running state.
- Kubernetes Service exposed the application through NodePort.
- Application was accessible through a web browser.
- Terraform successfully imported the existing ECR repository.
- Terraform plan reported no pending infrastructure changes.

## Application Access

The application is exposed through Kubernetes NodePort `30080`.

```text
http://16.179.131.252:30080
```

Jenkins is accessible through port `8081`:

```text
http://16.179.131.252:8081
```

## Key Learning Outcomes

Through this project, I gained hands-on experience with:

- Building automated CI/CD pipelines using Jenkins.
- Integrating GitHub webhooks with Jenkins.
- Building and managing Docker images.
- Pushing container images to Amazon ECR.
- Configuring AWS IAM roles and permissions.
- Deploying applications using Kubernetes.
- Managing Kubernetes Deployments, Pods, and Services.
- Automating application deployments through Jenkins.
- Using Terraform for AWS infrastructure management.
- Monitoring AWS EC2 resources using CloudWatch.
- Troubleshooting Linux, Docker, Jenkins, AWS, and Kubernetes environments.

## Project Limitations

- Kubernetes runs as a single-node K3s cluster on EC2.
- The application uses one replica.
- Jenkins and Kubernetes share the same EC2 instance.
- Terraform currently manages the ECR repository, not the EC2 infrastructure.
- Jenkins is configured for a learning and portfolio environment, not production use.

## Author

**Jyothish J Kumar**

GitHub: https://github.com/jyothishh
