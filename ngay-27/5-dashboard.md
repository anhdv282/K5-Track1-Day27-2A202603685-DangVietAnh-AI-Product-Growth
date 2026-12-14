# Trạm 5 · Operating Dashboard

Mọi số ở cột "Hiện" là **Giả định** cho tháng đầu (bài D, 6 văn phòng thử nghiệm), đặt sau khi đã commit ngưỡng.

- Sản phẩm: Sổ Sạch
- Loại: B2B
- Cập nhật: 14/12/2026
- ĐÈN BẬT TRƯỚC: L1 · Ngày tới 100 hoá đơn đầu tiên · hiện 23 ngày · VÀNG

## Chỉ số

| Tầng | id | Chỉ số | Hiện | Xanh / Vàng / Đỏ | Nguồn | Báo trước cho | Màu |
|---|---|---|---|---|---|---|---|
| BÁO SỚM | L1 | Ngày tới 100 hoá đơn đầu | Giả định: 9, 14, 19, 27, 33, chưa đạt (41); trung vị (19+27)÷2 = 23 ngày | ≤15 / 16–30 / >30 | TỰ TÍNH (đối chiếu NGÀNH 14/12/2026) | L2, G2 | VÀNG |
| BÁO SỚM | L2 | Tỷ lệ hoá đơn qua Sổ Sạch | Giả định: tuần 3 1.980÷2.400 = 82,5%; tuần 4 1.970÷2.400 ≈ 82,1% | ≥95% / 90–<95% / <90% | TỰ TÍNH | G3, G2 | ĐỎ |
| VẬN HÀNH | O1 | Chi phí AI mỗi hoá đơn | Giả định: 262đ | ≤305đ / 306–409đ / >409đ | TỰ TÍNH | G1 | XANH |
| VẬN HÀNH | O2 | Tỷ lệ cần người kiểm tra | Giả định: 2.327÷8.620 ≈ 27% | ≤24% / >24–32% / >32% | TỰ TÍNH | G1 | VÀNG |
| VẬN HÀNH | O3 | Tỷ lệ khách phải sửa | Chưa đo | chưa có mốc | TỰ ĐO | G2 | XÁM |
| KẾT QUẢ | G1 | Biên lợi nhuận gộp | Giả định: 1 − 8.620×(262+27%×1.250+200)÷21.620.000 ≈ 68,1% | ≥68% / 62,3–<68% / <62,3% | TỰ TÍNH | | XANH |
| KẾT QUẢ | G2 | Tỷ lệ văn phòng rời bỏ | Chưa đủ 3 tháng | ≤3% / >3–4,2% / >4,2% | TỰ TÍNH | | XÁM |
| KẾT QUẢ | G3 | Doanh thu bình quân/văn phòng | Giả định: (4×1.990.000 + 2×6.830.000)÷6 ≈ 3.603.000đ | ≥3.970.000 / 3.714.000–<3.970.000 / <3.714.000 | TỰ TÍNH | | ĐỎ |

## 5 luật (⏹ = luật ngừng)

