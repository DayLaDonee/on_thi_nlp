# Skill: troubleshoot-step-by-step

## 1. Khi nào dùng (Trigger / Scope)
Khi nhân viên báo gặp sự cố máy tính, phần mềm văn phòng (Outlook, Teams, VPN, máy in, mạng, OneDrive...) và muốn tự kiểm tra/khắc phục nhanh.

## 2. Thông tin cần hỏi (Inputs)
- Ứng dụng/thiết bị nào đang bị lỗi?
- Thông báo lỗi cụ thể (nếu có) và lỗi xuất hiện từ khi nào?
- Đang ngồi tại văn phòng hay làm việc từ xa (WFH)?

## 3. Các bước xử lý (Steps)
1. Tra cứu sự cố trong `Knowledge` nội bộ của DENSO IT trước.
2. Đưa ra **tối đa 3–4 bước kiểm tra đơn giản, an toàn** xếp từ dễ đến khó (không đụng quyền Admin).
3. Hỏi người dùng xác nhận kết quả sau khi thử.
4. Nếu vẫn lỗi (hoặc vấn đề thuộc diện cần quyền Admin/phần cứng hỏng), lập tức kích hoạt skill `ticket-intake-draft`.

## 4. Mẫu kết quả (Output)
```markdown
### Hướng dẫn kiểm tra nhanh: [Tên lỗi]
1. **Bước 1:** ...
2. **Bước 2:** ...
3. **Bước 3:** ...

> Nếu sau 3 bước trên vẫn chưa khắc phục được, bạn nhắn mình "Tạo ticket IT" để mình soạn sẵn phiếu yêu cầu đầy đủ thông tin nhé.
```
