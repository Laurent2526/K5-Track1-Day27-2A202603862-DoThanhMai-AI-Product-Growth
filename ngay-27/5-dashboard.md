# Trạm 5 · Operating Dashboard

Cách làm: [docs/07](../docs/07-tram-5-cong-va-dashboard.md). **Chỉ tô màu sau khi đã commit `3-thresholds.md`**, bằng số tháng đầu ở [Khối 2](../docs/08-khoi-2-so-thang-dau.md) (bài D: số giả định, ghi rõ là giả định). Tô theo đúng ngưỡng đã commit, không sửa ngưỡng cho đèn xanh.

Màu viết HOA: `XANH`, `VÀNG`, `ĐỎ`, hoặc `XÁM` khi chưa tính được từ Khối 2 (chỉ số XÁM phải có trong mục "Chưa đo được"). Giữ nguyên chữ trước dấu `:` và tiêu đề cột để script đọc được. Cả trang phải vừa một trang.

- Sản phẩm: Keeply · app AI ghi biên bản họp cho cá nhân
- Loại: B2C
- Cập nhật: 14/12/2026
- ĐÈN BẬT TRƯỚC: L2 · Độ sụt giữ chân W4→W6 · hiện 17,5%/tuần ở đợt mới nhất (Đợt 3) · ĐỎ

## Chỉ số

| Tầng | id | Chỉ số | Hiện | Xanh / Vàng / Đỏ | Nguồn | Báo trước cho | Màu |
|---|---|---|---|---|---|---|---|
| BÁO SỚM | L1 | Kích hoạt ngày đầu | 34% (4.080 ÷ 12.000), mới 1 chu kỳ | chưa có mốc | TỰ ĐO, có mốc 14/02/2027 | L2, O1 | XÁM |
| BÁO SỚM | L2 | Độ sụt giữ chân W4→W6 (đèn bật trước) | Đợt 3: (20 − 13) ÷ 20 ÷ 2 = 17,5%/tuần · Đợt 2: (34 − 32) ÷ 34 ÷ 2 ≈ 2,9% · Đợt 1: (37 − 35) ÷ 37 ÷ 2 ≈ 2,7% | ≤ 1,3% / 1,3–2,0% / > 2,0% mỗi tuần | TỰ TÍNH | G1 | ĐỎ |
| VẬN HÀNH | O1 | Miễn phí → trả tiền trong 35 ngày | 5,1% (Khối 2: dùng thử → trả tiền; 610 ÷ 12.000 ≈ 5,1%) | ≥ 4,5% / 2,1–4,5% / < 2,1% | NGÀNH: RevenueCat SOSA 2026 | G1 | XANH |
| VẬN HÀNH | O2 | Chi phí AI của 10% người trả tiền dùng nặng nhất | Khối 2 không có chi phí theo từng người | ≤ 85.000đ / 85.000–95.000đ / > 95.000đ | TỰ TÍNH | O3, G1 | XÁM |
| VẬN HÀNH | O3 | Chi phí AI gộp mỗi người trả tiền | Ước bằng đơn giá Khối 1: (610 × 28.000 + 9.000 × 2.500) ÷ 610 = 39.580.000 ÷ 610 ≈ 64.900đ | ≤ 29.000đ / 29.000–51.700đ / > 51.700đ | TỰ TÍNH | G1 | ĐỎ |
| KẾT QUẢ | G1 | Rời bỏ tháng của người trả tiền | Chưa có kỳ gia hạn nào trong Khối 2 | ≤ 5,6% / 5,6–8,5% / > 8,5% mỗi tháng | TỰ TÍNH | | XÁM |

Đọc nhanh: O1 XANH (chuyển đổi tốt hơn tứ phân vị trên của ngành), nhưng cả hai đèn lái được đều đỏ. Đường giữ chân của đợt sau chiến dịch quảng cáo lớn không phẳng lại, và 9.000 người miễn phí (≈ 14,8 người cho mỗi người trả tiền) đẩy chi phí AI gộp lên ≈ 64.900đ, tức hoàn vốn ≈ 420.000 ÷ (99.000 − 64.900) ≈ 12,3 tháng thay vì ≤ 6.

## 5 luật (⏹ = luật ngừng)

1. ⏹ NẾU L2 > 2,0%/tuần TRONG 2 đợt liên tiếp VÀ mỗi đợt ≥ 1.000 người THÌ dừng kênh quảng cáo mang về đợt đỏ, gọi 20 người đã bỏ sau W1 KHÔNG THÌ không tăng ngân sách hay mở kênh quảng cáo mới để bù đăng ký.
2. ⏹ NẾU O3 > 51.700đ/tháng TRONG 2 tuần liên tiếp THÌ cắt gói miễn phí 3 → 1 cuộc họp cho tài khoản mới, chuyển người miễn phí sang mô hình rẻ, dừng khuyến mãi miễn phí KHÔNG THÌ không tăng giá người đang trả hay đổ thêm quảng cáo để pha loãng chi phí.
3. NẾU O2 > 95.000đ/người/tháng TRONG 2 tuần liên tiếp VÀ nhóm ≥ 30 người THÌ tách gói, giới hạn gói 99.000đ ở mức 85.000đ chi phí AI KHÔNG THÌ không tăng giá cho toàn bộ người trả tiền.
4. NẾU O1 < 2,1% TRONG 3 đợt liên tiếp VÀ mỗi đợt ≥ 1.000 người THÌ gọi 15 người dùng hết gói miễn phí, A/B lời mời nâng cấp sau biên bản thứ 3 KHÔNG THÌ không giảm giá hay tặng tháng đầu.
5. ⏹ NẾU G1 > 8,5% TRONG 2 tháng liên tiếp VÀ ≥ 300 người trả tiền THÌ đóng băng ngân sách quảng cáo, gọi 20 người vừa huỷ KHÔNG THÌ không tặng giảm giá giữ chân.

