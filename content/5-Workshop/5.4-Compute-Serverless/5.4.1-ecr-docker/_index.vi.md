---
title: "Build & Push Docker Image lên ECR"
date: 2026-12-21
weight: 1
chapter: false
pre: " <b> 5.4.1 </b> "
---

Script `deploy-ecr.sh` tự động đăng nhập ECR, build multi-stage Docker image **Next.js 15 Standalone** với `PRISMA_SCHEMA=schema.postgresql.prisma` (`--platform linux/amd64`, tích hợp Docker `HEALTHCHECK /api/health`) và push tag `latest` lên repository `goldpulse-web`.

```bash
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
chmod +x infrastructure/scripts/deploy-ecr.sh
./infrastructure/scripts/deploy-ecr.sh ap-southeast-1 "$ACCOUNT_ID" latest
```

![AWS Console — Amazon ECR danh sách image goldpulse-web:latest](/images/goldpulse/04-ecr-images-list.jpg)

*Hình 5.7: AWS Console — Amazon ECR danh sách image `goldpulse-web:latest` (dung lượng tối ưu 90.23 MB).*

![AWS Console — Chi tiết image goldpulse-web:latest ở trạng thái Active trên Amazon ECR](/images/goldpulse/04-ecr-image-detail.jpg)

*Hình 5.8: AWS Console — Chi tiết image `goldpulse-web:latest` ở trạng thái `Active` trên Amazon ECR.*
