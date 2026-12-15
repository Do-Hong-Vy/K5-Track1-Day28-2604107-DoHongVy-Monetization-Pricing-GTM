# Trạm 2 · Đếm cái gì (ô 2)

Cách làm: [docs/04](../docs/04-tram-2-dem-cai-gi.md). Giữ nguyên các tiêu đề `##`, cột đầu của mỗi bảng và chữ trước dấu `:`.

## Chấm hai trục

Theo thực tế hôm nay, không theo kế hoạch.

| Trục | Mức (Thấp / Trung bình / Cao) | Bằng chứng (eval Day 21, log, …) |
|---|---|---|
| Attribution: đo được việc xong là nhờ AI không? | Trung bình | Log webhook Zalo OA / Fanpage xác nhận chính xác 2.100 cuộc hội thoại/tháng do AI tự trả lời xong không chuyển người (khớp eval 70%), nhưng chưa có bằng chứng kiểm chứng đầy đủ để quy 100% việc 54 học viên đóng học phí là nhờ AI vì tư vấn viên vẫn chốt sau học thử. |
| Autonomy: AI tự làm từ đầu tới cuối, hay cần người? | Trung bình | Kết quả eval và chạy thử Đề bài A đạt 70% containment (AI tự giải quyết trọn vẹn 2.100 cuộc/tháng); 30% còn lại (900 cuộc) vẫn phải chuyển tư vấn viên xử lý giảm giá, ca khó hoặc gọi chốt. |

## Hai sản phẩm thật để so

Mở link, tự xem trang giá, rồi mới ghi. AI hay bịa giá của sản phẩm khác. Ngày tra ghi dạng dd/mm/yyyy.

| Sản phẩm | Làm việc gì giống bạn | Đơn vị đếm | Giá | Link trang giá | Ngày tra |
|---|---|---|---|---|---|
| Intercom Fin AI Agent | Trợ lý AI giải đáp hội thoại khách hàng đa kênh và tự chuyển nhân viên khi không xử lý được | Outcome (mỗi hội thoại giải quyết xong, tối đa 1 outcome/cuộc, mở lại thì hoàn phí) | 0,99 USD / outcome (~25.740đ theo tỷ giá 26.000đ/USD) cho chat & email, kèm gói nền Helpdesk | https://www.intercom.com/pricing | 15/12/2026 |
| Fchat | Phần mềm chatbot và livechat tự động trên fanpage Facebook, Zalo OA phổ biến cho SME tại Việt Nam | Hybrid theo bậc tệp khách hàng + số ghế nhân viên | Gói Business: 999.000đ/tháng (đã gồm VAT) cho 10.000 khách hàng, 5 nhân viên (+20.000đ/nhân viên thêm) | https://fchat.vn/price | 15/12/2026 |

## Decision Note (3 câu)

1. Đơn vị chọn: Usage theo số **cuộc hội thoại hoàn thành** (tức các cuộc AI tự trả lời xong hoặc đặt xong lịch học thử mà không chuyển tư vấn viên; không thu phí 900 ca chuyển người mỗi tháng).
2. Attribution và autonomy, bằng chứng: Cả Attribution và Autonomy hiện ở mức **Trung bình**, có bằng chứng từ eval và log webhook đạt 70% containment (2.100/3.000 cuộc tự hoàn thành mỗi tháng), đủ để chứng minh AI gánh trọn từng cuộc hội thoại nhưng chưa đủ để thu theo kết quả đóng học phí cuối cùng.
3. Lệch khỏi gợi ý của ma trận, lý do thị trường: Lựa chọn này bám sát ma trận Attribution × Autonomy — không thu theo Seat (dễ lỗ khi trung tâm nhỏ và trung tâm lớn chênh lệch lượng tin nhắn gấp nhiều lần), không thu theo Outcome học viên (dễ tranh chấp công lao với tư vấn viên chốt sau học thử), và giúp chủ trung tâm so trực tiếp hóa đơn ~12,18 triệu/tháng với bảng lương 18 triệu của 2 tư vấn viên ca tối.

## Nếu chọn hybrid

- Phần nền cố định mua được: Không chọn hybrid (trong 90 ngày đầu giữ cấu trúc Usage thuần theo cuộc hội thoại hoàn thành kèm trần ngân sách tự chọn để chủ trung tâm dễ thử nghiệm không rào cản; từ tháng thứ 6 sẽ cân nhắc gói hybrid gồm phí nền 1.200.000đ/tháng phủ chi phí hạ tầng cho các trung tâm nhỏ dưới 1.000 cuộc/tháng).
