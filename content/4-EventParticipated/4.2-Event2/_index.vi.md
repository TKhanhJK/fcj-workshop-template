---
title: "Sự kiện 2"
date: 2026-12-19
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

# Sự kiện 2: The Software Factory: What It Means for the Next Generation

## 1. Tổng quan & Mục đích của sự kiện

- **Tên sự kiện:** The Software Factory: What It Means for the Next Generation
- **Chủ đề workshop:** *Từ Coding Agent đến Software Factory (From Coding Agents towards the Software Factory)*
- **Thời gian:** Thứ Bảy, ngày 19/12/2026 (9:00 – 12:00 GMT+7)
- **Địa điểm:** Tháp Tài chính Bitexco, Số 2 Đường Hải Triều, Bến Nghé, Quận 1, TP. Hồ Chí Minh
- **Đơn vị/Người tổ chức:** Dương Phúc Khang & Thien Lu
- **Trang sự kiện:** [Liên kết sự kiện trên Luma](https://luma.com/vprex4yt)

*"Khi AI viết gần hết code, kỹ sư còn lại gì để làm?"* — Đây là câu hỏi xuyên suốt buổi workshop kéo dài 3 giờ sáng nay với chủ đề **"From Coding Agents towards the Software Factory"**. Buổi chia sẻ mở đầu bằng hai câu hỏi đầy tính gợi mở và tranh luận: **Code có nên không do con người viết?** và **Có nên không do con người review?**

Các mục tiêu chính của sự kiện bao gồm:
- Tìm hiểu cách các coding agent đang thay đổi quy trình phát triển phần mềm và làm dịch chuyển nút thắt kỹ thuật.
- Phân tích những sự đánh đổi cốt lõi về tốc độ, chất lượng, quyền tự chủ, an toàn và khả năng học hỏi khi ứng dụng AI Agent.
- Khám phá mô hình **Software Factory**, các cổng kiểm soát (governance gates) và kinh nghiệm triển khai thực tế cho khách hàng doanh nghiệp.
- Xác định các năng lực cốt lõi mà thế hệ kỹ sư phần mềm tiếp theo cần xây dựng trong kỷ nguyên AI.

## 2. Diễn giả

- **Mr. Anurag (Anu)** – CEO tại DurrowJones
- **Mr. Nguyễn Hoài Nhân** – AI Engineering Lead tại DurrowJones

Hai diễn giả đã dẫn dắt người tham dự đi từ thực tế ứng dụng coding agent trong phát triển phần mềm, sang kiến trúc mô hình Software Factory thực chiến, và đúc kết thành những năng lực thiết yếu của người kỹ sư hiện đại.

## 3. Nội dung nổi bật

### 3.1. Phần 1: Agent viết code, nút thắt là kiểm chứng

Khi AI có thể sinh ra lượng mã nguồn lớn trong thời gian rất ngắn, điểm nghẽn của ngành phần mềm đã thay đổi rõ rệt:

- **Sự dịch chuyển của nút thắt:** Nút thắt đã dịch chuyển từ **hạ tầng** (trước năm 2001) sang **con người** (2001–2022), và hiện nay là **niềm tin và quản trị (trust & governance)**, bởi AI sinh code nhanh hơn khả năng review của con người.
- **Lớp vỏ kiểm soát bên ngoài (Outer Harness):** Trong khi hai lớp lõi bên trong (foundation model và công cụ như Claude Code) do các đơn vị như Anthropic xây dựng, kỹ sư phần mềm làm việc ở lớp **outer harness** xung quanh agent: `CLAUDE.md`, **Skills**, **MCP**, **Hooks** và **Governance**.
- **Thiết kế vòng lặp thay vì viết prompt rời rạc:** Thay vì viết từng câu prompt đơn lẻ, kỹ sư cần thiết kế vòng lặp vận hành có cấu trúc (**Goal → Act → Observe → Adjust → Stop**) với mục tiêu rõ ràng, đồng thời cung cấp đúng ngữ cảnh (context) vào đúng thời điểm.
- **Lựa chọn model phù hợp:** Việc chọn đúng mô hình AI cho từng tác vụ là yếu tố quan trọng khi vận hành AI Agent.
- **Các rủi ro cần cảnh giác:** Đội ngũ phát triển phải đối mặt với hàng loạt rủi ro như **speed gap** (khoảng cách tốc độ), **security gap** (lỗ hổng bảo mật), **compliance gap** (rủi ro tuân thủ), **cost gap** (chi phí), **comprehension debt** (nợ hiểu biết), **intent debt** (nợ ý định thiết kế) — và lớn nhất là **"cognitive surrender"** (từ bỏ tư duy phản biện, tin tưởng tuyệt đối vào mọi thứ AI đưa ra).

### 3.2. Phần 2: Năm sự đánh đổi

Không có một công thức chung cho mọi đội ngũ; mỗi dự án cần lựa chọn mức độ cân bằng phù hợp theo bối cảnh thực tế qua năm sự đánh đổi:

1. **Tốc độ vs Chất lượng:** Code ra nhanh nhưng khó bảo trì thì chưa chắc đã là nhanh thật.
2. **Tự chủ vs Kiểm soát:** AI càng tự chủ thì con người càng ít nhìn thấy bên trong — vậy ranh giới quyền hạn sẽ do ai quyết định?
3. **Sinh code vs Kiểm chứng:** Sinh code ngày càng rẻ, nhưng kiểm chứng lại rất đắt; bên viết code không nên là bên duy nhất đứng ra kiểm tra.
4. **Sức mạnh vs An toàn:** Dẫn chứng từ **PostHog** — ban đầu họ xây dựng 44 công cụ cố định cho agent, sau đó chuyển sang cho phép agent tự viết và thực thi code trong môi trường **sandbox** cô lập.
5. **Năng suất vs Học hỏi:** Khi AI đảm nhận gần hết các đầu việc cơ bản ở cấp độ đầu vào, các kỹ sư trẻ (junior) sẽ rèn luyện khả năng phán đoán kỹ thuật bằng cách nào?

### 3.3. Phần 3: Software Factory

Mô hình **Software Factory** chuyển phần lớn các bước thủ công sang một hạ tầng vận hành an toàn và có kiểm soát:

- **Hạ tầng nhà máy phần mềm:** Công việc đi vào từ hàng đợi (queue), mỗi agent hoạt động trong một môi trường cô lập riêng biệt, và quá trình kiểm chứng tự động (verification) luôn chạy trước khi con người tiến hành review.
- **Lợi thế cạnh tranh mới:** Dẫn ý của **Guillermo Rauch (CEO Vercel)**, lợi thế cạnh tranh đang dịch chuyển từ bản thân đoạn code đã viết sang chính *nhà máy* có khả năng sản xuất và kiểm chứng code liên tục.
- **Từ StrongDM đến Luật 3 của DurrowJones:** Tại **StrongDM**, con người viết đặc tả (specs) và kịch bản kiểm thử (scenarios), agent tự lặp cho đến khi chạy đạt yêu cầu theo hai luật: *"không người viết code, không người review code"*. **DurrowJones** bổ sung thêm **Luật 3: Nghiệp vụ (business) phải phê duyệt**.
- **Software Factory thực tế của DurrowJones:** Đã được ra mắt cho một số khách hàng châu Âu, quy trình gồm các bước **Interview → Triage → Plan → Test-Driven → Build → Review → UAT → Release → Production**, đi kèm **5 cổng do con người phê duyệt** (*Product Owner, Architect, Developer, Product Owner và Release Manager*).
- **Mức độ tự chủ theo bối cảnh dự án:** Với các ứng dụng tùy biến cao, nhiều quy tắc nghiệp vụ và rủi ro lớn, cần giữ nhiều cổng kiểm duyệt; với các ứng dụng chuẩn hóa, rủi ro thấp thì có thể tăng mức tự chủ. Nguyên tắc thực tế là **bắt đầu với nhiều cổng kiểm soát và chỉ lược bỏ khi đã thực sự tin tưởng vào chất lượng đầu ra**.

### 3.4. Phần 4: Thế hệ kỹ sư tiếp theo

Ba năng lực cốt lõi mà thế hệ kỹ sư tương lai cần sở hữu được minh họa rất sinh động qua bài toán xây dựng **tính năng hoàn tiền cho một món hàng** ($20 trong một đơn hàng trị giá $60):

- **Tư duy hệ thống (Systems Thinking):** Nhìn thấy rõ một thao tác hoàn tiền sẽ tác động dây chuyền đến thanh toán (payments), tồn kho (inventory), sổ cái kế toán (ledger) và thông báo (notifications); đồng thời ghi nhận các quyết định kiến trúc thành **ADR** (ví dụ: *"hoàn tiền là một bản ghi mới, tuyệt đối không sửa đè lên bản ghi cũ"*).
- **Phán đoán kỹ thuật (Engineering Judgment):** Hiểu rằng **12 test chạy xanh vẫn chưa đồng nghĩa với việc hoàn thành**. Quá trình kiểm định (validation) chỉ ra rằng mới chỉ chứng minh được **2 trên 4 tiêu chí nghiệm thu (AC)** — phát hiện lỗi nghiêm trọng khi đơn hàng được giảm giá 10% lại bị hoàn $20 thay vì $18. Vì vậy, bên kiểm tra không bao giờ được là chính agent đã viết đoạn code đó.
- **Làm chủ hệ thống (System Ownership):** Để lại đầy đủ **as-built note**, **decision log** và **runbook** vận hành, đảm bảo khi hệ thống gặp sự cố lúc 2 giờ sáng, người trực vẫn có thể xử lý được mà không cần phải gọi điện cho tác giả ban đầu.

## 4. Bài học rút ra

**Tư duy kỹ thuật và vận hành AI Agent:**
- Viết code không còn là điểm nghẽn lớn nhất; **kiểm chứng, quản trị và làm rõ yêu cầu** mới là yếu tố quyết định chất lượng phần mềm.
- Kỹ sư cần tập trung thiết kế **outer harness** (quy tắc, skills, MCP, hooks, vòng lặp kiểm chứng) và cấp đúng ngữ cảnh thay vì chỉ dừng ở mức prompt thủ công.
- Kiểm chứng phải độc lập với quá trình sinh code, và luôn cảnh giác trước hội chứng **cognitive surrender** để không đánh mất tư duy phản biện kỹ thuật.

**Quản trị quy trình theo mô hình Software Factory:**
- Mức độ tự chủ của AI cần được mở rộng từng bước dựa trên độ tin cậy thực tế, bắt đầu từ nhiều cổng kiểm duyệt và có sự phê duyệt từ phía nghiệp vụ (business).

**Thông điệp cốt lõi:**
> Kỹ sư của ngày mai có thể viết ít code hơn, nhưng phải quyết định nhiều hơn *cái gì* cần xây, chỉ đạo *cách* xây và chịu trách nhiệm đến cùng về kết quả giao ra.

## 5. Ứng dụng vào công việc và học tập

Những kiến thức thực tiễn từ workshop sẽ được em áp dụng trực tiếp vào quá trình thực tập, học tập và các dự án phần mềm sắp tới:

- **Thiết kế ngữ cảnh & vòng lặp làm việc với AI:** Tổ chức rõ tài liệu đặc tả, quy chuẩn dự án và tiêu chí hoàn thành trước khi giao việc cho coding agent, đồng thời chọn model phù hợp với từng loại tác vụ.
- **Kiểm chứng độc lập và chặt chẽ:** Không chủ quan khi unit test đã xanh; luôn đối chiếu lại đầy đủ các tiêu chí nghiệm thu (AC) và các trường hợp biên nghiệp vụ (như giảm giá, hoàn tiền một phần, tính toàn vẹn dữ liệu).
- **Ghi chép kiến trúc và vận hành:** Rèn luyện thói quen viết **ADR**, nhật ký quyết định (decision log) và **runbook** cho các dịch vụ cloud/backend nhằm nâng cao tính sẵn sàng vận hành và khả năng bảo trì.
- **Cân bằng giữa năng suất và học hỏi:** Tận dụng AI để tăng tốc độ triển khai nhưng vẫn chủ động đào sâu hiểu bản chất hệ thống, tránh phụ thuộc mù quáng vào AI.

## 6. Trải nghiệm và cảm nhận về sự kiện

Tham gia sự kiện **“The Software Factory: What It Means for the Next Generation”** tại Tháp Tài chính Bitexco là một trải nghiệm vô cùng giá trị và thực tế. Điều thú vị là nội dung buổi workshop lần này có sự kết nối rất chặt chẽ với buổi Fireside Chat cùng Tiến sĩ Werner Vogels trước đó: nếu sự kiện đầu tiên nhấn mạnh các phẩm chất của *"Renaissance Developer"* như tư duy hệ thống và tinh thần làm chủ, thì workshop lần này đã chỉ ra rất rõ những phẩm chất ấy được vận dụng cụ thể ra sao trong quy trình sản xuất phần mềm thời đại AI Agent.

Em đặc biệt ấn tượng với ví dụ thực tế về tính năng **hoàn tiền một món hàng ($20 trong đơn $60)** — chỉ một tình huống nhỏ về mã giảm giá 10% đã cho thấy rõ ràng vì sao 12 test xanh vẫn có thể bỏ lọt lỗi nghiệp vụ nghiêm trọng nếu thiếu phán đoán kỹ thuật và kiểm chứng độc lập. Bên cạnh đó, việc được tìm hiểu mô hình Software Factory 9 giai đoạn với 5 cổng phê duyệt thực tế của DurrowJones cũng giúp em hình dung rõ hơn cách các doanh nghiệp hiện đại kiểm soát rủi ro khi đưa AI vào sản xuất phần mềm.

Tổng thể, buổi workshop đã giúp em định hình rõ ràng hơn định hướng phát triển bản thân: thay vì chỉ tập trung vào tốc độ gõ code, người kỹ sư tương lai cần không ngừng rèn luyện tư duy hệ thống, năng lực phán đoán kỹ thuật và tinh thần chịu trách nhiệm trọn vẹn cho sản phẩm mình tạo ra.

## 7. Một số hình ảnh sự kiện

![Diễn giả Mr. Anurag trình bày phần "AI here means Coding Agent" tại văn phòng AWS](/images/4-EventParticipated/4.2-Event2/workshop-session.jpg)

*Diễn giả Mr. Anurag (CEO DurrowJones) trình bày nội dung "AI here means Coding Agent" tại văn phòng AWS Việt Nam.*

![Ảnh check-in tại khu vực hội trường văn phòng AWS trước giờ diễn ra workshop](/images/4-EventParticipated/4.2-Event2/check-in.jpg)

*Ảnh check-in tại khu vực hội trường văn phòng AWS ở Tháp Tài chính Bitexco trước giờ workshop.*

![Thẻ Visitor Pass dùng để vào văn phòng AWS tham dự sự kiện 2](/images/4-EventParticipated/4.2-Event2/visitor-pass.jpg)

*Thẻ Visitor Pass dùng để vào văn phòng AWS tại Tháp Tài chính Bitexco.*
