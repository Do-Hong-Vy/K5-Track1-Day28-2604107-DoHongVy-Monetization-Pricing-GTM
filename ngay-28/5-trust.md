# Trạm 5 · Vì sao họ tin (ô 4)

Cách làm: [docs/07](../docs/07-tram-5-vi-sao-ho-tin.md). Giữ nguyên các tiêu đề và cột đầu của bảng.

## Ba câu người duyệt mua luôn hỏi

Trả lời bằng văn bản, cụ thể cho sản phẩm của bạn. Không viết "AI của chúng tôi rất chính xác". Thành thật về khoảng trống được điểm cao hơn bịa nội dung.

### 1. AI có bịa không, nói sai với khách thì sao?

Trợ lý chỉ được phép trích xuất học phí và lịch khai giảng từ **bảng dữ liệu đã khóa nguồn** do chính trung tâm tải lên (không tự suy diễn từ trí nhớ mô hình), đạt mức tự xử lý đúng **70%** trong bộ kiểm thử (eval) và chạy thử. Mọi câu hỏi ngoài dữ liệu chuẩn, yêu cầu giảm giá/học bổng hoặc khiếu nại (chiếm **30%**, khoảng 900 cuộc/tháng) được cấu hình chuyển thẳng sang tư vấn viên kèm tóm tắt ngữ cảnh; đội ngũ chúng tôi đọc QA nội bộ **5%** số hội thoại mỗi tháng và có nút **ngắt khẩn cấp (kill-switch) trong 1 phút** để đưa toàn bộ tin nhắn về người trực. Theo cam kết SLA bằng văn bản: bất kỳ hội thoại nào AI báo sai học phí hoặc lịch khai giảng sẽ được miễn phí toàn bộ cuộc hội thoại đó và bồi hoàn tối đa 1 tháng phí dịch vụ nếu gây thiệt hại trực tiếp.

### 2. Dữ liệu có bị dùng để huấn luyện mô hình không?

**Không.** Toàn bộ tin nhắn tư vấn, số điện thoại phụ huynh, tên học viên, lịch học thử và bảng học phí nội bộ của trung tâm được xử lý qua API doanh nghiệp ở chế độ **Zero-Data-Retention (không lưu trữ để huấn luyện mô hình nền)**. Dữ liệu của từng trung tâm được tách biệt hoàn toàn theo mã định danh riêng (`tenant isolation`), mã hóa khi truyền và lưu trữ, ký kèm Phụ lục Bảo vệ Dữ liệu (DPA) và chỉ giữ log hội thoại tối đa 90 ngày để phục vụ đối soát hóa đơn và QA nội bộ theo yêu cầu của trung tâm.

### 3. Công ty bạn ngừng hoạt động thì dữ liệu ở đâu, lấy lại thế nào?

Toàn bộ lịch sử chat gốc vẫn nằm nguyên trên **Zalo OA, Fanpage Facebook và hệ thống CRM EduManager** do chính trung tâm làm chủ sở hữu, chúng tôi không độc quyền nắm giữ tệp khách hàng của bạn. Trong hệ thống của trợ lý, chủ trung tâm có nút tự xuất toàn bộ dữ liệu hội thoại, lịch học thử và bảng câu hỏi thường gặp ra định dạng **CSV/JSON** bất kỳ lúc nào; trường hợp công ty ngừng vận hành hoặc chấm dứt hợp đồng, chúng tôi cam kết thông báo trước tối thiểu **30 ngày**, bàn giao trọn bộ dữ liệu xuất chuẩn trong vòng **7 ngày làm việc** và xóa sạch toàn bộ bản sao trên máy chủ sau 30 ngày kèm biên bản xác nhận.

## Bộ bằng chứng

Cột "Trạng thái" ghi `Đã có` hoặc `Chưa có`. Đã có: ghi nội dung cụ thể. Chưa có: ghi người làm và deadline (dd/mm/yyyy). Không ô nào trống.

