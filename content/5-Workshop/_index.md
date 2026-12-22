---
title: "Workshop"
date: 2026-12-21
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

## End-to-End Deployment of the GoldPulse Platform on AWS
**Cost-Optimized Hybrid Architecture: Amazon EC2 (Nginx SSE) + Private RDS PostgreSQL 16.16 + Serverless Cron (EventBridge, Lambda, SQS DLQ) + CloudWatch/SNS in `ap-southeast-1`**

| Workshop Metadata | Deployed Configuration |
|---|---|
| **AWS Region** | `ap-southeast-1` (Asia Pacific - Singapore) |
| **Infrastructure as Code** | 4 Layered AWS CloudFormation Stacks (100% reproducible, 1-command cleanup) |
| **Integrated AWS Services** | 10 core services + AWS IAM (VPC, EC2 + EIP, ECR, RDS PostgreSQL 16.16, Lambda, EventBridge Scheduler, SQS DLQ, SSM Parameter Store & Session Manager, CloudWatch, SNS, IAM) |
| **GitHub Repository** | [https://github.com/TKhanhJK/GoldPulse-AWS-Workshop/tree/aws-workshop](https://github.com/TKhanhJK/GoldPulse-AWS-Workshop/tree/aws-workshop) |
| **AWS Pricing Calculator** | [GoldPulse AWS Workshop (ap-southeast-1)](https://calculator.aws/#/estimate?id=b924b1bc6c5d9fd45d6cd434011f56df9a455ddb) ($37.27/month On-Demand \| \~$0.00–$3.65/month Free Tier) |
| **Demo Video** | [Watch GoldPulse AWS Live Demo Video (Google Drive)](https://drive.google.com/file/d/1CeLKEYnoqMYVeH1RjeORmffro1xcE315/view?usp=sharing) |
| **Estimated Duration** | 45 – 60 minutes (including provisioning 4 stacks, verification, and resource cleanup) |

{{% notice info %}}
**Section 5 Structure:** 5.1 Overview & Architecture → 5.2 Prerequisites → 5.3 Network, Private DB & ECR (5.3.1 – 5.3.2) → 5.4 Containerization, EC2, SSM & Serverless Cron (5.4.1 – 5.4.4) → 5.5 Testing, Monitoring, Cost & Demo → 5.6 Resource Cleanup.
{{% /notice %}}

### Workshop Contents

1. [5.1. Workshop Overview & Architecture](5.1-workshop-overview/)
2. [5.2. Prerequisites](5.2-prerequisite/)
3. [5.3. Network, Security, Private RDS & Amazon ECR](5.3-network-database/)
4. [5.4. Containerization, EC2, SSM & Serverless Cron](5.4-compute-serverless/)
5. [5.5. Testing, Observability, Cost Estimation & Demo Evidence](5.5-testing-cost-demo/)
6. [5.6. Resource Cleanup](5.6-cleanup/)
