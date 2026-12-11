# Terraform AWS 3-Tier Architecture

Reusable Terraform modules that build a classic three-tier web stack on AWS.

```
                Internet
                    │
          ┌─────────▼─────────┐   public subnets (2 AZs)
          │ Application LB    │
          └─────────┬─────────┘
          ┌─────────▼─────────┐   app subnets (private, via NAT)
          │ Auto Scaling Group│   EC2 + nginx, scales on CPU
          └─────────┬─────────┘
          ┌─────────▼─────────┐   db subnets (private, no internet)
          │ RDS MySQL         │   encrypted, password in Secrets Manager
          └───────────────────┘
```

## Layout

| Path | Contents |
|---|---|
| `modules/network` | VPC, public/app/db subnets across 2 AZs, internet gateway, NAT gateway, route tables |
| `modules/web` | ALB, target group, launch template (IMDSv2), Auto Scaling Group, CPU target-tracking policy |
| `modules/database` | RDS MySQL, subnet group, security group that only allows the app tier |
| `envs/dev` | Environment that wires the modules together |

## Security design

- Each tier has its own security group, and traffic is only allowed from the tier above it.
- App servers and the database have no public IPs.
- The database password is generated and stored by AWS Secrets Manager, never in code or state.
- Storage is encrypted, and EC2 requires IMDSv2.

## Deploy

```bash
cd envs/dev
terraform init
terraform plan
terraform apply      # creates billable resources (NAT gateway, ALB, RDS)
terraform output website_url
terraform destroy    # clean up afterwards
```

CI runs `terraform fmt`, `terraform validate` and `tflint` on every push. It never runs `apply`.
