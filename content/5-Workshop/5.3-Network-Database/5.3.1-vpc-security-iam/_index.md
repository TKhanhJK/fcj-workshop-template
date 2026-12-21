---
title: "VPC, Security Groups & IAM (Stack 01)"
date: 2026-12-21
weight: 1
chapter: false
pre: " <b> 5.3.1 </b> "
---

Stack 01 provisions a Custom VPC `10.0.0.0/16` spanning 2 Availability Zones (`ap-southeast-1a/1b`), separating **2 Public Subnets** (attached to an Internet Gateway) and **2 Private Subnets** (with no outbound internet route). The EC2 Security Group opens only TCP `80/443` (with SSH port `22` completely closed), the RDS Security Group restricts TCP `5432` strictly to `ec2-sg`, and the EC2 IAM Role enforces per-ARN least privilege.

```bash
aws cloudformation deploy \
  --region ap-southeast-1 \
  --stack-name goldpulse-prod-01-network \
  --template-file infrastructure/cloudformation/01-network-security.yaml \
  --capabilities CAPABILITY_NAMED_IAM
```

**Verification:** Confirm the stack reaches `CREATE_COMPLETE` and inspect the created resources in the AWS Console:

![AWS Console — VPC Resource Map of goldpulse-prod-vpc](/images/goldpulse/01-vpc-resource-map.jpg)

*Figure 5.2: AWS Console — VPC Resource Map of `goldpulse-prod-vpc` (2 Public Subnets linked to IGW, 2 isolated Private Subnets).*

![AWS Console — EC2 Security Group goldpulse-prod-ec2-sg](/images/goldpulse/02-ec2-security-group.png)

*Figure 5.3: AWS Console — EC2 Security Group (`goldpulse-prod-ec2-sg`) allowing only HTTP 80 & HTTPS 443, with SSH port 22 closed.*

![AWS Console — RDS Security Group goldpulse-prod-rds-sg](/images/goldpulse/02-rds-security-group.png)

*Figure 5.4: AWS Console — RDS Security Group (`goldpulse-prod-rds-sg`) allowing PostgreSQL 5432 strictly from `ec2-sg`.*
