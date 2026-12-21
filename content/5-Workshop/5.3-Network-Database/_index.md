---
title: "Network, Private DB & ECR"
date: 2026-12-21
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
---

This section deploys the first two foundational stacks of GoldPulse in `ap-southeast-1`: the isolated network/security layer (**Stack 01**) and the Private RDS PostgreSQL database + Amazon ECR container registry (**Stack 02**).

### Implementation Steps

1. [5.3.1. Deploy Custom VPC, Security Groups & IAM Role (Stack 01)](5.3.1-vpc-security-iam/)
2. [5.3.2. Deploy Private RDS PostgreSQL 16.16 & Amazon ECR (Stack 02)](5.3.2-rds-ecr/)
