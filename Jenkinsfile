pipeline {
    agent any

    environment {
        IMAGE_NAME = 'aws-devops-app'
        IMAGE_TAG = 'latest'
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
