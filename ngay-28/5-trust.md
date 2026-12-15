# Trạm 5 · Vì sao họ tin (ô 4)

Cách làm: [docs/07](../docs/07-tram-5-vi-sao-ho-tin.md). Giữ nguyên các tiêu đề và cột đầu của bảng.

## Ba câu người duyệt mua luôn hỏi

Trả lời bằng văn bản, cụ thể cho sản phẩm của bạn. Không viết "AI của chúng tôi rất chính xác". Thành thật về khoảng trống được điểm cao hơn bịa nội dung.

### 1. AI có bịa không, nói sai với khách thì sao?

Trợ lý AI chỉ được phép trả lời học phí và lịch khai giảng bằng cơ chế trích dẫn trực tiếp từ bảng dữ liệu chuẩn đã được trung tâm phê duyệt (không tự bịa ưu đãi hay cam kết đầu ra) và tự động chuyển ngay sang tư vấn viên với các câu hỏi ngoài khung (hiện 30% hội thoại được chuyển người theo kết quả chạy thử). Ngoài bước hậu kiểm QA nội bộ 5% tổng hội thoại hàng tháng, quản lý trung tâm có nút ngắt khẩn cấp (kill switch) tự bấm tắt ngay trong vài giây lúc buổi tối để chuyển toàn bộ tin nhắn về người trực; hợp đồng pilot 30 ngày quy định rõ trần giới hạn trách nhiệm và quyền dừng hợp đồng không phạt nếu phát sinh lỗi báo sai học phí nghiêm trọng.

### 2. Dữ liệu có bị dùng để huấn luyện mô hình không?

Toàn bộ dữ liệu phát sinh gồm tin nhắn Zalo OA, tin nhắn Facebook Fanpage, họ tên, số điện thoại phụ huynh, thông tin trình độ học viên, lịch học thử và bảng học phí nội bộ của trung tâm đều không được dùng để huấn luyện mô hình AI chung. Hệ thống kết nối qua gói API thương mại có cam kết không lưu dữ liệu để huấn luyện từ nhà cung cấp mô hình, kèm phụ lục xử lý dữ liệu (DPA) tuân thủ Nghị định 13/2023/NĐ-CP; dữ liệu từng trung tâm được cô lập riêng biệt và thông tin định danh cá nhân (PII như số điện thoại) được che mờ tự động trước khi đội QA nội bộ đọc lại 5% hội thoại.

### 3. Công ty bạn ngừng hoạt động thì dữ liệu ở đâu, lấy lại thế nào?

Toàn bộ lịch sử tin nhắn gốc vẫn luôn nằm trực tiếp trên tài khoản Zalo OA, Facebook Fanpage và phần mềm quản lý EduManager thuộc quyền sở hữu của trung tâm, không bị khóa trên hệ thống của chúng tôi. Đối với log hội thoại, báo cáo tư vấn và danh sách lịch học thử lưu trên máy chủ của chúng tôi, chủ trung tâm có nút xuất dữ liệu ra file CSV/JSON bất kỳ lúc nào. Hợp đồng cam kết thông báo trước tối thiểu 30 ngày nếu ngừng cung cấp dịch vụ, hỗ trợ bàn giao trọn bộ dữ liệu sao lưu và gửi xác nhận xóa toàn bộ bản lưu trên máy chủ sau khi trung tâm kiểm tra đã nhận đủ.

## Bộ bằng chứng

Cột "Trạng thái" ghi `Đã có` hoặc `Chưa có`. Đã có: ghi nội dung cụ thể. Chưa có: ghi người làm và deadline (dd/mm/yyyy). Không ô nào trống.

| Tài sản | Trả lời câu gì | Nguồn trong khóa | Trạng thái | Nội dung cụ thể, hoặc người làm + deadline |
|---|---|---|---|---|
| Báo cáo eval | Đúng bao nhiêu %, ca nào chuyển người | Day 21 | Chưa có | Kỹ sư AI hoàn thiện báo cáo eval chi tiết trên 300 hội thoại mẫu (tách tỷ lệ containment 70%, tỷ lệ báo sai học phí và nhóm 30% ca chuyển người), deadline 22/12/2026 |
| Rủi ro và trách nhiệm | Ai chịu khi sai, quyền dừng ở đâu | Day 22 | Chưa có | Founder soạn phụ lục DPA theo Nghị định 13/2023/NĐ-CP, quy trình ẩn danh PII cho QA 5% và điều khoản SLA + pilot 30 ngày không phạt, deadline 24/12/2026 |
| Chuỗi cổng, luật dừng | Sai thì rút lại thế nào | Day 23 | Chưa có | Kỹ sư vận hành hoàn thiện tài liệu luật dừng (kill switch tự phục vụ) và quy trình kiểm thử 2 bước trước khi cập nhật bảng học phí mới, deadline 26/12/2026 |
| Kinh tế đơn vị | Bạn có sống đủ lâu để phục vụ tôi không | Day 24, Trạm 3 hôm nay | Đã có | File `ngay-28/3-cost-price.xlsx`: chi phí 1.821đ/job hoàn thành, giá bán 5.500đ, biên lãi gộp 66,9% (52,7% sau chia EduManager), ngưỡng sống còn 57,9% so với eval 70% |
| Operating dashboard | Bạn có biết mình đang tốt hay xấu không | Day 27 | Chưa có | Kỹ sư vận hành dựng dashboard theo dõi đèn báo sớm hàng tuần (containment dưới 62%, tỷ lệ chuyển người, tỷ lệ cache hit), deadline 29/12/2026 |
| Báo cáo cho người giữ tiền | Họ thấy giá trị bằng ngôn ngữ của họ | Hôm nay | Đã có | Mẫu báo cáo tháng 4 chỉ số gửi chủ trung tâm (số hội thoại xử lý xong, lịch học thử, doanh thu ước tính, tiền tiết kiệm so với quỹ lương) ở mục bên dưới |

## Báo cáo tháng gửi người giữ tiền

Phác thảo 3–4 con số, nói bằng ngôn ngữ của người giữ tiền (như BIVA: vé, tiền, xếp hạng so với nhân viên), không phải độ chính xác mô hình.

| Con số | Giá trị mẫu một tháng | Vì sao người giữ tiền quan tâm |
|---|---|---|
| Số hội thoại tư vấn AI tự xử lý xong | 2.100 cuộc (trong đó khoảng 945 cuộc ngoài giờ 18h–23h và cuối tuần) | Thấy ngay khối lượng tin nhắn được phản hồi tức thì ngoài giờ đóng cửa mà không phải tăng ca nhân viên |
| Số lịch học thử được đặt qua trợ lý AI | 180 lịch học thử / tháng | Chỉ số đầu vào trực tiếp của bộ phận tuyển sinh, đo được ngay trên lịch học của trung tâm |
| Doanh thu khóa học ước tính từ lịch học thử qua AI | 324.000.000 đ / tháng (180 lịch × 30% đăng ký × 6.000.000 đ) | So sánh trực tiếp giá trị mang về với 11.550.000 đ hóa đơn AI hàng tháng |
| Chi phí trực tin nhắn so với quỹ lương cũ | 11.550.000 đ / tháng (thấp hơn 6.450.000 đ so với 18.000.000 đ lương 2 tư vấn viên ca tối) | Khẳng định hiệu quả tiết kiệm ngay trên ngân sách nhân sự mà chủ trung tâm trực tiếp duyệt chi |