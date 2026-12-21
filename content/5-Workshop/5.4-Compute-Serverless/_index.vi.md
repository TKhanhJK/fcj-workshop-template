---
title: "Container, EC2, SSM & Serverless Cron"
date: 2026-12-21
weight: 4
chapter: false
pre: " <b> 5.4. </b> "
---

Phần này hoàn thiện toàn bộ tầng tính toán và tự động hóa sự kiện của GoldPulse: đóng gói Docker image Next.js 15 Standalone lên Amazon ECR, triển khai EC2 Web Server + Nginx SSE Proxy (**Stack 03**), nạp 9 tham số SSM Parameter Store & khởi chạy không SSH qua SSM Session Manager, và triển khai tầng Serverless Cron + Giám sát (**Stack 04**).

### Các bước thực hiện

1. [5.4.1. Build & Push Docker Image lên Amazon ECR](5.4.1-ecr-docker/)
2. [5.4.2. Triển khai EC2 Web Server, Elastic IP & Nginx SSE Proxy (Stack 03)](5.4.2-ec2-nginx-sse/)
3. [5.4.3. Nạp SSM Parameter Store & Khởi chạy qua SSM Session Manager](5.4.3-ssm-deploy/)
4. [5.4.4. Triển khai Lambda, EventBridge (6 Jobs), SQS DLQ & Alarms (Stack 04)](5.4.4-lambda-eventbridge-alarms/)
