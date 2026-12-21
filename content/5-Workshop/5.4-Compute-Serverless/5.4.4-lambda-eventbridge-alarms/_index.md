---
title: "Lambda, EventBridge, SQS & Alarms (Stack 04)"
date: 2026-12-21
weight: 4
chapter: false
pre: " <b> 5.4.4 </b> "
---

Stack 04 provisions the complete event-driven scheduling and operational alerting tier: **AWS Lambda `goldpulse-prod-cron-trigger`** (Node.js 20.x, 128 MB, 5-minute `CRON_SECRET` cache, SSRF allowlist), **6 EventBridge Scheduler schedules** (`crawl-gold`, `crawl-coffee`, `crawl-news`, `digest-morning`, `digest-evening`, `retention-rollup`), an **SQS Dead-Letter Queue** (14-day retention, SSE), **3 CloudWatch Alarms**, and **SNS Topic `goldpulse-prod-ops-alerts`**.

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
**Confirm SNS Subscription:** Open `<YOUR_EMAIL>` and click **Confirm subscription** to activate email alerts from Amazon SNS.
{{% /notice %}}

![AWS Console — Amazon EventBridge Scheduler with all 6 Enabled cron schedules](/images/goldpulse/07-eventbridge-schedules.jpg)

*Figure 5.11: AWS Console — Amazon EventBridge Scheduler with all 6 `Enabled` schedules targeting Lambda.*

![AWS Console — AWS Lambda function goldpulse-prod-cron-trigger](/images/goldpulse/07-lambda-function.jpg)

*Figure 5.12: AWS Console — AWS Lambda function `goldpulse-prod-cron-trigger` (Node.js 20.x, 128 MB RAM).*

![AWS Console — 3 CloudWatch Alarms in OK state with Actions enabled](/images/goldpulse/08-cloudwatch-alarms.jpg)

*Figure 5.13: AWS Console — 3 CloudWatch Alarms (`EC2 Status`, `Lambda Errors`, `SQS DLQ`) in `OK` state with `Actions enabled`.*
