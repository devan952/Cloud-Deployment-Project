Cloud Deployment Project

Project Overview

This project demonstrates a production-shaped cloud deployment architecture.

Technologies Used

- HTML
- Terraform
- AWS EC2
- Cloud Monitoring
- Backup Management

Project Files

- index.html – Web application
- main.tf – Infrastructure as Code
- backup.md – Backup strategy
- monitoring.md – Monitoring and alerts
- runbook.md – Troubleshooting guide
- Cloud-Deployment-Architecture.drawio.png – Architecture diagram

How to Run

1. Clone the GitHub repository.
2. Open index.html in a browser to view the demo.
3. Review the Terraform configuration.
4. Follow the backup and monitoring documentation.

Architecture

Refer to Cloud-Deployment-Architecture.drawio.png.

Failure Recovery

Refer to runbook.md for recovery procedures.

Author

Cloud Deployment Project – UpStartInterns Task 04
## Project Documentation

- [Cloud Architecture](architecture.md)
- [Monitoring Plan](monitoring.md)
- [Deployment Runbook](runbook.md)
- [Backup Plan](backup.md)

# AWS Cloud Deployment using Terraform

## Project Overview
This project demonstrates deploying an AWS EC2 instance using Terraform Infrastructure as Code (IaC).

## Technologies Used
- AWS
- Terraform
- HCL
- GitHub
- Amazon EC2
- Amazon Linux 2023

## AWS Configuration
- Region: ap-south-1 (Mumbai)
- Instance Type: t2.micro
- Environment: Development

## Project Files
- main.tf – EC2 infrastructure configuration
- variables.tf – Input variables
- outputs.tf – Deployment outputs
- versions.tf – Terraform version requirements
- terraform.tfvars.example – Example configuration
- .gitignore – Ignore sensitive files
- architecture.md – Cloud architecture documentation

## Deployment Steps

1. Install Terraform.
2. Configure AWS credentials.
3. Clone this repository.
4. Run terraform init.
5. Run terraform validate.
6. Run terraform plan.
7. Run terraform apply.

## Cleanup
Run terraform destroy to remove the created infrastructure.

## Author
Devan N
