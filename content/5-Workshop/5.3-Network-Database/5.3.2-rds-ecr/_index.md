---
title: "Private RDS & Amazon ECR (Stack 02)"
date: 2026-12-21
weight: 2
chapter: false
pre: " <b> 5.3.2 </b> "
---

Stack 02 provisions **Amazon RDS for PostgreSQL 16.16** (`db.t4g.micro` Graviton, 20 GB KMS-encrypted `gp3`, `PubliclyAccessible: false`, 1-day Automated Backups compatible with Free Tier and parameterized up to 7–35 days) alongside the private **Amazon ECR repository `goldpulse-web`** with **ScanOnPush**, `AES256` encryption, and a Lifecycle Policy retaining at most 5 images.

```bash
# Replace <STRONG_RDS_PASSWORD> with a strong password (>= 12 chars, never commit to Git)
aws cloudformation deploy \
  --region ap-southeast-1 \
  --stack-name goldpulse-prod-02-data \
  --template-file infrastructure/cloudformation/02-database-ecr.yaml \
  --parameter-overrides \
    DbPassword="<STRONG_RDS_PASSWORD>" \
    DbInstanceClass=db.t4g.micro

# Save the RDS Endpoint once stack creation finishes (~5–8 minutes)
RDS_ENDPOINT=$(aws cloudformation describe-stacks \
  --region ap-southeast-1 \
  --stack-name goldpulse-prod-02-data \
  --query "Stacks[0].Outputs[?OutputKey=='RdsEndpoint'].OutputValue" \
  --output text)
echo "RDS Endpoint: $RDS_ENDPOINT"
```

![AWS Console — Amazon RDS goldpulse-prod-db](/images/goldpulse/03-rds-postgresql-private.jpg)

*Figure 5.5: AWS Console — Amazon RDS `goldpulse-prod-db` (PostgreSQL 16.16, `db.t4g.micro`, Private Subnet, `Publicly accessible: No`).*

![AWS Console — Amazon ECR Private Repository goldpulse-web](/images/goldpulse/03-ecr-repository.png)

*Figure 5.6: AWS Console — Amazon ECR Private Repository `goldpulse-web` (Scan on Push & Lifecycle Policy enabled).*
