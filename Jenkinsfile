pipeline {
    agent any

    options {
        buildDiscarder(logRotator(numToKeepStr: '10'))
    }

    environment {
        JAVA_HOME   = '/usr/lib/jvm/java-17-openjdk-amd64'
        PATH        = "${JAVA_HOME}/bin:${env.PATH}"
        AWS_REGION  = 'ap-south-1'
        ECR_REPO    = 'springboot-aws-deploy'
        ECS_CLUSTER = 'springboot-cluster'        // NEW
        ECS_SERVICE = 'springboot-service'        // NEW
        TASK_FAMILY = 'springboot-task'           // NEW
        IMAGE_TAG   = "${BUILD_NUMBER}"
        ACCOUNT_ID  = sh(script: 'aws sts get-caller-identity --query Account --output text', returnStdout: true).trim()
        REGISTRY    = "${ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com"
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

        stage('Deploy to ECS') {                  // NEW STAGE
            steps {
                sh '''
                    TASK_JSON=$(aws ecs describe-task-definition --task-definition $TASK_FAMILY --region $AWS_REGION --query taskDefinition --output json)

                    NEW_TASK=$(echo "$TASK_JSON" | jq --arg IMG "$REGISTRY/$ECR_REPO:$IMAGE_TAG" \
                      '.containerDefinitions[0].image = $IMG | del(.taskDefinitionArn, .revision, .status, .requiresAttributes, .compatibilities, .registeredAt, .registeredBy)')

                    NEW_ARN=$(aws ecs register-task-definition --region $AWS_REGION --cli-input-json "$NEW_TASK" --query taskDefinition.taskDefinitionArn --output text)
                    echo "Registered: $NEW_ARN"

                    aws ecs update-service --cluster $ECS_CLUSTER --service $ECS_SERVICE --task-definition $NEW_ARN --region $AWS_REGION > /dev/null

                    echo "Waiting for ECS to finish the deployment..."
                    aws ecs wait services-stable --cluster $ECS_CLUSTER --services $ECS_SERVICE --region $AWS_REGION
                '''
            }
        }
    }

    post {
        always {
            sh 'docker image prune -f'
        }
        success {
            echo "Deployed ${REGISTRY}/${ECR_REPO}:${IMAGE_TAG} to ECS"
        }
        failure {
            echo 'Pipeline failed. Check the stage logs above.'
        }
    }
}
