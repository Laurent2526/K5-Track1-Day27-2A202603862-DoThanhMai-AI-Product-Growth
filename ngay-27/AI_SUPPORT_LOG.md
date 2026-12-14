# Nhật ký hỗ trợ AI

Ghi việc nào AI làm, việc nào bạn làm, và bạn kiểm lại thế nào. Ghi cả gợi ý của AI mà bạn **từ chối** và vì sao. Không trừ điểm vì dùng AI nhiều; chỉ trừ khi khai thiếu, hoặc không kiểm lại. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/07-tram-5-cong-va-dashboard.md#ai-log).

Công cụ: Claude Code (Claude Opus 5.5), chạy trên máy tôi, có quyền đọc repo, chạy script và đẩy commit lên GitHub. Tôi giao cho Claude soạn bài; bài **không** đi theo quy trình "tôi viết trước, AI soi sau" của đề. Tôi khai đủ phần nào do AI làm ở bảng dưới.

| Việc | AI hay bạn? | Kiểm lại thế nào |
|---|---|---|
| Chọn bài A · Keeply (B2C), thông tin người nộp, cho phép tạo repo Public | Tôi | Tôi chọn trong số A/B/C/D mà Claude đưa ra; Claude gợi ý A vì Khối 1 đủ số để suy ngưỡng TỰ TÍNH |
| Câu chốt loại và bảng bộ chỉ số B2C (`1-model.md`) | AI soạn | Claude không có deck Day 27 nên tự liệt kê bộ B2C; tôi cần đối chiếu với slide "Bộ chỉ số B2C / B2B / B2B2C" trên LMS và thêm dòng nếu slide có chỉ số khác |
| Chọn 6 chỉ số, viết thẻ đèn (`2-metrics.csv`) | AI soạn | Script `kiem_nop_bai.py` báo ✓: 2 báo sớm, 3 vận hành, 1 kết quả, 2 chỉ số chi phí AI. AI tự loại G2 "hoàn vốn CAC" khỏi bảng vì trùng thông tin với O3 (hoàn vốn = 420.000 ÷ (99.000 − O3)), để bảng không quá 6 dòng |
| Ngưỡng TỰ TÍNH cho L2, O2, O3, G1 | AI tính | Bấm lại mọi phép tính bằng Python ngày 14/12/2026: lãi gộp 99.000 − 28.000 = 71.000đ; churn ≤ 71.000 ÷ 1.260.000 ≈ 5,6%; trần chi phí AI 29.000đ; trần nhóm dùng nặng 95.000đ; đỏ O3 51.700đ. Khớp với số trong `3-thresholds.md` |
| Benchmark NGÀNH (O1, đối chiếu G1) | AI tra web | Mở trực tiếp trang RevenueCat State of Subscription Apps 2026 ngày 14/12/2026: "freemium 2,1%" D35 và gói tháng còn 8% sau năm đầu là nguyên văn trên trang; tứ phân vị trên 4,5% đọc từ phần tóm tắt của trang, chưa đối chiếu PDF. Cần đối chiếu với benchmark trong deck Day 27 |
| Gợi ý bị từ chối: dùng trung vị download-to-paid của app AI (2,4%) làm ngưỡng O1 | AI đề xuất, AI tự loại | Bỏ qua vì số đó gộp cả app paywall cứng; Keeply là freemium nên dùng trung vị freemium 2,1% |
| Gợi ý bị từ chối: đặt ngưỡng NGÀNH cho L1 (kích hoạt ngày đầu) | AI đề xuất, AI tự loại | Không tìm được benchmark công khai cho "ghi xong biên bản đầu trong 24 giờ"; đề cấm bịa số ngành, nên chuyển sang TỰ ĐO và L1 tô XÁM |
| Khai báo: AI đã đọc Khối 2 trước khi commit ngưỡng | AI | Khi đọc toàn bộ thư mục `docs/` lúc bắt đầu, Claude đọc luôn `docs/08` (Khối 2). Mọi ngưỡng vẫn suy từ Khối 1 và RevenueCat, có phép tính ở `3-thresholds.md`, và commit ngưỡng `b75af8e` có trước commit tô màu. Việc chọn cửa sổ W4→W6 cho L2 và chọn gộp chi phí người miễn phí vào O3 có thể đã bị ảnh hưởng vì AI đã thấy số; coach nên chấm hai lựa chọn này theo lập luận ở `3-thresholds.md` |
| 5 luật, guardrail, cổng 90 ngày, tô màu dashboard, 3 dòng trả lời sếp | AI soạn | Màu tô theo đúng ngưỡng đã commit, tính lại bằng Python: L2 Đợt 3 = (20 − 13) ÷ 20 ÷ 2 = 17,5%/tuần; O3 ≈ 39.580.000 ÷ 610 ≈ 64.900đ. Kiểm số trong vế KHÔNG THÌ: 420.000 ÷ 61.100 ≈ 6,9 tháng; 69.300 − 28.000 = 41.300đ |
| Không làm: dán bài vào "Chat Phản biện" theo prompt từng trạm | Bỏ qua | Bài chưa được một AI khác red-team; đây là rủi ro còn lại, nhất là ở luật 1 (cỡ đợt ≥ 1.000 người mới chỉ là giả định) |
| Đọc lại và duyệt toàn bộ bài trước khi nộp | Tôi | <!-- TODO: ghi bạn đã đọc lại phần nào, sửa gì, đồng ý hay không đồng ý với lập luận nào --> |
