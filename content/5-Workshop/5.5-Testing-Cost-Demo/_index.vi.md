---
title: "Kiểm thử, Giám sát, Chi phí & Demo"
date: 2026-12-21
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
---

## 1. Kiểm thử End-to-End API, SSE & Bảo mật (`401`)

```bash
# 1. Kiểm tra Health check & kết nối Private RDS PostgreSQL
curl -s http://<EIP>/api/health | jq .

# 2. Kiểm tra dữ liệu giá vàng & giá cà phê mới nhất
curl -s http://<EIP>/api/prices/latest | jq '.data[0]'
curl -s http://<EIP>/api/coffee/latest | jq '.data[0]'

# 3. Kịch bản bảo mật: gọi /api/cron/crawl KHÔNG có CRON_SECRET -> bắt buộc trả 401 Unauthorized
curl -i -X POST http://<EIP>/api/cron/crawl

# 4. Kiểm tra luồng Realtime SSE qua Nginx (nhận ngay event: snapshot không bị buffering)
curl -N -H "Accept: text/event-stream" http://<EIP>/api/prices/stream
```

## 2. Kiểm thử Lambda & Tiêm lỗi SSRF kích hoạt CloudWatch Alarm → Email SNS

```bash
# Kích hoạt Lambda hợp lệ (mô phỏng EventBridge Scheduler) -> kỳ vọng statusCode: 200, ok: true
aws lambda invoke \
  --region ap-southeast-1 \
  --function-name goldpulse-prod-cron-trigger \
  --cli-binary-format raw-in-base64-out \
  --payload '{"jobName":"manual-test-crawl","path":"/api/cron/crawl","method":"POST"}' \
  response.json && cat response.json

# Tiêm lỗi chống SSRF (đường dẫn ngoài allowlist) -> Lambda ném FORBIDDEN_PATH -> kích hoạt Alarm & SNS Email
aws lambda invoke \
  --region ap-southeast-1 \
  --function-name goldpulse-prod-cron-trigger \
  --cli-binary-format raw-in-base64-out \
  --payload '{"jobName":"ssrf-test","path":"/api/admin/users","method":"POST"}' \
  error_resp.json && cat error_resp.json
```

**Giám sát tập trung:** Truy vấn đồng thời 2 Log Groups (`/goldpulse/prod/web` và `/aws/lambda/goldpulse-prod-cron-trigger`) trong **CloudWatch Logs Insights**:

```text
fields @timestamp, @logStream, @message
| filter @message like /goldpulse-lambda-cron|HEALTH|ERROR/
| sort @timestamp desc
| limit 30
```

![AWS Console — CloudWatch Logs Insights gom log tập trung từ EC2 Docker và AWS Lambda](/images/goldpulse/08-cloudwatch-logs-insights.jpg)

*Hình 5.14: AWS Console — CloudWatch Logs Insights gom log tập trung từ EC2 Docker (`awslogs`) và AWS Lambda.*

![AWS Console — CloudWatch Alarm History của goldpulse-prod-lambda-cron-errors](/images/goldpulse/08-cloudwatch-alarm-history.jpg)

*Hình 5.15: AWS Console — CloudWatch Alarm History của `goldpulse-prod-lambda-cron-errors` (`OK → In alarm → Executed SNS → OK`).*

![Minh chứng thực tế — Email cảnh báo nhận được từ Amazon SNS khi kích hoạt bài test FORBIDDEN_PATH](/images/goldpulse/08-sns-alarm-email.jpg)

*Hình 5.16: Minh chứng thực tế — Email cảnh báo nhận được từ Amazon SNS khi kích hoạt bài test `FORBIDDEN_PATH`.*

## 3. Dự toán & Tối ưu Chi phí (AWS Pricing Calculator)

