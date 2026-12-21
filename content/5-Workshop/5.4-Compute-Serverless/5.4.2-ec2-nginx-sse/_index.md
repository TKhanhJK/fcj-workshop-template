---
title: "EC2 Web Server & Nginx SSE (Stack 03)"
date: 2026-12-21
weight: 2
chapter: false
pre: " <b> 5.4.2 </b> "
---

Stack 03 provisions an **EC2 `t3.micro`** instance (latest Amazon Linux 2023, mandatory **IMDSv2**, encrypted 20 GB `gp3` EBS volume), automatically configures **2 GB Swap** in `UserData`, associates a static **Elastic IP**, configures **Nginx Reverse Proxy** with buffering disabled specifically for `/api/prices/stream` (SSE), creates CloudWatch Log Group `/goldpulse/prod/web` (14-day retention), and installs `/usr/local/bin/goldpulse-deploy.sh`.

```bash
aws cloudformation deploy \
  --region ap-southeast-1 \
  --stack-name goldpulse-prod-03-compute \
  --template-file infrastructure/cloudformation/03-compute-ec2.yaml \
  --parameter-overrides InstanceType=t3.micro

EIP=$(aws cloudformation describe-stacks \
  --region ap-southeast-1 \
  --stack-name goldpulse-prod-03-compute \
  --query "Stacks[0].Outputs[?OutputKey=='ElasticIpAddress'].OutputValue" \
  --output text)
echo "App URL: http://$EIP"
```

{{% notice note %}}
**UserData Bootstrap Note:** Wait **1–2 minutes** after Stack 03 reaches `CREATE_COMPLETE` so EC2 finishes installing Docker, configuring Nginx, and creating the 2 GB Swap file before running the deployment script in the next step.
{{% /notice %}}
