# Terraform VPC + EC2 Module

This project provisions a **VPC with public & private subnets, NAT Gateway, route tables, security groups, and EC2 instances** using Terraform modules.

## 📂 Structure

```
terraform-project/
│── main.tf                 # Root module (calls vpc_ec2 module)
│── README.md               # Documentation
│── modules/
│   └── vpc_ec2/            # Reusable VPC + EC2 module
│       ├── main.tf
│       ├── variables.tf
│       └── outputs.tf
```

## 🚀 Usage

1. Initialize Terraform:
   ```bash
   terraform init
   ```

2. Validate configuration:
   ```bash
   terraform validate
   ```

3. Apply changes:
   ```bash
   terraform apply -auto-approve

4. Delete changes:
   ```bash
   terraform destroy -auto-approve
   ```

## 🔧 Customization

Edit variables in `main.tf` or `modules/vpc_ec2/variables.tf` to update:
- VPC CIDR
- Subnets
- Instance type
- AMI ID

## 📝 Notes
- Default region: **us-east-1**
- Default AMI: Amazon Linux 2
- Instance type: t2.micro (Free tier eligible)
