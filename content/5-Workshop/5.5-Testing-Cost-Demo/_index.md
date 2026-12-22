---
title: "Testing, Cost & Demo"
date: 2026-12-21
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
---

## 1. End-to-End API, SSE & Security (`401`) Testing

```bash
# 1. Verify Health check & Private RDS PostgreSQL connectivity
curl -s http://<EIP>/api/health | jq .

# 2. Verify latest gold & coffee price feeds
curl -s http://<EIP>/api/prices/latest | jq '.data[0]'
curl -s http://<EIP>/api/coffee/latest | jq '.data[0]'

# 3. Security check: invoking /api/cron/crawl WITHOUT CRON_SECRET must return 401 Unauthorized
curl -i -X POST http://<EIP>/api/cron/crawl

# 4. Verify Realtime SSE stream through Nginx (receives event: snapshot immediately without buffering)
curl -N -H "Accept: text/event-stream" http://<EIP>/api/prices/stream
```

## 2. Lambda Verification & SSRF Fault Injection → CloudWatch Alarm → SNS Email

```bash
# Valid Lambda invocation (simulating EventBridge Scheduler) -> expects statusCode: 200, ok: true
aws lambda invoke \
  --region ap-southeast-1 \
  --function-name goldpulse-prod-cron-trigger \
  --cli-binary-format raw-in-base64-out \
  --payload '{"jobName":"manual-test-crawl","path":"/api/cron/crawl","method":"POST"}' \
  response.json && cat response.json

# SSRF fault injection (disallowed path) -> Lambda throws FORBIDDEN_PATH -> triggers Alarm & SNS Email
aws lambda invoke \
  --region ap-southeast-1 \
  --function-name goldpulse-prod-cron-trigger \
  --cli-binary-format raw-in-base64-out \
  --payload '{"jobName":"ssrf-test","path":"/api/admin/users","method":"POST"}' \
  error_resp.json && cat error_resp.json
```

**Centralized Observability:** Query both Log Groups (`/goldpulse/prod/web` and `/aws/lambda/goldpulse-prod-cron-trigger`) simultaneously in **CloudWatch Logs Insights**:

```text
fields @timestamp, @logStream, @message
| filter @message like /goldpulse-lambda-cron|HEALTH|ERROR/
| sort @timestamp desc
| limit 30
```

![AWS Console — CloudWatch Logs Insights aggregating logs from EC2 Docker and AWS Lambda](/images/goldpulse/08-cloudwatch-logs-insights.jpg)

*Figure 5.14: AWS Console — CloudWatch Logs Insights aggregating logs from EC2 Docker (`awslogs`) and AWS Lambda.*

![AWS Console — CloudWatch Alarm History of goldpulse-prod-lambda-cron-errors](/images/goldpulse/08-cloudwatch-alarm-history.jpg)

*Figure 5.15: AWS Console — CloudWatch Alarm History of `goldpulse-prod-lambda-cron-errors` (`OK → In alarm → Executed SNS → OK`).*

![Live Evidence — Alert email received from Amazon SNS upon FORBIDDEN_PATH fault injection](/images/goldpulse/08-sns-alarm-email.jpg)

*Figure 5.16: Live evidence — Alert email delivered by Amazon SNS after triggering the `FORBIDDEN_PATH` test.*

## 3. Cost Estimation & Optimization (AWS Pricing Calculator)

- **Public AWS Pricing Calculator Link (`ap-southeast-1`):** [GoldPulse AWS Workshop (ap-southeast-1)](https://calculator.aws/#/estimate?id=b924b1bc6c5d9fd45d6cd434011f56df9a455ddb) *(Estimate date Dec 20, 2026: **$37.27/month** On-Demand, **$447.24/year**, $0.00 upfront; first 12-month AWS Free Tier: **\~$0.00 – $3.65/month**).*

![AWS Pricing Calculator — GoldPulse total cost estimate in Asia Pacific (Singapore)](/images/goldpulse/aws-pricing-calculator.jpg)

*Figure 5.17: AWS Pricing Calculator — Total GoldPulse estimate in Asia Pacific (Singapore): $37.27/month ($447.24/year).*

| AWS Service | Deployed Configuration (`ap-southeast-1`) | On-Demand/month | Free Tier (12 months) |
|---|---|---:|---:|
| **Amazon EC2 (+ EBS + Transfer)** | 1 × `t3.micro` (730h, 2 GB Swap), 20 GB EBS `gp3`, 10 GB Data Transfer Out | $11.56 | $0.00 |
| **Amazon VPC (Elastic IP)** | 1 × Public IPv4 attached to EC2 (`$0.005/hour` × 730h) | $3.65 | $0.00 – $3.65 |
| **Amazon RDS (PostgreSQL 16.16)** | 1 × `db.t4g.micro` (730h = $18.25) + 20 GB `gp3` ($2.76), 1-day backup | $21.01 | $0.00 |
| **Amazon ECR** | 1 repository `goldpulse-web`, 0.5 GB (Lifecycle max 5 images) | $0.05 | $0.00 |
| **Amazon CloudWatch** | 2 Log Groups (14-day retention, <1 GB/month) + 3 Alarms | $1.00 | $0.00 |
| **Lambda, EventBridge, SQS, SSM, SNS, IAM** | 6 cron schedules (1,860 runs/month), SQS DLQ, 9 SSM Standard params, SNS Email, 3 Roles | $0.00 | $0.00 |
| **ESTIMATED TOTAL (24/7)** | **\~70.4% cheaper than conventional ALB + NAT Gateway (\~$125.85/month)** | **$37.27/month** | **\~$0.00 – $3.65/month** |

## 4. Real-World Troubleshooting & Demo Evidence

| Observed Issue | Root Cause | Implemented Resolution |
|---|---|---|
| **`http://<EIP>` webpage breaks CSS/JS loading** | Build-time HSTS and CSP `upgrade-insecure-requests` forced browsers onto HTTPS | Set `COOKIE_SECURE=false` and `ENABLE_HTTPS_HEADERS=false` in SSM, plus `proxy_hide_header` and HTTP CSP in Nginx Stack 03. |
| **Stack 02 fails creating RDS on Free Tier** | `BackupRetentionPeriod > 1` or unsupported PostgreSQL minor version | Parameterized `DbEngineVersion=16.16` and `BackupRetentionPeriod=1` (Free Tier default, upgradeable to `7` on paid tiers). |
| **1 GiB RAM pressure on EC2 `t3.micro`** | Running Docker Next.js, Nginx, and in-process crawlers simultaneously | Auto-provisioned **2 GB Swap** in Stack 03 `UserData`, set `AUTO_REFRESH_PRICES_INTERVAL_MS=0`, and offloaded 6 crons to Lambda. |
| **Stack 02 deletion fails with `RepositoryNotEmptyException`** | Amazon ECR repository still contained Docker images | Purged images in `goldpulse-web` (or ran `cleanup-aws.sh`) prior to deleting Stack 02. |

{{% notice info %}}
**Product Demo & Automated Test Verification:**
- **Demo Video (Google Drive):** [Watch GoldPulse AWS Live Demo Video](https://drive.google.com/file/d/1CeLKEYnoqMYVeH1RjeORmffro1xcE315/view?usp=sharing)
- **Repository automated tests** (`npm run lint`, `npm run typecheck`, `npm test`): **49/49 test suites (295 tests) PASS** covering Web API, Crawler, Database, `aws-lambda-cron.test.ts`, and `aws-infrastructure.test.ts`.
{{% /notice %}}
