# Checklist cấu hình: S3-My-Mail-Watcher (24/7 Quét Mọi Thư Mục — Không Hardcode Folder)

> **Lưu ý kiến trúc:**
> - **Không hardcode bất kỳ tên thư mục nào** (không cần `DMVN` hay tên folder tự tạo). Dù bạn có tạo bao nhiêu Outlook Rule chia thư sang 10 thư mục khác nhau, agent vẫn bắt được **100% email mới**.
> - Agent này chạy **độc lập cho cá nhân** — **KHÔNG gắn vào `Connected agents` của Orchestrator chung** để giữ hệ thống chung 100% `End user account`.

| Mục trên Copilot Studio | Giá trị thiết lập | Ghi chú quan trọng |
| :--- | :--- | :--- |
| **Agent Name** | `S3-My-Mail-Watcher` | Agent cá nhân chạy ngầm 24/7 |
| **Description** | Trợ lý chạy ngầm 24/7 tự động quét TOÀN BỘ hộp thư (mọi thư mục, miễn nhiễm Outlook Rule) mỗi 30 phút, tóm tắt email mới sang tiếng Việt và nhắn báo qua Teams. | |
| **Model** | `Auto` *(ưu tiên model nhanh để tiết kiệm quota)* | |
| **Instructions** | Copy từ `06_personal_mail_watcher/instructions.md` | |
| **Triggers (+)** | Thêm **1 Trigger duy nhất** trong `triggers/watch-all-folders-recurrence.md` | **`Recurrence`** — mỗi **30 phút** (không còn phụ thuộc tên folder) |
| **Tools (+)** | Gắn 2 tool trong `tools/`:<br>1. `Poll All Folders Emails` (`Office 365 Outlook → Send an HTTP request`, `GET`)<br>2. `Notify Me on Teams` (`Microsoft Teams → Post message in a chat or channel`) | **BẮT BUỘC đặt `Authentication = Maker-provided credentials`** cho cả 2 tool vì chạy ngầm khi không có người chat |
| **Knowledge (+)** | Upload `03_translation_email/knowledge_templates/denso_glossary_template.csv` | **Xóa `Search all websites`** |
| **Connected agents** | **Để trống** | Không gắn chéo vào Orchestrator |
| **Memory** | `Off` | |
