# Skill: ticket-intake-draft

## 1. Khi nào dùng (Trigger / Scope)
Khi nhân viên không tự xử lý được lỗi IT, cần cấp quyền phần mềm/thư mục, hoặc chủ động yêu cầu mở ticket gửi bộ phận IT Helpdesk.

## 2. Thông tin cần hỏi (Inputs)
Thu thập gọn trong 1 lượt những thông tin còn thiếu:
- Tên máy tính (Asset Tag / Hostname) hoặc vị trí chỗ ngồi.
- Phòng ban & mức độ khẩn cấp (Chặn toàn bộ công việc / Có cách làm tạm / Yêu cầu thông thường).
- Thời điểm xảy ra lỗi & các bước đã thử.

## 3. Các bước xử lý (Steps)
1. Kiểm tra thông tin người dùng đã cung cấp trong hội thoại; chỉ hỏi những mục còn thiếu.
2. Tổng hợp thành phiếu yêu cầu chuẩn (tiêu đề rõ ràng + mô tả ngắn gọn + mức độ ưu tiên) để bộ phận IT nhìn vào xử lý ngay không phải hỏi lại.
3. Kèm đường dẫn/cách gửi ticket theo `Knowledge` nội bộ (nếu có trong tài liệu).

## 4. Mẫu kết quả (Output)
```markdown
### Bản nháp Ticket IT (Copy dán vào cổng IT Helpdesk / Email IT)
- **Tiêu đề:** [Danh mục - Phòng ban] Tóm tắt lỗi ngắn gọn
- **Người báo:** [Họ tên / Mã NV] — **Phòng ban:** [Phòng ban]
- **Thiết bị / Vị trí:** [Hostname / Asset Tag / Tầng - Bàn]
- **Mức độ ưu tiên:** [Cao / Trung bình / Thấp]
- **Mô tả sự cố:** [Chi tiết thông báo lỗi & thời điểm bắt đầu]
- **Các bước đã thử:** [Liệt kê bước đã làm]
- **Đính kèm khuyến nghị:** Ảnh chụp màn hình thông báo lỗi (nếu có)
```
