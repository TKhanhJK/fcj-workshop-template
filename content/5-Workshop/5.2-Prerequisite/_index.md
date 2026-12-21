---
title: "Prerequisites"
date: 2026-12-21
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---

## 1. AWS Account & IAM Permissions

- **AWS Account:** MFA enabled on the root account, operating via a dedicated IAM User or IAM Identity Center profile.
- **Required IAM Permissions:** Permissions to provision CloudFormation, VPC/EC2, RDS, ECR, Lambda, EventBridge Scheduler, SQS, SNS, SSM, CloudWatch, and IAM (including `CAPABILITY_NAMED_IAM`) in Region `ap-southeast-1`.
- **Budget Guardrails:** Create an **AWS Budgets Alarm** ($5 – $10 threshold) up front to prevent unexpected charges.

## 2. Local Development Tools

- **AWS CLI v2:** Installed and configured with credentials targeting `ap-southeast-1` as the default region.
- **Docker Desktop:** Running and capable of building `--platform linux/amd64` images compatible with Amazon Linux 2023 `x86_64`.
- **CLI Utilities:** Git, Node.js 20+, and OpenSSL (available natively on macOS/Linux or via Git Bash / WSL on Windows).

```bash
# Verify AWS CLI and clone the Workshop repository (aws-workshop branch)
aws --version
aws sts get-caller-identity

git clone -b aws-workshop https://github.com/TKhanhJK/GoldPulse-AWS-Workshop.git
cd GoldPulse-AWS-Workshop
```
