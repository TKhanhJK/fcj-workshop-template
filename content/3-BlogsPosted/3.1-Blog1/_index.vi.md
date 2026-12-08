---
title: "Blog 1"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# API bị Spam Request và tấn công SQLi/XSS? Cách dựng lá chắn đa lớp với AWS WAF và Amazon API Gateway Throttling

Khi mở một API ra internet (như API đăng nhập, tra cứu thông tin hay gửi biểu mẫu), nhiều hệ thống chỉ dừng lại ở bước xác thực người dùng (**Authentication**) và kiểm tra dữ liệu đầu vào trong mã nguồn backend.

Tuy nhiên, thực tế triển khai cho thấy chỉ cần một kịch bản tự động (bot) liên tục gửi hàng nghìn yêu cầu mỗi giây hoặc quét các lỗ hổng phổ biến như **SQL Injection (SQLi)** và **Cross-Site Scripting (XSS)**, toàn bộ tầng xử lý phía sau (**AWS Lambda**, **EC2** hay **Cơ sở dữ liệu**) sẽ nhanh chóng cạn kiệt tài nguyên, gây gián đoạn dịch vụ hoặc làm đội hóa đơn AWS bất thường. Giải pháp chuẩn theo trụ cột **Security** và **Reliability** của **AWS Well-Architected Framework** là dựng một kiến trúc phòng thủ đa lớp (**Defense in Depth**): kết hợp **AWS WAF** để lọc lưu lượng độc hại ở tầng ứng dụng (Layer 7) và **Amazon API Gateway Throttling** để điều tiết lưu lượng trước khi yêu cầu chạm tới backend.

Tổng hợp từ tài liệu chính thức của AWS về **AWS WAF** và **Amazon API Gateway**, bài viết này chia sẻ cơ chế phối hợp giữa hai dịch vụ, bài toán cân bằng chi phí và những bẫy cấu hình thực tế cần tránh.

---

## 1. Vấn đề: Khi Backend phải "gánh" mọi request từ Internet

- **Cạn kiệt tài nguyên và đội chi phí (Denial of Wallet):** Với kiến trúc Serverless (AWS Lambda) hoặc Auto Scaling, bot spam hàng nghìn request mỗi giây sẽ kích hoạt hàng loạt phiên thực thi mới, làm tăng đột biến chi phí gọi hàm và gây nghẽn kết nối tới cơ sở dữ liệu.
- **Lỗ hổng ở tầng ứng dụng (SQLi, XSS):** Nếu chỉ dựa hoàn toàn vào mã nguồn backend để lọc chuỗi đầu vào, chỉ một sai sót nhỏ trong câu truy vấn hoặc thiếu bước mã hóa dữ liệu cũng đủ để kẻ tấn công khai thác dữ liệu nhạy cảm.
- **Hiệu ứng "hàng xóm ồn ào" (Noisy Neighbor):** Khi không có cơ chế giới hạn lưu lượng, một địa chỉ IP hoặc một khách hàng gửi lượng request quá lớn sẽ chiếm hết băng thông và năng lực xử lý của tất cả người dùng hợp lệ khác.

---

## 2. Khái niệm cốt lõi cần nắm vững

- **AWS WAF (Web Application Firewall) & Web ACL:** Tường lửa tầng ứng dụng (Layer 7) cho phép kiểm tra nội dung gói tin HTTP/HTTPS (Header, URI, Query String, Body) dựa trên tập luật gọi là **Web ACL (Web Access Control List)**.
- **AWS Managed Rules:** Các bộ luật được AWS xây dựng và cập nhật tự động, giúp chặn nhanh các mẫu tấn công phổ biến như `AWSManagedRulesCommonRuleSet` (chống nhóm lỗ hổng OWASP, XSS) và `AWSManagedRulesSQLiRuleSet` (chống SQL Injection).
- **Rate-based Rule:** Luật tự động theo dõi số lượng request từ từng địa chỉ IP trong một khung thời gian trượt (mặc định 5 phút). Nếu IP vượt ngưỡng, AWS WAF sẽ tự động chặn và trả về mã lỗi `HTTP 403 Forbidden`.
- **Amazon API Gateway Throttling & Thuật toán Token Bucket:** Cơ chế kiểm soát tốc độ truy cập tích hợp sẵn trong API Gateway, vận hành dựa trên hai thông số cốt lõi:
  - **Rate Limit (Steady-state):** Số lượng request trung bình tối đa được phép đi qua mỗi giây (Requests Per Second - RPS).
  - **Burst Limit:** Số lượng request tối đa có thể xử lý đồng thời trong một khoảnh khắc lưu lượng tăng đột biến (tương ứng với dung tích tối đa của "xô chứa token").
  - Khi lưu lượng vượt ngưỡng cho phép, API Gateway tự động từ chối yêu cầu bằng mã lỗi `HTTP 429 Too Many Requests`.

