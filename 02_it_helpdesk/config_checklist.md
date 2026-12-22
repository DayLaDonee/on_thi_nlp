# Checklist cấu hình: DENSO-S2-IT-Helpdesk

| Mục trên Copilot Studio | Giá trị thiết lập | Ghi chú |
| :--- | :--- | :--- |
| **Agent Name** | `DENSO-S2-IT-Helpdesk` | |
| **Description** | Trợ lý hỗ trợ xử lý lỗi IT văn phòng (VPN, Outlook, Teams, máy in, tài khoản, cấp quyền phần mềm) và tạo bản nháp ticket gửi bộ phận IT DENSO. | Dán vào Description |
| **Model** | `Auto` | |
| **Instructions** | Copy từ `02_it_helpdesk/instructions.md` | |
| **Skills (+)** | Thêm 2 skill trong `02_it_helpdesk/skills/` | `troubleshoot-step-by-step`, `ticket-intake-draft` |
| **Tools (+)** | Để trống ở MVP (sau này gắn Power Automate tạo ticket / gửi mail IT) | |
| **Knowledge (+)** | Upload `it_faq_template.csv` (sau khi bổ sung FAQ & link cổng IT thật của DENSO) | **Khuyến nghị XÓA `Search all websites`** để tránh hướng dẫn sai chính sách bảo mật công ty |
| **Memory** | `Off` | |
