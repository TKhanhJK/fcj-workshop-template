---
title: "EC2 Web Server & Nginx SSE (Stack 03)"
date: 2026-12-21
weight: 2
chapter: false
pre: " <b> 5.4.2 </b> "
---

Stack 03 khởi tạo **EC2 `t3.micro`** (Amazon Linux 2023 mới nhất, bắt buộc **IMDSv2**, EBS 20 GB `gp3` mã hóa), tự động cấu hình **2 GB Swap** trong `UserData`, gắn **Elastic IP** cố định, thiết lập **Nginx Reverse Proxy** tắt buffering riêng cho `/api/prices/stream` (SSE), tạo CloudWatch Log Group `/goldpulse/prod/web` (retention 14 ngày) và script `/usr/local/bin/goldpulse-deploy.sh`.

```bash
aws cloudformation deploy \
  --region ap-southeast-1 \
  --stack-name goldpulse-prod-03-compute \
  --template-file infrastructure/cloudformation/03-compute-ec2.yaml \
  --parameter-overrides InstanceType=t3.micro

EIP=$(aws cloudformation describe-stacks \
  --region ap-southeast-1 \
  --stack-name goldpulse-prod-03-compute \
  --query "Stacks[0].Outputs[?OutputKey=='ElasticIpAddress'].OutputValue" \
  --output text)
echo "App URL: http://$EIP"
```

{{% notice note %}}
**Lưu ý khởi tạo UserData:** Chờ khoảng **1–2 phút** sau khi Stack 03 đạt `CREATE_COMPLETE` để EC2 hoàn tất cài đặt Docker, Nginx và tạo 2 GB Swap trước khi chạy script deploy ở bước tiếp theo.
{{% /notice %}}
