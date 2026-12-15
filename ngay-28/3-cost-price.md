# Trạm 3 · Chi phí và giá (ô 2, phần số)

Cách làm: [docs/05](../docs/05-tram-3-chi-phi-va-gia.md). Mọi số chép từ [`3-cost-price.xlsx`](3-cost-price.xlsx), tab `cost` và `price`. Chạy `python3 scripts/tom_tat.py` (Windows: `py scripts/tom_tat.py`) để in số. Giữ nguyên chữ ở cột "Con số" để script đối chiếu được.

## Sáu con số

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí mỗi job (chia cho job hoàn thành) | 1.821 đ | cost, B40 |
| Giá sàn (3 ×) | 5.462 đ / hội thoại hoàn thành | price, B23 (mỗi job) hoặc B24 (mỗi đơn vị tính tiền) |
| Giá trần (cách bạn chọn) | 6.000 đ / hội thoại hoàn thành (12.600.000 đ / tháng) | price, B29 (một tháng) hoặc B30 (mỗi đơn vị tính tiền) |
| Giá bán đề xuất | 5.500 đ / hội thoại hoàn thành | price, B6 |
| Biên lãi gộp | 66,9% | price, B21 |
| Ngưỡng sống còn | 57,9% | price, B34 |
| Eval hiện tại | 70,0% | price, B33 |

## Số đi kèm

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí AI một job, không cache (USD) | 0,0500 USD | cost, B19 |
| Chi phí AI một job, có cache (USD) | 0,0258 USD | cost, B20 |
| Cache tiết kiệm | 48,4% | cost, B21 |
| Tổng chi phí một tháng | 3.823.392 đ | cost, B38 |
| Chi phí mỗi job thử | 1.274 đ | cost, B39 |

## Biến thể HITL

- Chọn: A
- Lý do (một câu): Tư vấn viên của chính trung tâm tự xử lý 30% ca khó chuyển người (đúng phạm vi Trạm 1 và Đề bài A) nên khoản chuyển người 5.400.000đ/tháng không vào chi phí của startup, chỉ tính QA nội bộ 5% (450.000đ/tháng) vào giá vốn.

## Giá trần: chọn cách nào

- Lý do chọn: Trần theo nhân công là 9,0–12,6 triệu/tháng (50–70% của 18 triệu tiền lương 2 tư vấn viên), còn trần theo giá trị tạo ra là 32,4–81,0 triệu/tháng (10–25% của 324 triệu doanh thu khóa học kỳ vọng) — chênh nhau hơn 6 lần; chọn trần theo nhân công (12,6 triệu/tháng = 6.000đ/hội thoại hoàn thành) vì chủ trung tâm tự kiểm chứng ngay trên bảng lương hiện tại thay vì tranh cãi nguồn gốc học viên đăng ký.

## Ngưỡng sống còn

- Một câu: Ngưỡng sống còn để giữ biên lãi gộp 60% ở giá 5.500đ/hội thoại là containment ≥ 57,9%, trong khi eval hiện tại đạt 70,0% — đang dư 12,1 điểm phần trăm nên mô hình an toàn và chưa cần tăng giá hay đổi biến thể HITL.