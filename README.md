# Automated CI/CD Pipeline for a Spring Boot App on AWS ECS Fargate

A `git push` to GitHub automatically builds, tests, containerizes and deploys a Spring Boot application to AWS ECS Fargate using Jenkins, with logs collected in CloudWatch. No manual steps between commit and live app.

## Why this project
Without automation, a developer builds the code, creates the Docker image, uploads it and deploys it by hand. That is slow, error-prone and different for every person. This pipeline does it the same way every time.

## Architecture

```
Developer ──push──▶ GitHub ──webhook──▶ Jenkins (EC2)
                                           │
                     1. Maven build + test │
                     2. Docker image build │
                     3. Push image         ▼
                                      Amazon ECR (private registry)
                                           │
                     4. New task definition revision + service update
                                           ▼
                                  ECS Fargate (serverless containers)
                                           │
                                           ├──▶ Users (http://<task-ip>:8000)
                                           └──▶ CloudWatch Logs
```

## Tech stack
| Area | Tools |
|---|---|
| Application | Java 17, Spring Boot 3, Maven (wrapper) |
| Containers | Docker |
| CI/CD | Jenkins (declarative pipeline), GitHub webhook |
| AWS | EC2, ECR, ECS Fargate, IAM, CloudWatch Logs, VPC security groups |

## Setup

### 1. EC2 workstation and local test
An Ubuntu EC2 server with Git, Java 17, Maven and Docker was used to build the application and test the container on port 8000 before automating anything.

![EC2 instance running](screenshots/01-ec2-instance-running.png)

SSH is limited to the EC2 Instance Connect prefix list, and port 8080 is used for Jenkins.

![EC2 security group](screenshots/02-security-group-rules.png)

The app was built with Maven, packaged with Docker and tested on the server.

![Local Docker test](screenshots/03-local-docker-test.png)

### 2. GitHub repository
The repository holds the source code, the `Dockerfile` and the `Jenkinsfile`.

![GitHub repository](screenshots/04-github-repo.png)

### 3. Amazon ECR
A private ECR repository stores the images. Every pipeline run pushes an image tagged with the Jenkins build number and `latest`, so each image is traceable to a build and easy to roll back.

![ECR images](screenshots/05-ecr-images.png)

### 4. IAM roles (no stored access keys)
| Identity | Used by | Permissions |
|---|---|---|
| `jenkins-ec2-role` (instance role) | Jenkins on EC2 | Push to ECR, register task definitions, update the ECS service, pass only the task execution role |
| `ecsTaskExecutionRole` | ECS Fargate | Pull the image from ECR and write logs to CloudWatch |

Jenkins uses temporary credentials from the instance role, so no access keys are stored anywhere.

![Jenkins IAM role](screenshots/06-iam-jenkins-role.png)

### 5. Jenkins
Jenkins runs as a service on the EC2 instance. It uses JDK 17 for the Maven build and the `docker` group for image builds.

![Jenkins dashboard](screenshots/07-jenkins-dashboard.png)

### 6. ECS Fargate
The task definition describes the container: image, 0.5 vCPU, 1 GB memory, port 8000 and CloudWatch log settings.

![ECS task definition](screenshots/08-ecs-task-definition.png)

The ECS service keeps one task running and replaces it if it fails.

![ECS service running](screenshots/09-ecs-service-running.png)

The service has its own security group that allows the application port 8000.

![ECS security group](screenshots/02b-ecs-security-group.png)

### 7. GitHub webhook
A webhook calls Jenkins on every push, so builds start without any manual action.

- Payload URL: `http://<jenkins-ip>:8080/github-webhook/`
- Content type: `application/json`
- Event: push only

![GitHub webhook](screenshots/10-github-webhook-green-tick.png)

## Pipeline stages (`Jenkinsfile`)
| Stage | What it does | Why |
|---|---|---|
| Checkout | Pulls the code from GitHub | One source of truth |
| Build and Test | `./mvnw clean package` with JDK 17 | A failing build stops the pipeline, so broken code is never deployed |
| Docker Build | Builds the image, tagged with the build number and `latest` | Traceable versions and easy rollback |
| Push to ECR | Logs in with a temporary token and pushes both tags | Private image storage |
| Deploy to ECS | Registers a new task definition revision with the new image tag, updates the service and waits until it is stable | Rolling update with a record of every version |

All five stages passed:

![Jenkins stage view](screenshots/11-jenkins-stage-view.png)

The build was started automatically by the GitHub push:

![Started by GitHub push](screenshots/12-jenkins-started-by-github-push.png)

## Deployment and result
Each deploy creates a new task definition revision. ECS starts the new task, waits until it is healthy, then stops the old one.

![ECS deployment completed](screenshots/13-ecs-deployments-completed.png)

After pushing a code change, the live application showed the new message with no manual deployment step.

![Live application](screenshots/14-live-app-v3.png)

Container output is collected in CloudWatch through the `awslogs` driver. This is the main debugging tool for Fargate, since there is no server to log in to.

![CloudWatch logs](screenshots/15-cloudwatch-logs.png)

## Problems I solved
| Problem | Cause | Fix |
|---|---|---|
| EC2 Instance Connect failed | SSH was limited to my IP, but the browser connection comes from AWS addresses | Added the EC2 Instance Connect prefix list to the security group |
| Browser timeout on the app | My public IP had changed, and the security group still allowed the old one | Updated the rule to My IP |
| Jenkins repository was "not signed" | Jenkins rotated its package signing key | Installed the current signing key |
| Build failed: `release version 17 not supported` | Jenkins used a Java runtime without a compiler | Pointed `JAVA_HOME` at JDK 17 in the Jenkinsfile |
| Deploy failed: `ServiceNotFoundException` | The pipeline ran before the ECS service existed | Created the service, then re-ran. The earlier stages had already succeeded. |
| Push did not start a build | `git push` failed after extra lines were pasted into the credential prompt | Pushed again with the correct username and token |

## What I would improve next
- Add unit tests, since the test stage currently finds none to run
- Put an Application Load Balancer and HTTPS in front of the service, for a stable URL
- Restrict the Jenkins port to GitHub's webhook IP ranges and give Jenkins a fixed address
- Run the container as a non-root user
- Use an IAM admin user instead of the root account for daily work
- Define the infrastructure as code with Terraform
- Add failure notifications (email or Slack)

## Cost and cleanup
Stop the EC2 instance when not in use, set the ECS service's desired count to 0, and keep the Jenkins port restricted to my IP outside of testing.

## Summary
I automated build, test, containerization and deployment of a Spring Boot app to AWS ECS Fargate using Jenkins, so a code push goes live without manual work.
