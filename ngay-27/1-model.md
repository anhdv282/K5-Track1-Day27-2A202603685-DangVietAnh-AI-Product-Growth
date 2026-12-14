# Trạm 1 · Chốt mô hình và lấy bộ chỉ số

Sản phẩm: **Sổ Sạch** (bài D, lấy từ Day 24, "Đề bài 1"; mọi số là giả định, không có dữ liệu khách thật).

## Ba câu hỏi

- Ai trả tiền: văn phòng kế toán dịch vụ, trả gói tháng 1.990.000đ cộng phí vượt hạn mức 2.200đ mỗi hoá đơn.
- Ai dùng: kế toán viên của chính văn phòng đó, dùng hằng ngày để nhập hoá đơn đầu vào; người ký tiền là chủ văn phòng.
- Chạm người dùng cuối: Không có trung gian, bán trực tiếp (chia đối tác 0%), Sổ Sạch chạm kế toán viên qua màn hình kiểm tra hoá đơn và kết nối phần mềm kế toán.

## Câu chốt loại

- Loại: B2B
- Câu chốt: Chúng tôi là B2B vì tiền đến từ văn phòng kế toán dịch vụ, người dùng là kế toán viên trong chính văn phòng đó, và chúng tôi bán thẳng, không có đối tác đứng giữa.

## Bộ chỉ số của mô hình: đo được hay chưa

Sáu dòng đầu là bộ chỉ số B2B trong deck Day 27; các dòng sau là chỉ số riêng của Sổ Sạch dùng trên dashboard.

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| Deck: số ngày từ lúc ký tới khi khách thấy kết quả đo được | Chưa đo được, làm được trong 2 tuần | Ngày ký và sự kiện hoá đơn thứ 100 vào phần mềm kế toán (chính là L1) |
| Deck: tổng cơ hội đang có ÷ chỉ tiêu doanh thu quý | Chưa đo được, làm được trong 2 tuần | Cần lập bảng cơ hội bán hàng và chốt chỉ tiêu quý, hiện chưa có |
| Deck: % hợp đồng chết ở khâu duyệt an toàn, mua hàng | Chưa biết cách đo | Văn phòng kế toán nhỏ do chủ tự quyết, chưa rõ có khâu duyệt riêng hay không |
| Deck: % khách chạy thử rồi ký thật | Chưa đo được, làm được trong 2 tuần | Ghi kết quả từng đợt thử; đợt thử 3 tháng nên cần chờ hết đợt mới có số |
| Deck: % người được cấp tài khoản thật sự dùng | Chưa đo được, làm được trong 2 tuần | Gắn sự kiện nhập hoá đơn theo từng tài khoản kế toán viên |
| Deck: một khách chiếm bao nhiêu % doanh thu | Đo được hôm nay | Hoá đơn thu phí; theo số giả định tháng đầu là 6.830.000 ÷ 21.620.000 ≈ 31,6%, mức đỏ của deck (> 30%) |
| Thời gian tới giá trị đầu tiên | Chưa đo được, làm được trong 2 tuần | Cần ngày ký (hợp đồng) và sự kiện "hoá đơn đã nhập vào phần mềm kế toán" |
| Mức dùng thật so với khối lượng đã khai | Chưa đo được, làm được trong 2 tuần | Cần đếm hoá đơn nhập mỗi tuần và hỏi khối lượng hằng tháng lúc ký |
| Chi phí AI mỗi hoá đơn | Đo được hôm nay | Day 24, sheet 1 (254đ, giá trị kế hoạch); khi chạy lấy từ hoá đơn nhà cung cấp mô hình |
| Tỷ lệ cần người kiểm tra | Chưa đo được, làm được trong 2 tuần | Cần gắn cờ trên mỗi hoá đơn được chuyển cho kế toán viên |
| Tỷ lệ phải sửa sau khi nhập | Chưa biết cách đo | Khách sửa thẳng trong phần mềm kế toán, chưa biết phần mềm có trả lại lịch sử sửa không |
| Biên lợi nhuận gộp | Đo được hôm nay | Day 24, sheet 4 (68,8%, giá trị kế hoạch); khi chạy lấy từ sổ thu chi |
| Tỷ lệ văn phòng rời bỏ | Chưa đo được, làm được trong 2 tuần | Gắn trạng thái gia hạn trong bảng khách; cần ít nhất 3 tháng mới có số |
| Doanh thu bình quân mỗi văn phòng | Đo được hôm nay | Day 24, sheet 2 (3.970.000đ, giá trị kế hoạch); khi chạy lấy từ hoá đơn thu phí |
