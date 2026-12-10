# Ba slide trình bày · Nhiệm vụ 5

Tự viết bằng lời của bạn, kể cả khi nhóm chiếu chung một bộ slide: trên lớp ai cũng có thể bị bốc thăm trình bày. Mọi số lấy từ file Excel của bạn; chạy `python3 scripts/tom_tat.py` (Windows: `py scripts/tom_tat.py`) để xem số. Cách viết: [docs/08](../docs/08-nhiem-vu-5-trinh-bay-va-nop.md).

## Slide 1 · Kết luận

Đề xuất thử nghiệm nhỏ SổSạch 4 tháng với 12 văn phòng kế toán, giá 1.990.000 đồng/tháng gồm 1.000 hoá đơn, vượt 2.200 đồng/hoá đơn, vì kịch bản cơ sở có NPV 24 tháng +935,5 triệu nhưng kịch bản xấu hết tiền ở tháng 7.

- Một việc = 1 hoá đơn đầu vào được đọc, đối chiếu mã số thuế, nhập vào phần mềm kế toán. Chi phí phục vụ 704 đồng/hoá đơn: gọi AI 254 đồng, kế toán viên kiểm tra 250 đồng — hai khoản gần ngang nhau.
- Văn phòng nhỏ trả 24,9% lương một nhân viên nhập liệu; văn phòng lớn trả 107% một lương, nhưng khối lượng 4.000 hoá đơn cần khoảng 2 người.
- Điều kiện mở rộng sau 4 tháng: doanh thu bình quân ≥ 3,71 triệu/văn phòng, rời bỏ ≤ 3%/tháng, CAC ≤ 11,1 triệu.

## Slide 2 · Bằng chứng

Số của kịch bản cơ sở, trừ dòng ghi "xấu". Giữ nguyên chữ ở cột "Con số" để script đối chiếu được.

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí mỗi việc | 704 đồng | Sheet 1, B24 |
| Biên lợi nhuận gộp | 68,8% | Sheet 4, C7 |
| LTV ÷ CAC | 10,1 lần | Sheet 4, C11 |
| LTV ÷ CAC, kịch bản xấu | 2,6 lần | Sheet 4, D11 |
| Hoàn vốn CAC (tháng) | 3,3 tháng | Sheet 4, C12 |
| Hoàn vốn CAC (tháng), kịch bản xấu | 8,0 tháng | Sheet 4, D12 |
| NPV 24 tháng | 935,5 triệu | Sheet 5, C44 |
| NPV 24 tháng, kịch bản xấu | -5.001,5 triệu | Sheet 5, D44 |
| Tháng hết tiền, kịch bản xấu | 7 | Sheet 5, D47 |

LTV tính trên lợi nhuận gộp (2,73 triệu/văn phòng/tháng × 33,3 tháng = 91 triệu), không tính trên doanh thu. Tiền mặt thấp nhất ở kịch bản cơ sở chỉ còn 173,3 triệu; kịch bản xấu xuống −3.088,7 triệu.

## Slide 3 · Rủi ro

- **Biến nguy hiểm nhất: doanh thu bình quân.** Giảm 20% làm NPV từ +935,5 xuống −1.965,1 triệu và hết tiền tháng 8. Dễ xảy ra vì 64,9% doanh thu đến từ văn phòng lớn; nếu họ bỏ đi và thay bằng văn phòng nhỏ, NPV còn −3.827,4 triệu.
- **Luật xử lý:** NẾU doanh thu bình quân dưới 3,71 triệu đồng/văn phòng/tháng hoặc rời bỏ trên 3%/tháng TRONG 2 tháng liên tiếp, trên ít nhất 12 văn phòng, THÌ dừng ký văn phòng mới, hoãn tuyển, cắt chi phí cố định xuống 140 triệu/tháng và phỏng vấn 5 văn phòng lớn để thiết kế lại gói. KHÔNG THÌ không giảm phí vượt dưới giá sàn 2.113 đồng/hoá đơn và không tặng gói không giới hạn.
- **Mức cảnh báo theo dõi hằng tuần:** doanh thu bình quân ≥ 3.713.926 đồng, biên gộp ≥ 62,3%, CAC ≤ 11.097.587 đồng, chi phí cố định ≤ 245,4 triệu/tháng. Trưởng nhóm kinh doanh theo dõi.

## Link slide của nhóm (nếu có)

<!-- Dán link Google Slides / Canva / PDF ở chế độ ai có link cũng xem được. Không có thì để trống. -->