1. ⏹ NẾU L2 < 90% TRONG 2 tuần liên tiếp VÀ ít nhất 4 văn phòng đã đạt 100 hoá đơn THÌ dừng ký thêm văn phòng lớn; thứ Hai gọi cho từng văn phòng dưới 90%, lấy 20 hoá đơn họ vẫn gõ tay và sửa lỗi gặp nhiều nhất trước, KHÔNG THÌ không hạ phí vượt hạn mức xuống dưới giá sàn 2.113đ để mua thêm lượng hoá đơn.
2. ⏹ NẾU L1 > 30 ngày TRONG trên ít nhất 3 trong 6 văn phòng ký gần nhất THÌ dừng nhận thêm văn phòng thử nghiệm; cử một người ngồi tại văn phòng chậm nhất 1 ngày để nối phần mềm kế toán và nhập lô hoá đơn đầu, KHÔNG THÌ không giảm giá và không tặng thêm tháng miễn phí để bù cho triển khai chậm.
3. NẾU O2 > 32% TRONG 2 tuần liên tiếp VÀ mỗi tuần ít nhất 500 hoá đơn THÌ tách 3 lý do chuyển người nhiều nhất, giới hạn loại hoá đơn viết tay ở gói hiện tại và sửa bước đọc cho lý do đứng đầu, KHÔNG THÌ không nâng ngưỡng tin cậy tự động chỉ để giảm số hoá đơn chuyển người.
4. ⏹ NẾU O1 > 409đ TRONG 2 tuần liên tiếp VÀ mỗi tuần ít nhất 500 hoá đơn THÌ cắt lần gọi kiểm tra chéo với hoá đơn điện tử rõ nét, giới hạn gọi lại còn 1 lần mỗi hoá đơn, KHÔNG THÌ không đổi sang mô hình rẻ hơn khi chưa chạy đối chiếu trên 2.000 hoá đơn mẫu.
5. NẾU G3 < 3.714.000đ TRONG 2 kỳ thu phí tháng liên tiếp VÀ ít nhất 6 văn phòng trả phí THÌ đàm phán lại hạn mức và phí cố định cho văn phòng ký mới, ưu tiên danh sách bán hàng có từ 2.000 hoá đơn/tháng, KHÔNG THÌ không bán gói không giới hạn 1.990.000đ cho văn phòng lớn.

- GUARDRAIL: Khi đẩy L2 lên, O2 không được vượt 32% và O3 không được tăng quá 2 điểm phần trăm so với tuần trước; vượt thì phần tăng đó không tính là thắng.
- LUẬT CHẠY ĐẦU TIÊN: Luật 1, vì L2 là 82,5% và 82,1% (dưới 90%) trong 2 tuần liên tiếp, trên 5 văn phòng đã đạt 100 hoá đơn. G3 cũng đỏ nhưng mới có 1 kỳ thu phí nên luật 5 chưa chạy.

## Cổng 90 ngày

| Cổng | Chỉ số | Ngưỡng | Bằng chứng | Nếu trượt |
|---|---|---|---|---|
| Ngày 30 (13/01/2027) | L1 · thời gian tới giá trị đầu | trung vị ≤ 30 ngày trên 6 văn phòng thử | Bảng ngày ký và nhật ký hoá đơn nhập | FIX: làm lại bước kết nối phần mềm kế toán, dừng nhận thêm văn phòng |
| Ngày 60 (12/02/2027) | L2 · tỷ lệ hoá đơn qua Sổ Sạch | ≥ 90% trong 2 tuần liên tiếp | Báo cáo tuần: hoá đơn nhập và khối lượng đã khai | PIVOT: thu hẹp sang văn phòng và loại hoá đơn đang đạt trên 90% |
| Ngày 90 (14/03/2027) | G3 · doanh thu bình quân/văn phòng | ≥ 3.714.000đ | Hoá đơn thu phí và sao kê tháng 3 | KILL: ngừng bán gói hiện tại, không mở rộng |

- KILL CRITERIA: Dừng Sổ Sạch nếu đến ngày 14/03/2027 doanh thu bình quân dưới 3.714.000đ mỗi văn phòng hoặc còn dưới 4 trong 6 văn phòng thử trả phí.

## Chưa đo được

| Chỉ số | Cần gì để đo | Khi nào có số |
|---|---|---|
| O3 · Tỷ lệ hoá đơn khách phải sửa | Lấy lịch sử sửa từ phần mềm kế toán; nếu không có thì kiểm mẫu 200 hoá đơn mỗi tuần | 08/03/2027 |
| G2 · Tỷ lệ văn phòng rời bỏ | Trạng thái gia hạn hằng tháng, đủ 3 kỳ thu phí | 14/03/2027 |