{{% notice tip %}}
**Hình dung đơn giản:** Nếu xem hệ thống Backend là sảnh chính của một tòa nhà, **AWS WAF** đóng vai trò như **cổng soi chiếu an ninh** ở cửa ra vào — phát hiện và chặn ngay những người mang vật cấm (SQLi/XSS) hoặc cố tình gây rối liên tục (IP spam). Sau khi vượt qua cổng an ninh, **API Gateway Throttling** đóng vai trò như **cửa xoay tự động**, chỉ cho phép một số lượng người nhất định đi qua mỗi giây để đảm bảo khu vực bên trong không bao giờ bị quá tải.
{{% /notice %}}

---

## 3. Kiến trúc & Luồng xử lý phòng thủ đa lớp

![Bảo vệ API đa lớp trên AWS với AWS WAF & API Gateway Throttling](/images/3-BlogsPosted/3.1-Blog1/waf-apigw-architecture-en.jpg)

Luồng xử lý một HTTP/HTTPS Request đi qua hệ thống gồm **3 lớp bảo vệ** và **1 lớp giám sát**:

1. **Tiếp nhận và lọc tấn công tại AWS WAF:** Khi người dùng hoặc bot gửi yêu cầu đến REST API, AWS WAF gắn trực tiếp trên Stage của API Gateway sẽ kiểm tra gói tin đầu tiên. Mọi yêu cầu chứa payload SQLi/XSS hoặc đến từ IP spam vượt ngưỡng Rate-based Rule sẽ bị chặn ngay lập tức với mã `HTTP 403 Forbidden`, không làm tiêu tốn lượt gọi API Gateway hay tài nguyên Backend.
2. **Điều tiết lưu lượng tại Amazon API Gateway:** Các yêu cầu hợp lệ ("request sạch") tiếp tục đi vào API Gateway. Tại đây, thuật toán Token Bucket kiểm tra giới hạn Rate Limit và Burst Limit đã thiết lập (theo cấp Account, Stage, Method hoặc Usage Plan / API Key). Nếu vượt quá sức chịu tải cho phép, hệ thống trả về `HTTP 429 Too Many Requests`.
3. **Xử lý nghiệp vụ tại Backend:** Chỉ những yêu cầu đã qua lọc an ninh và nằm trong ngưỡng lưu lượng an toàn mới được chuyển tiếp tới **AWS Lambda** hoặc **EC2** để xử lý và tương tác với cơ sở dữ liệu.
4. **Giám sát tập trung với Amazon CloudWatch:** Toàn bộ nhật ký chặn của WAF (`WAF Logs` / `Sampled Requests`) cùng các chỉ số của API Gateway (`Count`, `4XXError`, `5XXError`) được đẩy về CloudWatch để theo dõi theo thời gian thực và kích hoạt cảnh báo (**CloudWatch Alarms**) khi có dấu hiệu tấn công bất thường.

---

## 4. Chi phí & Hiệu năng: Cân bằng giữa bảo mật và ngân sách

- **API Gateway Throttling hoàn toàn miễn phí:** Đây là tính năng có sẵn của Amazon API Gateway, không phát sinh thêm chi phí cấu hình. Với các dự án nhỏ hoặc môi trường học tập, việc thiết lập chặt chẽ Throttling và Usage Plans đã giúp giảm thiểu đáng kể rủi ro quá tải.
- **Cơ chế tính phí của AWS WAF (Lưu ý quan trọng):** AWS WAF **không nằm trong AWS Free Tier**. Chi phí bao gồm:
  - Phí cố định hàng tháng cho mỗi Web ACL (**$5/tháng**).
  - Phí mỗi Rule (**$1/tháng** — các bộ AWS Managed Rules cơ bản miễn phí thuê bao nhưng vẫn tính phí Rule).
  - Phí theo lưu lượng (**$0.60 cho mỗi 1 triệu request**).
- **Tối ưu chi phí & hiệu năng:** Chặn sớm request độc hại tại tầng biên giúp cắt giảm trực tiếp số lần gọi (invocations) của AWS Lambda và giảm tải CPU/RAM cho EC2. Ngoài ra, khi ghép nhiều bộ luật vào một Web ACL, cần giữ tổng trọng số dưới ngưỡng **1.500 WCU (Web ACL Capacity Units)** để tránh phát sinh phụ phí vượt dung lượng.

