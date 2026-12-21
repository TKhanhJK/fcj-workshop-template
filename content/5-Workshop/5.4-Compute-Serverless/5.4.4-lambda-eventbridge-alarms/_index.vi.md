---
title: "Lambda, EventBridge, SQS & Alarms (Stack 04)"
date: 2026-12-21
weight: 4
chapter: false
pre: " <b> 5.4.4 </b> "
---

Stack 04 triển khai trọn bộ tầng tự động hóa hướng sự kiện và cảnh báo vận hành: **AWS Lambda `goldpulse-prod-cron-trigger`** (Node.js 20.x, 128 MB, cache `CRON_SECRET` 5 phút, allowlist chống SSRF), **6 lịch EventBridge Scheduler** (`crawl-gold`, `crawl-coffee`, `crawl-news`, `digest-morning`, `digest-evening`, `retention-rollup`), **SQS Dead-Letter Queue** (14 ngày, SSE), **3 CloudWatch Alarms** và **SNS Topic `goldpulse-prod-ops-alerts`**.

```bash
aws cloudformation deploy \
  --region ap-southeast-1 \
  --stack-name goldpulse-prod-04-scheduler \
  --template-file infrastructure/cloudformation/04-scheduler-observability.yaml \
  --capabilities CAPABILITY_NAMED_IAM \
  --parameter-overrides \
    AppBaseUrl="http://${EIP}" \
    AlertEmail="<YOUR_EMAIL>"
```

{{% notice tip %}}
**Xác nhận đăng ký SNS:** Mở hộp thư `<YOUR_EMAIL>` và bấm **Confirm subscription** để kích hoạt nhận email cảnh báo từ Amazon SNS.
{{% /notice %}}

![AWS Console — Amazon EventBridge Scheduler với đủ 6 lịch cron trạng thái Enabled](/images/goldpulse/07-eventbridge-schedules.jpg)

*Hình 5.11: AWS Console — Amazon EventBridge Scheduler với đủ 6 lịch cron trạng thái `Enabled` trỏ tới Lambda.*

![AWS Console — Hàm AWS Lambda goldpulse-prod-cron-trigger](/images/goldpulse/07-lambda-function.jpg)

*Hình 5.12: AWS Console — Hàm AWS Lambda `goldpulse-prod-cron-trigger` (Node.js 20.x, 128 MB RAM).*

![AWS Console — 3 CloudWatch Alarms ở trạng thái OK với Actions enabled](/images/goldpulse/08-cloudwatch-alarms.jpg)

*Hình 5.13: AWS Console — 3 CloudWatch Alarms (`EC2 Status`, `Lambda Errors`, `SQS DLQ`) ở trạng thái `OK` với `Actions enabled`.*
