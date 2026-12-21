---
title: "Private RDS & Amazon ECR (Stack 02)"
date: 2026-12-21
weight: 2
chapter: false
pre: " <b> 5.3.2 </b> "
---

Stack 02 khởi tạo **Amazon RDS for PostgreSQL 16.16** (`db.t4g.micro` Graviton, 20 GB `gp3` mã hóa KMS, `PubliclyAccessible: false`, Automated Backups 1 ngày tương thích Free Tier và tham số hóa lên 7–35 ngày) cùng kho chứa **Amazon ECR `goldpulse-web`** bật **ScanOnPush**, mã hóa `AES256` và Lifecycle Policy giữ tối đa 5 images.

```bash
# Thay <STRONG_RDS_PASSWORD> bằng mật khẩu mạnh >= 12 ký tự (không commit vào Git)
aws cloudformation deploy \
  --region ap-southeast-1 \
  --stack-name goldpulse-prod-02-data \
  --template-file infrastructure/cloudformation/02-database-ecr.yaml \
  --parameter-overrides \
    DbPassword="<STRONG_RDS_PASSWORD>" \
    DbInstanceClass=db.t4g.micro

# Lưu lại RDS Endpoint sau khi stack hoàn tất (~5–8 phút)
RDS_ENDPOINT=$(aws cloudformation describe-stacks \
  --region ap-southeast-1 \
  --stack-name goldpulse-prod-02-data \
  --query "Stacks[0].Outputs[?OutputKey=='RdsEndpoint'].OutputValue" \
  --output text)
echo "RDS Endpoint: $RDS_ENDPOINT"
```

![AWS Console — Amazon RDS goldpulse-prod-db](/images/goldpulse/03-rds-postgresql-private.jpg)

*Hình 5.5: AWS Console — Amazon RDS `goldpulse-prod-db` (PostgreSQL 16.16, `db.t4g.micro`, Private Subnet, `Publicly accessible: No`).*

![AWS Console — Amazon ECR Private Repository goldpulse-web](/images/goldpulse/03-ecr-repository.png)

*Hình 5.6: AWS Console — Amazon ECR Private Repository `goldpulse-web` (bật Scan on Push & Lifecycle Policy).*
