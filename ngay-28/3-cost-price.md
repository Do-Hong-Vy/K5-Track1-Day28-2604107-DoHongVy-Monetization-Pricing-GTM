# Trạm 3 · Chi phí và giá (ô 2, phần số)

Cách làm: [docs/05](../docs/05-tram-3-chi-phi-va-gia.md). Mọi số chép từ [`3-cost-price.xlsx`](3-cost-price.xlsx), tab `cost` và `price`. Chạy `python3 scripts/tom_tat.py` (Windows: `py scripts/tom_tat.py`) để in số. Giữ nguyên chữ ở cột "Con số" để script đối chiếu được.

## Sáu con số

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí mỗi job (chia cho job hoàn thành) | 1.821 đ | cost, B40 |
| Giá sàn (3 ×) | 5.462 đ | price, B23 (mỗi job) hoặc B24 (mỗi đơn vị tính tiền) |
| Giá trần (cách bạn chọn) | 12.600.000 đ/tháng (tức 6.000 đ/đơn vị) | price, B29 (một tháng) hoặc B30 (mỗi đơn vị tính tiền) |
| Giá bán đề xuất | 5.800 đ | price, B6 |
| Biên lãi gộp | 68,6% | price, B21 |
| Ngưỡng sống còn | 54,9% | price, B34 |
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
- Lý do (một câu): Tư vấn viên của trung tâm tự xử lý 900 ca chuyển người (vốn cần quyền giảm giá và gọi chốt sau học thử) nên khoản 5.400.000đ chuyển người nằm ở phía trung tâm, startup chỉ tính 450.000đ QA nội bộ 5% vào chi phí để giữ giá sàn ở 5.462đ thay vì bị đẩy lên 13.176đ vượt trần 6.000đ nếu chọn biến thể B.

## Giá trần: chọn cách nào

- Lý do chọn: Trần theo nhân công (50–70% của 18.000.000đ/tháng) ra 9.000.000–12.600.000 đ/tháng (tối đa 6.000đ/job), còn trần theo giá trị (10–25% của 324.000.000đ doanh thu học thử) ra 32.400.000–81.000.000 đ/tháng (tối đa 38.571đ/job), chênh nhau 6,4 lần; tôi chọn trần **Nhân công** vì chủ trung tâm tự kiểm được ngay trên bảng lương hai tư vấn viên ca tối thay vì tranh cãi AI đóng góp bao nhiêu phần trăm trong việc học viên đóng học phí.

## Ngưỡng sống còn

- Một câu: Ngưỡng sống còn là **54,9%** (để đạt biên lãi gộp 60% ở giá 5.800đ/job), hiện tại eval đạt **70,0%** tức dư vùng đệm **+15,1 điểm %** (giảm xuống 60% vẫn còn biên 63,4%, xuống 50% mới tụt về 56,1%); nếu containment thực tế rơi dưới 60% trong 2 tuần liên tiếp sẽ ưu tiên sửa prompt/cập nhật bảng học phí để kéo lại containment lên ≥ 65% trước khi xét tăng giá.
