<h1 align="center">Magdi Ali</h1>

<p align="center"><strong>DevOps Engineer</strong> · Toronto, Canada</p>

<p align="center">I automate AWS deployments and troubleshoot the path from the build pipeline to the application.</p>

<h2 align="center">Tech stack</h2>

<p align="center">
  <img src="https://img.shields.io/badge/AWS-FF9900?style=for-the-badge&amp;logo=amazonecs&amp;logoColor=white" alt="AWS">
  <img src="https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&amp;logo=terraform&amp;logoColor=white" alt="Terraform">
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&amp;logo=docker&amp;logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&amp;logo=githubactions&amp;logoColor=white" alt="GitHub Actions">
  <img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&amp;logo=linux&amp;logoColor=black" alt="Linux">
  <img src="https://img.shields.io/badge/NGINX-009639?style=for-the-badge&amp;logo=nginx&amp;logoColor=white" alt="NGINX">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/ECS%20Fargate-FF9900?style=for-the-badge&amp;logo=amazonecs&amp;logoColor=white" alt="ECS Fargate">
  <img src="https://img.shields.io/badge/CloudWatch-D13212?style=for-the-badge&amp;logo=amazoncloudwatch&amp;logoColor=white" alt="CloudWatch">
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&amp;logo=git&amp;logoColor=white" alt="Git">
  <img src="https://img.shields.io/badge/Trivy-1904DA?style=for-the-badge&amp;logo=trivy&amp;logoColor=white" alt="Trivy">
</p>

<p align="center"><strong>Also used on AWS:</strong> ECR, VPC, Application Load Balancer, Route 53, ACM, and S3</p>

<p align="center"><strong>Currently practicing:</strong> Kubernetes workloads and services with Kind</p>

## Featured project · IT-Tools on AWS ECS

I deployed IT-Tools on **ECS Fargate** in private subnets behind an HTTPS Application Load Balancer. The GitHub Actions pipeline authenticates to AWS with **OIDC**, builds and scans the Docker image, pushes it to ECR, applies Terraform, and verifies the deployed service.

- **Deployment troubleshooting.** Fixed failing ALB target checks with a dedicated NGINX `/health` route and resolved an Apple Silicon image mismatch by targeting `linux/amd64` with Docker Buildx.
- **Deployment safeguards.** Added Trivy image scanning, Terraform checks with TFLint and Checkov, and health checks before and after deployment.

[Architecture and demo](https://github.com/kkruze/it-tools-ecs#architecture) · [CI/CD workflows](https://github.com/kkruze/it-tools-ecs/tree/main/.github/workflows) · [Troubleshooting notes](https://github.com/kkruze/it-tools-ecs#challenges--solutions)

## Infrastructure and labs

| Repository | What you’ll find |
| --- | --- |
| [Terraform AWS VPC + EC2](https://github.com/kkruze/terraform-aws-vpc-ec2-modules) | Reusable VPC and EC2 modules across dev, staging, and prod with remote state in S3. |
| [DevOps labs](https://github.com/kkruze/devops-learning) | Hands-on exercises and notes from my DevOps practice. |

## Connect

I’m open to DevOps and Cloud Engineering opportunities in the Toronto area. For questions about the ECS project, [start a conversation on GitHub](https://github.com/kkruze/it-tools-ecs/issues).
