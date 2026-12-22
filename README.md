# End-to-End DevOps CI/CD Pipeline on AWS

## Project Overview

This project demonstrates an automated CI/CD pipeline using AWS, Jenkins, Docker, Kubernetes, Terraform and GitHub.

The objective is to automate application building, containerization, image management and deployment.

## Technologies Used

- AWS
- Jenkins
- Git and GitHub
- Docker
- Kubernetes
- Terraform
- Linux
- Amazon ECR
- AWS CloudWatch

## Project Architecture

The application source code is maintained in GitHub. Jenkins will automate the build and deployment process using Docker and Kubernetes.

## Current Implementation

- Created a simple Nginx-based web application.
- Created a custom Dockerfile.
- Built a Docker image.
- Ran the application inside a Docker container.
- Verified application accessibility through a web browser.

## Project Structure

```text
aws-devops-cicd-pipeline/
│
├── app/
│   └── index.html
│
├── Dockerfile
├── .dockerignore
├── README.md
└── screenshots/
```

## Application Access

Local testing URL:

http://3.25.164.14:8080

## Upcoming Implementation

1. GitHub integration.
2. Jenkins installation and configuration.
3. Automated CI pipeline.
4. Docker image creation.
5. Amazon ECR integration.
6. Kubernetes deployment.
7. Terraform infrastructure automation.
8. CloudWatch monitoring.

## Author

Jyothish J Kumar
