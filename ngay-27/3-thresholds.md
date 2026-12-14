# Trạm 3 · Ngưỡng

Cách làm: [docs/05](../docs/05-tram-3-nguong.md). **Commit và push file này TRƯỚC khi mở Khối 2** ([docs/08](../docs/08-khoi-2-so-thang-dau.md)). Coach mở lịch sử commit để kiểm.

Mỗi chỉ số trong `2-metrics.csv` một dòng, cùng `id`. Cột "Nguồn" mở đầu bằng một trong ba nhãn:

- `NGÀNH: <tên benchmark trong deck Day 27> · kiểm tra <dd/mm/yyyy>`. Không có số ngành cho chỉ số đó thì đừng bịa: chuyển sang TỰ ĐO.
- `TỰ TÍNH: xem phép tính <id>`: phép tính ghi ở mục dưới. **Ít nhất 2 ngưỡng TỰ TÍNH.**
- `TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ <dd/mm/yyyy>, dự kiến có mốc ngày <dd/mm/yyyy>`. Khi đó ô Xanh / Vàng / Đỏ ghi `chưa có mốc`. Đây là câu trả lời hợp lệ.

**Khối 1 của bài A (số của đề, dùng cho mọi phép tính dưới đây):** giá 99.000đ/tháng · chi phí AI trung bình mỗi người trả tiền 28.000đ/tháng · chi phí AI của 10% người trả tiền dùng nặng nhất 85.000đ/tháng mỗi người · chi phí AI mỗi người miễn phí 2.500đ/tháng · CAC 420.000đ mỗi người trả tiền · mục tiêu LTV/CAC ≥ 3 và hoàn vốn CAC ≤ 6 tháng.

| id | Chỉ số | Xanh | Vàng | Đỏ | Nguồn | Lý do (một câu) |
|---|---|---|---|---|---|---|
| L1 | Kích hoạt ngày đầu | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ (2 tháng đăng ký) từ 14/12/2026, dự kiến có mốc ngày 14/02/2027 | Khối 1 không cho cách suy ra tỷ lệ kích hoạt cần có, và tôi không tìm được benchmark công khai cho "ghi xong biên bản đầu tiên trong 24 giờ", nên đo 2 chu kỳ của chính Keeply rồi lấy làm mốc thay vì đoán. |
| L2 | Độ sụt giữ chân W4→W6 (đèn bật trước) | ≤ 1,3%/tuần | 1,3–2,0%/tuần | > 2,0%/tuần | TỰ TÍNH: xem phép tính L2 | Người còn ghi biên bản sau W4 là nguồn người trả tiền lâu dài; nếu họ rời nhanh hơn 1,3%/tuần (≈ 5,6%/tháng) thì LTV/CAC không đạt 3, nhanh hơn 2,0%/tuần (≈ 8,5%/tháng) thì LTV/CAC dưới 2. |
| O1 | Miễn phí → trả tiền trong 35 ngày | ≥ 4,5% | 2,1–4,5% | < 2,1% | NGÀNH: RevenueCat State of Subscription Apps 2026, download-to-paid D35, app freemium: trung vị 2,1%, tứ phân vị trên 4,5% · kiểm tra 14/12/2026 | Keeply là freemium (3 cuộc họp miễn phí), nên dưới trung vị ngành nghĩa là mỗi người miễn phí tốn 2.500đ/tháng mà phễu không ra tiền; xanh đặt ở tứ phân vị trên vì CAC 420.000đ chỉ đứng được khi chuyển đổi tốt hơn mức giữa. |
| O2 | Chi phí AI của 10% người trả tiền dùng nặng nhất | ≤ 85.000đ/người/tháng | 85.000–95.000đ | > 95.000đ | TỰ TÍNH: xem phép tính O2 | Trên 95.000đ thì chỉ riêng nhóm dùng nặng đã đẩy chi phí AI trung bình quá 29.000đ, làm hoàn vốn CAC vượt 6 tháng, và mỗi người nhóm này gần như không còn lãi ở giá 99.000đ. |
| O3 | Chi phí AI gộp mỗi người trả tiền (gồm phần người miễn phí) | ≤ 29.000đ/tháng | 29.000–51.700đ | > 51.700đ | TỰ TÍNH: xem phép tính O3 | Trên 29.000đ là hoàn vốn CAC vượt 6 tháng; trên 51.700đ thì dù churn đạt mục tiêu 5,6% LTV/CAC vẫn dưới 2, tức mỗi đồng quảng cáo không thu về nổi 2 đồng lãi gộp. |
| G1 | Rời bỏ tháng của người trả tiền | ≤ 5,6%/tháng | 5,6–8,5%/tháng | > 8,5%/tháng | TỰ TÍNH: xem phép tính G1 · đối chiếu NGÀNH: RevenueCat State of Subscription Apps 2026, gói tháng còn 8% sau năm đầu · kiểm tra 14/12/2026 | 5,6% là mức rời bỏ cao nhất mà LTV/CAC vẫn ≥ 3 với lãi gộp 71.000đ; trung vị ngành (≈ 19%/tháng) nằm sâu trong vùng đỏ của Keeply, nên không lấy trung vị làm đích. |

