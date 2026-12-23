pipeline {
    agent any

    environment {
        IMAGE_NAME = 'aws-devops-app'
        IMAGE_TAG = "${BUILD_NUMBER}"
        AWS_REGION = 'ap-southeast-2'
        AWS_ACCOUNT_ID = '527159818173'
        ECR_REGISTRY = '527159818173.dkr.ecr.ap-southeast-2.amazonaws.com'
        ECR_REPOSITORY = 'aws-devops-app'
        KUBECONFIG = '/var/lib/jenkins/.kube/config'
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/jyothishh/aws-devops-cicd-pipeline.git'
            }
        }

        stage('Validate') {
            steps {
                sh '''
                    echo "Checking application files..."
                    test -f Dockerfile
                    test -f app/index.html
                    echo "Validation successful!"
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build \
                      -t ${IMAGE_NAME}:${IMAGE_TAG} \
                      -t ${IMAGE_NAME}:latest .
                '''
            }
        }

        stage('Verify Docker Image') {
            steps {
                sh '''
                    docker images ${IMAGE_NAME}
                '''
            }
        }

        stage('Push Docker Image to ECR') {
            steps {
                echo 'Authenticating Docker with Amazon ECR...'

                sh '''
                    aws ecr get-login-password --region $AWS_REGION | \
                    docker login --username AWS --password-stdin $ECR_REGISTRY
                '''

                sh '''
                    docker tag ${IMAGE_NAME}:${IMAGE_TAG} \
                    ${ECR_REGISTRY}/${ECR_REPOSITORY}:${IMAGE_TAG}

                    docker tag ${IMAGE_NAME}:latest \
                    ${ECR_REGISTRY}/${ECR_REPOSITORY}:latest

                    docker push \
                    ${ECR_REGISTRY}/${ECR_REPOSITORY}:${IMAGE_TAG}

                    docker push \
                    ${ECR_REGISTRY}/${ECR_REPOSITORY}:latest
                '''
            }
        }

        stage('Refresh Kubernetes ECR Secret') {
            steps {
                sh '''
                    kubectl create secret docker-registry ecr-secret \
                      --docker-server="$ECR_REGISTRY" \
                      --docker-username=AWS \
                      --docker-password="$(aws ecr get-login-password --region $AWS_REGION)" \
                      --dry-run=client -o yaml | kubectl apply -f -
                '''
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                sh '''
                    kubectl set image deployment/aws-devops-app \
                      aws-devops-app=${ECR_REGISTRY}/${ECR_REPOSITORY}:${IMAGE_TAG}

                    kubectl rollout status deployment/aws-devops-app \
                      --timeout=180s
                '''
            }
        }

        stage('Verify Kubernetes Deployment') {
            steps {
                sh '''
                    echo "Checking Kubernetes deployment..."

                    kubectl get deployments
                    kubectl get pods -l app=aws-devops-app
                    kubectl get services
                '''
            }
        }
    }

    post {
        success {
            echo 'Complete CI/CD pipeline and Kubernetes deployment successful!'
        }

        failure {
            echo 'CI/CD pipeline failed. Check the console output.'
        }
    }
}
