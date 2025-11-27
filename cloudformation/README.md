# AWS VPC + EC2 + ALB + RDS + S3 + Lambda (Full Cloud Project)

This project deploys a full AWS 3-tier architecture using CloudFormation:

## Architecture
- VPC with 2 Public + 2 Private Subnets
- Application Load Balancer (ALB)
- EC2 Web Server
- RDS MySQL Database
- S3 Bucket with Lambda Trigger
- Security Groups for Web, ALB, and DB

## Files
- `project-stack.yaml` — CloudFormation template
- `screenshots/` — Architecture and deployment validation
- `terraform-outputs.txt` — Extracted subnet & SG IDs used as parameters

## How to deploy
aws cloudformation deploy
--template-file project-stack.yaml
--stack-name project-stack
--parameter-overrides
...your parameters here...
--capabilities CAPABILITY_NAMED_IAM

## Status
Fully deployed and tested (EC2 + ALB Working, RDS connected, S3 + Lambda configured)

