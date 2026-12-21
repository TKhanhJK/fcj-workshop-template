---
title: "SSM Parameter Store & Session Manager"
date: 2026-12-21
weight: 3
chapter: false
pre: " <b> 5.4.3 </b> "
---

Toàn bộ **9 biến môi trường** được quản lý tập trung dưới `/goldpulse/prod/*` trong **AWS SSM Parameter Store** (gồm 5 khóa bí mật `SecureString` mã hóa KMS và 4 tham số `String` runtime), tuyệt đối không hard-code vào mã nguồn:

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
# (Tùy chọn) Bật Trợ lý AI Gemini
aws ssm put-parameter --region ap-southeast-1 --name "/goldpulse/prod/GEMINI_API_KEY" --type SecureString --value "<YOUR_GEMINI_KEY>" --overwrite
```

![AWS Console — AWS SSM Parameter Store chứa 9 tham số dưới /goldpulse/prod/*](/images/goldpulse/05-ssm-parameter-store.jpg)

*Hình 5.9: AWS Console — AWS SSM Parameter Store chứa 9 tham số dưới `/goldpulse/prod/*` (5 `SecureString` + 4 `String`).*

Mở **AWS Console → EC2 → chọn `goldpulse-prod-ec2` → Connect → Session Manager** (không cần SSH key hay port `22`), sau đó khởi chạy container và đẩy Prisma schema lên Private RDS:

```bash
# 1. Kéo secrets từ SSM, login ECR, pull image và chạy container với awslogs
sudo /usr/local/bin/goldpulse-deploy.sh latest

# 2. Đồng bộ cấu trúc bảng PostgreSQL lên Private RDS từ bên trong mạng VPC
docker exec goldpulse-web npx prisma db push --schema=packages/database/prisma/schema.postgresql.prisma

# 3. Kiểm tra /api/health trả status ok & database up
curl -s http://127.0.0.1:3000/api/health
```

![AWS Console — SSM Session Manager chạy goldpulse-deploy.sh và xác nhận /api/health](/images/goldpulse/06-session-manager-health.jpg)

*Hình 5.10: AWS Console — SSM Session Manager chạy `goldpulse-deploy.sh` và xác nhận `/api/health` trả `status: ok`, `database: up`.*
