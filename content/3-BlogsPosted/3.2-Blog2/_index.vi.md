---
title: "Blog 2"
date: 2026-12-11
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# Cháy tài khoản AWS vì "tài nguyên ma" chạy ngầm? Cách phòng thủ và truy vết với AWS Budgets và AWS CloudTrail

**Bài viết gốc trên AWS Study Group:** [Xem trên Facebook](https://www.facebook.com/photo?fbid=1149535684458823&set=gm.2367150210716604&idorvanity=660548818043427)

Rất nhiều sinh viên và kỹ sư mới làm quen với AWS từng rơi vào cảnh "dở khóc dở cười": đã tắt và xóa sạch EC2, RDS sau khi làm lab, nhưng cuối tháng vẫn nhận hóa đơn hàng chục đến hàng trăm USD mà không rõ tiền chảy đi đâu.

Nguyên nhân thường đến từ các "tài nguyên ma" tính phí theo giờ bị bỏ quên ở một Region khác hoặc còn sót lại sau khi xóa máy chủ chính. Giải pháp chuẩn theo trụ cột **Cost Optimization** của **AWS Well-Architected Framework** là dựng một quy trình phòng thủ và truy vết khép kín: dùng **AWS Budgets** để cảnh báo sớm trước khi cháy ví, kết hợp **AWS Cost Explorer** và **AWS CloudTrail** để tìm ra chính xác "thủ phạm" đang ngốn tiền.

Tổng hợp từ tài liệu chính thức của AWS, bài viết này chia sẻ cơ chế giám sát chi phí chủ động, cách truy vết tài nguyên chạy ngầm và những bẫy thực tế cần tránh.

---

### 1. Vấn đề: Những "tài nguyên ma" âm thầm đốt tiền trên AWS

- **Tài nguyên tính phí theo giờ dù không có lưu lượng:** NAT Gateway (khoảng $0.045/giờ chưa kể phí xử lý dữ liệu), VPC Interface Endpoint hay Application Load Balancer quên xóa sau khi dọn EC2.
- **Tài nguyên "mồ côi" (Orphaned Resources):** Elastic IP (EIP) đã cấp phát nhưng không gắn vào máy chủ nào (AWS thu phí cho mọi địa chỉ IPv4 công cộng), hoặc ổ đĩa EBS Volume còn sót lại khi xóa EC2 nhưng tắt tùy chọn `Delete on termination`.
- **Quên tài nguyên ở Region khác:** Tạo nhầm dịch vụ ở `us-east-1` trong khi hằng ngày chỉ kiểm tra ở `ap-southeast-1`.

---

### 2. Khái niệm cốt lõi cần nắm vững

- **AWS Budgets:** Dịch vụ cho phép đặt ngưỡng ngân sách (`Cost Budget`, `Usage Budget`) và gửi cảnh báo tự động qua Email hoặc Amazon SNS khi chi phí vượt mức quy định.
- **Actual vs. Forecasted:** Cảnh báo dựa trên số tiền đã tiêu thực tế (**Actual**) hoặc chi phí dự báo cuối tháng dựa trên tốc độ tiêu hiện tại (**Forecasted**).
- **Zero-Spend Budget:** Mẫu ngân sách đặt ngưỡng cực thấp ($0.01) để báo động ngay khi tài khoản vừa phát sinh bất kỳ khoản phí nào ngoài Free Tier.
- **AWS Cost Explorer:** Công cụ trực quan hóa chi phí, cho phép lọc (`Group by`) theo **Service**, **Region** hoặc **Usage Type** để khoanh vùng nhanh dịch vụ đang phát sinh tiền.
- **AWS CloudTrail (Event History):** Nhật ký ghi lại toàn bộ các lệnh gọi API trên tài khoản AWS (mặc định lưu miễn phí 90 ngày gần nhất cho Management Events), cho biết rõ **Ai làm** (User/Role), **Làm gì** (Event name), **Khi nào** và **Ở Region nào**.

{{% notice tip %}}
**Hình dung đơn giản:** Nếu tài khoản AWS là một căn nhà dùng điện trả sau, **AWS Budgets** là chiếc đồng hồ điện thông minh tự nhắn tin báo động ngay khi tiền điện có dấu hiệu tăng vọt; **Cost Explorer** là bảng kê cho biết phòng nào đang tốn điện nhất; còn **AWS CloudTrail** chính là camera hành lang ghi lại chính xác ai đã bật chiếc máy lạnh đó và quên tắt.
{{% /notice %}}

---

### 3. Kiến trúc & Luồng giám sát – truy vết chi phí

![Kiến trúc giám sát và truy vết chi phí trên AWS với Budgets và CloudTrail](/images/3-BlogsPosted/3.2-Blog2/budgets-cloudtrail-architecture.jpg)

- **Luồng 1 (Cảnh báo sớm):** Khi các tài nguyên AWS (EC2, NAT Gateway, EIP...) hoạt động, dữ liệu sử dụng được tổng hợp về hệ thống Billing. AWS Budgets liên tục đối chiếu chi phí Actual và Forecasted với ngưỡng đã đặt; ngay khi vượt ngưỡng, Budgets kích hoạt Amazon SNS gửi Email cảnh báo tới Admin / Dev.
- **Luồng 2 (Khoanh vùng & Truy vết):** Song song đó, mọi lệnh gọi API đều được ghi nhận vào AWS CloudTrail và dữ liệu chi phí được đẩy lên AWS Cost Explorer. Khi nhận cảnh báo, kỹ sư mở Cost Explorer lọc theo **Service** và **Region** để tìm nơi phát sinh phí, sau đó mở **CloudTrail Event History** tại đúng Region đó để truy ra chính xác ID tài nguyên cần xóa.

---

### 4. Chi phí của hệ thống giám sát

- **AWS Budgets:** Miễn phí cho 2 ngân sách đầu tiên (và miễn phí cho Zero-Spend Budget cơ bản); từ ngân sách thứ 3 trở đi chỉ tốn $0.02/ngày.
- **AWS CloudTrail:** Xem Event History trong 90 ngày gần nhất hoàn toàn miễn phí (chỉ tốn phí lưu trữ S3 nếu tạo thêm Trail dài hạn hoặc bật Data Events).
- **AWS Cost Explorer:** Xem trực tiếp trên giao diện AWS Console hoàn toàn miễn phí (chỉ tính phí nếu truy vấn qua API).

---

### 5. Rút kinh nghiệm: Những bẫy hay gặp khi quản lý chi phí

- **Chỉ đặt cảnh báo theo Actual Cost:** Đợi đến khi tiền thực tế chạm 100% ngân sách mới báo thì thường đã muộn. Hãy luôn đặt ít nhất 2 mốc: **80% Actual** và **100% Forecasted**.
- **Quên bật quyền xem Billing cho IAM User:** Mặc định chỉ Root User mới xem được Billing & Budgets; cần bật tùy chọn *"IAM user and role access to Billing information"* trong **Account Settings** để quản lý an toàn bằng IAM User thay vì dùng Root hằng ngày.
- **Dữ liệu Billing có độ trễ:** AWS Billing và Budgets không cập nhật theo từng giây mà có độ trễ vài giờ, nên không thể ỷ lại vào Budgets mà bỏ qua thói quen dọn dẹp ngay sau khi làm lab.
- **Tìm tài nguyên thủ công từng Region:** Nếu nghi ngờ quên tài nguyên ở nhiều Region, hãy dùng **AWS Resource Groups & Tag Editor** (chọn `All regions` và `All supported resource types`) để quét toàn bộ tài khoản trong một lần.

---

### 6. Kiểm chứng thế nào?

- **Thiết lập Zero-Spend Budget:** Vào AWS Budgets, tạo ngân sách từ mẫu `Zero spend budget` (ngưỡng $0.01) và nhập email nhận cảnh báo.
- **Kiểm tra CloudTrail Event History:** Mở AWS CloudTrail, vào mục **Event history**, lọc theo **Event name** (ví dụ `RunInstances` hoặc `AllocateAddress`) để xem chi tiết thời gian, người tạo và `Resource name`.
- **Kiểm tra Cost Explorer:** Mở AWS Cost Explorer, chọn bộ lọc `Group by: Service` và `Group by: Region` để rà soát xem có dịch vụ nào đang chạy ngầm ngoài dự kiến hay không.

---

### Tài liệu tham khảo

- AWS: [Managing your costs with AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html)
- AWS: [Analyzing your costs with AWS Cost Explorer](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html)
- AWS: [Viewing recent management events with the console (CloudTrail)](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events.html)
- AWS: [Well-Architected Framework – Cost Optimization Pillar](https://docs.aws.amazon.com/wellarchitected/latest/cost-optimization-pillar/welcome.html)

`#AWS` `#CostOptimization` `#AWSBudgets` `#AWSCloudTrail` `#CostExplorer` `#FinOps` `#AWSStudyGroup`
