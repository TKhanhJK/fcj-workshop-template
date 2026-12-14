---
title: "Blog 3"
date: 2026-12-14
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# Phân tích cảm xúc khách hàng tự động không cần huấn luyện model với Amazon Comprehend và AWS Lambda

**Bài viết gốc trên AWS Study Group:** [Xem trên Facebook](https://www.facebook.com/photo?fbid=1152732244139167&set=gm.2370345617063730&idorvanity=660548818043427)

Các nền tảng thương mại điện tử hay ứng dụng dịch vụ thường tiếp nhận hàng nghìn bình luận và đánh giá của khách hàng mỗi ngày. Nếu muốn tự động phân loại cảm xúc (tích cực, tiêu cực, trung tính) bằng cách tự thu thập dữ liệu, gắn nhãn và huấn luyện mô hình NLP từ đầu, đội ngũ kỹ thuật sẽ tốn rất nhiều thời gian cũng như chi phí thuê máy chủ GPU chạy 24/7.

Giải pháp gọn nhẹ theo kiến trúc **Serverless AI** trên AWS là kết hợp **Amazon Comprehend** (dịch vụ NLP được quản lý hoàn toàn) cùng **AWS Lambda** và **Amazon API Gateway**. Hệ thống tự động mở rộng theo lưu lượng, không cần quản lý máy chủ và chỉ tính phí theo đúng lượng văn bản xử lý.

Tổng hợp từ tài liệu chính thức của AWS, bài viết này chia sẻ cách thiết kế luồng phân tích cảm xúc Serverless, bài toán tính phí theo đơn vị ký tự và các bẫy thực tế khi xử lý dữ liệu tiếng Việt.

---

### 1. Vấn đề: Rào cản khi tự xây dựng hệ thống NLP

- **Chi phí hạ tầng và bảo trì cao:** Duy trì máy chủ GPU để phục vụ mô hình Machine Learning ngay cả trong khung giờ ít khách gây lãng phí ngân sách lớn.
- **Phức tạp về dữ liệu và ngôn ngữ:** Bình luận người dùng thường đa ngôn ngữ, độ dài không đồng đều; việc duy trì độ chính xác mô hình đòi hỏi nhân sự chuyên sâu về ML.
- **Khó mở rộng khi lưu lượng tăng đột biến:** Trong các đợt khuyến mãi lớn, lượng đánh giá tăng vọt dễ làm quá tải dịch vụ phân tích nếu không có kiến trúc tự động co giãn.

---

### 2. Khái niệm cốt lõi cần nắm vững

- **Amazon Comprehend:** Dịch vụ xử lý ngôn ngữ tự nhiên (NLP) do AWS quản lý hoàn toàn, cho phép trích xuất cảm xúc (`Sentiment`), thực thể (`Entities`), cụm từ khóa (`Key Phrases`) và ngôn ngữ chính thông qua API mà không cần tự huấn luyện model.
- **Kết quả phân tích cảm xúc (`Sentiment` & `SentimentScore`):** Trả về 1 trong 4 nhãn gồm `POSITIVE` (tích cực), `NEGATIVE` (tiêu cực), `NEUTRAL` (trung tính) hoặc `MIXED` (hỗn hợp), đi kèm bộ 4 điểm xác suất tin cậy.
- **3 chế độ gọi API chính:**
  - `DetectSentiment`: Xử lý đồng bộ từng văn bản đơn lẻ, phù hợp cho ứng dụng thời gian thực (real-time).
  - `BatchDetectSentiment`: Xử lý đồng bộ tối đa 25 văn bản trong một lần gọi, giúp giảm độ trễ và chi phí kết nối mạng.
  - `StartSentimentDetectionJob`: Xử lý bất đồng bộ (async) cho tập dữ liệu khổng lồ lưu trên Amazon S3.

{{% notice tip %}}
**Hình dung đơn giản:** Nếu tự huấn luyện model giống như tự mở trung tâm đào tạo phiên dịch viên và phải trả lương cứng hằng tháng, thì **Amazon Comprehend** giống như thuê chuyên gia phân tích theo từng trang tài liệu — gửi văn bản tới là nhận kết quả ngay, không dùng thì không tốn tiền.
{{% /notice %}}

---

### 3. Kiến trúc & Luồng xử lý Serverless NLP

![Kiến trúc phân tích cảm xúc Serverless trên AWS với Amazon Comprehend và AWS Lambda](/images/3-BlogsPosted/3.3-Blog3/comprehend-lambda-architecture.jpg)

- **Bước 1 (Tiếp nhận yêu cầu):** Client (Web / Mobile) gửi nội dung đánh giá của khách hàng tới Amazon API Gateway thông qua endpoint `POST /analyze`.
- **Bước 2 (Kiểm tra và điều phối tại AWS Lambda):** API Gateway kích hoạt hàm AWS Lambda. Tại đây, Lambda kiểm tra tính hợp lệ của văn bản (không rỗng, đúng giới hạn byte UTF-8) và xác định ngôn ngữ đầu vào.
- **Bước 2b (Dịch trung gian nếu là tiếng Việt):** Vì API phân tích cảm xúc chưa hỗ trợ trực tiếp tiếng Việt, Lambda gọi **Amazon Translate** để dịch nhanh văn bản từ tiếng Việt (`vi`) sang tiếng Anh (`en`).
- **Bước 3 (Phân tích cảm xúc):** Lambda gọi API `DetectSentiment` của Amazon Comprehend để nhận nhãn cảm xúc và điểm số tin cậy, sau đó trả kết quả JSON về cho Client.
- **Giám sát (Amazon CloudWatch):** Toàn bộ nhật ký thực thi và lỗi phát sinh từ Lambda được ghi nhận về CloudWatch để theo dõi và cảnh báo.

---

### 4. Chi phí & Hiệu năng: Tính phí theo đơn vị ký tự

- **Cơ chế tính phí theo Unit:** Amazon Comprehend tính phí theo đơn vị **100 ký tự = 1 Unit**, với mức tính tối thiểu cho mỗi yêu cầu là **3 Units** (tương đương 300 ký tự).
- **Tận dụng AWS Free Tier:** Tài khoản mới được miễn phí **50.000 Units/tháng** cho các API phân tích văn bản cơ bản trong 12 tháng đầu, rất phù hợp cho sinh viên làm đồ án và thử nghiệm thực tế.
- **Lưu ý tối ưu chi phí:** Nên lọc bỏ các bình luận quá ngắn hoặc vô nghĩa ngay tại tầng Lambda trước khi gọi Comprehend (vì gửi 10 ký tự vẫn bị tính tối thiểu 300 ký tự), và ưu tiên `BatchDetectSentiment` hoặc Async Job khi xử lý dữ liệu lịch sử số lượng lớn.

---

### 5. Rút kinh nghiệm: Những bẫy hay gặp khi triển khai

- **Nhầm lẫn về hỗ trợ tiếng Việt:** API nhận diện ngôn ngữ (`DetectDominantLanguage`) hỗ trợ tiếng Việt (`vi`), nhưng `DetectSentiment` hiện chỉ hỗ trợ nhóm ngôn ngữ chính (như tiếng Anh, Nhật, Hàn, Trung...). Truyền trực tiếp mã ngôn ngữ `vi` vào `DetectSentiment` sẽ gặp lỗi `ValidationException`; cần dùng Amazon Translate làm cầu nối.
- **Vượt giới hạn 5.000 bytes (UTF-8):** Mỗi yêu cầu đồng bộ của `DetectSentiment` chỉ nhận tối đa **5.000 bytes** (không phải 5.000 ký tự — ký tự có dấu tiếng Việt hoặc emoji tốn nhiều byte hơn). Nếu không kiểm tra và cắt chuỗi ở Lambda sẽ dính lỗi `TextSizeLimitExceededException`.
- **Quên cấp quyền IAM tối thiểu cho Lambda:** Thiếu quyền `comprehend:DetectSentiment` (và `translate:TranslateText` nếu có dịch) trong IAM Execution Role của Lambda sẽ gây lỗi `AccessDeniedException`.
- **Không xử lý giới hạn tốc độ (`ThrottlingException`):** Khi lưu lượng tăng đột biến vượt ngưỡng TPS của Comprehend, cần cài đặt cơ chế thử lại có độ trễ tăng dần (**Exponential Backoff**) hoặc đưa qua hàng đợi **Amazon SQS** để làm bộ đệm.

---

### 6. Kiểm chứng thế nào?

- **Kiểm chứng nhanh bằng AWS CLI:** Chạy lệnh `aws comprehend detect-sentiment` với ngôn ngữ `en` và một câu vừa khen vừa chê (ví dụ `"The product is great, but the delivery was late."`) để xác nhận hệ thống trả về nhãn `MIXED` cùng 4 chỉ số `SentimentScore`.
- **Kiểm chứng luồng tiếng Việt:** Thử gửi một đánh giá tiếng Việt qua `API Gateway -> Lambda` (tích hợp Amazon Translate và Amazon Comprehend), sau đó kiểm tra **CloudWatch Logs** để đối chiếu bản dịch trung gian và kết quả cảm xúc trả về.
- **Dọn dẹp (Cleanup):** Kiến trúc hoàn toàn Serverless nên không phát sinh phí duy trì khi không có request; chỉ cần xóa API Gateway và hàm Lambda nếu không còn nhu cầu sử dụng.

---

### Tài liệu tham khảo

- AWS: [What is Amazon Comprehend?](https://docs.aws.amazon.com/comprehend/latest/dg/what-is.html)
- AWS: [Determining sentiment (Amazon Comprehend)](https://docs.aws.amazon.com/comprehend/latest/dg/how-sentiment.html)
- AWS: [Languages supported in Amazon Comprehend](https://docs.aws.amazon.com/comprehend/latest/dg/supported-languages.html)
- AWS: [Amazon Comprehend Pricing](https://aws.amazon.com/comprehend/pricing/)

`#AWS` `#AmazonComprehend` `#AWSLambda` `#Serverless` `#CloudAI` `#NLP` `#AWSStudyGroup` `#FCAJ` `#FirstCloudAIJourney`
