# Skill: route-request

## 1. Khi nào dùng (Trigger / Scope)
Kích hoạt cho mọi tin nhắn mới từ người dùng để xác định chính xác Sub-agent phụ trách.

## 2. Thông tin cần kiểm tra (Inputs)
- Nội dung yêu cầu của người dùng.
- File/văn bản đính kèm hoặc dán kèm (nếu có).
- Ngữ cảnh cuộc hội thoại trước đó trong `Memory`.

## 3. Các bước xử lý (Steps)
1. Xác định ý định chính theo bảng định tuyến:
   - Công thức Excel, bảng dữ liệu, KPI, biểu đồ → gọi `DENSO-S1-Data-Excel`.
   - Lỗi phần mềm/mạng/VPN/Outlook/Teams/máy in, yêu cầu cấp quyền, tạo ticket → gọi `DENSO-S2-IT-Helpdesk`.
   - Dịch Việt/Nhật/Anh, chỉnh câu từ, viết email, tóm tắt văn bản dài → gọi `DENSO-S3-Translation-Email`.
   - Biên bản họp, transcript họp, tách đầu việc, báo cáo tuần/tháng → gọi `DENSO-S4-Meeting-Reporting`.
   - 5W1H, nguyên nhân gốc rễ (Root Cause/Fishbone), PDCA, báo cáo A3, viết SOP, đề xuất Kaizen → gọi `DENSO-S5-Kaizen-A3`.
2. Đóng gói nguyên văn dữ liệu đầu vào + ngôn ngữ mong muốn và gửi cho Sub-agent được chọn.
3. Nếu không khớp nhóm nào, trả lời lịch sự ngoài phạm vi và gợi ý 5 nhóm hỗ trợ sẵn có.

## 4. Mẫu kết quả (Output)
- Trả về trực tiếp kết quả đã hoàn thiện từ Sub-agent (không lặp lại câu hỏi thừa).
- Cuối câu trả lời, gợi ý tối đa 1 bước tiếp theo hữu ích (ví dụ: *"Bạn có muốn mình chuyển phần này sang S3 để dịch sang tiếng Nhật hoặc soạn email gửi nhóm không?"*).
