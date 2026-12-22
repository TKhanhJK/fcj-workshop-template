---
title: "Proposal"
date: 2026-12-21
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# Real-Time Gold & Coffee Price Tracking, AI Forecasting, and Multi-Channel Alert Platform on AWS
**A Cost-Optimized Hybrid Architecture Combining Amazon EC2 (Nginx SSE), Private RDS PostgreSQL, and Serverless Cron (EventBridge + Lambda + SQS DLQ)**

## 1. Executive Summary

Price movements for **Gold** (SJC, DOJI, PNJ, Bao Tin Minh Chau, and international spot XAU/USD) and **Coffee** (Vietnam Central Highlands: Dak Lak, Dak Nong, Gia Lai, Lam Dong; London ICE Robusta & New York ICE Arabica futures) fluctuate continuously throughout the day. However, market data remains fragmented across disconnected websites and RSS feeds, lacking standardized historical records, instant threshold alerts, and portfolio valuation tools. Meanwhile, deploying a real-time web platform to the cloud using a conventional architecture (Application Load Balancer, NAT Gateway for VPC-attached Lambda functions, and oversized compute/database instances) pushes monthly operating costs to roughly **\~$125.85/month**, making it impractical for students or small businesses.

In **`ap-southeast-1` (Singapore)**, the **GoldPulse** platform is provisioned end-to-end via **4 AWS CloudFormation Stacks**, integrating **10 core AWS services alongside AWS IAM**. The web tier packages a **Next.js 15 Standalone** application (\~90.23 MB/image) stored in **Amazon ECR** and executed inside Docker on **Amazon EC2 (`t3.micro` + 2 GB Swap)** behind an **Nginx Reverse Proxy** specifically tuned for **Server-Sent Events (SSE)**. The **Amazon RDS for PostgreSQL 16.16 (`db.t4g.micro` Graviton)** database is completely isolated inside **Private Subnets**.

All **6 scheduled workloads** (gold price crawling, coffee price crawling, AI news sentiment ingestion, morning/evening digest delivery, and OHLC historical rollup) are decoupled into **Amazon EventBridge Scheduler** invoking **AWS Lambda (`goldpulse-prod-cron-trigger`)**, protected by an **Amazon SQS Dead-Letter Queue**. All sensitive secrets are stored as KMS-encrypted `SecureString` entries in **AWS SSM Parameter Store**, EC2 administration runs with zero SSH port 22 exposure via **SSM Session Manager**, and observability is centralized through **Amazon CloudWatch Logs Insights + 3 Alarms → Amazon SNS Email**. Price feeds, quantitative forecasts, and AI Assistant responses are provided strictly for informational purposes and do not constitute financial investment advice.

