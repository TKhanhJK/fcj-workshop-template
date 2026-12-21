---
title: "Hạ tầng Mạng, CSDL & ECR"
date: 2026-12-21
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
---

Phần này triển khai 2 stack nền tảng đầu tiên của hệ thống GoldPulse tại `ap-southeast-1`: tầng mạng/bảo mật cô lập (**Stack 01**) và tầng lưu trữ dữ liệu Private RDS + Container Registry ECR (**Stack 02**).

### Các bước thực hiện

1. [5.3.1. Triển khai Custom VPC, Security Groups & IAM Role (Stack 01)](5.3.1-vpc-security-iam/)
2. [5.3.2. Triển khai Private RDS PostgreSQL 16.16 & Amazon ECR (Stack 02)](5.3.2-rds-ecr/)
