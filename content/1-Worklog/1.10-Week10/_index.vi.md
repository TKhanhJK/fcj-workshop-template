---
title: "Worklog Tuần 10"
date: 2026-12-07
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10:

- Hiểu rõ các thực hành nâng cao về bảo mật (security) và độ tin cậy (reliability) trên AWS.
- Tìm hiểu cách IAM Permission Boundaries giới hạn quyền hạn tối đa được cấp cho các định danh IAM (IAM identities).
- Hiểu cách các chính sách IAM (IAM policies) và điều kiện (conditions) giúp hạn chế quyền truy cập dựa trên các yêu cầu cụ thể.
- Nắm vững kiến thức nền tảng về AWS Web Application Firewall (AWS WAF).
- Hiểu cách AWS WAF bảo vệ các ứng dụng web và API khỏi các cuộc tấn công web phổ biến.
- Hiểu mục đích của AWS Backup trong việc bảo vệ dữ liệu tập trung và tự động hóa.
- Học cách tạo kế hoạch sao lưu (backup plans) và kiểm thử các thao tác sao lưu/khôi phục (backup/restore).
- Hiểu về VPC Peering và cách các tài nguyên trong những VPC khác nhau có thể giao tiếp qua mạng riêng (private networking).
- Áp dụng các khái niệm về bảo mật và độ tin cậy vào một kiến trúc AWS.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Nghiên cứu IAM Permission Boundary và hiểu cách permission boundaries giới hạn quyền hạn tối đa có thể được cấp cho các IAM users hoặc roles. | 07/12/2026 | 07/12/2026 | [First Cloud Journey – IAM Permission Boundary](https://cloudjourney.awsfcaj.com/3-optimize/) |
| 3 | Nghiên cứu IAM Role & Condition và thực hành giới hạn quyền truy cập của role bằng các điều kiện như địa chỉ IP và thời gian. | 08/12/2026 | 08/12/2026 | [IAM Role & Condition](https://000044.awsfcaj.com/) |
| 4 | Tìm hiểu AWS Web Application Firewall (AWS WAF), cấu hình Web ACLs cùng các quy tắc (rules), và hiểu cách các yêu cầu (requests) được lọc và ghi nhật ký (logged). | 09/12/2026 | 09/12/2026 | [AWS Web Application Firewall](https://000026.awsfcaj.com/) |
| 5 | Nghiên cứu AWS Backup, tạo kế hoạch sao lưu (backup plan), tìm hiểu các chính sách sao lưu tự động và thực hành các thao tác sao lưu/khôi phục (backup/restore). | 10/12/2026 | 10/12/2026 | [Deploy AWS Backup to the System](https://000013.awsfcaj.com/) |
| 6 | Nghiên cứu VPC Peering và hiểu cách hai VPC có thể giao tiếp với nhau thông qua địa chỉ IP riêng (private IP addresses). Ôn tập route tables, Network ACLs và Cross-Peering DNS. | 11/12/2026 | 11/12/2026 | [Setting up VPC Peering](https://000019.awsfcaj.com/) |

### Kết quả đạt được tuần 10:

*Sẽ cập nhật sau khi hoàn thành các hoạt động học tập và bài thực hành đã đề ra.*

Kết quả kỳ vọng đạt được:

- Hiểu rõ mục đích của IAM Permission Boundaries.
- Áp dụng được các điều kiện IAM (IAM conditions) để giới hạn quyền truy cập dựa trên các yêu cầu cụ thể.
- Hiểu cách AWS WAF bảo vệ các ứng dụng web.
- Cấu hình được các quy tắc WAF cơ bản và hiểu cơ chế lọc yêu cầu (request filtering).
- Hiểu rõ cơ chế sao lưu và khôi phục tập trung bằng AWS Backup.
- Tạo và kiểm thử được một quy trình sao lưu và khôi phục (backup and restore workflow) cơ bản.
- Hiểu cách VPC Peering kết nối các VPC tách biệt với nhau.
- Hiểu rõ vai trò của route tables và Network ACLs trong một kiến trúc VPC Peering.
- Áp dụng các thực hành bảo mật và độ tin cậy để cải thiện một kiến trúc hệ thống AWS.
