# Trạm 1 · Chốt mô hình và lấy bộ chỉ số

Cách làm: [docs/03](../docs/03-tram-1-mo-hinh.md). Trả lời theo **thực tế hôm nay**, không theo kế hoạch năm sau. Giữ nguyên chữ trước dấu `:` để script đọc được.

## Ba câu hỏi

- Ai trả tiền: Một cá nhân tự bấm thanh toán gói 99.000đ/tháng trong app (thẻ, ví, cửa hàng ứng dụng). Hôm nay không có hợp đồng doanh nghiệp hay đối tác chia doanh thu nào; bản bán cho doanh nghiệp là Harbor Docs, không phải Keeply.
- Ai dùng: Chính người trả tiền. Họ tự cài app, tự bấm ghi cuộc họp của mình và đọc biên bản. Người dùng miễn phí (3 cuộc họp/tháng) cũng là cá nhân tự cài.
- Chạm người dùng cuối: Không có trung gian. Keeply bán thẳng qua app của mình: thương hiệu Keeply ở trước mặt người dùng, mọi sự kiện (đăng ký, ghi biên bản, nâng cấp, huỷ) nằm trong bảng sự kiện và cổng thanh toán của Keeply.

## Câu chốt loại

- Loại: B2C
- Câu chốt: Keeply là B2C vì tiền đến từ chính cá nhân dùng app (99.000đ/tháng, tự trả), người trả tiền và người dùng là một người, và không có bên trung gian: chúng tôi chạm họ trực tiếp qua app mang tên Keeply và giữ toàn bộ dữ liệu sử dụng của họ.

## Bộ chỉ số của mô hình: đo được hay chưa

Bộ B2C dưới đây chép theo thực đơn chỉ số B2C (kích hoạt, giữ chân theo đợt, chuyển đổi, rời bỏ, kinh tế đơn vị, chi phí AI, lan truyền). Đóng vai người vận hành Keeply **trước khi mở Khối 2**: số nằm ở hệ thống nào.

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| Đăng ký mới mỗi tuần | Đo được hôm nay | Bảng sự kiện app, sự kiện `signup`, lọc tài khoản nội bộ theo email công ty |
| Kích hoạt ngày đầu (ghi xong biên bản đầu tiên trong 24 giờ) | Chưa đo được, làm được trong 2 tuần | Đã có sự kiện `note_completed`, nhưng cần thêm trường thời lượng âm thanh và cờ "file mẫu" để loại ghi âm thử, rồi nối với giờ `signup` |
| Đường giữ chân theo đợt (W1, W4, độ sụt W4→W6) | Chưa đo được, làm được trong 2 tuần | Cần dựng bảng đợt (cohort) theo tuần đăng ký từ `note_completed`; mỗi đợt cần đủ 6 tuần dữ liệu mới đọc được W6 |
| Nhịp dùng: biên bản mỗi người mỗi tuần | Đo được hôm nay | Bảng sự kiện app: đếm `note_completed` theo `user_id` theo tuần |
| Miễn phí → trả tiền (trong 35 ngày từ đăng ký) | Đo được hôm nay | Nối bảng `signup` với giao dịch đầu tiên ở cổng thanh toán theo `user_id` |
| Rời bỏ tháng của người trả tiền (churn) | Chưa đo được, làm được trong 2 tuần | Cổng thanh toán có lệnh huỷ và gia hạn, nhưng phải chờ hết kỳ gia hạn đầu tiên (30 ngày) mới có tỷ lệ đầu tiên |
| ARPU (doanh thu mỗi người trả tiền) | Đo được hôm nay | Khối 1: giá 99.000đ/tháng; cổng thanh toán cho doanh thu thật (trừ hoàn tiền) |
| Chi phí AI trung bình mỗi người trả tiền | Đo được hôm nay | Khối 1: 28.000đ/tháng; hoá đơn nhà cung cấp mô hình (nhận giọng nói + mô hình ngôn ngữ) |
| Chi phí AI mỗi người dùng miễn phí | Đo được hôm nay | Khối 1: 2.500đ/tháng; cùng hoá đơn, tách theo loại tài khoản |
| Chi phí AI theo từng người, nhóm 10% dùng nặng | Chưa đo được, làm được trong 2 tuần | Khối 1 chỉ có số trung bình (85.000đ); cần log số phút âm thanh và token gắn `user_id`, nhân đơn giá mô hình |
| CAC mỗi người trả tiền | Đo được hôm nay | Khối 1: 420.000đ; tài khoản quảng cáo chia số người trả tiền mới theo kênh |
| Hoàn vốn CAC (tháng) | Đo được hôm nay | Ước từ Khối 1: 420.000 ÷ (99.000 − 28.000) ≈ 5,9 tháng; chưa tính chi phí người miễn phí |
| LTV/CAC | Chưa đo được, làm được trong 2 tuần | Cần churn thật (xem dòng rời bỏ); trước đó chỉ có giả định |
| Lan truyền: % đăng ký đến từ biên bản được chia sẻ hoặc lời mời | Chưa biết cách đo | Biên bản chia sẻ ra ngoài chưa gắn mã giới thiệu; người được mời vào họp thấy tên Keeply nhưng chưa có cách gán họ vào một đăng ký sau đó |
| Chất lượng biên bản (người dùng có tin biên bản không) | Chưa biết cách đo | Chưa có định nghĩa "sửa nhiều" hay "không dùng được"; chưa biết đo bằng số lần sửa tay, nút đánh giá hay tỷ lệ chia sẻ |
