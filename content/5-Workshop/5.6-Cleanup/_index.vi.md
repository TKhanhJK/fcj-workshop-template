---
title: "Dọn dẹp Tài nguyên"
date: 2026-12-21
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

Để đảm bảo **0 chi phí phát sinh ngoài ý muốn** sau khi hoàn tất bài Workshop và quay video Demo, hãy xóa toàn bộ tài nguyên theo đúng thứ tự ngược phụ thuộc: **Stack 04 → Stack 03 → Empty ECR & Stack 02 → Stack 01 → SSM Parameters**.

## Cách 1: Dọn dẹp tự động bằng Script (Khuyên dùng)

```bash
chmod +x infrastructure/scripts/cleanup-aws.sh
./infrastructure/scripts/cleanup-aws.sh ap-southeast-1 prod
```

## Cách 2: Dọn dẹp thủ công từng bước bằng AWS CLI

```bash
# Bước 1: Xóa Stack 04 (Lambda, EventBridge Scheduler, SQS DLQ, SNS, CloudWatch Alarms)
aws cloudformation delete-stack --region ap-southeast-1 --stack-name goldpulse-prod-04-scheduler
aws cloudformation wait stack-delete-complete --region ap-southeast-1 --stack-name goldpulse-prod-04-scheduler

# Bước 2: Xóa Stack 03 (EC2, Elastic IP, Web Log Group)
aws cloudformation delete-stack --region ap-southeast-1 --stack-name goldpulse-prod-03-compute
aws cloudformation wait stack-delete-complete --region ap-southeast-1 --stack-name goldpulse-prod-03-compute

# Bước 3: Dọn rỗng Amazon ECR rồi xóa Stack 02 (Private RDS + ECR)
IMAGE_IDS=$(aws ecr list-images --region ap-southeast-1 --repository-name goldpulse-web --query 'imageIds[*]' --output json)
aws ecr batch-delete-image --region ap-southeast-1 --repository-name goldpulse-web --image-ids "$IMAGE_IDS"
aws cloudformation delete-stack --region ap-southeast-1 --stack-name goldpulse-prod-02-data
aws cloudformation wait stack-delete-complete --region ap-southeast-1 --stack-name goldpulse-prod-02-data

# Bước 4: Xóa Stack 01 (VPC, Subnets, Security Groups, IAM Roles)
aws cloudformation delete-stack --region ap-southeast-1 --stack-name goldpulse-prod-01-network
aws cloudformation wait stack-delete-complete --region ap-southeast-1 --stack-name goldpulse-prod-01-network

# Bước 5: Xóa toàn bộ tham số SSM Parameter Store dưới /goldpulse/prod/
for name in $(aws ssm get-parameters-by-path --region ap-southeast-1 --path "/goldpulse/prod/" --query 'Parameters[*].Name' --output text); do
  aws ssm delete-parameter --region ap-southeast-1 --name "$name"
done
```

## Xác minh 0 Tài nguyên & 0 Chi phí (AWS CLI & Console)

```bash
# Tất cả 4 lệnh kiểm tra dưới đây bắt buộc trả về mảng rỗng []
aws cloudformation list-stacks --region ap-southeast-1 --stack-status-filter CREATE_COMPLETE UPDATE_COMPLETE --query "StackSummaries[?starts_with(StackName, 'goldpulse')].StackName"
aws ec2 describe-addresses --region ap-southeast-1 --query "Addresses[*].PublicIp"
aws rds describe-db-instances --region ap-southeast-1 --query "DBInstances[?DBInstanceIdentifier=='goldpulse-prod-db'].DBInstanceIdentifier"
aws ssm get-parameters-by-path --region ap-southeast-1 --path "/goldpulse/prod/" --query "Parameters[*].Name"
```

- **EC2 → Instances & Elastic IPs:** Không còn instance `goldpulse-prod-ec2` đang running và `0` Elastic IP bỏ trống (unassociated EIP bị tính `$0.005/giờ`).
- **RDS → Databases & Snapshots:** Không còn DB `goldpulse-prod-db` và đã xóa sạch manual snapshots (nếu có).
- **ECR → Repositories:** Repository `goldpulse-web` đã bị xóa hoàn toàn.
- **CloudWatch, EventBridge, SQS, SNS & SSM:** Đã xóa sạch 2 Log Groups, 3 Alarms, 6 Schedules, queue `goldpulse-prod-cron-dlq`, SNS topic `goldpulse-prod-ops-alerts` và toàn bộ `/goldpulse/prod/*`.
