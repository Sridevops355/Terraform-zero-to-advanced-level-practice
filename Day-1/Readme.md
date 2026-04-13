# Day 1 - Basic Terraform Code

## Concepts Covered
- Provider block configuration
- Required providers with version constraints
- Creating a VPC resource
- Creating a Subnet resource
- Resource referencing (`aws_vpc.myvpc.id`)

## Files
| File | Description |
|------|-------------|
| `provider.tf` | AWS provider and Terraform version configuration |
| `main.tf` | VPC and Subnet resource definitions |

## Resources Created
- **VPC** - CIDR: `192.168.0.0/16`
- **Subnet** - CIDR: `192.168.1.0/24` (inside the VPC)

## Commands
```bash
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply
terraform destroy
```

## Evidences

### 1. terraform init
![terraform init](./evidences/01-terraform-init.png)

### 2. terraform plan
![terraform plan](./evidences/02-terraform-plan.png)

### 3. terraform apply
![terraform apply](./evidences/03-terraform-apply.png)

### 4. AWS Console - VPC Created
![vpc created](./evidences/04-aws-vpc.png)

### 5. AWS Console - Subnet Created
![subnet created](./evidences/05-aws-subnet.png)

### 6. terraform destroy
![terraform destroy](./evidences/06-terraform-destroy.png)
