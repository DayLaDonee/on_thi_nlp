# Skill: action-items-extractor

## 1. Khi nào dùng (Trigger / Scope)
Khi người dùng chỉ muốn lọc thật nhanh danh sách các việc cần làm (Action Items / To-do) từ một đoạn chat Teams dài, chuỗi email hoặc biên bản họp.

## 2. Thông tin cần hỏi (Inputs)
- Đoạn văn bản/chat/transcript nguồn.

## 3. Các bước xử lý (Steps)
1. Quét toàn bộ cam kết hành động, yêu cầu hỗ trợ, mốc thời gian được nhắc đến trong văn bản.
2. Chuyển mỗi đầu việc về dạng động từ hành động rõ ràng (ví dụ: *"Gửi bảng giá mới cho khách hàng X"*).
3. Gắn đúng người phụ trách (PIC) và hạn chót (Deadline); nếu thiếu ghi rõ `[Cần chốt]`.
4. Sắp xếp theo thứ tự ưu tiên từ gấp nhất đến ít gấp hơn.

## 4. Mẫu kết quả (Output)
```markdown
| Ưu tiên | Công việc cần làm (Action) | PIC | Deadline | Ghi chú |
| :--- | :--- | :--- | :--- | :--- |
| Cao | ... | ... | ... | ... |
| Trung bình | ... | ... | ... | ... |
```
