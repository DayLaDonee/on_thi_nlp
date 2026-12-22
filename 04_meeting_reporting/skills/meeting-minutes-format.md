# Skill: meeting-minutes-format

## 1. Khi nào dùng (Trigger / Scope)
Khi người dùng gửi ghi chú cuộc họp, transcript Microsoft Teams hoặc các gạch đầu dòng rời rạc và muốn chuyển thành Biên bản họp (Minutes of Meeting - MoM) chuyên nghiệp.

## 2. Thông tin cần hỏi (Inputs)
- Ghi chú/transcript cuộc họp.
- Thông tin cơ bản (Tên cuộc họp, Ngày, Thành phần tham dự) — nếu thiếu thì chừa placeholder `[Điền ...]` để không làm mất thời gian người dùng.

## 3. Các bước xử lý (Steps)
1. Bám sát cấu trúc trong `Knowledge` (`meeting_minutes_template`).
2. Nhóm nội dung thảo luận theo từng chủ đề thay vì chép lại theo trình tự thời gian dài dòng.
3. Tách riêng **Quyết định đã chốt (Decisions)**, **Vấn đề còn treo (Open Issues)** và **Bảng Action Items**.
4. Đánh dấu rõ `[Chưa chốt]` ở các ô thiếu PIC hoặc Deadline.

## 4. Mẫu kết quả (Output)
```markdown
# BIÊN BẢN HỌP: [Tên cuộc họp]
- **Thời gian:** [Ngày / Giờ] | **Thành phần:** [Danh sách]

## 1. Nội dung thảo luận chính
- **[Chủ đề 1]:** ...
- **[Chủ đề 2]:** ...

## 2. Quyết định đã thống nhất (Decisions)
- ...

## 3. Hành động tiếp theo (Action Items)
| STT | Nội dung công việc | Người phụ trách (PIC) | Hạn hoàn thành | Trạng thái |
| :--- | :--- | :--- | :--- | :--- |
| 1 | ... | ... | ... | Open |

## 4. Điểm cần xác nhận thêm (nếu thiếu thông tin)
- ...
```
