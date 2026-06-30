# GitHub Actions CI/CD Pipeline for AWS EC2 with CodeDeploy

This project demonstrates how to build a CI/CD pipeline that deploys a sample Java Spring Boot web application to Amazon EC2 instances using GitHub Actions and AWS CodeDeploy.

The pipeline builds the application, packages the deployment artifact, uploads it to Amazon S3, and triggers AWS CodeDeploy to deploy the application onto EC2 instances in an Auto Scaling group.

## Architecture

```text
Developer
   |
   | Pushes code to GitHub
   v
GitHub Repository
   |
   | GitHub Actions workflow
   v
Build and Package Stage
   |
   | Upload deployment artifact
   v
Amazon S3
   |
   | Trigger deployment
   v
AWS CodeDeploy
   |
   | Deploy to EC2 instances
   v
EC2 Auto Scaling Group behind an Application Load Balancer
```

## AWS Services Used

- **GitHub Actions**: Runs the CI/CD workflow.
- **AWS CodeDeploy**: Manages application deployments to EC2.
- **Amazon EC2**: Hosts the deployed application.
- **AWS Auto Scaling**: Maintains EC2 instance availability and capacity.
- **Elastic Load Balancing**: Routes HTTP traffic to the EC2 instances.
- **Amazon S3**: Stores deployment artifacts.
- **AWS CloudFormation**: Provisions the AWS infrastructure.
- **AWS IAM OIDC Identity Provider**: Allows GitHub Actions to authenticate to AWS without long-lived AWS access keys.

## Prerequisites

Before starting, you need:

- An AWS account with permissions to create EC2, IAM, S3, CodeDeploy, Auto Scaling, and CloudFormation resources.
- A GitHub account.
- Git installed locally.
- Permission to create GitHub repositories, GitHub Actions workflows, and repository secrets.
- AWS region set to `us-east-1` unless you update the configuration.

## Repository Contents

The repository contains:

```text
.
├── .github/
│   └── workflows/
│       └── deploy.yml
├── aws/
│   └── scripts/
├── cloudformation/
│   └── template.yaml
├── Spring-boot-hello-world-example/
├── appspec.yml
└── README.md
```

### Important Files

- `.github/workflows/deploy.yml`: GitHub Actions workflow definition.
- `aws/scripts/`: CodeDeploy lifecycle scripts.
- `cloudformation/template.yaml`: CloudFormation template for AWS infrastructure.
- `Spring-boot-hello-world-example/`: Sample Java Spring Boot application.
- `appspec.yml`: CodeDeploy deployment specification file.

## Deployment Flow

1. A developer pushes code to GitHub or manually starts the workflow.
2. GitHub Actions builds the Spring Boot application.
3. The workflow packages the application as a WAR artifact.
4. GitHub Actions authenticates to AWS using IAM OIDC.
5. The workflow uploads the artifact to Amazon S3.
6. GitHub Actions invokes AWS CodeDeploy.
7. CodeDeploy downloads the artifact from S3.
8. CodeDeploy runs lifecycle scripts on EC2 instances.
9. The application becomes available through the Application Load Balancer.

## Setup Instructions

### 1. Clone the AWS Sample Repository

```bash
git clone https://github.com/aws-samples/aws-codedeploy-github-actions-deployment.git
```

### 2. Create Your Own GitHub Repository

Create an empty repository in your GitHub account, then clone it:

```bash
git clone https://github.com/<username>/<repo-name>.git
```

Copy the AWS sample project into your repository:

```bash
cp -r aws-codedeploy-github-actions-deployment/. <repo-name>/
```

Move into your repository:

```bash
cd <repo-name>
```

Update the Git remote if required:

```bash
git remote remove origin
git remote add origin https://github.com/<username>/<repo-name>.git
git branch -M main
git push -u origin main
```

## Provision AWS Infrastructure

### 1. Open AWS CloudFormation

Open the AWS CloudFormation console in `us-east-1`.

### 2. Create a Stack

Use the template located at:

```text
cloudformation/template.yaml
```

Select:

```text
Template is ready -> Upload a template file
```

### 3. Configure Stack Parameters

Use these values:

```text
Stack name: CodeDeployStack
GitHubThumbprintList: 6938fd4d98bab03faadb97b34396831e3780aea1
GitHubRepoName: <your-github-repository-name>
```

Use the default VPC and subnet values unless you need a specific network topology.

### 4. Acknowledge IAM Resource Creation

CloudFormation creates IAM roles and policies. Select the IAM acknowledgement checkbox, then create the stack.

The stack takes approximately 10 minutes to complete.

## Resources Created by CloudFormation

The CloudFormation stack creates:

- Two Amazon Linux EC2 instances.
- An Auto Scaling group.
- An internet-facing Application Load Balancer.
- AWS CodeDeploy application.
- AWS CodeDeploy deployment group.
- Amazon S3 bucket for deployment artifacts.
- IAM OIDC identity provider for GitHub Actions.
- IAM instance profile for EC2.
- IAM service role for CodeDeploy.
- Security groups for EC2 and the load balancer.
- Tomcat and CodeDeploy agent installation on EC2.

