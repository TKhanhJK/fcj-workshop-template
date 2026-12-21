---
title: "Container, EC2, SSM & Serverless Cron"
date: 2026-12-21
weight: 4
chapter: false
pre: " <b> 5.4. </b> "
---

This section completes GoldPulse's compute and event-driven automation layers: building and pushing the Next.js 15 Standalone Docker image to Amazon ECR, deploying the EC2 Web Server + Nginx SSE Proxy (**Stack 03**), seeding 9 SSM Parameter Store values and starting the container via Zero-SSH SSM Session Manager, and deploying the Serverless Cron + Observability stack (**Stack 04**).

### Implementation Steps

1. [5.4.1. Build & Push Docker Image to Amazon ECR](5.4.1-ecr-docker/)
2. [5.4.2. Deploy EC2 Web Server, Elastic IP & Nginx SSE Proxy (Stack 03)](5.4.2-ec2-nginx-sse/)
3. [5.4.3. Seed SSM Parameter Store & Launch via SSM Session Manager](5.4.3-ssm-deploy/)
4. [5.4.4. Deploy Lambda, EventBridge (6 Jobs), SQS DLQ & Alarms (Stack 04)](5.4.4-lambda-eventbridge-alarms/)
