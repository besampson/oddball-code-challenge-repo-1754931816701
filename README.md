# oddball-code-challenge-repo-1754931816701

# Coding Challenge

## Problem Description
You are tasked with creating a CI/CD pipeline that automates the deployment of a simple web application to an AWS environment using GitHub Actions. The web application consists of a front-end developed in React and a back-end built with Node.js. The application should be containerized using Docker, and the deployment should involve AWS services such as ECS for container orchestration and S3 for static asset hosting. 

Additionally, you will create an Ansible playbook to set up the necessary infrastructure, including an S3 bucket for hosting static files and an ECS cluster for running the application.

## Requirements
1. **CI/CD Pipeline**:
   - Use GitHub Actions to create a CI/CD pipeline that:
     - Builds the Docker images for both the front-end and back-end.
     - Pushes the Docker images to Amazon ECR.
     - Deploys the application to an ECS cluster.
     - Provides notifications on build success or failure.

2. **Infrastructure Automation**:
   - Use Terraform to define the infrastructure needed to support the application, including:
     - An S3 bucket for static assets.
     - An ECS cluster and related services for deploying the application.
  
3. **Configuration Management**:
   - Write an Ansible playbook that:
     - Creates the S3 bucket.
     - Sets necessary permissions for the bucket.
     - Deploys the ECS service.

4. **Documentation**:
   - Provide detailed documentation on how to set up and run your pipeline and infrastructure code.

## Technical Specifications
- Use the following technologies:
  - GitHub Actions for CI/CD
  - AWS (ECS, S3, ECR)
  - Docker for containerization
  - Terraform for infrastructure as code
  - Ansible for configuration management

- Ensure that:
  - The web application is built and deployed successfully.
  - The infrastructure is created without manual intervention.
  - The pipeline logs and notifications are informative.

## Evaluation Criteria
- **Functionality**: The CI/CD pipeline successfully builds and deploys the application.
- **Code Quality**: The code is clean, well-organized, and follows best practices.
- **Infrastructure Code**: Terraform and Ansible scripts are efficient and correctly implemented.
- **Documentation**: Clear and comprehensive documentation is provided.
- **Error Handling**: The pipeline and scripts handle errors gracefully.

## Submission Instructions
1. Fork the provided GitHub repository (link to be provided).
2. Implement your solution in the repository.
3. Ensure that the README.md file contains your documentation.
4. Create a pull request with your changes.
5. In the pull request description, explain your approach and any assumptions made.

## Starter Code Files
You can start with the following files. Each of these files contains intentional bugs that you will need to identify and fix.

1. **.github/workflows/ci-cd.yml**
   ```yaml
   name: CI/CD Pipeline

   on:
     push:
       branches:
         - main

   jobs:
     build:
       runs-on: ubuntu-latest
       steps:
         - name: Checkout code
           uses: actions/checkout@v2
         
         - name: Build Docker images
           run: |
             docker build -t my-app-frontend ./frontend
             docker build -t my-app-backend ./backend
         
         - name: Push Docker images
           run: |
             aws ecr get-login-password --region us-west-2 | docker login --username AWS --password-stdin <AWS_ACCOUNT_ID>.dkr.ecr.us-west-2.amazonaws.com
             docker push <AWS_ACCOUNT_ID>.dkr.ecr.us-west-2.amazonaws.com/my-app-frontend
             docker push <AWS_ACCOUNT_ID>.dkr.ecr.us-west-2.amazonaws.com/my-app-backend

     deploy:
       runs-on: ubuntu-latest
       steps:
         - name: Deploy to ECS
           run: |
             ecs deploy --task-definition my-app --cluster my-cluster
   ```

2. **infrastructure/main.tf**
   ```hcl
   provider "aws" {
     region = "us-west-2"
   }

   resource "aws_s3_bucket" "my_bucket" {
     bucket = "my-app-static-assets"
     acl    = "public-read"
   }

   resource "aws_ecs_cluster" "my_cluster" {
     name = "my-cluster"
   }

   resource "aws_ecs_service" "my_service" {
     name            = "my-app-service"
     cluster         = aws_ecs_cluster.my_cluster.id
     task_definition = aws_ecs_task_definition.my_task.id
     desired_count   = 1
   }
   ```

3. **ansible/playbook.yml**
   ```yaml
   - hosts: localhost
     tasks:
       - name: Create S3 bucket
         aws_s3:
           bucket: "my-app-static-assets"
           state: present
           acl: "public-read"

       - name: Deploy ECS Service
         ecs_service:
           cluster: "my-cluster"
           service: "my-app-service"
           desired_count: 1
   ```

Make sure to test your pipeline, infrastructure, and playbooks thoroughly before submitting! Good luck!