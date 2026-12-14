---
title: "Blog 1"
date: 2026-12-09
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# API bị spam request và tấn công SQLi/XSS? Cách dựng lá chắn đa lớp với AWS WAF và Amazon API Gateway Throttling

**Bài viết gốc trên AWS Study Group:** [Xem trên Facebook](https://www.facebook.com/photo?fbid=1147474231331635&set=gm.2365038560927769&idorvanity=660548818043427)

Khi mở một API ra internet (như API đăng nhập, tra cứu dữ liệu hay gửi biểu mẫu), nhiều hệ thống chỉ dừng lại ở bước xác thực người dùng và kiểm tra dữ liệu đầu vào trong mã nguồn backend.

Tuy nhiên, chỉ cần một kịch bản bot spam hàng nghìn request mỗi giây hoặc quét lỗ hổng SQL Injection (SQLi) và Cross-Site Scripting (XSS), tầng xử lý phía sau (AWS Lambda, EC2, Database) sẽ nhanh chóng cạn kiệt tài nguyên, gây gián đoạn dịch vụ hoặc làm đội hóa đơn AWS bất thường. Giải pháp chuẩn trên AWS là dựng kiến trúc phòng thủ đa lớp: kết hợp **AWS WAF** để lọc tấn công ở tầng ứng dụng (Layer 7) và **Amazon API Gateway Throttling** để điều tiết lưu lượng trước khi yêu cầu chạm tới backend.

Tổng hợp từ tài liệu chính thức của AWS, bài viết này chia sẻ cơ chế phối hợp giữa hai dịch vụ, bài toán chi phí và những bẫy cấu hình thực tế cần tránh.

---

### 1. Vấn đề: Khi Backend phải "gánh" mọi request từ Internet

- **Đội chi phí và quá tải tài nguyên (Denial of Wallet):** Với kiến trúc Serverless (AWS Lambda) hoặc Auto Scaling, bot spam liên tục sẽ kích hoạt hàng loạt phiên thực thi mới, làm tăng đột biến chi phí và gây nghẽn kết nối cơ sở dữ liệu.
- **Lỗ hổng ứng dụng (SQLi, XSS):** Nếu chỉ dựa vào code backend để lọc dữ liệu đầu vào, một sai sót nhỏ cũng có thể làm lộ dữ liệu nhạy cảm.
- **Hiệu ứng "hàng xóm ồn ào" (Noisy Neighbor):** Khi không có giới hạn lưu lượng, một IP gửi quá nhiều request sẽ chiếm hết năng lực xử lý của toàn bộ người dùng hợp lệ khác.

---

### 2. Khái niệm cốt lõi cần nắm vững

- **AWS WAF & Web ACL:** Tường lửa tầng ứng dụng (Layer 7) kiểm tra nội dung gói tin HTTP/HTTPS dựa trên tập luật (Web ACL).
- **AWS Managed Rules:** Bộ luật có sẵn do AWS duy trì, giúp chặn nhanh các mẫu tấn công phổ biến như `AWSManagedRulesCommonRuleSet` (chống OWASP, XSS) và `AWSManagedRulesSQLiRuleSet` (chống SQL Injection).
- **Rate-based Rule:** Tự động chặn các IP gửi vượt ngưỡng request trong khung thời gian trượt (mặc định 5 phút) và trả về mã lỗi `HTTP 403 Forbidden`.
- **Amazon API Gateway Throttling (Thuật toán Token Bucket):**
  - **Rate Limit:** Số request trung bình tối đa cho phép mỗi giây (RPS).
  - **Burst Limit:** Số request tối đa có thể xử lý đồng thời khi lưu lượng tăng đột biến trong tích tắc.
  - Khi vượt ngưỡng, API Gateway tự động từ chối bằng mã lỗi `HTTP 429 Too Many Requests`.

{{% notice tip %}}
**Hình dung đơn giản:** Nếu Backend là sảnh chính của một tòa nhà, **AWS WAF** là cổng soi chiếu an ninh giúp chặn ngay người mang vật cấm (SQLi/XSS) hoặc cố tình gây rối (IP spam). Còn **API Gateway Throttling** là cửa xoay tự động điều tiết chỉ cho một số lượng người nhất định đi qua mỗi giây để bên trong không bị quá tải.
{{% /notice %}}

---

### 3. Kiến trúc & Luồng xử lý phòng thủ đa lớp

![Kiến trúc phòng thủ đa lớp với AWS WAF và Amazon API Gateway Throttling](/images/3-BlogsPosted/3.1-Blog1/waf-apigw-architecture.jpg)

- **Lớp 1 (AWS WAF):** Gắn trực tiếp trên REST API Stage để kiểm tra gói tin đầu tiên. Request chứa payload độc hại hoặc IP spam bị chặn ngay với mã `403 Forbidden`, không tốn tài nguyên Backend.
- **Lớp 2 (Amazon API Gateway):** Request sạch đi tiếp vào API Gateway để kiểm tra Token Bucket (Rate & Burst Limit). Nếu vượt ngưỡng chịu tải, hệ thống trả về `429 Too Many Requests`.
- **Lớp 3 (Backend - Lambda / EC2):** Chỉ tiếp nhận các request đã được làm sạch và nằm trong ngưỡng an toàn.
- **Giám sát (Amazon CloudWatch):** Thu thập WAF Logs và API Gateway Metrics (`Count`, `4XXError`, `5XXError`) để theo dõi và kích hoạt cảnh báo khi có tấn công.

---

### 4. Chi phí & Hiệu năng

- **API Gateway Throttling miễn phí:** Có sẵn trong API Gateway, rất phù hợp làm lớp bảo vệ cơ bản cho các dự án nhỏ hoặc môi trường học tập.
- **AWS WAF không nằm trong AWS Free Tier:** Tính phí cố định mỗi tháng cho từng Web ACL ($5/tháng), từng Rule ($1/tháng) và phí theo lưu lượng ($0.60 / 1 triệu request).
- **Lưu ý tối ưu:** Chặn sớm ở biên giúp giảm trực tiếp số lần gọi Lambda và tải CPU cho EC2. Khi ghép nhiều bộ luật vào một Web ACL, cần giữ tổng trọng số dưới **1.500 WCU** (Web ACL Capacity Units) để tránh phát sinh phụ phí.

---

### 5. Rút kinh nghiệm: Những bẫy hay gặp khi cấu hình

- **Nhầm lẫn giữa REST API và HTTP API:** AWS WAF chỉ gắn trực tiếp được vào REST API. Nếu dùng HTTP API, bạn phải đặt Amazon CloudFront phía trước rồi gắn WAF lên CloudFront.
- **Đặt Burst Limit quá thấp:** Khi mở một trang web, trình duyệt thường gọi song song 4–5 API cùng lúc. Đặt Burst Limit quá nhỏ (như 1 hoặc 2) sẽ khiến chính người dùng thật liên tục dính lỗi `429`.
- **Bật ngay chế độ Block mà bỏ qua Count Mode:** Gắn AWS Managed Rules lên hệ thống đang chạy mà bật Block ngay rất dễ chặn nhầm request hợp lệ (False Positive). Hãy luôn chạy chế độ **Count** trước để kiểm tra log, tinh chỉnh ngoại lệ rồi mới chuyển sang **Block**.
- **Quên đặt giới hạn ở cấp Stage/Method:** Mặc định hạn mức API Gateway dùng chung cho toàn bộ tài khoản trong 1 Region (10.000 RPS / 5.000 Burst). Một API bị spam có thể "ăn" hết hạn mức của tất cả các API khác nếu không tách giới hạn riêng.

---

### 6. Kiểm chứng thế nào?

- **Kiểm chứng AWS WAF:** Gắn bộ luật SQLi và Common Rule Set ở chế độ Block vào một REST API Stage, sau đó dùng Postman hoặc `curl` gửi thử tham số chứa chuỗi giả lập tấn công (như tham số `id` chứa chuỗi `1' OR '1'='1`). Kết quả kỳ vọng trả về mã `403 Forbidden` và ghi nhận trong mục **Sampled Requests**.
- **Kiểm chứng Throttling:** Đặt tạm `Rate = 2` và `Burst = 2` trên Stage, gửi nhanh 10 request hợp lệ liên tiếp. Kết quả kỳ vọng 2 request đầu trả về `200 OK`, các request sau trả về `429 Too Many Requests`.
- **Dọn dẹp (Cleanup):** Sau khi test xong, nhớ gỡ liên kết (**Disassociate**) và xóa **Web ACL** để dừng tính phí AWS WAF.

---

### Tài liệu tham khảo

- AWS: [How AWS WAF works](https://docs.aws.amazon.com/waf/latest/developerguide/how-aws-waf-works.html)
- AWS: [Using AWS WAF to protect your APIs in API Gateway](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-control-access-aws-waf.html)
- AWS: [Throttle API requests for better throughput in API Gateway](https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-request-throttling.html)
- AWS: [AWS WAF Pricing](https://aws.amazon.com/waf/pricing/)

`#AWS` `#AWSWAF` `#APIGateway` `#CloudSecurity` `#Serverless` `#CloudArchitecture` `#AWSStudyGroup` `#FCAJ` `#FirstCloudAIJourney`
