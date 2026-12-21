---
title: "Tổng quan & Kiến trúc"
date: 2026-12-21
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

Bài Workshop hướng dẫn triển khai hoàn chỉnh nền tảng **GoldPulse** (theo dõi giá Vàng & Cà phê Việt Nam thời gian thực qua Server-Sent Events, dự báo AI đa biến 7/14/30 ngày, quản lý danh mục đầu tư P&L, cảnh báo đa kênh và Trợ lý AI Gemini) lên AWS Region `ap-southeast-1` bằng **4 AWS CloudFormation Stacks** độc lập, tuân thủ 5 trụ cột của **AWS Well-Architected Framework**.

![Sơ đồ kiến trúc hệ thống GoldPulse trên AWS ap-southeast-1](/images/goldpulse/architecture-diagram.jpg)

*Hình 5.1: Sơ đồ kiến trúc hệ thống GoldPulse trên AWS `ap-southeast-1` (tự thiết kế bằng draw.io với bộ AWS4 Icons chính thức).*

## Chi tiết 10 Luồng Dữ liệu trên Sơ đồ Kiến trúc

1. **(1) Web & Realtime SSE:** Trình duyệt người dùng → Internet Gateway → EC2 Nginx (`80/443`, `proxy_buffering off` cho `/api/prices/stream`) → Next.js Standalone Container (`:3000`).
2. **(2) Truy vấn CSDL cô lập:** EC2 Container → Amazon RDS PostgreSQL 16.16 trong Private Subnet A (TCP `5432` SSL, chỉ cho phép từ `ec2-sg`).
3. **(3) Lập lịch Event-Driven:** 6 lịch Amazon EventBridge Scheduler kích hoạt AWS Lambda `goldpulse-prod-cron-trigger`.
4. **(4) Lấy bí mật Cron an toàn:** AWS Lambda đọc và cache 5 phút tham số `/goldpulse/prod/CRON_SECRET` (`SecureString`) từ SSM Parameter Store.
5. **(5) Kích hoạt thu thập định kỳ:** Lambda gửi `POST /api/cron/*` kèm `Authorization: Bearer <CRON_SECRET>` tới EC2 → EC2 thu thập giá vàng/cà phê/tin tức từ nguồn ngoài → lưu Private RDS & phát SSE.
6. **(6) Chống mất tác vụ (DLQ):** Sự kiện cron lỗi sau 2 lần retry được chuyển vào Amazon SQS `goldpulse-prod-cron-dlq` (lưu 14 ngày, bật SSE) và ghi metric DLQ Depth lên CloudWatch.
7. **(7) Tải Container Image:** EC2 dùng IAM Role để `docker pull` image `goldpulse-web:latest` (\~90,23 MB) từ Amazon ECR.
8. **(8) Quản trị Zero-SSH & Cấu hình động:** EC2 lấy 9 tham số cấu hình từ SSM Parameter Store khi deploy; quản trị viên truy cập EC2 qua SSM Session Manager (đóng 100% port 22 SSH).
9. **(9) Gom log & metric tập trung:** Docker (`--log-driver=awslogs`) và Lambda đẩy log JSON về 2 CloudWatch Log Groups (retention 14 ngày).
10. **(10) Cảnh báo vận hành tự động:** 3 CloudWatch Alarms (`EC2 StatusCheckFailed`, `Lambda Errors`, `SQS DLQ Visible Messages`) kích hoạt Amazon SNS `goldpulse-prod-ops-alerts` gửi email cảnh báo tới quản trị viên.

## Phân tầng 4 AWS CloudFormation Stacks

| Thứ tự | Tên Stack | File Template | Tài nguyên chính được khởi tạo |
|---|---|---|---|
| **1** | `goldpulse-prod-01-network` | `01-network-security.yaml` | Custom VPC (`10.0.0.0/16`, 2 AZs), 2 Public + 2 Private Subnets, IGW, `ec2-sg` (`80/443`), `rds-sg` (`5432`), EC2 IAM Role & Profile |
| **2** | `goldpulse-prod-02-data` | `02-database-ecr.yaml` | Private RDS PostgreSQL 16.16 (`db.t4g.micro`, 20 GB `gp3` KMS encrypted, 1-day backup), DB Subnet Group, ECR `goldpulse-web` |
| **3** | `goldpulse-prod-03-compute` | `03-compute-ec2.yaml` | EC2 `t3.micro` (+ 2 GB Swap, IMDSv2, EBS encrypted), Elastic IP, Nginx SSE Proxy, `/usr/local/bin/goldpulse-deploy.sh`, Web Log Group |
| **4** | `goldpulse-prod-04-scheduler` | `04-scheduler-observability.yaml` | Lambda `cron-trigger` (Node.js 20), 6 EventBridge Schedules, SQS DLQ, 3 CloudWatch Alarms & SNS Topic |
