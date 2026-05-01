# project-4
## 🚀 Automated Docker Image Deployment to Amazon ECR with Jenkins & Lambda
### 📌 Project Overview

This project demonstrates a complete CI/CD pipeline that automates the process of building, tagging, and pushing Docker images to AWS Elastic Container Registry (ECR) using Jenkins. After a successful deployment, an AWS Lambda function is triggered to perform post-deployment tasks such as logging and notifications.

![](./Images/Screenshot%202026-05-01%20153733.png)

### 🎯 Objective

To design and implement an automated CI/CD workflow that:

Builds Docker images from application source code
Pushes images to AWS ECR
Triggers AWS Lambda for post-deployment automation

### 🏗️ Architecture
Developer pushes code to GitHub
Jenkins pipeline is triggered
Jenkins builds Docker image
Image is tagged and pushed to ECR
AWS Lambda is triggered via EventBridge / webhook
Lambda performs post-deployment tasks

### 🛠️ Tech Stack
Cloud: AWS (ECR, Lambda, EventBridge, IAM, SNS, DynamoDB, S3)
CI/CD: Jenkins
Containerization: Docker
Infrastructure (optional): Terraform / AWS CLI
Languages: Python / Node.js

### 📁 Project Structure
├── app/ 
                   
├── Dockerfile 
             
├── Jenkinsfile 
            
├── lambda/  
               
├── terraform/ (optional) 
                   
└── README.md

### ⚙️ Setup & Installation

#### 1️⃣ Docker Setup

``` bash
# Build Docker image
docker build -t sample-app .

# Run container locally
docker run -p 3000:3000 sample-app
```

#### 2️⃣ Amazon ECR Setup

``` bash
# Create repository
aws ecr create-repository --repository-name sample-repo

# Authenticate Docker to ECR
aws ecr get-login-password --region <region> \
| docker login --username AWS --password-stdin <account-id>.dkr.ecr.<region>.amazonaws.com

# Tag image
docker tag sample-app:latest <account-id>.dkr.ecr.<region>.amazonaws.com/sample-repo:latest

# Push image
docker push <account-id>.dkr.ecr.<region>.amazonaws.com/sample-repo:latest
```
#### 3️⃣ Jenkins Pipeline

Jenkins pipeline performs:

Pull code from GitHub

Build Docker image

Tag with commit hash

Push to ECR
![](./Images/Screenshot%202026-05-01%20153811.png)

``` groovy
pipeline {
    agent any

    environment {
        AWS_REGION = 'ap-south-1'
        ECR_REPO = '<account-id>.dkr.ecr.ap-south-1.amazonaws.com/sample-repo'
    }

    stages {
        stage('Clone Repo') {
            steps {
                git 'https://github.com/your-username/your-repo.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t sample-app .'
            }
        }

        stage('Tag Image') {
            steps {
                sh 'docker tag sample-app:latest $ECR_REPO:latest'
            }
        }

        stage('Push to ECR') {
            steps {
                sh '''
                aws ecr get-login-password --region $AWS_REGION | \
                docker login --username AWS --password-stdin $ECR_REPO
                docker push $ECR_REPO:latest
                '''
            }
        }
    }

    post {
        success {
            echo 'Deployment Successful'
        }
    }
}
```
![](./Images/Screenshot%202026-05-01%20153834.png)

### ⚡ Lambda Function Integration

**Trigger Methods**

- Amazon EventBridge (recommended)

- Jenkins Webhook (post-build trigger)

``` python
import json
import boto3
from datetime import datetime

def lambda_handler(event, context):
    print("Image pushed to ECR")

    # Example: Log to DynamoDB
    dynamodb = boto3.resource('dynamodb')
    table = dynamodb.Table('deployment-logs')

    table.put_item(
        Item={
            'id': str(datetime.now()),
            'message': 'New Docker image pushed',
            'timestamp': str(datetime.now())
        }
    )

    return {
        'statusCode': 200,
        'body': json.dumps('Lambda executed successfully')
    }
```
![](./Images/Screenshot%202026-05-01%20153944.png)
![](./Images/Screenshot%202026-05-01%20154034.png)
### 🔐 Security Best Practices

- Use Jenkins Credentials Manager for AWS keys
- Avoid hardcoding secrets
- Use IAM roles with least privilege
- Enable ECR image scanning

### 🚧 Future Enhancements

- Integrate Kubernetes (EKS) deployment
- Add Blue-Green deployment strategy
- Implement monitoring with CloudWatch
- Add Slack/Email notifications

### 📸 Output / Results
- Docker image successfully pushed to ECR
- Jenkins pipeline executed automatically
- Lambda triggered post-deployment
- Logs stored in DynamoDB / notifications sent

### 🙌 Conclusion

This project showcases how modern DevOps practices can automate container deployment and integrate serverless workflows, improving efficiency, scalability, and reliability.
