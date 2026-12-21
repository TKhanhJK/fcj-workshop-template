---
title: "Build & Push Docker Image to ECR"
date: 2026-12-21
weight: 1
chapter: false
pre: " <b> 5.4.1 </b> "
---

The `deploy-ecr.sh` script automatically authenticates with Amazon ECR, builds the multi-stage **Next.js 15 Standalone** Docker image with `PRISMA_SCHEMA=schema.postgresql.prisma` (`--platform linux/amd64`, including Docker `HEALTHCHECK /api/health`), and pushes the `latest` tag to `goldpulse-web`.

```bash
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
chmod +x infrastructure/scripts/deploy-ecr.sh
./infrastructure/scripts/deploy-ecr.sh ap-southeast-1 "$ACCOUNT_ID" latest
```

![AWS Console — Amazon ECR image list for goldpulse-web:latest](/images/goldpulse/04-ecr-images-list.jpg)

*Figure 5.7: AWS Console — Amazon ECR image list for `goldpulse-web:latest` (optimized size: 90.23 MB).*

![AWS Console — Active details of goldpulse-web:latest on Amazon ECR](/images/goldpulse/04-ecr-image-detail.jpg)

*Figure 5.8: AWS Console — Details of `goldpulse-web:latest` in `Active` status on Amazon ECR.*