## Phép tính TỰ TÍNH

Mỗi ngưỡng TỰ TÍNH một mục `### <id>`. Suy ngược từ Khối 1 của bài A. Mọi phép tính đã bấm lại bằng máy (Python) ngày 14/12/2026.

### G1

- Lãi gộp mỗi người trả tiền mỗi tháng = 99.000 − 28.000 = 71.000đ
- Muốn LTV/CAC ≥ 3 thì LTV ≥ 3 × 420.000 = 1.260.000đ
- LTV = 71.000 ÷ churn, nên churn ≤ 71.000 ÷ 1.260.000 ≈ 0,0563 = **5,6%/tháng** (khách phải ở lại ≥ 1 ÷ 0,0563 ≈ 17,7 tháng)
- Ngưỡng đỏ: LTV/CAC < 2 khi churn > 71.000 ÷ (2 × 420.000) = 71.000 ÷ 840.000 ≈ **8,5%/tháng**
- Đối chiếu ngành: gói tháng còn 8% sau 12 tháng, tức churn trung bình ≈ 1 − 0,08^(1/12) ≈ 19%/tháng. Trung vị ngành đã ở vùng đỏ của Keeply.
- Lưu ý: phép tính dùng lãi gộp chưa trừ chi phí người miễn phí, là trường hợp lạc quan. Nếu O3 cao hơn 28.000đ thì trần churn còn thấp hơn: churn ≤ (99.000 − O3) ÷ 1.260.000.

### L2

- Từ G1: churn tháng tối đa 5,6% (xanh) và 8,5% (đỏ).
- Một tháng ≈ 52 ÷ 12 ≈ 4,33 tuần. Độ sụt mỗi tuần tương đương = 1 − (1 − churn tháng)^(12/52)
- Xanh: 1 − (1 − 0,0563)^(12/52) ≈ 1 − 0,9867 ≈ **1,3%/tuần**
- Đỏ: 1 − (1 − 0,0845)^(12/52) ≈ 1 − 0,9798 ≈ **2,0%/tuần**
- Cách đo trên một đợt: L2 = (R4 − R6) ÷ R4 ÷ 2, với R4, R6 là % người của đợt còn ghi xong ≥ 1 biên bản trong tuần W4, W6.
- Giả định: người trả tiền là tập con dùng đều nhất của đợt; nếu cả nhóm còn dùng sau W4 vẫn sụt nhanh hơn mức trên thì người trả tiền đến từ đợt đó sẽ huỷ ít nhất nhanh như vậy. Dashboard là giả thuyết: sau 2 chu kỳ kiểm lại L2 có thật sự đi trước G1 không.

### O2

- Chi phí AI trung bình của 90% người trả tiền còn lại = (28.000 − 0,1 × 85.000) ÷ 0,9 = 19.500 ÷ 0,9 ≈ 21.700đ/tháng
- Trần chi phí AI trung bình để hoàn vốn ≤ 6 tháng: 420.000 ÷ 6 = 70.000đ lãi gộp, tức chi phí AI ≤ 99.000 − 70.000 = 29.000đ (xem O3)
- Chi phí trung bình = 0,9 × 21.700 + 0,1 × x ≤ 29.000, nên x ≤ (29.000 − 19.500) ÷ 0,1 = **95.000đ/người/tháng** (đỏ khi vượt)
- Xanh ≤ 85.000đ: mức của Khối 1, khi đó chi phí trung bình 28.000đ và hoàn vốn = 420.000 ÷ 71.000 ≈ 5,9 tháng.
- Đây là trần lỏng nhất vì giả sử người miễn phí không tốn gì; có người miễn phí thì trần của nhóm dùng nặng còn thấp hơn.
- Kiểm tra câu hỏi "10% người dùng tăng gấp ba lượng dùng": x ≈ 3 × 85.000 = 255.000đ > 95.000đ, đèn này đỏ trước khi lãi gộp tháng kịp hiện ra.

### O3

- Hoàn vốn CAC = 420.000 ÷ (99.000 − O3) ≤ 6 tháng, nên 99.000 − O3 ≥ 70.000, tức O3 ≤ **29.000đ/tháng** (xanh)
- Đỏ: dù churn đạt mục tiêu 5,63%, LTV/CAC < 2 khi lãi gộp < 2 × 420.000 × 0,0563 ≈ 47.300đ, tức O3 > 99.000 − 47.300 ≈ **51.700đ/tháng** (hoàn vốn khi đó = 420.000 ÷ 47.300 ≈ 8,9 tháng)
- Hệ quả cho gói miễn phí: ở mức xanh, mỗi người trả tiền (28.000đ) chỉ gánh thêm được (29.000 − 28.000) ÷ 2.500 = 0,4 người miễn phí; trước khi đỏ, gánh được (51.700 − 28.000) ÷ 2.500 ≈ 9,5 người miễn phí.
- Vì sao gộp người miễn phí: đó là tiền công ty trả mỗi tháng để nuôi phễu; không gộp thì lãi gộp trên dashboard đẹp hơn thực tế.
