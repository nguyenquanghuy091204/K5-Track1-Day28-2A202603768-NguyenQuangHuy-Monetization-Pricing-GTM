# Trạm 4 · Gặp khách ở đâu (ô 3)

Cách làm: [docs/06](../docs/06-tram-4-gap-khach-o-dau.md). Giữ nguyên các tiêu đề `##`, cột đầu của bảng và chữ trước dấu `:`.

## Pain moment

Đủ 3 phần. Đạt: "23h, lập trình viên vừa đẩy code, không ai review. Họ đang ở GitHub." Chưa đạt: "khi khách cần hỗ trợ".

| Phần | Của bạn |
|---|---|
| Mấy giờ | 20h–22h30 các buổi tối trong tuần và cả ngày thứ Bảy, Chủ nhật (khung 18h–23h và cuối tuần chiếm 45% = 1.350/3.000 cuộc hội thoại mỗi tháng). |
| Khách đang làm gì | Chủ trung tâm kiểm tra tin nhắn chưa trả lời sau giờ đóng cửa khi phụ huynh hỏi học phí, lịch khai giảng và xin đặt lịch học thử nhưng 2 tư vấn viên trực ca tối đang quá tải hoặc đã nghỉ ca, làm rơi lịch học thử. |
| Đang nhìn vào app, kênh nào | Hộp thư Zalo OA, Facebook Fanpage (Meta Business Suite) và màn hình danh sách học viên tiềm năng trên phần mềm quản lý trung tâm EduManager. |

## Điểm nhúng

- Sản phẩm nằm ở: Tích hợp trực tiếp vào Zalo OA và Facebook Fanpage của trung tâm tiếng Anh, đồng thời là tiện ích (add-on) kích hoạt ngay trong phần mềm quản lý trung tâm EduManager để đồng bộ thông tin phụ huynh và lịch học thử tự động.

## Tiền nuôi kênh

Chép từ tab `channel`. Giữ nguyên chữ ở cột "Con số".

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Doanh thu một khách mỗi tháng | 11.550.000 đ | channel, B13 |
| Doanh thu một khách mỗi tháng (USD) | 444,2 USD | channel, B14 |
| Ngân sách CAC | 92.719.296 đ | channel, B16 |
| Chi phí thật để có một khách bằng người đi bán | 25.000.000 đ | channel, B6 |
| Ngân sách CAC ÷ chi phí thật (lần) | 3,7 lần | channel, B17 |
| Biên lãi gộp nếu chia doanh thu cho đối tác | 52,7% | channel, B18 |

- Kết luận vùng chết: Doanh thu một khách là 444,2 USD/tháng, rơi đúng vào vùng chết (50–1.000 USD/tháng). Dù về số học 12 tháng ngân sách CAC (92,7 triệu) gấp 3,7 lần chi phí bán trực tiếp (25 triệu), mô hình này quá đắt để khách tự mua (PLG) nhưng lại tốn 25 triệu ứng trước và mất hơn 3 tháng lãi gộp hoàn vốn nếu nuôi đội sales đi gõ cửa từng trung tâm; vì vậy cần đi qua đối tác đã nắm sẵn tập khách.

## Kênh 90 ngày

Đúng 1 kênh.

- Kênh: Partner-led
- Lý do bằng số: Doanh thu 444,2 USD/tháng rơi vào vùng chết nên nuôi đội sales-led (tốn 25.000.000đ ứng trước mỗi trung tâm) rất nặng vốn và chậm mở rộng; đi qua đối tác EduManager (1.200 trung tâm sẵn có) giúp không tốn 25 triệu CAC ứng trước, đứng đúng điểm nhúng quản lý học viên của khách, và biên lãi gộp sau chia 30% doanh thu vẫn đạt 52,7% (vượt mốc an toàn 50%).
- Tên công ty đối tác: EduManager (tên giả trong Đề bài A, phần mềm quản lý trung tâm tiếng Anh có 1.200 trung tâm đang dùng)
- Đối tác được gì ngoài hoa hồng: Giảm tỷ lệ trung tâm rời bỏ phần mềm (churn) nhờ giải quyết nỗi đau trực tin nhắn ngoài giờ mà EduManager chưa có, tăng mức độ gắn kết khi lịch học thử từ Zalo OA/fanpage đổ thẳng vào hệ thống, và có thêm lợi thế bán hàng "phần mềm quản lý tích hợp AI tư vấn" trước đối thủ.
- Nếu họ bỏ mình ngày mai, họ mất gì: Mất ngay dòng doanh thu chia sẻ 30% (~3.465.000đ/trung tâm/tháng) trên tập khách đã kích hoạt, mất tính năng trực tin nhắn buổi tối khiến các trung tâm đang dùng phàn nàn hoặc chuyển nền tảng, và phải tự tốn chi phí kỹ thuật xây dựng lại hệ thống eval, tích hợp đa kênh và quy trình QA 5% từ đầu.

## Kế hoạch 90 ngày

Ba chặng. Mỗi chặng có số và có người chịu trách nhiệm. Tháng 1 là học, chưa phải scale.

| Chặng | Mục tiêu bằng số | Người chịu trách nhiệm | Làm gì, thu dữ liệu hay chỉ số gì |
|---|---|---|---|
| Tháng 1 · học sâu với ít khách, làm tận tay | 2 tuần đầu kiểm chứng 20 lời giới thiệu từ EduManager (≥ 5 demo, ≥ 2 cam kết); chạy thử tận tay 5 trung tâm đạt containment ≥ 70% và dưới 5% lỗi sai bảng học phí | Founder (đi gặp trực tiếp chủ trung tâm) và Kỹ sư AI (cài đặt, đọc log QA) | Tích hợp trực tiếp Zalo OA/fanpage từng trung tâm, đọc log hội thoại buổi tối mỗi ngày, đo thực tế containment, tỷ lệ cache hit, retry và mức độ hài lòng của phụ huynh để chốt gói tài liệu triển khai chuẩn. |
| Tháng 2–3 · nhân rộng qua kênh đã chọn | Ký 20 trung tâm trả phí qua kênh giới thiệu và gói tiện ích của EduManager (tổng 25 trung tâm đang chạy) | Trưởng nhóm Đối tác (làm việc với đội kinh doanh EduManager) và Kỹ sư vận hành | Mở chương trình đồng bán hàng cùng 10 nhân viên kinh doanh EduManager, đào tạo bộ demo 10 phút; theo dõi đèn báo sớm Day 27: containment từng trung tâm (báo động dưới 62%), tỷ lệ phản hồi chậm và tỷ lệ chuyển người theo tuần. |
| Tháng 4 trở đi · chỉ mở rộng sau khi thắng rõ một ngách | Đạt 60 trung tâm trả phí trên tệp EduManager trước khi đàm phán thêm 1 đối tác phần mềm quản lý giáo dục thứ hai | Ban điều hành (Founder và Trưởng nhóm Đối tác) | Điều kiện mở rộng: duy trì biên lãi gộp sau chia đối tác ≥ 50%, tỷ lệ giữ chân sau 90 ngày ≥ 85% và thời gian cài đặt mỗi trung tâm mới dưới 3 ngày làm việc. |