- GUARDRAIL: Khi đẩy O1 lên (Luật 4), L2 của đợt đó không được vượt 2,0%/tuần; khi cắt chi phí AI (Luật 2, 3), O1 không được rơi dưới 2,1% trong 2 đợt liên tiếp.
- LUẬT CHẠY ĐẦU TIÊN: Luật 1, vì Đợt 2 (≈ 2,9%/tuần) và Đợt 3 (17,5%/tuần) là 2 đợt liên tiếp vượt ngưỡng đỏ 2,0%/tuần. Cỡ đợt: Khối 2 không ghi; 12.000 đăng ký chia 3 đợt ≈ 4.000 người mỗi đợt, đủ điều kiện VÀ ≥ 1.000 (giả định, xác nhận trên bảng sự kiện sáng thứ Hai). O3 cũng ĐỎ (≈ 64.900đ > 51.700đ) nhưng Luật 2 chưa chạy: số này ước từ đơn giá Khối 1 và một điểm cuối tháng, chưa có 2 tuần hoá đơn 7 ngày cuộn. Kéo hoá đơn trong tuần này; xác nhận được thì Luật 2 chạy ngay sau.

## Cổng 90 ngày

Mỗi cổng đúng **một** chỉ số gác cổng, một ngưỡng có số, bằng chứng phải tồn tại (một file, một báo cáo, một log), và quyết định nếu trượt: FIX, PIVOT hay KILL. Ngày 30 là cổng **học**, không đặt mục tiêu doanh thu. FIX chỉ được dùng một lần cho cùng một vấn đề.

| Cổng | Chỉ số | Ngưỡng | Bằng chứng | Nếu trượt |
|---|---|---|---|---|
| Ngày 30 (13/01/2027) · cổng học: có kênh nào mang về người dùng thành thói quen hằng tuần không? | L2 · độ sụt giữ chân W4→W6, tách theo kênh | ≥ 1 kênh có 2 đợt liên tiếp L2 ≤ 2,0%/tuần, mỗi đợt ≥ 1.000 người | File `cohort_L2_theo_kenh.csv` xuất từ bảng sự kiện `note_completed`, kèm truy vấn SQL đã dùng | FIX: sửa luồng đầu (ghi xong biên bản đầu trong 24 giờ) và đo lại 2 đợt; FIX này chỉ dùng một lần |
| Ngày 60 (12/02/2027) | O3 · chi phí AI gộp mỗi người trả tiền | ≤ 51.700đ/tháng (ra khỏi vùng đỏ) | Hoá đơn 30 ngày của nhà cung cấp mô hình ÷ số người trả tiền cuối kỳ từ báo cáo cổng thanh toán | PIVOT: bỏ gói miễn phí, chuyển sang dùng thử 7 ngày phải nhập thẻ |
| Ngày 90 (14/03/2027) | G1 · rời bỏ tháng của người trả tiền | ≤ 8,5%/tháng ở cả tháng 2 và tháng 3 | Báo cáo huỷ và gia hạn theo tháng xuất từ cổng thanh toán | KILL: dừng toàn bộ quảng cáo trả phí cho Keeply cá nhân |

- KILL CRITERIA: Nếu đến ngày 14/03/2027 G1 (rời bỏ tháng của người trả tiền) vẫn > 8,5% trong 2 tháng liên tiếp, tức LTV/CAC < 2, thì dừng hẳn quảng cáo trả phí và ngừng bán gói Keeply cá nhân.

## Chưa đo được

| Chỉ số | Cần gì để đo | Khi nào có số |
|---|---|---|
| L1 · Kích hoạt ngày đầu | Khối 2 mới cho 1 chu kỳ (34%); cần đợt tháng thứ 2, kèm trường thời lượng âm thanh để loại ghi âm thử, rồi lấy trung bình 2 chu kỳ làm mốc TỰ ĐO | 14/02/2027 |
| O2 · Chi phí AI của 10% người trả tiền dùng nặng nhất | Log số phút âm thanh và token gắn `user_id`, nhân đơn giá mô hình; Khối 2 chỉ có tổng số người, không có chi phí theo người | 28/12/2026 |
| G1 · Rời bỏ tháng của người trả tiền | Khối 2 là tháng đầu, chưa tới kỳ gia hạn; cần báo cáo huỷ và gia hạn tháng 2 từ cổng thanh toán | 14/01/2027 |
| O3 · Chi phí AI gộp (số thật) | Số trên bảng đang ước bằng đơn giá Khối 1; cần 2 tuần hoá đơn 7 ngày cuộn của nhà cung cấp mô hình để xác nhận Luật 2 | 28/12/2026 |
