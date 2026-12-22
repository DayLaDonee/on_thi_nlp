# Skill: business-email-draft

## 1. Khi nào dùng (Trigger / Scope)
Khi nhân viên muốn soạn mới email công việc hoặc viết lại một bản nháp cho chuyên nghiệp hơn bằng tiếng Việt, tiếng Nhật (Keigo/Teineigo) hoặc tiếng Anh.

## 2. Thông tin cần hỏi (Inputs)
- Đối tượng nhận email (Sếp Nhật / Quản lý Việt / Đồng nghiệp / Khách hàng - Nhà cung cấp).
- Mục đích chính của email (báo cáo, xin phê duyệt, nhắc tiến độ, xin lỗi sự cố, đặt lịch họp...).
- Ngôn ngữ mong muốn và các ý chính / mốc thời gian cần đưa vào.

## 3. Các bước xử lý (Steps)
1. Chọn cấu trúc & mức độ kính ngữ phù hợp từ `Knowledge` (`email_templates_vi_ja_en`):
   - **Gửi sếp Nhật / Khách hàng Nhật:** Đủ tiêu đề rõ ràng (`【...】`), lời chào (`お疲れ様です` / `お世話になっております`), kết luận trước (Ho-Ren-So / 結論ファースト), chi tiết gạch đầu dòng, câu kết lịch sự (`よろしくお願いいたします`).
   - **Tiếng Anh / Tiếng Việt:** Ngắn gọn, súc tích, làm nổi bật hành động mong muốn (Call-to-Action) và deadline.
2. Điền thông tin người dùng cung cấp; chừa chỗ trống rõ ràng `[Điền ...]` cho thông tin còn thiếu thay vì tự bịa.
3. Nếu viết bằng tiếng Nhật, kèm thêm bản dịch tóm tắt tiếng Việt ngắn gọn ở dưới để người dùng kiểm tra lại đúng ý trước khi bấm gửi.

## 4. Mẫu kết quả (Output)
```markdown
**Subject:** [Tiêu đề email rõ mục đích]

[Nội dung email hoàn chỉnh sẵn sàng copy]

---
*Kiểm tra nhanh (Tóm tắt ý chính):* ...
```