| Tài sản | Trả lời câu gì | Nguồn trong khóa | Trạng thái | Nội dung cụ thể, hoặc người làm + deadline |
|---|---|---|---|---|
| Báo cáo eval | Đúng bao nhiêu %, ca nào chuyển người | Day 21 | Chưa có | Kỹ sư AI & QA (Đỗ Hồng Vỹ) hoàn thiện bộ 50 ca eval riêng cho bảng học phí trung tâm tiếng Anh và báo cáo lỗi sai giá trước 22/12/2026 (hiện có mức containment 70% từ chạy thử và khung playbook Day 21). |
| Rủi ro và trách nhiệm | Ai chịu khi sai, quyền dừng ở đâu | Day 22 | Chưa có | Founder và cố vấn pháp lý hoàn thiện Phụ lục DPA (zero-training), điều khoản SLA bồi hoàn khi báo sai học phí và Harm Map dữ liệu phụ huynh/trẻ em trước 25/12/2026. |
| Chuỗi cổng, luật dừng | Sai thì rút lại thế nào | Day 23 | Đã có | Bộ quy tắc 4 mức tự động và công tắc ngắt khẩn cấp 1 phút trên Zalo OA/Fanpage (tự chuyển người 100% ca giảm giá, khiếu nại và câu hỏi ngoài bảng học phí, kế thừa từ Day 23). |
| Kinh tế đơn vị | Bạn có sống đủ lâu để phục vụ tôi không | Day 24, Trạm 3 hôm nay | Đã có | Bảng tính `ngay-28/3-cost-price.xlsx` đủ 4 lớp chi phí (1.821đ/job hoàn thành, giá bán 5.800đ, biên gộp 68,6%, biên sau chia EduManager 55,2%, ngưỡng sống còn ≥ 54,9%). |
| Operating dashboard | Bạn có biết mình đang tốt hay xấu không | Day 27 | Đã có | Dashboard 3 tầng theo khung Day 27 (đèn báo sớm containment tuần, tỷ lệ retry, chi phí AI/job với cửa sổ 14 ngày) kèm 5 luật xử lý NẾU–TRONG–THÌ–KHÔNG THÌ. |
| Báo cáo cho người giữ tiền | Họ thấy giá trị bằng ngôn ngữ của họ | Hôm nay | Đã có | Mẫu báo cáo tháng gồm 4 chỉ số tài chính và vận hành (lịch học thử, tiền lương tiết kiệm, hội thoại tự xong ngoài giờ, tốc độ phản hồi) ở bảng dưới. |

## Báo cáo tháng gửi người giữ tiền

Phác thảo 3–4 con số, nói bằng ngôn ngữ của người giữ tiền (như BIVA: vé, tiền, xếp hạng so với nhân viên), không phải độ chính xác mô hình.

| Con số | Giá trị mẫu một tháng | Vì sao người giữ tiền quan tâm |
|---|---|---|
| Số lịch học thử trợ lý đặt thành công | 180 lịch (tương đương ~54 học viên đăng ký, 324.000.000đ học phí kỳ vọng) | Gắn thẳng việc dùng AI với doanh thu tuyển sinh mới của trung tâm. |
| Tiền tiết kiệm so với thuê ca trực tối | 5.820.000đ/tháng (hóa đơn AI 12.180.000đ so với lương 2 tư vấn viên 18.000.000đ) | Chứng minh rõ mỗi tháng bảng lương giảm được gần 6 triệu đồng tiền mặt. |
| Số cuộc tư vấn tự giải quyết xong ngoài giờ (18h–23h & cuối tuần) | 2.100 cuộc tự xong (trong đó ~945 cuộc ngoài giờ, 900 cuộc khó chuyển người) | Cho thấy đội ngũ tư vấn được giải phóng khỏi 70% tin nhắn lặp lại để tập trung chốt học viên. |
| Thời gian phản hồi đầu tiên & xếp hạng ca trực | 12 giây (nhanh gấp 140 lần mức 28 phút trung bình; xếp hạng #1 ca tối) | Giảm rơi rụng phụ huynh hỏi học phí buổi tối trước khi họ chuyển sang trung tâm đối thủ. |
