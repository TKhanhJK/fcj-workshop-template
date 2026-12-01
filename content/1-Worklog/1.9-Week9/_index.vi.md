---
title: "Worklog Tuần 9"
date: 2026-11-30
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu tuần 9:

- Hiểu cách AWS Lambda tương tác với các dịch vụ AWS khác trong một ứng dụng serverless.
- Xây dựng quy trình xử lý hình ảnh không máy chủ (serverless image processing workflow) sử dụng Lambda và Amazon S3.
- Cấu hình luồng làm việc dựa trên S3 để xử lý các hình ảnh được tải lên.
- Hiểu cách Lambda truy cập S3 thông qua các quyền IAM (IAM permissions).
- Cấu hình biến môi trường (environment variables) cho một Lambda function.
- Tạo và cấu hình bảng Amazon DynamoDB để lưu trữ dữ liệu ứng dụng.
- Sử dụng Lambda để ghi dữ liệu vào DynamoDB.
- Hiểu cách kết hợp Lambda, S3 và DynamoDB để xây dựng một ứng dụng serverless hoàn chỉnh.
- Thực hành kiểm thử, xác thực và dọn dẹp tài nguyên sau khi hoàn thành workshop.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Ôn tập kiến trúc Serverless và tìm hiểu sự tương tác giữa Lambda, S3 và DynamoDB. Tập trung vào cách các dịch vụ này phối hợp với nhau thay vì lặp lại các khái niệm cơ bản. | 30/11/2026 | 30/11/2026 | [Serverless – Interaction between Lambda with S3 and DynamoDB](https://000078.awsfcaj.com/) |
| 3 | Xây dựng Lambda function xử lý ảnh bằng Node.js. Cấu hình hàm, tải mã nguồn lên và thiết lập các biến môi trường cần thiết như kích thước ảnh và bucket đích. | 01/12/2026 | 01/12/2026 | [Creating a Lambda Function for Image Processing](https://000078.awsfcaj.com/2-resize-image-function/2-1-create-lambda-function/) |
| 4 | Tạo các Amazon S3 bucket dùng để lưu trữ ảnh gốc và ảnh đã xử lý. Cấu hình các quyền truy cập cần thiết và kết nối luồng xử lý S3 với Lambda function. | 02/12/2026 | 02/12/2026 | [Image Processing and Optimization on AWS](https://000078.awsfcaj.com/2-resize-image-function/) |
| 5 | Cấu hình IAM role và quyền hạn cho Lambda, kiểm thử luồng xử lý ảnh, kiểm tra nhật ký (logs) và xác minh ảnh tối ưu được tạo ra chính xác. | 03/12/2026 | 03/12/2026 | [Image Processing and Optimization on AWS](https://000078.awsfcaj.com/2-resize-image-function/) |
| 6 | Tạo bảng DynamoDB và cấu hình partition key/sort key. Phát triển Lambda function bằng Python để ghi dữ liệu ứng dụng vào DynamoDB và kiểm thử toàn bộ luồng serverless. | 04/12/2026 | 04/12/2026 | [Writing Data to Amazon DynamoDB](https://000078.awsfcaj.com/3-write-data-to-dynaomodb/) |

### Kết quả đạt được tuần 9:

*Sẽ cập nhật sau khi hoàn thành các hoạt động học tập và bài thực hành đã đề ra.*

Kết quả kỳ vọng đạt được:

- Hiểu rõ sự tương tác giữa Lambda, S3 và DynamoDB trong kiến trúc serverless.
- Xây dựng được một Lambda function để tự động xử lý hình ảnh.
- Cấu hình được S3 làm nguồn (source) và đích (destination) cho các thao tác xử lý hình ảnh.
- Cấu hình thành công các quyền IAM cho phép Lambda tương tác với S3.
- Biết cách sử dụng biến môi trường của Lambda để cấu hình hành vi ứng dụng.
- Tạo được bảng DynamoDB với cấu hình khóa (key) phù hợp.
- Phát triển được Lambda function ghi dữ liệu vào DynamoDB.
- Kiểm thử và xác thực được một quy trình ứng dụng serverless cơ bản.
- Hiểu cách kết hợp nhiều dịch vụ quản lý (managed services) của AWS để xây dựng giải pháp serverless mà không cần quản lý máy chủ.
