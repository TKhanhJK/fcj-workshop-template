---
title: "Bản đề xuất"
date: 2026-12-21
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# Nền tảng Theo dõi Giá Vàng & Cà phê Thời gian thực, Dự báo AI và Cảnh báo Đa kênh trên AWS
**Kiến trúc Lai Tối ưu Chi phí kết hợp Amazon EC2 (Nginx SSE), Private RDS PostgreSQL và Serverless Cron (EventBridge + Lambda + SQS DLQ)**

## 1. Tóm tắt điều hành (Executive Summary)

Biến động giá **Vàng** (SJC, DOJI, PNJ, Bảo Tín Minh Châu, vàng thế giới XAU/USD) và **Cà phê** (Tây Nguyên: Đắk Lắk, Đắk Nông, Gia Lai, Lâm Đồng; sàn quốc tế London ICE Robusta & New York ICE Arabica) diễn ra liên tục trong ngày, nhưng dữ liệu trên thị trường hiện phân tán ở nhiều nguồn web và RSS khác nhau, thiếu chuẩn hóa lịch sử, thiếu cảnh báo tức thời và thiếu công cụ định giá danh mục tài sản. Trong khi đó, triển khai nền tảng web thời gian thực lên Cloud theo mô hình phổ thông (dùng Application Load Balancer, NAT Gateway cho Lambda riêng tư và cấu hình compute/database dư thừa) làm chi phí đội lên khoảng **\~$125.85/tháng**, không tối ưu cho quy mô sinh viên hoặc doanh nghiệp nhỏ.

Tại **`ap-southeast-1` (Singapore)**, hệ thống **GoldPulse** được triển khai trọn gói bằng **4 AWS CloudFormation Stacks**, tích hợp **10 dịch vụ AWS cốt lõi cùng AWS IAM**. Tầng web đóng gói ứng dụng **Next.js 15 Standalone** (\~90,23 MB/image) lưu trên **Amazon ECR** và chạy trong Docker trên **Amazon EC2 (`t3.micro` + 2 GB Swap)** sau **Nginx Reverse Proxy** cấu hình riêng cho kết nối **Server-Sent Events (SSE)**. Cơ sở dữ liệu **Amazon RDS for PostgreSQL 16.16 (`db.t4g.micro` Graviton)** được đặt cô lập hoàn toàn trong **Private Subnets**.

Toàn bộ **6 tác vụ định kỳ** (thu thập giá vàng, giá cà phê, tin tức AI Sentiment, gửi bản tin sáng/tối và nén lịch sử OHLC) được tách sang **Amazon EventBridge Scheduler** kích hoạt **AWS Lambda (`goldpulse-prod-cron-trigger`)**, có hàng đợi lỗi **Amazon SQS Dead-Letter Queue** bảo vệ. Mọi thông tin nhạy cảm lưu dạng `SecureString` trong **AWS SSM Parameter Store**, quản trị EC2 không mở SSH port 22 qua **SSM Session Manager**, và giám sát tập trung qua **Amazon CloudWatch Logs Insights + 3 Alarms → Amazon SNS Email**. Dữ liệu giá, dự báo định lượng và phản hồi từ Trợ lý AI chỉ phục vụ mục đích tham khảo thông tin, không cấu thành khuyến nghị đầu tư tài chính.

