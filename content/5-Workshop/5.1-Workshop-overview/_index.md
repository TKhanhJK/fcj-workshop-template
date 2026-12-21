---
title: "Overview & Architecture"
date: 2026-12-21
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

This workshop guides you through deploying the complete **GoldPulse** platform (real-time Vietnam Gold & Coffee price tracking via Server-Sent Events, 7/14/30-day multivariate AI forecasting, P&L portfolio management, multi-channel alerts, and Gemini AI Assistant) to AWS Region `ap-southeast-1` using **4 layered AWS CloudFormation Stacks**, aligned with the 5 pillars of the **AWS Well-Architected Framework**.

![GoldPulse System Architecture on AWS ap-southeast-1](/images/goldpulse/architecture-diagram.jpg)

*Figure 5.1: GoldPulse system architecture on AWS `ap-southeast-1` (authored in draw.io using official AWS4 Icons).*

## 10 Data Flows Across the Architecture

1. **(1) Web & Realtime SSE:** User browser → Internet Gateway → EC2 Nginx (`80/443`, `proxy_buffering off` for `/api/prices/stream`) → Next.js Standalone Container (`:3000`).
2. **(2) Isolated Database Queries:** EC2 Container → Amazon RDS PostgreSQL 16.16 inside Private Subnet A (TCP `5432` SSL, allowed strictly from `ec2-sg`).
3. **(3) Event-Driven Scheduling:** 6 Amazon EventBridge Scheduler schedules invoke AWS Lambda `goldpulse-prod-cron-trigger`.
4. **(4) Secure Cron Secret Retrieval:** AWS Lambda reads and caches `/goldpulse/prod/CRON_SECRET` (`SecureString`) from SSM Parameter Store with a 5-minute TTL.
5. **(5) Scheduled Ingestion Trigger:** Lambda sends `POST /api/cron/*` with `Authorization: Bearer <CRON_SECRET>` to EC2 → EC2 crawls gold/coffee/news feeds → persists to Private RDS & broadcasts SSE updates.
6. **(6) Dead-Letter Protection (DLQ):** Failed cron events after 2 retries route to Amazon SQS `goldpulse-prod-cron-dlq` (14-day retention, SSE enabled) and emit DLQ Depth metrics to CloudWatch.
7. **(7) Container Image Pull:** EC2 uses its IAM Role to `docker pull` `goldpulse-web:latest` (\~90.23 MB) from Amazon ECR.
8. **(8) Zero-SSH Admin & Dynamic Config:** EC2 fetches 9 runtime parameters from SSM Parameter Store on deploy; operators connect via SSM Session Manager (100% closed SSH port 22).
9. **(9) Centralized Logging & Metrics:** Docker (`--log-driver=awslogs`) and Lambda stream structured JSON logs to 2 CloudWatch Log Groups (14-day retention).
10. **(10) Automated Operational Alerting:** 3 CloudWatch Alarms (`EC2 StatusCheckFailed`, `Lambda Errors`, `SQS DLQ Visible Messages`) trigger Amazon SNS `goldpulse-prod-ops-alerts` to deliver email notifications to administrators.

## 4 Layered AWS CloudFormation Stacks

| Order | Stack Name | Template File | Core Resources Provisioned |
|---|---|---|---|
| **1** | `goldpulse-prod-01-network` | `01-network-security.yaml` | Custom VPC (`10.0.0.0/16`, 2 AZs), 2 Public + 2 Private Subnets, IGW, `ec2-sg` (`80/443`), `rds-sg` (`5432`), EC2 IAM Role & Profile |
| **2** | `goldpulse-prod-02-data` | `02-database-ecr.yaml` | Private RDS PostgreSQL 16.16 (`db.t4g.micro`, 20 GB `gp3` KMS encrypted, 1-day backup), DB Subnet Group, ECR `goldpulse-web` |
| **3** | `goldpulse-prod-03-compute` | `03-compute-ec2.yaml` | EC2 `t3.micro` (+ 2 GB Swap, IMDSv2, EBS encrypted), Elastic IP, Nginx SSE Proxy, `/usr/local/bin/goldpulse-deploy.sh`, Web Log Group |
| **4** | `goldpulse-prod-04-scheduler` | `04-scheduler-observability.yaml` | Lambda `cron-trigger` (Node.js 20), 6 EventBridge Schedules, SQS DLQ, 3 CloudWatch Alarms & SNS Topic |