- **Link công khai AWS Pricing Calculator (`ap-southeast-1`):** [GoldPulse AWS Workshop (ap-southeast-1)](https://calculator.aws/#/estimate?id=b924b1bc6c5d9fd45d6cd434011f56df9a455ddb) *(Ước tính ngày 20/12/2026: **$37.27/tháng** On-Demand, **$447.24/năm**, trả trước $0.00; AWS Free Tier 12 tháng đầu chỉ **\~$0.00 – $3.65/tháng**).*

![AWS Pricing Calculator — Tổng dự toán chi phí GoldPulse tại Asia Pacific (Singapore)](/images/goldpulse/aws-pricing-calculator.jpg)

*Hình 5.17: AWS Pricing Calculator — Tổng dự toán chi phí GoldPulse tại Asia Pacific (Singapore): $37.27/tháng ($447.24/năm).*

| Dịch vụ AWS | Cấu hình triển khai thực tế (`ap-southeast-1`) | On-Demand/tháng | Free Tier (12 tháng) |
|---|---|---:|---:|
| **Amazon EC2 (+ EBS + Transfer)** | 1 × `t3.micro` (730h, 2 GB Swap), 20 GB EBS `gp3`, 10 GB Data Transfer Out | $11.56 | $0.00 |
| **Amazon VPC (Elastic IP)** | 1 × Public IPv4 gắn vào EC2 (`$0.005/giờ` × 730h) | $3.65 | $0.00 – $3.65 |
| **Amazon RDS (PostgreSQL 16.16)** | 1 × `db.t4g.micro` (730h = $18.25) + 20 GB `gp3` ($2.76), backup 1 ngày | $21.01 | $0.00 |
| **Amazon ECR** | 1 repository `goldpulse-web`, 0.5 GB (Lifecycle giữ tối đa 5 images) | $0.05 | $0.00 |
| **Amazon CloudWatch** | 2 Log Groups (retention 14 ngày, <1 GB/tháng) + 3 Alarms | $1.00 | $0.00 |
| **Lambda, EventBridge, SQS, SSM, SNS, IAM** | 6 lịch cron (1.860 lượt/tháng), SQS DLQ, 9 SSM Standard params, SNS Email, 3 Roles | $0.00 | $0.00 |
| **TỔNG CỘNG ƯỚC TÍNH (24/7)** | **Giảm \~70,4% so với kiến trúc phổ thông ALB + NAT Gateway (\~$125.85/tháng)** | **$37.27/tháng** | **\~$0.00 – $3.65/tháng** |

## 4. Xử lý Sự cố Thực tế (Troubleshooting) & Minh chứng Demo

| Hiện tượng lỗi gặp phải | Nguyên nhân gốc rễ | Giải pháp đã triển khai |
|---|---|---|
| **Trang web `http://<EIP>` bị vỡ CSS/JS** | Header HSTS và CSP `upgrade-insecure-requests` lúc build ép trình duyệt gọi HTTPS | Đặt `COOKIE_SECURE=false`, `ENABLE_HTTPS_HEADERS=false` trong SSM và thêm `proxy_hide_header` + CSP HTTP trong Nginx Stack 03. |
| **Stack 02 lỗi khi tạo RDS trên Free Tier** | `BackupRetentionPeriod > 1` hoặc phiên bản Postgres không khớp danh sách hỗ trợ | Tham số hóa `DbEngineVersion=16.16` và `BackupRetentionPeriod=1` (mặc định Free Tier, nâng lên 7 khi trả phí). |
| **Áp lực RAM 1 GiB trên EC2 `t3.micro`** | Chạy đồng thời Docker Next.js, Nginx và tác vụ crawl | Tự tạo **2 GB Swap** trong `UserData` Stack 03, đặt `AUTO_REFRESH_PRICES_INTERVAL_MS=0` và tách 6 cron sang Lambda. |
| **Xóa Stack 02 lỗi `RepositoryNotEmptyException`** | Amazon ECR vẫn còn các Docker image bên trong | Dọn rỗng image trong `goldpulse-web` (hoặc dùng `cleanup-aws.sh`) trước khi xóa Stack 02. |

{{% notice info %}}
**Minh chứng Sản phẩm & Kiểm thử Tự động:**
- **Video Demo (Google Drive):** [Xem Video Demo hệ thống GoldPulse trên AWS](https://drive.google.com/file/d/1CeLKEYnoqMYVeH1RjeORmffro1xcE315/view?usp=sharing)
- **Kiểm thử tự động trong repository** (`npm run lint`, `npm run typecheck`, `npm test`): **49/49 test suites (295 tests) PASS** gồm Web API, Crawler, Database, `aws-lambda-cron.test.ts` và `aws-infrastructure.test.ts`.
{{% /notice %}}
