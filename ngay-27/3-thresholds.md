# Trạm 3 · Ngưỡng

**Số đầu vào (Day 24, `CS9_Workshop.xlsx`, "Đề bài 1 · SổSạch", đều là giả định):** gói 1.990.000đ/tháng gồm 1.000 hoá đơn; vượt hạn mức 2.200đ; khách thường 70% (800 hoá đơn/tháng), khách lớn 30% (4.000); chi phí phục vụ 704đ/hoá đơn = gọi AI 254 + người kiểm tra 250 + hạ tầng và khác 200; doanh thu bình quân 3.970.000đ; biên gộp 68,8%; CAC 9.000.000đ (xấu 13.500.000đ); rời bỏ 3%/tháng; biên gộp mục tiêu ≥ 60%; doanh thu bình quân hoà vốn NPV 24 tháng 3.713.926đ; biên gộp hoà vốn 62,3%.

Ngưỡng NGÀNH: deck Day 27, slide "Bộ chỉ số B2B", cho thời gian tới kết quả đo được là xanh < 30, vàng 30–60, đỏ > 60 ngày (kiểm tra 14/12/2026). L1 siết chặt hơn mốc này (xanh ≤ 15, đỏ > 30) vì đợt thử chỉ dài 90 ngày; mốc ngành dùng để đối chiếu, không dùng để tô màu.

| id | Chỉ số | Xanh | Vàng | Đỏ | Nguồn | Lý do (một câu) |
|---|---|---|---|---|---|---|
| L1 | Ngày tới 100 hoá đơn đầu tiên | ≤ 15 ngày | 16–30 ngày | > 30 ngày | TỰ TÍNH: xem phép tính L1; đối chiếu NGÀNH: deck Day 27 bộ chỉ số B2B · kiểm tra 14/12/2026 | Quá 30 ngày thì đợt thử 3 tháng không còn đủ 2 kỳ kế toán dùng thật để quyết định |
| L2 | Tỷ lệ hoá đơn đi qua Sổ Sạch | ≥ 95% | 90 – dưới 95% | < 90% | TỰ TÍNH: xem phép tính L2 | Dưới 90% thì doanh thu bình quân rơi xuống dưới mức hoà vốn |
| O1 | Chi phí AI gọi mô hình mỗi hoá đơn | ≤ 305đ | 306–409đ | > 409đ | TỰ TÍNH: xem phép tính O1 | Trên 409đ thì văn phòng lớn không còn đạt biên gộp 60% |
| O2 | Tỷ lệ hoá đơn cần người kiểm tra | ≤ 24% | trên 24 – 32% | > 32% | TỰ TÍNH: xem phép tính O2 | Trên 32% thì tiền người kiểm tra đẩy biên gộp văn phòng lớn xuống dưới 60% |
| O3 | Tỷ lệ hoá đơn khách phải sửa | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 04/01/2027, dự kiến có mốc ngày 08/03/2027 | Chưa có số lịch sử và chưa có benchmark cho đúng định nghĩa này |
| G1 | Biên lợi nhuận gộp | ≥ 68% | 62,3 – dưới 68% | < 62,3% | TỰ TÍNH: xem phép tính G1 | Dưới 62,3% thì NPV 24 tháng âm, còn 68% là sát kế hoạch Day 24 |
| G2 | Tỷ lệ văn phòng rời bỏ | ≤ 3% | trên 3 – 4,2% | > 4,2% | TỰ TÍNH: xem phép tính G2 | Trên 4,2% thì kịch bản CAC và lãi gộp xấu không còn giữ được LTV/CAC 3 |
| G3 | Doanh thu bình quân mỗi văn phòng | ≥ 3.970.000đ | 3.714.000 – dưới 3.970.000đ | < 3.714.000đ | TỰ TÍNH: xem phép tính G3 | Đây là mức hoà vốn NPV và là biến nguy hiểm nhất ở Day 24 |

## Phép tính TỰ TÍNH

### L1

- Đợt thử Day 24 dài 3 tháng = 3 × 30 = 90 ngày.
- Cần ít nhất 2 kỳ kế toán dùng thật trước khi quyết định: 90 − 2 × 30 = 30 ngày (đỏ nếu lâu hơn).
- Xanh khi kịp chốt sổ ngay kỳ đầu: 30 ÷ 2 = 15 ngày.

### L2

- Gọi p là phần khối lượng văn phòng lớn đưa qua Sổ Sạch; văn phòng nhỏ 800 < 1.000 hoá đơn nên vẫn trả phí cố định.
- Doanh thu bình quân = 1.990.000 + 30% × (4.000 × p − 1.000) × 2.200 = 1.330.000 + 2.640.000 × p.
- Hoà vốn: p = (3.713.926 − 1.330.000) ÷ 2.640.000 ≈ 0,903, lấy 90% (đỏ).
- Xanh ở giữa hoà vốn và kế hoạch 100%: (90 + 100) ÷ 2 = 95%.
- Giới hạn: ngưỡng tính từ văn phòng lớn, dùng chung cho tỷ lệ gộp.

### O1

- Văn phòng lớn là ràng buộc chặt nhất: doanh thu = 1.990.000 + 3.000 × 2.200 = 8.590.000đ.
- Chi phí tối đa mỗi hoá đơn để biên 60% = 8.590.000 × 40% ÷ 4.000 = 859đ.
- Đỏ: 859 − 250 − 200 = 409đ.
- Xanh: kế hoạch 254 × 1,2 ≈ 305đ (mức sốc chi phí 20% của bảng độ nhạy Day 24, NPV còn +29,7 triệu).

### O2

- Một lần kiểm tra = 1,5 × 50.000 ÷ 60 = 1.250đ.
- Đỏ: (859 − 254 − 200) ÷ 1.250 = 405 ÷ 1.250 ≈ 32%.
- Xanh: kế hoạch 20% × 1,2 = 24%.

### G1

- Đỏ: biên gộp hoà vốn NPV ở Day 24 = 62,3%.
- Kiểm chéo: 1 − 3.713.926 × (1 − 62,3%) ÷ 3.713.926 = 62,3%; kế hoạch là 1 − 1.239.695 ÷ 3.970.000 ≈ 68,8%.
- Xanh: 68,8% làm tròn xuống ≈ 68%.

### G2

- Kịch bản xấu: LTV cần ≥ 3 × 13.500.000 = 40.500.000đ.
- Số tháng ở lại tối thiểu = 40.500.000 ÷ 1.688.365 ≈ 24 tháng.
- Rời bỏ tối đa = 1 ÷ 24 ≈ 4,2%/tháng (đỏ). Xanh = kế hoạch 3%.

### G3

- Đỏ: mức hoà vốn 3.713.926đ ≈ 3.714.000đ (Day 24, sheet 5).
- Xanh: kế hoạch = 70% × 1.990.000 + 30% × 8.590.000 = 3.970.000đ.
