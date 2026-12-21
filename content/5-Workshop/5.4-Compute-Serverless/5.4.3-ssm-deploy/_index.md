---
title: "SSM Parameter Store & Session Manager"
date: 2026-12-21
weight: 3
chapter: false
pre: " <b> 5.4.3 </b> "
---

All **9 runtime configuration values** are centrally managed under `/goldpulse/prod/*` in **AWS SSM Parameter Store** (5 KMS-encrypted `SecureString` secrets + 4 runtime `String` parameters), with zero secrets hardcoded in source control:

```bash
DB_URL="postgresql://goldpulse_admin:<STRONG_RDS_PASSWORD>@${RDS_ENDPOINT}:5432/goldpulse?sslmode=require"
JWT_SEC=$(openssl rand -hex 32)
CRON_SEC=$(openssl rand -hex 32)

aws ssm put-parameter --region ap-southeast-1 --name "/goldpulse/prod/DATABASE_URL" --type SecureString --value "$DB_URL" --overwrite
aws ssm put-parameter --region ap-southeast-1 --name "/goldpulse/prod/DIRECT_URL" --type SecureString --value "$DB_URL" --overwrite
aws ssm put-parameter --region ap-southeast-1 --name "/goldpulse/prod/JWT_SECRET" --type SecureString --value "$JWT_SEC" --overwrite
aws ssm put-parameter --region ap-southeast-1 --name "/goldpulse/prod/CRON_SECRET" --type SecureString --value "$CRON_SEC" --overwrite
aws ssm put-parameter --region ap-southeast-1 --name "/goldpulse/prod/NEXT_PUBLIC_APP_URL" --type String --value "http://${EIP}" --overwrite
aws ssm put-parameter --region ap-southeast-1 --name "/goldpulse/prod/AUTO_REFRESH_PRICES_INTERVAL_MS" --type String --value "0" --overwrite
aws ssm put-parameter --region ap-southeast-1 --name "/goldpulse/prod/COOKIE_SECURE" --type String --value "false" --overwrite
aws ssm put-parameter --region ap-southeast-1 --name "/goldpulse/prod/ENABLE_HTTPS_HEADERS" --type String --value "false" --overwrite
# (Optional) Enable Gemini AI Assistant
aws ssm put-parameter --region ap-southeast-1 --name "/goldpulse/prod/GEMINI_API_KEY" --type SecureString --value "<YOUR_GEMINI_KEY>" --overwrite
```

![AWS Console — AWS SSM Parameter Store holding 9 parameters under /goldpulse/prod/*](/images/goldpulse/05-ssm-parameter-store.jpg)

*Figure 5.9: AWS Console — AWS SSM Parameter Store storing 9 parameters under `/goldpulse/prod/*` (5 `SecureString` + 4 `String`).*

Open **AWS Console → EC2 → select `goldpulse-prod-ec2` → Connect → Session Manager** (no SSH key or port `22` required), then start the container and push the Prisma schema to Private RDS:

```bash
# 1. Fetch secrets from SSM, log in to ECR, pull the image, and start the container with awslogs
sudo /usr/local/bin/goldpulse-deploy.sh latest

# 2. Push PostgreSQL schema tables to Private RDS from inside the VPC
docker exec goldpulse-web npx prisma db push --schema=packages/database/prisma/schema.postgresql.prisma

# 3. Verify /api/health returns status ok & database up
curl -s http://127.0.0.1:3000/api/health
```

![AWS Console — SSM Session Manager running goldpulse-deploy.sh and verifying /api/health](/images/goldpulse/06-session-manager-health.jpg)

*Figure 5.10: AWS Console — SSM Session Manager running `goldpulse-deploy.sh` and confirming `/api/health` returns `status: ok`, `database: up`.*
