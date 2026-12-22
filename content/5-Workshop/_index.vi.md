---
title: "Workshop"
date: 2026-12-21
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

## Triển khai Nền tảng GoldPulse End-to-End trên AWS
**Kiến trúc Lai Tối ưu Chi phí: Amazon EC2 (Nginx SSE) + Private RDS PostgreSQL 16.16 + Serverless Cron (EventBridge, Lambda, SQS DLQ) + CloudWatch/SNS tại `ap-southeast-1`**

| Thông số Workshop | Giá trị triển khai thực tế |
|---|---|
| **AWS Region** | `ap-southeast-1` (Asia Pacific - Singapore) |
| **Hạ tầng IaC** | 4 AWS CloudFormation Stacks phân tầng (tái lập 100%, dọn dẹp 1 lệnh) |
| **Dịch vụ AWS tích hợp** | 10 dịch vụ cốt lõi + AWS IAM (VPC, EC2 + EIP, ECR, RDS PostgreSQL 16.16, Lambda, EventBridge Scheduler, SQS DLQ, SSM Parameter Store & Session Manager, CloudWatch, SNS, IAM) |
| **Mã nguồn GitHub** | [https://github.com/TKhanhJK/GoldPulse-AWS-Workshop/tree/aws-workshop](https://github.com/TKhanhJK/GoldPulse-AWS-Workshop/tree/aws-workshop) |
| **AWS Pricing Calculator** | [GoldPulse AWS Workshop (ap-southeast-1)](https://calculator.aws/#/estimate?id=b924b1bc6c5d9fd45d6cd434011f56df9a455ddb) ($37.27/tháng On-Demand \| \~$0.00–$3.65/tháng Free Tier) |
| **Video Demo** | [Xem Video Demo hệ thống GoldPulse trên AWS (Google Drive)](https://drive.google.com/file/d/1CeLKEYnoqMYVeH1RjeORmffro1xcE315/view?usp=sharing) |
| **Thời lượng thực hành** | 45 – 60 phút (bao gồm dựng 4 stacks, kiểm thử và dọn dẹp tài nguyên) |

{{% notice info %}}
**Cấu trúc Mục 5:** 5.1 Tổng quan & Kiến trúc → 5.2 Điều kiện tiên quyết → 5.3 Hạ tầng Mạng, CSDL & ECR (5.3.1 – 5.3.2) → 5.4 Đóng gói Container, EC2, SSM & Serverless Cron (5.4.1 – 5.4.4) → 5.5 Kiểm thử, Giám sát, Chi phí & Demo → 5.6 Dọn dẹp tài nguyên (Clean up).
{{% /notice %}}

### Nội dung Workshop

1. [5.1. Tổng quan & Kiến trúc Workshop](5.1-workshop-overview/)
2. [5.2. Điều kiện Tiên quyết (Prerequisites)](5.2-prerequisite/)
3. [5.3. Hạ tầng Mạng, Bảo mật, CSDL Private & Amazon ECR](5.3-network-database/)
4. [5.4. Đóng gói Container, EC2, SSM & Serverless Cron](5.4-compute-serverless/)
5. [5.5. Kiểm thử, Giám sát, Dự toán Chi phí & Minh chứng Demo](5.5-testing-cost-demo/)
6. [5.6. Dọn dẹp Tài nguyên (Clean up)](5.6-cleanup/)
