# Terraform AWS S3 

A hands-on Cloud & DevOps project demonstrating how to provision an AWS S3 bucket using Terraform (Infrastructure as Code).

## Tools Used
- AWS
- Terraform
- AWS CLI
- Git & GitHub

## Prerequisites
- An AWS account
- AWS CLI installed and configured
- Terraform installed

## Getting Started

Clone the repository:

```bash
git clone https://github.com/ngumkelly/terraform-aws-s3-workshop.git
cd terraform-aws-s3-workshop
```

Initialize Terraform:

```bash
terraform init
```

Validate the configuration:

```bash
terraform validate
```

Preview the infrastructure changes:

```bash
terraform plan
```

Deploy the S3 bucket:

```bash
terraform apply
```

Type `yes` when prompted.

## Clean Up

To delete the resources created during the workshop:

```bash
terraform destroy
```

**Note:** Configure your own AWS credentials and use a globally unique S3 bucket name. Never upload AWS credentials or Terraform state files to GitHub.

---