- **Video Demo (Google Drive)**: [Xem Video Demo hệ thống GoldPulse trên AWS](https://drive.google.com/file/d/1CeLKEYnoqMYVeH1RjeORmffro1xcE315/view?usp=sharing)
- **Mã nguồn triển khai AWS (GitHub)**: [https://github.com/TKhanhJK/GoldPulse-AWS-Workshop/tree/aws-workshop](https://github.com/TKhanhJK/GoldPulse-AWS-Workshop/tree/aws-workshop)

### Phạm vi triển khai theo từng phần của workshop

| Hạng mục | Nội dung triển khai thực tế |
|---|---|
| **Ứng dụng & Dữ liệu đa tài sản** | Phát triển Monorepo Next.js 15 + Prisma + Crawler đa nguồn (SJC, DOJI, PNJ, BTMC, Cà phê Tây Nguyên/ICE, RSS tin tức), Dự báo AI Damped Holt (7/14/30 ngày), Danh mục P&L, Cảnh báo giá thông minh và Trợ lý AI Gemini. |
| **Đóng gói Container & IaC** | Chuẩn hóa multi-stage `Dockerfile` (`schema.postgresql.prisma`, `HEALTHCHECK`), thiết kế 4 CloudFormation Stacks (`01-network` → `04-scheduler`), cấu hình Nginx SSE Proxy (`proxy_buffering off`), viết script `deploy-ecr.sh` và `cleanup-aws.sh`. |
| **Triển khai AWS & Bảo mật** | Cô lập RDS PostgreSQL 16.16 trong Private Subnets, thiết lập 3 IAM Roles Least Privilege, đóng 100% SSH port 22 (dùng SSM Session Manager), nạp 9 tham số SSM Parameter Store và viết Lambda `cron-trigger` chống SSRF. |
| **Giám sát, Kiểm thử & Tài liệu** | Thiết lập CloudWatch Logs Insights, 3 Alarms + SNS Email, thực hiện bài kiểm thử lỗi (`FORBIDDEN_PATH`), tự vẽ sơ đồ kiến trúc AWS4 (draw.io), lập bảng dự toán AWS Pricing Calculator, hoàn thiện 49 test suites (295 tests) và tài liệu song ngữ VI/EN. |

Toàn bộ các kịch bản kiểm thử API, SSE, bảo mật `401` và kích hoạt cảnh báo SNS được trình bày chi tiết tại [mục 5.5](../5-workshop/5.5-testing-cost-demo/). Với từng kịch bản, kết quả trên giao diện Web và CLI được đối chiếu trực tiếp với CloudWatch Logs Insights, lịch sử CloudWatch Alarm và email cảnh báo từ Amazon SNS.

**Liên hệ:** Tống Gia Khánh (`23110032@student.hcmute.edu.vn`).

---

## 2. Tuyên bố vấn đề (Problem Statement)

### Vấn đề hiện tại
- **Dữ liệu giá vàng & cà phê phân mảnh, thiếu phân tích và cảnh báo tức thời**: Nhà đầu tư cá nhân và thương lái nông sản phải tra cứu rời rạc nhiều trang web, không có lịch sử chuẩn hóa để so sánh chênh lệch nội – ngoại (SJC vs XAU/USD, Tây Nguyên vs Robusta London) hay nhận cảnh báo ngay khi giá chạm ngưỡng.
- **Nút thắt khi đưa ứng dụng Realtime đa tác vụ lên Cloud**:
  - Luồng cập nhật giá tức thời **Server-Sent Events (`/api/prices/stream`)** cần tiến trình Node.js duy trì kết nối HTTP dài hạn và Event Bus trong bộ nhớ — không phù hợp với môi trường Serverless có giới hạn timeout ngắn, đồng thời dễ bị treo nếu Nginx bật bộ đệm mặc định.
  - **6 tác vụ định kỳ** (crawl giá vàng, giá cà phê, tin tức AI Sentiment, bản tin sáng/tối và nén dữ liệu lịch sử) ban đầu gắn với `vercel.json`, bị giới hạn tần suất trên gói miễn phí và thiếu cơ chế hàng đợi chống mất tác vụ (DLQ).
  - Triển khai theo mô hình truyền thống (ALB \~$22/tháng + NAT Gateway \~$32.85/tháng + EC2/RDS cấu hình lớn) làm chi phí vận hành vượt quá **\~$125.85/tháng**.
- **Rủi ro bảo mật và thiếu giám sát tập trung**: Để CSDL công khai ra Internet, mở SSH port 22, lưu mật khẩu/API Key trong mã nguồn hoặc thiếu log & cảnh báo lỗi tự động sẽ gây rủi ro vận hành khi có sự cố thật.

### Giải pháp đề xuất
Xây dựng kiến trúc lai hướng sự kiện trên AWS (`ap-southeast-1`) giải quyết trực tiếp từng nút thắt:
- **Compute ổn định cho SSE & tối ưu bộ nhớ `t3.micro`**: Đóng gói ứng dụng thành Next.js Standalone (\~90,23 MB) chạy trên **EC2 `t3.micro`** kèm **2 GB Swap** (tự động tạo trong `UserData`) và **Nginx Reverse Proxy** cấu hình chuyên biệt (`proxy_buffering off`, `proxy_cache off`, `proxy_read_timeout 3600s`) cho `/api/prices/stream`. Tắt cơ chế tự crawl ngầm trên EC2 (`AUTO_REFRESH_PRICES_INTERVAL_MS=0`) để dành toàn bộ tài nguyên phục vụ người dùng.
- **Cô lập hoàn toàn tầng CSDL (Private RDS)**: Triển khai **Amazon RDS for PostgreSQL 16.16 (`db.t4g.micro` Graviton)** trong **2 Private Subnets** (`PubliclyAccessible: false`, Private Route Table không có đường ra Internet); Security Group của RDS chỉ cho phép TCP `5432` SSL từ đúng Security Group của EC2.
- **Tách rời 6 tác vụ định kỳ không cần NAT Gateway**: **6 lịch Amazon EventBridge Scheduler** kích hoạt **AWS Lambda (`goldpulse-prod-cron-trigger`, Node.js 20, 128 MB)** chạy ngoài VPC. Lambda đọc và cache `CRON_SECRET` (5 phút) từ SSM Parameter Store, kiểm tra whitelist chống SSRF (`ALLOWED = ['/api/cron/', '/api/alerts/check']`), rồi gửi yêu cầu `POST /api/cron/*` kèm `Bearer CRON_SECRET` tới EC2. Sự kiện lỗi sau 2 lần thử được đẩy vào **SQS Dead-Letter Queue** (`goldpulse-prod-cron-dlq`).
- **Bảo mật Zero-SSH & Giám sát tự động**: Đóng 100% port 22 SSH, quản trị qua **SSM Session Manager**, bắt buộc **IMDSv2**, lưu 5 bí mật dạng `SecureString` trong SSM Parameter Store. Đẩy log Docker (`awslogs`) và Lambda về **CloudWatch Logs** (14 ngày), kết nối **3 CloudWatch Alarms** gửi email tức thời qua **Amazon SNS**.

### Lợi ích và Hiệu quả đầu tư (ROI)
- **Chi phí theo tải thực tế**: Với kịch bản vận hành 24/7 (200–500 người dùng/ngày, 1.860 lượt cron/tháng), **AWS Pricing Calculator** ước tính **$37.27/tháng** On-Demand (**\~$0.00 – $3.65/tháng** trong 12 tháng AWS Free Tier). So với kiến trúc phổ thông dùng ALB, NAT Gateway và compute/database lớn hơn (giả định khoảng **\~$125.85/tháng**), thiết kế này giúp **giảm khoảng 70,4% chi phí**.
- **Tự động dọn rác & kiểm soát ngân sách**: ECR Lifecycle chỉ giữ tối đa 5 images gần nhất, CloudWatch Logs lưu 14 ngày, cron `/api/cron/retention` gộp lịch sử giá thô thành `DailyPriceRollup` giữ dung lượng RDS dưới 20 GB, gắn Cost Allocation Tags (`Project=goldpulse`, `Environment=prod`), thiết lập **AWS Budgets** ($5–$10) và cung cấp script `cleanup-aws.sh` dọn sạch toàn bộ 4 stack.

---

## 3. Kiến trúc giải pháp (Solution Architecture)

![Kiến trúc Hệ thống GoldPulse trên AWS (ap-southeast-1 — EC2 + Lambda + RDS Private)](/images/goldpulse/architecture-diagram.jpg)

### Danh mục dịch vụ AWS sử dụng
- **Amazon VPC (`goldpulse-prod-vpc` — `10.0.0.0/16`, `ap-southeast-1`)**: Mạng riêng trải trên 2 Availability Zones (`ap-southeast-1a/1b`) gồm **2 Public Subnets** (`10.0.1.0/24`, `10.0.2.0/24`) nối Internet Gateway và **2 Private Subnets** (`10.0.11.0/24`, `10.0.12.0/24`) không có route ra Internet, sẵn sàng mở rộng Multi-AZ.
- **AWS IAM (Global)**: Tách biệt **3 Execution/Instance Roles** theo nguyên tắc đặc quyền tối thiểu (`goldpulse-prod-ec2-role`, `goldpulse-prod-lambda-cron-role`, `goldpulse-prod-scheduler-role`), phạm vi quyền khóa chặt theo từng ARN tài nguyên và không lưu Access Key tĩnh.
- **Amazon EC2 + Elastic IP (`goldpulse-prod-ec2` — `t3.micro`, 20 GB EBS `gp3` mã hóa)**: Chạy Amazon Linux 2023, Docker Container Next.js 15 Standalone và Nginx Reverse Proxy (chỉ mở TCP `80/443`, đóng port `22`), bắt buộc **IMDSv2** (`HttpTokens: required`) và tự tạo 2 GB Swap.
- **Amazon ECR (`goldpulse-web`)**: Private Container Registry lưu image \~90,23 MB, bật **Scan on Push**, mã hóa `AES256` và **Lifecycle Policy** tự động xóa image cũ (giữ tối đa 5 images).
- **Amazon RDS for PostgreSQL 16.16 (`goldpulse-prod-db` — `db.t4g.micro` Graviton)**: Đặt trong Private DB Subnet Group (`PubliclyAccessible: false`), ổ đĩa 20 GB `gp3` mã hóa KMS, `rds-sg` chỉ mở cổng `5432` cho đúng `ec2-sg`, Automated Backups 1 ngày (tương thích Free Tier, tham số hóa lên 7–35 ngày).
- **AWS Systems Manager (Parameter Store & Session Manager)**: Lưu 9 tham số dưới `/goldpulse/prod/*` (5 `SecureString` mã hóa KMS: `DATABASE_URL`, `DIRECT_URL`, `JWT_SECRET`, `CRON_SECRET`, `GEMINI_API_KEY` + 4 `String` cấu hình runtime); Session Manager thay thế hoàn toàn SSH port 22.
- **Amazon EventBridge Scheduler**: Chạy **6 lịch cron** độc lập (`crawl-gold`, `crawl-coffee`, `crawl-news`, `digest-morning`, `digest-evening`, `retention-rollup`), cấu hình `MaximumRetryAttempts: 2`.
- **AWS Lambda (`goldpulse-prod-cron-trigger` — Node.js 20.x, 128 MB, 30s)**: Đọc và cache `CRON_SECRET` từ SSM (TTL 5 phút), kiểm tra whitelist chống SSRF và gọi `POST /api/cron/*` có xác thực `Bearer` tới EC2.
- **Amazon SQS (`goldpulse-prod-cron-dlq`)**: Dead-Letter Queue (lưu 14 ngày, bật SQS Managed SSE) tiếp nhận các sự kiện cron thất bại sau 2 lần retry để điều tra và kích hoạt cảnh báo.
- **Amazon CloudWatch**: Tập trung 2 Log Groups (`/goldpulse/prod/web`, `/aws/lambda/goldpulse-prod-cron-trigger`, retention 14 ngày), Logs Insights và **3 Alarms** (`goldpulse-prod-ec2-status-failed`, `goldpulse-prod-lambda-cron-errors`, `goldpulse-prod-cron-dlq-messages`).
- **Amazon SNS (`goldpulse-prod-ops-alerts`)**: Gửi email cảnh báo vận hành tức thời tới quản trị viên ngay khi CloudWatch Alarm phát hiện sự cố trên EC2, Lambda hoặc SQS DLQ.

### Đối chiếu 5 Trụ cột AWS Well-Architected Framework (+ Sustainability)

| Trụ cột | Giải pháp kỹ thuật áp dụng trong GoldPulse AWS |
|---|---|
| **Operational Excellence** | IaC phân tầng **4 CloudFormation Stacks** (`Export/ImportValue`), tự động hóa deploy/cleanup (`deploy-ecr.sh`, `goldpulse-deploy.sh`, `cleanup-aws.sh`), structured JSON logging trên CloudWatch Logs Insights và CI GitHub Actions. |
| **Security** | 3 IAM Roles Least Privilege; RDS Private Subnet (`PubliclyAccessible: false`, SG-to-SG `5432`); đóng 100% port 22 SSH (dùng SSM Session Manager); bắt buộc IMDSv2; mã hóa EBS/RDS/SQS/ECR; 5 secrets `SecureString` trong SSM; chống SSRF/CSRF/`401` guard. |
| **Reliability** | RDS Automated Backups + nền VPC 2 AZs; Docker `--restart unless-stopped` + `HEALTHCHECK /api/health`; EventBridge Retry (2×) + SQS DLQ (14 ngày); 3 CloudWatch Alarms → SNS Email; crawler dùng `Promise.allSettled` cách ly lỗi từng nguồn. |
| **Performance Efficiency** | Tách 6 cron jobs sang Serverless Lambda (`AUTO_REFRESH_PRICES_INTERVAL_MS=0` trên EC2); Next.js Standalone (\~90,23 MB); Nginx tắt buffering cho SSE; Lambda cache SSM secret 5 phút; RDS Graviton ARM64 + `DailyPriceRollup`. |
| **Cost Optimization** | Tổng On-Demand **$37.27/tháng** (**\~$0.00 – $3.65/tháng** Free Tier), giảm \~70,4% nhờ bỏ NAT Gateway (-$32.85) & ALB (-$22); ECR max 5 images; CloudWatch Logs 14 ngày; AWS Budgets & script Clean-up triệt để. |
| **Sustainability** *(Checklist)* | Dùng chip AWS Graviton ARM64 (`db.t4g.micro`), Serverless Lambda không tiêu thụ tài nguyên khi nhàn rỗi, right-sizing `t3.micro` và chính sách retention tránh lưu trữ rác. |

---

## 4. Triển khai kỹ thuật & Kết quả thực nghiệm thực tế

### Cấu trúc 4 CloudFormation Stacks & 6 Lịch Cron EventBridge

| Stack CloudFormation | Tên Stack triển khai (`ap-southeast-1`) | Thành phần cốt lõi |
|---|---|---|
| `01-network-security.yaml` | `goldpulse-prod-01-network` | Custom VPC `10.0.0.0/16` (2 AZs), 2 Public + 2 Private Subnets, IGW, `ec2-sg` (`80/443`, không port 22), `rds-sg` (`5432` chỉ từ `ec2-sg`), EC2 IAM Role & Profile |
| `02-database-ecr.yaml` | `goldpulse-prod-02-data` | Private RDS PostgreSQL `16.16` (`db.t4g.micro`, 20 GB `gp3` encrypted, backup 1 ngày Free Tier) & ECR `goldpulse-web` (`ScanOnPush`, max 5 images) |
| `03-compute-ec2.yaml` | `goldpulse-prod-03-compute` | EC2 `t3.micro` (+ 2 GB Swap, IMDSv2, EBS encrypted), Elastic IP, Nginx SSE Proxy, `/usr/local/bin/goldpulse-deploy.sh`, Log Group `/goldpulse/prod/web` |
| `04-scheduler-observability.yaml` | `goldpulse-prod-04-scheduler` | Lambda `cron-trigger` (Node.js 20), 6 EventBridge Schedules (`crawl-gold`, `crawl-coffee`, `crawl-news`, `digest-morning`, `digest-evening`, `retention-rollup`), SQS DLQ, 3 CloudWatch Alarms & SNS Topic |

### Kết quả kiểm thử thực tế trên AWS tại Singapore (`ap-southeast-1`)

Bảng dưới ghi nhận kết quả kiểm chứng thực tế trên hạ tầng đã triển khai tại `ap-southeast-1` cùng bộ kiểm thử tự động trong repository:

| Kịch bản kiểm thử | Phương thức thực hiện | Kết quả thực tế ghi nhận | Minh chứng đối chiếu |
|---|---|---|---|
| **Health Check & Private RDS** | `curl -s http://127.0.0.1:3000/api/health` trong SSM Session Manager | HTTP `200 OK`, `"status": "ok"`, `"database": "up"`, kết nối thành công Private RDS PG 16.16 | `06-session-manager-health.jpg` |
| **Luồng Realtime SSE qua Nginx** | `curl -N -H "Accept: text/event-stream" http://<EIP>/api/prices/stream` | Trả ngay `event: snapshot` và heartbeat định kỳ không bị Nginx buffer | Giao diện Live Dashboard + `aws-infrastructure.test.ts` |
| **Kích hoạt Lambda Cron Trigger** | 6 lịch EventBridge tự chạy & `aws lambda invoke` (`path: /api/cron/crawl`) | HTTP `200`, `"ok": true`, log JSON đẩy về CloudWatch, giá vàng/cà phê cập nhật vào RDS | `07-eventbridge-schedules.jpg`, `07-lambda-function.jpg`, `08-cloudwatch-logs-insights.jpg` |
| **Kiểm thử bảo mật (`401`)** | `curl -i -X POST http://<EIP>/api/cron/crawl` không kèm `CRON_SECRET` | Hệ thống từ chối truy cập, trả HTTP `401 Unauthorized` | `TESTING_AND_OBSERVABILITY.vi.md` |
| **Tiêm lỗi SSRF → Alarm → SNS** | `aws lambda invoke` với đường dẫn ngoài allowlist (`path: /api/admin/users`) | Lambda chặn ngay với `FORBIDDEN_PATH` → Alarm `goldpulse-prod-lambda-cron-errors` chuyển `OK → In alarm` → gửi Email SNS thật → phục hồi `OK` | `08-cloudwatch-alarm-history.jpg`, `08-sns-alarm-email.jpg` |
| **Kiểm thử tự động (Local & CI)** | `npm run lint`, `npm run typecheck`, `npm test` | **49/49 test suites (295 tests) PASS** (Web API, AI/Prediction, Crawler, Database, Lambda Cron & CloudFormation IaC) | `aws-infrastructure.test.ts`, `aws-lambda-cron.test.ts` |

---

## 5. Lộ trình & Mốc triển khai (Timeline)

- **Tuần 1 – Tuần 7 (Nền tảng & Kiến trúc AWS)**: Thực hành các dịch vụ cốt lõi của AWS (IAM, VPC, EC2/SSM, S3, RDS, ECR, Lambda, EventBridge, SQS/SNS, CloudWatch, tối ưu chi phí) và phân tích yêu cầu đưa ứng dụng đa tài sản GoldPulse (SSE + 6 cron jobs) lên Cloud.
- **Tuần 8 (Chuẩn hóa Ứng dụng & Đóng gói Container)**: Tối ưu multi-stage `Dockerfile` với `schema.postgresql.prisma` và `HEALTHCHECK`, thêm biến môi trường HTTP/HTTPS linh hoạt (`COOKIE_SECURE`, `ENABLE_HTTPS_HEADERS`), xây dựng hàm Lambda Cron Trigger và bộ kiểm thử `aws-lambda-cron.test.ts`.
- **Tuần 9 (Triển khai thực tế 4 CloudFormation Stacks trên `ap-southeast-1`)**: Triển khai hoàn chỉnh VPC/SG/IAM, Private RDS PG 16.16 & ECR, EC2 `t3.micro` + 2 GB Swap + Nginx SSE, nạp 9 tham số SSM Parameter Store, đồng bộ Prisma schema qua SSM Session Manager, triển khai 6 lịch EventBridge + SQS DLQ + 3 CloudWatch Alarms → SNS Email và xử lý triệt để các sự cố phát sinh thực tế.
- **Tuần 10 – 12 (Dự toán Chi phí, Tài liệu song ngữ, Demo & Clean-up)**: Tự vẽ sơ đồ kiến trúc AWS4 (draw.io), hoàn thiện bảng dự toán công khai trên AWS Pricing Calculator ($37.27/tháng), quay video Demo sản phẩm live, hoàn thiện bộ tài liệu báo cáo song ngữ VI/EN cùng tệp nộp nhóm `FCAJ_WORKSHOP_SUMMARY.md` và file kiến trúc `.xml`, sau đó chạy `cleanup-aws.sh` dọn sạch tài nguyên.

---

## 6. Ước tính ngân sách & Tối ưu chi phí (Cost Estimation & Optimization)

- **Link AWS Pricing Calculator chính thức (Public Share)**: [GoldPulse AWS Workshop (ap-southeast-1)](https://calculator.aws/#/estimate?id=b924b1bc6c5d9fd45d6cd434011f56df9a455ddb)

![AWS Pricing Calculator — Tổng chi phí GoldPulse tại Asia Pacific (Singapore): $37.27/tháng](/images/goldpulse/aws-pricing-calculator.jpg)

Kịch bản dự toán tại Singapore (`ap-southeast-1`) mô phỏng tải thực tế quy mô cá nhân/SME với **200–500 người dùng/ngày** (\~50–100 kết nối SSE đồng thời vào giờ cao điểm), vận hành **24/7 (730 giờ/tháng)**, **10 GB Data Transfer Out/tháng**, **1.860 lượt chạy Lambda/tháng** (6 lịch EventBridge, 128 MB RAM, 2 giây/lượt), **20 GB EBS `gp3`**, **20 GB RDS `gp3`** và **< 1 GB CloudWatch Logs/tháng**. Phí thực trả tùy mức sử dụng và hạn mức AWS Free Tier của từng tài khoản.

| Dịch vụ AWS | Thông số ước tính / tháng trên AWS Pricing Calculator | Dự toán (USD/tháng) |
|---|---|---:|
| **Amazon EC2** *(+ EBS + Transfer)* | 1 × `t3.micro` (730h, 2 GB Swap), 20 GB EBS `gp3`, 10 GB Data Transfer Out | $11.56 |
| **Amazon VPC (Elastic IP)** | 1 × Public IPv4 gắn vào EC2 (`$0.005/giờ` × 730h) | $3.65 |
| **Amazon RDS (PostgreSQL 16.16)** | 1 × `db.t4g.micro` Single-AZ (730h = $18.25) + 20 GB `gp3` ($2.76), backup 1 ngày Free Tier | $21.01 |
| **Amazon ECR** | 1 repository `goldpulse-web`, 0.5 GB lưu trữ (Lifecycle giữ tối đa 5 images) | $0.05 |
| **AWS Lambda** | `goldpulse-prod-cron-trigger` (128 MB, 2.000 ms, 1.860 lượt/tháng) | $0.00 |
| **Amazon EventBridge Scheduler** | 6 lịch cron (1.860 invocations/tháng, payload 1 KB) | $0.00 |
| **Amazon SQS (DLQ)** | 1 Standard Queue `goldpulse-prod-cron-dlq` (\~1.000 requests/tháng) | $0.00 |
| **AWS SSM & AWS IAM** | 9 Standard Parameters (5 `SecureString` + 4 `String`), Session Manager, 3 IAM Roles *(Always Free)* | $0.00 |
| **Amazon CloudWatch** | 2 Log Groups (retention 14 ngày, 1 GB/tháng) + 3 Standard Alarms | $1.00 |
| **Amazon SNS (Email)** | 1 Topic `goldpulse-prod-ops-alerts` (\~100 email cảnh báo/tháng) | $0.00 |
| **Tổng mỗi tháng (On-Demand)** | **Toàn bộ hệ thống Production 24/7** *(Free Tier 12 tháng đầu: \~$0.00 – $3.65/tháng)* | **$37.27** |
| **Tổng 12 tháng (On-Demand)** | **Giữ nguyên mức sử dụng** *(Trả trước $0.00)* | **$447.24** |

### Các biện pháp Tối ưu Chi phí (Cost Optimization) đã áp dụng
- **Loại bỏ NAT Gateway (-$32.85/tháng) & ALB giai đoạn MVP (-$22.00/tháng)**: Chạy Lambda ngoài VPC gọi `/api/cron/*` có xác thực `CRON_SECRET` và dùng Nginx trực tiếp trên EC2; kết hợp right-sizing `t3.micro` (+ 2 GB Swap) và chip Graviton `db.t4g.micro` giúp giảm tổng chi phí On-Demand khoảng **70,4%** so với kiến trúc phổ thông (\~$125.85/tháng). Nếu chạy dài hạn, 1-Year Compute Savings Plan + RDS Reserved Instance có thể giảm tiếp xuống **\~$23.50 – $25.50/tháng**.
- **Quản trị vòng đời lưu trữ tự động**: ECR Lifecycle chỉ giữ tối đa 5 images (\~450 MB); CloudWatch Logs tự xóa sau 14 ngày; cron `/api/cron/retention` gộp lịch sử giá thô thành `DailyPriceRollup` giúp dung lượng RDS luôn gọn dưới 20 GB.
- **Kiểm soát rủi ro vượt ngân sách & Clean-up triệt để**: Gắn thẻ `Project=goldpulse` và `Environment=prod` trên cả 4 stack để theo dõi trên AWS Cost Explorer, thiết lập **AWS Budgets** ($5–$10) cảnh báo ở mốc 80%/100%, và chạy script `cleanup-aws.sh` xóa ngược 4 stack + empty ECR ngay sau khi hoàn tất demo (chi phí thực tế 1 đợt lab 3–5 ngày chỉ khoảng **$0.00 – $2.50**).

---

## 7. Đánh giá rủi ro & Phương án giảm thiểu (Risk Assessment)

| Rủi ro | Mức ảnh hưởng | Xác suất | Chiến lược giảm thiểu đã triển khai |
|---|---|---|---|
| **Header HSTS & CSP `upgrade-insecure-requests` làm vỡ CSS/JS trên HTTP Elastic IP** | Cao | Cao | Tham số hóa `COOKIE_SECURE=false`, `ENABLE_HTTPS_HEADERS=false` trong SSM; bổ sung `proxy_hide_header` và chính sách CSP tương thích HTTP trong Nginx (`goldpulse.conf` & Stack 03). |
| **CloudFormation rollback khi tạo RDS trên Free Tier (`BackupRetentionPeriod` & `EngineVersion`)** | Cao | Trung bình | Tham số hóa `DbEngineVersion` (mặc định `'16.16'`) và `BackupRetentionPeriod` (mặc định `1` ngày tương thích Free Tier, dễ dàng nâng lên `7` trên gói trả phí) trong Stack 02. |
| **Áp lực RAM trên EC2 `t3.micro` (1 GiB) khi chạy Docker + Crawler** | Cao | Trung bình | Tự động cấu hình **2 GB Swap** trong `UserData` Stack 03, tắt tự động refresh ngầm (`AUTO_REFRESH_PRICES_INTERVAL_MS=0`) và chuyển toàn bộ 6 cron jobs sang Serverless Lambda. |
| **Nginx mặc định gom bộ đệm làm trễ hoặc ngắt luồng SSE `/api/prices/stream`** | Trung bình | Cao | Tách riêng `location /api/prices/stream` đặt `proxy_buffering off`, `proxy_cache off`, `proxy_read_timeout 3600s` và khóa kiểm thử tự động trong `aws-infrastructure.test.ts`. |
| **Lộ bí mật hệ thống hoặc truy cập trái phép endpoint `/api/cron/*`** | Cao | Thấp | Lưu 5 secrets dạng `SecureString` mã hóa KMS trong SSM Parameter Store, đóng 100% port 22 SSH (dùng SSM Session Manager), bật bắt buộc IMDSv2, xác thực `Bearer CRON_SECRET` (`401`) và whitelist chống SSRF trong Lambda. |
| **Phát sinh chi phí ngoài ý muốn sau Workshop (quên xóa RDS / Elastic IP bỏ trống)** | Cao | Thấp | Loại bỏ NAT Gateway & ALB, thiết lập AWS Budgets ($5–$10), chạy `cleanup-aws.sh` xóa ngược 4 stack và xác minh lại bằng AWS CLI trả rỗng `[]`. |

---

## 8. Kết quả kỳ vọng & Đạt được (Outcomes)

- **Kết quả thử nghiệm:** Toàn bộ 4 CloudFormation Stacks (`01-network` → `04-scheduler`) triển khai thành công tại `ap-southeast-1` khớp 100% sơ đồ kiến trúc: `/api/health` trả `database: "up"` từ Private RDS, luồng SSE đẩy giá mượt qua Nginx, 6 lịch EventBridge chạy đúng lịch, truy cập cron không xác thực bị chặn `401`, và kịch bản tiêm lỗi `FORBIDDEN_PATH` kích hoạt CloudWatch Alarm gửi email cảnh báo thực tế qua Amazon SNS. Toàn bộ 49 test suites (295 tests) đều đạt.
- **Về giá trị học thuật & thực tiễn:** Hoàn thiện một bộ tài liệu thực hành (Hands-on AWS Workshop) song ngữ Anh – Việt có tính tái lập 100%, minh họa rõ cách cân bằng giữa hiệu năng kết nối thời gian thực (SSE), bảo mật mạng Private/Zero-SSH và tối ưu chi phí (\~70,4%) theo chuẩn **AWS Well-Architected Framework**, đồng thời giữ sẵn nền VPC 2 AZs cho lộ trình mở rộng lên **Route 53 + ACM HTTPS + ALB/ASG + RDS Multi-AZ** trong thực tế.