- **Demo Video (Google Drive)**: [Watch GoldPulse AWS Live Demo Video](https://drive.google.com/file/d/1CeLKEYnoqMYVeH1RjeORmffro1xcE315/view?usp=sharing)
- **AWS Deployment Source Code (GitHub)**: [https://github.com/TKhanhJK/GoldPulse-AWS-Workshop/tree/aws-workshop](https://github.com/TKhanhJK/GoldPulse-AWS-Workshop/tree/aws-workshop)

### Workshop Implementation Breakdown

| Workstream | Actual Implementation Scope |
|---|---|
| **Multi-Asset Application & Data** | Built the Next.js 15 + Prisma monorepo with multi-source crawlers (SJC, DOJI, PNJ, BTMC, Central Highlands/ICE Coffee, RSS news), Damped Holt AI forecasting (7/14/30 days), Portfolio P&L tracking, smart price alerts, and Gemini AI Assistant. |
| **Containerization & IaC** | Standardized the multi-stage `Dockerfile` (`schema.postgresql.prisma`, `HEALTHCHECK`), designed 4 CloudFormation Stacks (`01-network` → `04-scheduler`), configured the Nginx SSE Proxy (`proxy_buffering off`), and wrote `deploy-ecr.sh` and `cleanup-aws.sh`. |
| **AWS Deployment & Security** | Isolated RDS PostgreSQL 16.16 in Private Subnets, configured 3 least-privilege IAM Roles, closed 100% of SSH port 22 (using SSM Session Manager), seeded 9 SSM Parameter Store entries, and built the SSRF-protected `cron-trigger` Lambda. |
| **Observability, Testing & Docs** | Configured CloudWatch Logs Insights, 3 Alarms + SNS Email, executed fault-injection testing (`FORBIDDEN_PATH`), authored the AWS4 architecture diagram (draw.io), published the AWS Pricing Calculator estimate, completed 49 test suites (295 tests), and wrote bilingual VI/EN documentation. |

All API, SSE, `401` security, and SNS alarm test scenarios are documented in detail in [Section 5.5](../5-workshop/5.5-testing-cost-demo/). For each scenario, Web UI and CLI outputs are cross-verified directly against CloudWatch Logs Insights, CloudWatch Alarm history, and Amazon SNS alert emails.

**Contact:** Tong Gia Khanh (`23110032@student.hcmute.edu.vn`).

---

## 2. Problem Statement

### Current Challenges
- **Fragmented gold & coffee pricing without real-time analytics or alerts**: Individual investors and agricultural traders must manually check multiple websites, lacking standardized historical data to track domestic-vs-global spreads (SJC vs. XAU/USD, Central Highlands vs. London Robusta) or receive immediate alerts when target price thresholds are crossed.
- **Bottlenecks when migrating a multi-task real-time application to the Cloud**:
  - The real-time **Server-Sent Events (`/api/prices/stream`)** stream requires a persistent Node.js process maintaining long-lived HTTP connections and an in-memory Event Bus — unsuitable for short-timeout serverless runtimes and prone to stalling when Nginx response buffering is enabled by default.
  - **6 recurring cron workloads** (gold crawling, coffee crawling, AI news sentiment, morning/evening digests, and historical data retention) were originally coupled to `vercel.json`, constrained by free-tier frequency limits and lacking dead-letter queue (DLQ) protection against dropped jobs.
  - Conventional cloud deployments (ALB \~$22/month + NAT Gateway \~$32.85/month + larger EC2/RDS instances) inflate monthly costs beyond **\~$125.85/month**.
- **Security and observability gaps**: Exposing databases publicly, leaving SSH port 22 open, hardcoding credentials/API keys, or operating without centralized logs and automated alerting introduces severe operational risks.

### Proposed Solution
Build a cost-optimized, event-driven hybrid architecture on AWS (`ap-southeast-1`) directly addressing each bottleneck:
- **Stable compute for SSE & memory-tuned `t3.micro`**: Package the app as a Next.js Standalone container (\~90.23 MB) on **EC2 `t3.micro`** with **2 GB Swap** (auto-provisioned in `UserData`) and an **Nginx Reverse Proxy** tuned specifically for `/api/prices/stream` (`proxy_buffering off`, `proxy_cache off`, `proxy_read_timeout 3600s`). Disable in-process background crawling on EC2 (`AUTO_REFRESH_PRICES_INTERVAL_MS=0`) so compute stays dedicated to user traffic.
- **Fully isolated database tier (Private RDS)**: Deploy **Amazon RDS for PostgreSQL 16.16 (`db.t4g.micro` Graviton)** across **2 Private Subnets** (`PubliclyAccessible: false`, Private Route Table with no internet route); the RDS Security Group allows TCP `5432` SSL strictly from the EC2 Security Group.
- **Decoupled 6 scheduled jobs without NAT Gateway**: **6 Amazon EventBridge Scheduler schedules** invoke **AWS Lambda (`goldpulse-prod-cron-trigger`, Node.js 20, 128 MB)** running outside the VPC. Lambda reads and caches `CRON_SECRET` (5-minute TTL) from SSM Parameter Store, enforces an SSRF allowlist (`ALLOWED = ['/api/cron/', '/api/alerts/check']`), and sends authenticated `POST /api/cron/*` requests with `Bearer CRON_SECRET` to EC2. Failed invocations after 2 retries route to an **SQS Dead-Letter Queue** (`goldpulse-prod-cron-dlq`).
- **Zero-SSH Security & Automated Monitoring**: Close 100% of SSH port 22, manage EC2 exclusively via **SSM Session Manager**, enforce **IMDSv2**, and store 5 secrets as `SecureString` in SSM Parameter Store. Stream Docker (`awslogs`) and Lambda logs to **CloudWatch Logs** (14-day retention), wired to **3 CloudWatch Alarms** sending instant **Amazon SNS** email alerts.

### Benefits and Return on Investment (ROI)
- **Right-sized operational cost**: Under 24/7 operation (200–500 daily users, 1,860 cron invocations/month), the **AWS Pricing Calculator** estimates **$37.27/month** On-Demand (**\~$0.00 – $3.65/month** within the 12-month AWS Free Tier). Compared with a conventional architecture using an ALB, NAT Gateway, and larger compute/database instances (\~**$125.85/month**), this design **reduces costs by approximately 70.4%**.
- **Automated lifecycle & budget governance**: ECR Lifecycle retains at most the latest 5 images, CloudWatch Logs expire after 14 days, `/api/cron/retention` rolls up raw price ticks into `DailyPriceRollup` to keep RDS storage under 20 GB, Cost Allocation Tags (`Project=goldpulse`, `Environment=prod`) and **AWS Budgets** ($5–$10) track spending, and `cleanup-aws.sh` cleanly tears down all 4 stacks.

---

## 3. Solution Architecture

![GoldPulse System Architecture on AWS (ap-southeast-1 — EC2 + Lambda + Private RDS)](/images/goldpulse/architecture-diagram.jpg)

### AWS Services Used
- **Amazon VPC (`goldpulse-prod-vpc` — `10.0.0.0/16`, `ap-southeast-1`)**: Private network spanning 2 Availability Zones (`ap-southeast-1a/1b`) with **2 Public Subnets** (`10.0.1.0/24`, `10.0.2.0/24`) attached to an Internet Gateway and **2 Private Subnets** (`10.0.11.0/24`, `10.0.12.0/24`) with no outbound internet route, ready for Multi-AZ expansion.
- **AWS IAM (Global)**: Separates **3 Execution/Instance Roles** following least privilege (`goldpulse-prod-ec2-role`, `goldpulse-prod-lambda-cron-role`, `goldpulse-prod-scheduler-role`), scoped tightly to specific resource ARNs with zero static access keys.
- **Amazon EC2 + Elastic IP (`goldpulse-prod-ec2` — `t3.micro`, 20 GB encrypted EBS `gp3`)**: Runs Amazon Linux 2023, the Next.js 15 Standalone Docker container, and Nginx Reverse Proxy (only TCP `80/443` open, port `22` closed), enforcing **IMDSv2** (`HttpTokens: required`) and provisioning 2 GB Swap.
- **Amazon ECR (`goldpulse-web`)**: Private container registry storing the \~90.23 MB image with **Scan on Push**, `AES256` encryption, and a **Lifecycle Policy** retaining at most 5 images.
- **Amazon RDS for PostgreSQL 16.16 (`goldpulse-prod-db` — `db.t4g.micro` Graviton)**: Hosted in a Private DB Subnet Group (`PubliclyAccessible: false`), 20 GB KMS-encrypted `gp3` volume, `rds-sg` allowing port `5432` strictly from `ec2-sg`, and 1-day Automated Backups (Free Tier compatible, parameterized up to 7–35 days).
- **AWS Systems Manager (Parameter Store & Session Manager)**: Stores 9 parameters under `/goldpulse/prod/*` (5 KMS-encrypted `SecureString`: `DATABASE_URL`, `DIRECT_URL`, `JWT_SECRET`, `CRON_SECRET`, `GEMINI_API_KEY` + 4 runtime `String` configs); Session Manager completely replaces SSH port 22.
- **Amazon EventBridge Scheduler**: Runs **6 independent cron schedules** (`crawl-gold`, `crawl-coffee`, `crawl-news`, `digest-morning`, `digest-evening`, `retention-rollup`) configured with `MaximumRetryAttempts: 2`.
- **AWS Lambda (`goldpulse-prod-cron-trigger` — Node.js 20.x, 128 MB, 30s)**: Reads and caches `CRON_SECRET` from SSM (5-minute TTL), validates paths against an SSRF allowlist, and calls `POST /api/cron/*` on EC2 with `Bearer` authentication.
- **Amazon SQS (`goldpulse-prod-cron-dlq`)**: Dead-Letter Queue (14-day retention, SQS Managed SSE enabled) capturing failed cron invocations after 2 retries for inspection and alerting.
- **Amazon CloudWatch**: Centralizes 2 Log Groups (`/goldpulse/prod/web`, `/aws/lambda/goldpulse-prod-cron-trigger`, 14-day retention), Logs Insights, and **3 Alarms** (`goldpulse-prod-ec2-status-failed`, `goldpulse-prod-lambda-cron-errors`, `goldpulse-prod-cron-dlq-messages`).
- **Amazon SNS (`goldpulse-prod-ops-alerts`)**: Delivers immediate operational alert emails to administrators whenever CloudWatch Alarms detect EC2, Lambda, or SQS DLQ failures.

### Alignment with AWS Well-Architected Framework (+ Sustainability)

| Pillar | Technical Practices Implemented in GoldPulse AWS |
|---|---|
| **Operational Excellence** | Layered IaC across **4 CloudFormation Stacks** (`Export/ImportValue`), automated deployment/cleanup (`deploy-ecr.sh`, `goldpulse-deploy.sh`, `cleanup-aws.sh`), structured JSON logging in CloudWatch Logs Insights, and GitHub Actions CI. |
| **Security** | 3 least-privilege IAM Roles; RDS in Private Subnets (`PubliclyAccessible: false`, SG-to-SG `5432`); 100% closed SSH port 22 (SSM Session Manager); mandatory IMDSv2; encrypted EBS/RDS/SQS/ECR; 5 SSM `SecureString` secrets; SSRF/CSRF/`401` guards. |
| **Reliability** | RDS Automated Backups + 2-AZ VPC foundation; Docker `--restart unless-stopped` + `HEALTHCHECK /api/health`; EventBridge Retry (2×) + SQS DLQ (14 days); 3 CloudWatch Alarms → SNS Email; `Promise.allSettled` crawler fault isolation. |
| **Performance Efficiency** | Offloaded 6 cron jobs to Serverless Lambda (`AUTO_REFRESH_PRICES_INTERVAL_MS=0` on EC2); Next.js Standalone (\~90.23 MB); Nginx buffering disabled for SSE; 5-minute Lambda SSM secret cache; RDS Graviton ARM64 + `DailyPriceRollup`. |
| **Cost Optimization** | Total On-Demand **$37.27/month** (**\~$0.00 – $3.65/month** Free Tier), \~70.4% savings by eliminating NAT Gateway (-$32.85) & ALB (-$22); ECR max 5 images; 14-day CloudWatch Logs retention; AWS Budgets & full cleanup script. |
| **Sustainability** *(Checklist)* | Uses AWS Graviton ARM64 (`db.t4g.micro`), idle-free Serverless Lambda execution, right-sized `t3.micro` compute, and automated data/image/log retention policies to avoid storage waste. |

---

## 4. Technical Implementation & Empirical Verification

### 4 CloudFormation Stacks & 6 EventBridge Cron Schedules

| CloudFormation Template | Deployed Stack (`ap-southeast-1`) | Core Resources |
|---|---|---|
| `01-network-security.yaml` | `goldpulse-prod-01-network` | Custom VPC `10.0.0.0/16` (2 AZs), 2 Public + 2 Private Subnets, IGW, `ec2-sg` (`80/443`, no port 22), `rds-sg` (`5432` from `ec2-sg` only), EC2 IAM Role & Instance Profile |
| `02-database-ecr.yaml` | `goldpulse-prod-02-data` | Private RDS PostgreSQL `16.16` (`db.t4g.micro`, 20 GB `gp3` encrypted, 1-day Free Tier backup) & ECR `goldpulse-web` (`ScanOnPush`, max 5 images) |
| `03-compute-ec2.yaml` | `goldpulse-prod-03-compute` | EC2 `t3.micro` (+ 2 GB Swap, IMDSv2, encrypted EBS), Elastic IP, Nginx SSE Proxy, `/usr/local/bin/goldpulse-deploy.sh`, Log Group `/goldpulse/prod/web` |
| `04-scheduler-observability.yaml` | `goldpulse-prod-04-scheduler` | Lambda `cron-trigger` (Node.js 20), 6 EventBridge Schedules (`crawl-gold`, `crawl-coffee`, `crawl-news`, `digest-morning`, `digest-evening`, `retention-rollup`), SQS DLQ, 3 CloudWatch Alarms & SNS Topic |

### Real-World Verification Results on AWS Singapore (`ap-southeast-1`)

The table below summarizes live verification performed on the deployed `ap-southeast-1` environment alongside the automated test suite in the repository:

| Test Scenario | Execution Method | Observed Result | Verification Evidence |
|---|---|---|---|
| **Health Check & Private RDS** | `curl -s http://127.0.0.1:3000/api/health` via SSM Session Manager | HTTP `200 OK`, `"status": "ok"`, `"database": "up"`, verified connection to Private RDS PG 16.16 | `06-session-manager-health.jpg` |
| **Real-Time SSE Stream via Nginx** | `curl -N -H "Accept: text/event-stream" http://<EIP>/api/prices/stream` | Immediately emits `event: snapshot` and periodic heartbeats with zero Nginx buffering | Live Dashboard UI + `aws-infrastructure.test.ts` |
| **Lambda Cron Trigger Execution** | 6 EventBridge schedules & `aws lambda invoke` (`path: /api/cron/crawl`) | HTTP `200`, `"ok": true`, structured JSON logs in CloudWatch, gold/coffee prices updated in RDS | `07-eventbridge-schedules.jpg`, `07-lambda-function.jpg`, `08-cloudwatch-logs-insights.jpg` |
| **Security Verification (`401`)** | `curl -i -X POST http://<EIP>/api/cron/crawl` without `CRON_SECRET` | Request rejected with HTTP `401 Unauthorized` | `TESTING_AND_OBSERVABILITY.vi.md` |
| **SSRF Fault Injection → Alarm → SNS** | `aws lambda invoke` with disallowed path (`path: /api/admin/users`) | Blocked immediately with `FORBIDDEN_PATH` → Alarm `goldpulse-prod-lambda-cron-errors` transitioned `OK → In alarm` → delivered live SNS alert email → recovered to `OK` | `08-cloudwatch-alarm-history.jpg`, `08-sns-alarm-email.jpg` |
| **Automated Test Suite (Local & CI)** | `npm run lint`, `npm run typecheck`, `npm test` | **49/49 test suites (295 tests) PASS** (Web API, AI/Prediction, Crawler, Database, Lambda Cron & CloudFormation IaC) | `aws-infrastructure.test.ts`, `aws-lambda-cron.test.ts` |

---

## 5. Timeline & Milestones

- **Weeks 1 – 7 (AWS Foundations & Architecture Design)**: Completed hands-on labs across core AWS services (IAM, VPC, EC2/SSM, S3, RDS, ECR, Lambda, EventBridge, SQS/SNS, CloudWatch, cost optimization) and analyzed cloud migration requirements for GoldPulse (SSE + 6 scheduled jobs).
- **Week 8 (Application Hardening & Containerization)**: Optimized the multi-stage `Dockerfile` (`schema.postgresql.prisma`, `HEALTHCHECK`), added flexible HTTP/HTTPS environment flags (`COOKIE_SECURE`, `ENABLE_HTTPS_HEADERS`), implemented the Lambda Cron Trigger, and authored `aws-lambda-cron.test.ts`.
- **Week 9 (Live Deployment of 4 CloudFormation Stacks in `ap-southeast-1`)**: Provisioned VPC/SG/IAM, Private RDS PG 16.16 & ECR, EC2 `t3.micro` + 2 GB Swap + Nginx SSE, seeded 9 SSM Parameter Store entries, synced the Prisma schema via SSM Session Manager, deployed 6 EventBridge schedules + SQS DLQ + 3 CloudWatch Alarms → SNS Email, and resolved live deployment edge cases.
- **Weeks 10 – 12 (Cost Estimation, Bilingual Documentation, Demo & Cleanup)**: Created the AWS4 architecture diagram (draw.io), published the public AWS Pricing Calculator estimate ($37.27/month), recorded the live product demo video, finalized bilingual VI/EN documentation plus `FCAJ_WORKSHOP_SUMMARY.md` and the `.xml` architecture file, and executed `cleanup-aws.sh` to clean up all cloud resources.

---

## 6. Budget Estimation & Cost Optimization

- **Official AWS Pricing Calculator Link (Public Share)**: [GoldPulse AWS Workshop (ap-southeast-1)](https://calculator.aws/#/estimate?id=b924b1bc6c5d9fd45d6cd434011f56df9a455ddb)

![AWS Pricing Calculator — GoldPulse Monthly Cost in Asia Pacific (Singapore): $37.27/month](/images/goldpulse/aws-pricing-calculator.jpg)

The Singapore (`ap-southeast-1`) estimate models realistic individual/SME load with **200–500 daily users** (\~50–100 concurrent SSE connections at peak), **24/7 operation (730 hours/month)**, **10 GB Data Transfer Out/month**, **1,860 Lambda invocations/month** (6 EventBridge schedules, 128 MB RAM, 2s/run), **20 GB EBS `gp3`**, **20 GB RDS `gp3`**, and **< 1 GB CloudWatch Logs/month**. Actual billing depends on usage and each account's AWS Free Tier eligibility.

| AWS Service | Monthly Configuration in AWS Pricing Calculator | Estimate (USD/month) |
|---|---|---:|
| **Amazon EC2** *(+ EBS + Transfer)* | 1 × `t3.micro` (730h, 2 GB Swap), 20 GB EBS `gp3`, 10 GB Data Transfer Out | $11.56 |
| **Amazon VPC (Elastic IP)** | 1 × Public IPv4 attached to EC2 (`$0.005/hour` × 730h) | $3.65 |
| **Amazon RDS (PostgreSQL 16.16)** | 1 × `db.t4g.micro` Single-AZ (730h = $18.25) + 20 GB `gp3` ($2.76), 1-day Free Tier backup | $21.01 |
| **Amazon ECR** | 1 repository `goldpulse-web`, 0.5 GB storage (Lifecycle max 5 images) | $0.05 |
| **AWS Lambda** | `goldpulse-prod-cron-trigger` (128 MB, 2,000 ms, 1,860 invocations/month) | $0.00 |
| **Amazon EventBridge Scheduler** | 6 cron schedules (1,860 invocations/month, 1 KB payload) | $0.00 |
| **Amazon SQS (DLQ)** | 1 Standard Queue `goldpulse-prod-cron-dlq` (\~1,000 requests/month) | $0.00 |
| **AWS SSM & AWS IAM** | 9 Standard Parameters (5 `SecureString` + 4 `String`), Session Manager, 3 IAM Roles *(Always Free)* | $0.00 |
| **Amazon CloudWatch** | 2 Log Groups (14-day retention, 1 GB/month) + 3 Standard Alarms | $1.00 |
| **Amazon SNS (Email)** | 1 Topic `goldpulse-prod-ops-alerts` (\~100 alert emails/month) | $0.00 |
| **Monthly Total (On-Demand)** | **Full 24/7 Production Stack** *(First 12-month Free Tier: \~$0.00 – $3.65/month)* | **$37.27** |
| **12-Month Total (On-Demand)** | **Steady-state usage** *($0.00 upfront)* | **$447.24** |

### Cost Optimization Measures Applied
- **Eliminating NAT Gateway (-$32.85/month) & MVP ALB (-$22.00/month)**: Running Lambda outside the VPC to call `CRON_SECRET`-authenticated `/api/cron/*` endpoints and terminating HTTP directly with Nginx on EC2 — combined with right-sized `t3.micro` (+ 2 GB Swap) and Graviton `db.t4g.micro` — lowers On-Demand costs by roughly **70.4%** compared with a conventional architecture (\~$125.85/month). For long-term production, a 1-Year Compute Savings Plan + RDS Reserved Instance can reduce costs further to **\~$23.50 – $25.50/month**.
- **Automated storage lifecycle management**: ECR Lifecycle retains at most 5 images (\~450 MB), CloudWatch Logs expire after 14 days, and `/api/cron/retention` compacts raw price history into `DailyPriceRollup` to keep RDS storage comfortably under 20 GB.
- **Budget guardrails & thorough cleanup**: Tagged all 4 stacks with `Project=goldpulse` and `Environment=prod` for AWS Cost Explorer tracking, configured **AWS Budgets** ($5–$10) with 80%/100% alert thresholds, and provided `cleanup-aws.sh` to delete all 4 stacks in reverse order and empty ECR after demos (actual cost for a 3–5 day lab run is only **\~$0.00 – $2.50**).

---

## 7. Risk Assessment & Mitigation Strategies

| Risk | Impact | Probability | Implemented Mitigation Strategy |
|---|---|---|---|
| **HSTS & CSP `upgrade-insecure-requests` headers breaking CSS/JS over HTTP Elastic IP** | High | High | Parameterized `COOKIE_SECURE=false` and `ENABLE_HTTPS_HEADERS=false` in SSM; added `proxy_hide_header` and HTTP-compatible CSP rules in Nginx (`goldpulse.conf` & Stack 03). |
| **CloudFormation rollback during RDS creation on Free Tier (`BackupRetentionPeriod` & `EngineVersion`)** | High | Medium | Parameterized `DbEngineVersion` (default `'16.16'`) and `BackupRetentionPeriod` (default `1` day for Free Tier compatibility, easily raised to `7` on paid tiers) in Stack 02. |
| **RAM pressure on EC2 `t3.micro` (1 GiB) running Docker + Crawlers** | High | Medium | Automatically configured **2 GB Swap** in Stack 03 `UserData`, disabled in-process auto-refresh (`AUTO_REFRESH_PRICES_INTERVAL_MS=0`), and offloaded all 6 cron jobs to Serverless Lambda. |
| **Default Nginx buffering delaying or dropping SSE `/api/prices/stream`** | Medium | High | Configured a dedicated `location /api/prices/stream` block with `proxy_buffering off`, `proxy_cache off`, `proxy_read_timeout 3600s`, locked down by automated checks in `aws-infrastructure.test.ts`. |
| **Secret leakage or unauthorized access to `/api/cron/*` endpoints** | High | Low | Stored 5 secrets as KMS-encrypted `SecureString` in SSM Parameter Store, closed 100% of SSH port 22 (SSM Session Manager), enforced IMDSv2, required `Bearer CRON_SECRET` (`401`), and enforced an SSRF allowlist in Lambda. |
| **Unexpected post-workshop billing (forgotten RDS / unattached Elastic IP)** | High | Low | Removed NAT Gateway & ALB, configured AWS Budgets ($5–$10), executed `cleanup-aws.sh` to tear down all 4 stacks in reverse order, and verified empty `[]` results via AWS CLI. |

---

## 8. Expected & Achieved Outcomes

- **Empirical Verification Results:** All 4 CloudFormation Stacks (`01-network` → `04-scheduler`) deployed cleanly in `ap-southeast-1`, matching the architecture diagram 100%: `/api/health` returned `database: "up"` from Private RDS, SSE streamed smoothly through Nginx, all 6 EventBridge schedules executed reliably, unauthenticated cron calls returned `401`, and the `FORBIDDEN_PATH` fault-injection test triggered the CloudWatch Alarm and delivered a live Amazon SNS alert email. All 49 test suites (295 tests) passed.
- **Academic & Practical Value:** Delivered a 100% reproducible bilingual (Vietnamese–English) Hands-on AWS Workshop demonstrating how to balance real-time SSE performance, Private/Zero-SSH security, and \~70.4% cost optimization aligned with the **AWS Well-Architected Framework**, while preserving a 2-AZ VPC foundation for future production scaling to **Route 53 + ACM HTTPS + ALB/ASG + RDS Multi-AZ**.
