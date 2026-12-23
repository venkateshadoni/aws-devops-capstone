
pipeline {
    agent any

    tools {
        jdk 'Java21'
        maven 'Maven'
    }

    environment {
        AWS_REGION = 'ap-south-1'
        ECR_REPOSITORY = 'aws-devops-capstone'
        IMAGE_NAME = 'aws-devops-capstone'
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Source code checkout completed'
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean compile'
            }
        }

        stage('Unit Tests') {
            steps {
                sh 'mvn test'
            }
        }

        stage('Package') {
            steps {
                sh 'mvn package -DskipTests'
            }
        }

        stage('Docker Build') {
            steps {
                sh '''
                    docker build \
                    -t ${IMAGE_NAME}:${BUILD_NUMBER} .
                '''
            }
        }

        stage('AWS ECR Authentication') {
            steps {
                script {
                    def accountId = sh(
                        script: 'aws sts get-caller-identity --query Account --output text',
                        returnStdout: true
                    ).trim()

                    env.ECR_URI = "${accountId}.dkr.ecr.${AWS_REGION}.amazonaws.com"

                    sh '''
                        aws ecr get-login-password \
                        --region ${AWS_REGION} | \
                        docker login \
                        --username AWS \
                        --password-stdin ${ECR_URI}
                    '''
                }
            }
        }

        stage('Docker Image Tagging') {
            steps {
                sh '''
                    docker tag \
                    ${IMAGE_NAME}:${BUILD_NUMBER} \
                    ${ECR_URI}/${ECR_REPOSITORY}:${BUILD_NUMBER}

                    docker tag \
                    ${IMAGE_NAME}:${BUILD_NUMBER} \
                    ${ECR_URI}/${ECR_REPOSITORY}:latest
                '''
            }
        }

        stage('Push Image to ECR') {
            steps {
                sh '''
                    docker push \
                    ${ECR_URI}/${ECR_REPOSITORY}:${BUILD_NUMBER}

                    docker push \
                    ${ECR_URI}/${ECR_REPOSITORY}:latest
                '''
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Docker image published to Amazon ECR!'
        }

        failure {
            echo 'FAILED: Check Jenkins console output.'
        }

        always {
            echo 'AWS DevOps Capstone pipeline execution completed.'
        }
    }
}
