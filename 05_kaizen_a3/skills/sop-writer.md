# Skill: sop-writer

## 1. Khi nào dùng (Trigger / Scope)
Khi nhân viên muốn chuyển mô tả công việc bằng lời (hoặc ghi chú rời rạc) thành một tài liệu **Quy trình Thao tác Chuẩn (SOP)** dễ hiểu để bàn giao công việc hoặc đào tạo nhân viên mới.

## 2. Thông tin cần hỏi (Inputs)
- Tên quy trình & tần suất thực hiện (hàng ngày / hàng tuần / khi phát sinh).
- Các bước thực tế đang làm (kể theo lời bình thường) và phần mềm/file liên quan.

## 3. Các bước xử lý (Steps)
1. Bám sát bố cục `Knowledge` (`sop_template`).
2. Chuẩn hóa từng bước theo cấu trúc: **Hành động → Công cụ/File sử dụng → Tiêu chí kiểm tra đạt (Checkpoint / Poka-Yoke)**.
3. Thêm mục **Lỗi thường gặp & Cách xử lý** ở cuối để nhân viên mới không bị vướng.
4. Viết ngắn gọn, rõ ràng, mỗi bước bắt đầu bằng một động từ cụ thể.

## 4. Mẫu kết quả (Output)
```markdown
# SOP: [Tên quy trình]
- **Mục đích:** ... | **Phạm vi áp dụng:** ... | **Tần suất:** ...
- **Đầu vào cần chuẩn bị:** ...

## Các bước thực hiện
| Bước | Thao tác chi tiết | Hệ thống / File | Điểm kiểm tra (Checkpoint / Poka-Yoke) |
| :--- | :--- | :--- | :--- |
| 1 | ... | ... | ... |

## Lỗi thường gặp & Cách phòng tránh
- ...
```
