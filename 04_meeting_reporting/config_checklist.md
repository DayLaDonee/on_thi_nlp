# Checklist cấu hình: DENSO-S4-Meeting-Reporting

| Mục trên Copilot Studio | Giá trị thiết lập | Ghi chú |
| :--- | :--- | :--- |
| **Agent Name** | `DENSO-S4-Meeting-Reporting` | |
| **Description** | Trợ lý viết biên bản họp chuẩn mẫu DENSO từ ghi chú/transcript, trích xuất bảng Action Items (Ai làm - Việc gì - Deadline) và soạn báo cáo tuần/tháng. | Dán vào Description |
| **Model** | `Auto` | |
| **Instructions** | Copy từ `04_meeting_reporting/instructions.md` | |
| **Skills (+)** | Thêm 3 skill trong `04_meeting_reporting/skills/` | `meeting-minutes-format`, `action-items-extractor`, `weekly-report-draft` |
| **Tools (+)** | Gắn 3 tool trong `04_meeting_reporting/tools/` | **Tất cả đặt `End user credentials`:** `Create Planner Action Item` • `Post Meeting Minutes to Teams` • `Create Weekly Report Draft` |
| **Triggers (+)** | **XÓA / ĐỂ TRỐNG** *(trên bản dùng chung)* | Trigger `Recurrence` chạy bằng tài khoản Maker, không cá nhân hóa lịch/chat riêng từng End User được |
| **Knowledge (+)** | Upload `meeting_minutes_template.md` và `weekly_report_template.md` (thay bằng template thật của phòng ban) | **Khuyến nghị XÓA `Search all websites`** |
| **Memory** | `Off` | |
