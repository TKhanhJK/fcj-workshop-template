---
title: "Resource Cleanup"
date: 2026-12-21
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

To guarantee **zero unexpected charges** after completing the workshop and recording the demo video, delete all resources in reverse dependency order: **Stack 04 → Stack 03 → Empty ECR & Stack 02 → Stack 01 → SSM Parameters**.

## Option 1: Automated Cleanup Script (Recommended)

```bash
chmod +x infrastructure/scripts/cleanup-aws.sh
./infrastructure/scripts/cleanup-aws.sh ap-southeast-1 prod
```

## Option 2: Step-by-Step Manual Cleanup via AWS CLI

```bash
# Step 1: Delete Stack 04 (Lambda, EventBridge Scheduler, SQS DLQ, SNS, CloudWatch Alarms)
aws cloudformation delete-stack --region ap-southeast-1 --stack-name goldpulse-prod-04-scheduler
aws cloudformation wait stack-delete-complete --region ap-southeast-1 --stack-name goldpulse-prod-04-scheduler

# Step 2: Delete Stack 03 (EC2, Elastic IP, Web Log Group)
aws cloudformation delete-stack --region ap-southeast-1 --stack-name goldpulse-prod-03-compute
aws cloudformation wait stack-delete-complete --region ap-southeast-1 --stack-name goldpulse-prod-03-compute

# Step 3: Empty Amazon ECR before deleting Stack 02 (Private RDS + ECR)
IMAGE_IDS=$(aws ecr list-images --region ap-southeast-1 --repository-name goldpulse-web --query 'imageIds[*]' --output json)
aws ecr batch-delete-image --region ap-southeast-1 --repository-name goldpulse-web --image-ids "$IMAGE_IDS"
aws cloudformation delete-stack --region ap-southeast-1 --stack-name goldpulse-prod-02-data
aws cloudformation wait stack-delete-complete --region ap-southeast-1 --stack-name goldpulse-prod-02-data

# Step 4: Delete Stack 01 (VPC, Subnets, Security Groups, IAM Roles)
aws cloudformation delete-stack --region ap-southeast-1 --stack-name goldpulse-prod-01-network
aws cloudformation wait stack-delete-complete --region ap-southeast-1 --stack-name goldpulse-prod-01-network

# Step 5: Delete all SSM Parameter Store entries under /goldpulse/prod/
for name in $(aws ssm get-parameters-by-path --region ap-southeast-1 --path "/goldpulse/prod/" --query 'Parameters[*].Name' --output text); do
  aws ssm delete-parameter --region ap-southeast-1 --name "$name"
done
```

## Verify Zero Resources & Zero Cost (AWS CLI & Console)

```bash
# All 4 verification commands below MUST return empty arrays []
aws cloudformation list-stacks --region ap-southeast-1 --stack-status-filter CREATE_COMPLETE UPDATE_COMPLETE --query "StackSummaries[?starts_with(StackName, 'goldpulse')].StackName"
aws ec2 describe-addresses --region ap-southeast-1 --query "Addresses[*].PublicIp"
aws rds describe-db-instances --region ap-southeast-1 --query "DBInstances[?DBInstanceIdentifier=='goldpulse-prod-db'].DBInstanceIdentifier"
aws ssm get-parameters-by-path --region ap-southeast-1 --path "/goldpulse/prod/" --query "Parameters[*].Name"
```

- **EC2 → Instances & Elastic IPs:** No running `goldpulse-prod-ec2` instance and `0` unassociated Elastic IPs (billed at `$0.005/hour` if left unattached).
- **RDS → Databases & Snapshots:** No `goldpulse-prod-db` instance and all manual snapshots removed (if any).
- **ECR → Repositories:** The `goldpulse-web` repository is completely removed.
- **CloudWatch, EventBridge, SQS, SNS & SSM:** Both Log Groups, 3 Alarms, 6 Schedules, `goldpulse-prod-cron-dlq` queue, `goldpulse-prod-ops-alerts` SNS topic, and all `/goldpulse/prod/*` parameters are deleted.