---

## 5. Rút kinh nghiệm: Những bẫy hay gặp khi cấu hình

- **Nhầm lẫn giữa REST API và HTTP API:** AWS WAF chỉ hỗ trợ gắn trực tiếp vào **Amazon API Gateway REST API**. Nếu hệ thống sử dụng **HTTP API** (loại nhẹ và rẻ hơn), bạn không thể gắn trực tiếp AWS WAF mà phải đặt **Amazon CloudFront** phía trước HTTP API rồi gắn WAF lên CloudFront.
- **Đặt Burst Limit quá thấp:** Nhiều người mới thường cấu hình `Rate = 2` và `Burst = 1` vì nghĩ như vậy sẽ an toàn hơn. Tuy nhiên, khi một người dùng hợp lệ mở trang web, trình duyệt thường gọi song song 4–5 API cùng lúc; Burst Limit quá nhỏ sẽ khiến chính người dùng thật liên tục gặp lỗi `429`.
- **Bật ngay chế độ Block mà bỏ qua Count Mode:** Khi mới áp dụng các bộ AWS Managed Rules lên hệ thống đang vận hành, việc bật ngay hành động **Block** rất dễ gây ra tình trạng **False Positive** (chặn nhầm request hợp lệ có chứa ký tự đặc biệt trong nội dung bài viết hoặc JSON). Quy trình chuẩn là luôn chạy ở chế độ **Count** trước, theo dõi log trên CloudWatch để tinh chỉnh ngoại lệ (**Exclusion**), sau đó mới chuyển sang **Block**.
- **Quên thiết lập giới hạn riêng ở cấp Stage/Method:** Mặc định, API Gateway áp dụng hạn mức chung cho toàn bộ tài khoản trong một AWS Region (`10.000 RPS / 5.000 Burst`). Nếu không đặt giới hạn riêng cho từng Stage hoặc từng Method nhạy cảm (như `/login`, `/search`), một API bị spam có thể "ngốn" sạch hạn mức và làm tê liệt toàn bộ các API khác trong cùng tài khoản AWS.

---

## 6. Kiểm chứng thế nào?

### 6.1. Kiểm chứng AWS WAF chặn SQLi/XSS

1. Tạo một **REST API** đơn giản trên API Gateway, triển khai ra Stage (ví dụ `dev`), sau đó tạo một **Web ACL** chứa `AWSManagedRulesSQLiRuleSet` và `AWSManagedRulesCommonRuleSet` ở chế độ **Block** rồi gắn vào Stage đó.
2. Gửi thử một yêu cầu chứa chuỗi giả lập tấn công bằng `curl` hoặc Postman:

```bash
curl -i "https://<api-id>.execute-api.<region>.amazonaws.com/dev/items?id=1' OR '1'='1"
```

3. **Kết quả kỳ vọng:** Hệ thống trả về mã `HTTP 403 Forbidden` và ghi nhận sự kiện bị chặn trong mục **Sampled Requests** trên giao diện AWS WAF.

### 6.2. Kiểm chứng API Gateway Throttling

1. Trong cấu hình Stage của REST API, đặt tạm `Rate = 2` và `Burst = 2`.
2. Gửi liên tiếp 10 yêu cầu hợp lệ trong vòng 1–2 giây.
3. **Kết quả kỳ vọng:** 2 yêu cầu đầu tiên trả về `HTTP 200 OK`, các yêu cầu vượt ngưỡng ngay sau đó trả về `HTTP 429 Too Many Requests`.

### 6.3. Dọn dẹp tài nguyên (Cleanup)

- Gỡ liên kết (**Disassociate**) Web ACL khỏi API Gateway Stage, sau đó xóa **Web ACL** trên AWS WAF và xóa **REST API** nếu không còn sử dụng để dừng tính phí theo giờ.

---

*Trong các dự án thực tế trên AWS, bạn thường chọn REST API + AWS WAF trực tiếp hay dùng HTTP API đi qua CloudFront + AWS WAF để tối ưu chi phí? Cùng chia sẻ kinh nghiệm nhé!*

---

## Tài liệu tham khảo

- [AWS: How AWS WAF works](https://docs.aws.amazon.com/waf/latest/developerguide/how-aws-waf-works.html)
- [AWS: Using AWS WAF to protect your APIs in API Gateway](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-control-access-aws-waf.html)
- [AWS: Throttle API requests for better throughput in API Gateway](https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-request-throttling.html)
- [AWS: AWS WAF Pricing](https://aws.amazon.com/waf/pricing/)
