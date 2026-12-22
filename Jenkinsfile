pipeline {
    agent any

    options {
        buildDiscarder(logRotator(numToKeepStr: '10'))
    }

    environment {
        JAVA_HOME  = '/usr/lib/jvm/java-17-openjdk-amd64'        // NEW
        PATH       = "${JAVA_HOME}/bin:${env.PATH}"              // NEW
        AWS_REGION = 'ap-south-1'
        ECR_REPO   = 'springboot-aws-deploy'
        IMAGE_TAG  = "${BUILD_NUMBER}"
        ACCOUNT_ID = sh(script: 'aws sts get-caller-identity --query Account --output text', returnStdout: true).trim()
        REGISTRY   = "${ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build and Test') {
            steps {
                sh 'java -version && javac -version'
                sh 'chmod +x mvnw'
                sh './mvnw clean package'
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t $REGISTRY/$ECR_REPO:$IMAGE_TAG -t $REGISTRY/$ECR_REPO:latest .'
            }
        }

        stage('Push to ECR') {
            steps {
                sh '''
                    aws ecr get-login-password --region $AWS_REGION | docker login --username AWS --password-stdin $REGISTRY
                    docker push $REGISTRY/$ECR_REPO:$IMAGE_TAG
                    docker push $REGISTRY/$ECR_REPO:latest
                '''
            }
        }
    }

    post {
        always {
            sh 'docker image prune -f'
        }
        success {
            echo "Image pushed: ${REGISTRY}/${ECR_REPO}:${IMAGE_TAG}"
        }
        failure {
            echo 'Pipeline failed. Check the stage logs above.'
        }
    }
}
