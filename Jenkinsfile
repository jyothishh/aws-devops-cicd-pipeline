pipeline {
    agent any

    environment {
        IMAGE_NAME = 'aws-devops-app'
        IMAGE_TAG = 'latest'
	AWS_REGION = 'ap-southeast-2'
	AWS_ACCOUNT_ID = '527159818173'
	ECR_REGISTRY = '527159818173.dkr.ecr.ap-southeast-2.amazonaws.com'
	ECR_REPOSITORY = 'aws-devops-app'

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
                    docker build -t ${IMAGE_NAME}:${IMAGE_TAG} .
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

        echo 'Tagging Docker image for ECR...'

        sh '''
            docker tag ${IMAGE_NAME}:${IMAGE_TAG} \
            ${ECR_REGISTRY}/${ECR_REPOSITORY}:${IMAGE_TAG}
        '''

        echo 'Pushing Docker image to Amazon ECR...'

        sh '''
            docker push \
            ${ECR_REGISTRY}/${ECR_REPOSITORY}:${IMAGE_TAG}
        '''
    }
}
    }

    post {
        success {
            echo 'CI Pipeline completed successfully!'
        }

        failure {
            echo 'CI Pipeline failed!'
        }
    }
}
