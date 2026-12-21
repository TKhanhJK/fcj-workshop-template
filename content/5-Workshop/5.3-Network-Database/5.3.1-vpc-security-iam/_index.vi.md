---
title: "VPC, Security Groups & IAM (Stack 01)"
date: 2026-12-21
weight: 1
chapter: false
pre: " <b> 5.3.1 </b> "
---

Stack 01 khởi tạo Custom VPC `10.0.0.0/16` trải trên 2 AZs (`ap-southeast-1a/1b`), tách biệt **2 Public Subnets** (nối Internet Gateway) và **2 Private Subnets** (không có route ra Internet). Security Group của EC2 chỉ mở TCP `80/443` (tuyệt đối không mở port `22` SSH); Security Group của RDS chỉ mở TCP `5432` cho đúng `ec2-sg`; IAM Role của EC2 áp dụng Least Privilege theo từng ARN.

```bash
aws cloudformation deploy \
  --region ap-southeast-1 \
  --stack-name goldpulse-prod-01-network \
  --template-file infrastructure/cloudformation/01-network-security.yaml \
  --capabilities CAPABILITY_NAMED_IAM
```

**Kiểm tra kết quả:** Xác minh stack đạt trạng thái `CREATE_COMPLETE` và đối chiếu tài nguyên trên AWS Console:

![AWS Console — VPC Resource Map của goldpulse-prod-vpc](/images/goldpulse/01-vpc-resource-map.jpg)

*Hình 5.2: AWS Console — VPC Resource Map của `goldpulse-prod-vpc` (2 Public Subnets nối IGW, 2 Private Subnets cô lập).*

![AWS Console — EC2 Security Group goldpulse-prod-ec2-sg](/images/goldpulse/02-ec2-security-group.png)

*Hình 5.3: AWS Console — EC2 Security Group (`goldpulse-prod-ec2-sg`) chỉ mở HTTP 80 & HTTPS 443, đóng 100% SSH port 22.*

![AWS Console — RDS Security Group goldpulse-prod-rds-sg](/images/goldpulse/02-rds-security-group.png)

*Hình 5.4: AWS Console — RDS Security Group (`goldpulse-prod-rds-sg`) chỉ mở PostgreSQL 5432 từ nguồn `ec2-sg`.*
