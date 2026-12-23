# Trigger S4: Tự Động Nhắc Làm Báo Cáo Tuần Chiều Thứ 6 (`friday-weekly-report-trigger`)

> **Mục tiêu (Autonomous Agent):** Đúng **15:00 chiều Thứ 6 hàng tuần**, agent **S4 tự thức dậy** nhắn tin vào Microsoft Teams nhắc bạn/nhóm gửi nhanh 4 gạch đầu dòng đầu việc trong tuần → bạn chỉ cần trả lời ngay trong chat là S4 tự gom thành Báo cáo tuần chuẩn và lưu sẵn nháp vào Outlook Drafts.

---

## 1. Cách bấm nút gắn Trigger trên Copilot Studio

1. Mở agent **`DENSO-S4-Meeting-Reporting`** → cột phải bấm **`Triggers` (+)**.
2. Tìm và chọn **`Recurrence`** (lịch định kỳ) → bấm **Next**.
3. Cấu hình lịch chạy:

| Tham số Trigger | Giá trị thiết lập | Ghi chú |
| :--- | :--- | :--- |
| **`Interval`** | `1` | |
| **`Frequency`** | `Week` | Chạy đúng 1 lần/tuần (cực kỳ tiết kiệm quota!) |
| **`Time zone`** | `(UTC+07:00) Bangkok, Hanoi, Jakarta` | Giờ Việt Nam |
| **`On these days`** | `Friday` | Chỉ chạy Thứ 6 |
| **`At these hours`** | `15` | 15:00 chiều (đủ thời gian hoàn thiện trước giờ tan ca) |
| **`At these minutes`** | `0` | |

4. Dán đoạn **Trigger Prompt / Payload Instructions** sau vào phần hướng dẫn của Trigger:
```text
Đã đến 15:00 chiều Thứ 6. Hãy gọi tool Teams nhắn tin nhắc làm Báo cáo tuần ngắn gọn, thân thiện theo mẫu sau:

"Chào bạn! Đã đến giờ chuẩn bị Báo cáo tuần rồi 📋
Bạn chỉ cần nhắn lại nhanh các ý thô theo 4 gạch đầu dòng (không cần chau chuốt):
1. Đã xong tuần này:
2. Đang làm (% tiến độ):
3. Vướng mắc / Cần hỗ trợ:
4. Kế hoạch tuần tới:

Nhắn xong mình sẽ tự chuẩn hóa thành Báo cáo tuần chuẩn DENSO và lưu sẵn vào mục Drafts trong Outlook cho bạn nhé!"
```

---

## 2. Mở rộng nâng cao (Khi đã quen - Tùy chọn)
Sau khi Trigger Thứ 6 chạy ổn định, bạn có thể gắn thêm Trigger thứ 2 trên S4:
- **`When a file is created (properties only)`** (connector **SharePoint**) trỏ vào 1 thư mục riêng tên `Meeting-Transcripts`.
- Khi họp Teams xong, bạn tải file transcript `.txt`/`.docx` bỏ vào thư mục đó → S4 tự xuất biên bản gửi lên kênh Teams và liệt kê sẵn bảng Action Items chờ bạn xác nhận đẩy lên Planner.