## Configure the GitHub Actions Workflow

After the CloudFormation stack finishes, open the **Outputs** tab and copy:

- S3 bucket name.
- GitHub IAM role ARN.

### 1. Update `deploy.yml`

Open:

```text
.github/workflows/deploy.yml
```

Replace:

```text
##s3-bucket##
```

with the S3 bucket name from CloudFormation.

Replace:

```text
##region##
```

with your AWS region, for example:

```text
us-east-1
```

### 2. Update `after-install.sh`

Open:

```text
aws/scripts/after-install.sh
```

Replace the placeholder S3 bucket name with the S3 bucket created by CloudFormation.

This script copies the deployment artifact from S3 to the Tomcat `webapps` directory on the EC2 instances.

### 3. Commit and Push the Changes

Verify the Git remote:

```bash
git remote -v
```

Commit and push:

```bash
git add .
git commit -m "Configure GitHub Actions CodeDeploy pipeline"
git push
```

## Configure GitHub Repository Secret

The workflow uses IAM OIDC authentication. Instead of storing AWS access keys, GitHub assumes an AWS IAM role.

In GitHub, go to:

```text
Repository -> Settings -> Secrets and variables -> Actions -> New repository secret
```

Create this secret:

```text
Name: IAMROLE_GITHUB
Value: <GitHubIAMRole ARN from CloudFormation outputs>
```

## Integrate CodeDeploy with GitHub

CodeDeploy must be linked to GitHub so it can access deployment scripts from the repository.

Use the CodeDeploy application and deployment group created by CloudFormation:

```text
CodeDeploy application: CodeDeployAppNameWithASG
Deployment group: CodeDeployGroupName
```

Link your GitHub account to CodeDeploy through the AWS CodeDeploy console. Stop after completing the GitHub authorization step; you do not need to manually create a deployment.

## Run the Pipeline Manually

The workflow is configured for manual execution.

In GitHub:

```text
Repository -> Actions -> Build and Deploy -> Run workflow
```

The workflow has two main stages:

1. **Build and Package**
2. **Deploy**

### Build and Package

This stage:

- Builds the Spring Boot application.
- Creates the WAR file.
- Uploads the WAR artifact to Amazon S3.

### Deploy

This stage:

- Invokes AWS CodeDeploy.
- Starts a deployment to the EC2 Auto Scaling group.
- Runs CodeDeploy lifecycle scripts.
- Deploys the WAR file to Tomcat.

## Verify the Deployment

### 1. Check CodeDeploy

Open the AWS CodeDeploy console.

Select:

```text
Application -> Deployment group
```

The deployment status should be:

```text
Succeeded
```

### 2. Open the Application

Get the Application Load Balancer DNS name from either:

- CloudFormation stack outputs.
- EC2 console under Load Balancers.

Open the load balancer URL in a browser:

```text
http://<load-balancer-dns-name>
```

You should see the deployed Spring Boot web application.

## Enable Automatic Deployments

After validating the manual workflow, you can trigger deployments automatically on pushes to `main`.

In `.github/workflows/deploy.yml`, replace:

```yaml
workflow_dispatch: {}
```

with:

```yaml
push:
  branches:
    - main
pull_request:
```

This runs the workflow on:

- Pushes to `main`.
- Pull requests.

## Cleanup

To avoid AWS charges, delete the resources when finished.

### 1. Empty the S3 Bucket

CloudFormation cannot delete a non-empty S3 bucket. Empty the artifact bucket first.

### 2. Delete the CloudFormation Stack

Delete:

```text
CodeDeployStack
```

from the AWS CloudFormation console.

### 3. Delete the GitHub Secret

In GitHub:

```text
Repository -> Settings -> Secrets and variables -> Actions
```

Delete:

```text
IAMROLE_GITHUB
```

## Production Hardening

For production workloads, consider adding:

- Dedicated VPC, private subnets, and NAT gateways.
- Restrictive security group ingress rules.
- AWS Systems Manager Session Manager instead of SSH.
- GitHub Actions branch protection rules.
- Automated tests before deployment.
- Static analysis and dependency scanning.
- CloudWatch Logs and application metrics.
- CodeDeploy deployment alarms and automatic rollback.
- Blue/green deployments.
- S3 artifact lifecycle policies.
- Least-privilege IAM policies instead of broad managed policies.

## Summary

This project deploys a Java Spring Boot application to EC2 using a GitHub Actions pipeline integrated with AWS CodeDeploy.

The high-level flow is:

```text
GitHub Actions -> Build WAR -> Upload to S3 -> Trigger CodeDeploy -> Deploy to EC2
```

The solution uses IAM OIDC federation so GitHub Actions can authenticate to AWS without storing long-lived AWS credentials in GitHub secrets.
