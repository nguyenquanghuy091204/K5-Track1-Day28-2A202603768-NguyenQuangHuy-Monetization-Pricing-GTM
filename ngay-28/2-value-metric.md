# Trạm 2 · Đếm cái gì (ô 2)

Cách làm: [docs/04](../docs/04-tram-2-dem-cai-gi.md). Giữ nguyên các tiêu đề `##`, cột đầu của bảng và chữ trước dấu `:`.

## Chấm hai trục

Theo thực tế hôm nay, không theo kế hoạch.

| Trục | Mức (Thấp / Trung bình / Cao) | Bằng chứng (eval Day 21, log, …) |
|---|---|---|
| Attribution: đo được việc xong là nhờ AI không? | Trung bình | Log hệ thống Zalo OA và fanpage chứng minh được chính xác cuộc hội thoại nào do AI tự trả lời xong không chuyển người; nhưng nếu xét kết quả học viên đăng ký đóng học phí thì attribution thấp vì còn phụ thuộc buổi học thử, giáo viên và tư vấn viên gọi chốt. |
| Autonomy: AI tự làm từ đầu tới cuối, hay cần người? | Trung bình | Theo eval và chạy thử ở Đề bài A, tỷ lệ tự xử lý xong (containment) đạt 70% (2.100/3.000 cuộc/tháng); vẫn còn 30% (900 cuộc) ca khó hoặc phụ huynh yêu cầu gặp người phải chuyển sang tư vấn viên. |

## Hai sản phẩm thật để so

Mở link, tự xem trang giá, rồi mới ghi. AI hay bịa giá của sản phẩm khác. Ngày tra ghi dạng dd/mm/yyyy.

| Sản phẩm | Làm việc gì giống bạn | Đơn vị đếm | Giá | Link trang giá | Ngày tra |
|---|---|---|---|---|---|
| Intercom Fin AI Agent | Trợ lý AI tự trả lời tin nhắn chat và email tư vấn khách hàng, chuyển nhân viên khi không xử lý được | Outcome / Resolution (cuộc hội thoại AI tự giải quyết xong) | 0,99 USD / resolution (chat và email; gói helpdesk Intercom từ 29 USD/ghế/tháng trả theo năm, hoặc dùng với helpdesk ngoài không mất phí nền tảng) | https://www.intercom.com/pricing | 15/12/2026 |
| Manychat (Pro Plan) | Chatbot và AI tự động trả lời tin nhắn tư vấn khách hàng trên Facebook Messenger, Instagram, WhatsApp | Hybrid (phí nền cố định theo hạn mức Active Contacts + phí vượt mức theo lượng dùng) | 39 USD/tháng (hoặc 29 USD/tháng trả theo năm) cho tối đa 2.500 Active Contacts; vượt mức 0,05 USD/contact (trả tháng) hoặc 0,038 USD/contact (trả năm) | https://manychat.com/pricing | 15/12/2026 |

## Decision Note (3 câu)

1. Đơn vị chọn: Usage (theo lượng dùng), tính tiền theo từng cuộc hội thoại tư vấn hoàn thành mà AI tự giải đáp xong (không chuyển tư vấn viên và khách không hỏi lại trong 24 giờ), không thu phí với 30% ca chuyển người.
2. Attribution và autonomy, bằng chứng: Autonomy hiện ở mức Trung bình (70% containment theo eval và chạy thử Đề bài A, còn 30% cần người) và Attribution ở mức Trung bình cho hội thoại hoàn thành nhưng Thấp cho doanh thu khóa học (log Zalo OA/fanpage đếm được phiên AI giải quyết xong, nhưng không tách bạch được việc đăng ký khóa học là do AI hay do buổi học thử).
3. Lệch khỏi gợi ý của ma trận, lý do thị trường: Lựa chọn này bám sát gợi ý của ma trận Attribution × Autonomy — không chọn Seat vì trung tâm lớn và nhỏ có lưu lượng tin nhắn chênh nhau nhiều lần, và chưa chọn Outcome theo học viên đăng ký để tránh tranh chấp attribution — đồng thời hợp thói quen của chủ trung tâm tiếng Anh khi chỉ trả tiền cho các cuộc tư vấn AI thực sự xử lý xong.

## Nếu chọn hybrid

- Phần nền cố định mua được: Không chọn hybrid (chọn Usage thuần theo hội thoại tư vấn hoàn thành để minh bạch với chủ trung tâm và khớp mô hình tính toán theo job hoàn thành ở Trạm 3; khi vận hành thực tế có thể bổ sung điều khoản sản lượng tối thiểu nếu khách dưới ngưỡng chi phí hạ tầng cố định).