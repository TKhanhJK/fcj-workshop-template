---
title: "Điều kiện Tiên quyết"
date: 2026-12-21
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---

## 1. Tài khoản AWS & Quyền hạn IAM

- **Tài khoản AWS:** Đã bật MFA cho tài khoản root và thao tác qua một IAM User / IAM Identity Center riêng biệt.
- **Quyền IAM cần thiết:** Có quyền triển khai CloudFormation, VPC/EC2, RDS, ECR, Lambda, EventBridge Scheduler, SQS, SNS, SSM, CloudWatch và IAM (hỗ trợ `CAPABILITY_NAMED_IAM`) tại Region `ap-southeast-1`.
- **Kiểm soát ngân sách:** Khuyến nghị tạo sẵn **AWS Budgets Alarm** (ngưỡng $5 – $10) để kiểm soát chi phí ngay từ đầu.

## 2. Công cụ cài đặt trên máy cục bộ

- **AWS CLI v2:** Đã cài đặt và cấu hình credential với Region mặc định `ap-southeast-1`.
- **Docker Desktop:** Đang chạy và hỗ trợ build kiến trúc `--platform linux/amd64` tương thích Amazon Linux 2023 `x86_64`.
- **Công cụ dòng lệnh:** Git, Node.js 20+ và OpenSSL (có sẵn trên macOS/Linux hoặc Git Bash / WSL trên Windows).

```bash
# Kiểm tra nhanh AWS CLI và tải mã nguồn Workshop (nhánh aws-workshop)
aws --version
aws sts get-caller-identity

git clone -b aws-workshop https://github.com/TKhanhJK/GoldPulse-AWS-Workshop.git
cd GoldPulse-AWS-Workshop
```
