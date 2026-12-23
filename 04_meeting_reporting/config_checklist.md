# Checklist cấu hình: DENSO-S4-Meeting-Reporting

| Mục trên Copilot Studio | Giá trị thiết lập | Ghi chú |
| :--- | :--- | :--- |
| **Agent Name** | `DENSO-S4-Meeting-Reporting` | |
| **Description** | Trợ lý viết biên bản họp chuẩn mẫu DENSO từ ghi chú/transcript, trích xuất bảng Action Items (Ai làm - Việc gì - Deadline) và soạn báo cáo tuần/tháng. | Dán vào Description |
| **Model** | `Auto` | |
| **Instructions** | Copy từ `04_meeting_reporting/instructions.md` | |
| **Skills (+)** | Thêm 3 skill trong `04_meeting_reporting/skills/` | `meeting-minutes-format`, `action-items-extractor`, `weekly-report-draft` |
| **Tools (+)** | Gắn 3 tool trong `04_meeting_reporting/tools/` | `Create Planner Action Item` • `Post Meeting Minutes to Teams` • `Create Weekly Report Draft` |
| **Triggers (+)** | *(Tùy chọn - chạy ngầm)* Gắn trigger trong `04_meeting_reporting/triggers/` | `Recurrence` — 15:00 chiều Thứ 6 hàng tuần nhắc gom Báo cáo tuần |
| **Knowledge (+)** | Upload `meeting_minutes_template.md` và `weekly_report_template.md` (thay bằng template thật của phòng ban) | **Khuyến nghị XÓA `Search all websites`** |
| **Memory** | `Off` | |
