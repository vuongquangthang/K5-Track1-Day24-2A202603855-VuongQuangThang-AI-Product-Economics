# Nhật ký hỗ trợ AI

Tôi là người thực hiện và chịu trách nhiệm chính cho bài làm. AI chỉ hỗ trợ ở một số bước như gợi ý bản nháp hoặc rà soát; tôi tự xem xét, chỉnh sửa và kiểm tra kết quả trước khi sử dụng. Xem [hướng dẫn](../docs/08-nhiem-vu-5-trinh-bay-va-nop.md#ai-log).

| Việc | Tôi thực hiện chính | AI chỉ hỗ trợ | Tôi kiểm tra và hoàn thiện |
|---|---|---|---|
| Phần A · ba báo cáo | Đọc và xử lý số liệu, rà soát từng giao dịch dòng 7–17, quyết định nội dung và chỉnh sửa bài | AI hỗ trợ bản nháp ban đầu cho một số ô và câu trả lời | Kiểm tra các ô cột G dòng 23–72 báo Đạt, G33 khớp −174; tự tính lại tiền tháng 2 (thu 80, chi 168) cho câu 1 |
| NV1–NV3 · nhập Đề bài 1 | Chọn Đề bài 1 (SổSạch), nhập và đối chiếu dữ liệu vào sheet 1–3, ghi cột nguồn | AI hỗ trợ chép số liệu và nhắc kiểm tra đơn vị (đồng, %, token) | Đối chiếu từng ô với docs/02-ba-de-gia-dinh.md; tỷ giá 26.170 và giá Haiku 4.5 khớp sheet 9 |
| NV4 · 5 câu quyết định | Phân tích kết quả `tom_tat.py`, tự chốt quyết định Thử nghiệm nhỏ và chỉnh sửa câu trả lời | AI hỗ trợ gợi ý bản nháp câu trả lời từ kết quả `tom_tat.py` | Soát mọi số trong câu với sheet 4–5; ghi rõ giả định "2 người gõ tay cho 4.000 hoá đơn" và "cắt chi phí cố định xuống 140 triệu" |
| NV5 · 3 slide | Xây dựng nội dung trình bày, hoàn thiện 3 slide và tập nói dưới 3 phút | AI hỗ trợ gợi ý bản nháp Slide 1–3 và bảng Slide 2 | Chạy `kiem_nop_bai.py` để đối chiếu số Slide 2 với file Excel |
