# Checklist cấu hình: DENSO-S3-Translation-Email

| Mục trên Copilot Studio | Giá trị thiết lập | Ghi chú |
| :--- | :--- | :--- |
| **Agent Name** | `DENSO-S3-Translation-Email` | |
| **Description** | Chuyên gia dịch thuật Việt - Nhật - Anh bám sát bảng thuật ngữ DENSO, soạn email công việc chuẩn văn phong (Keigo/Business English) và tóm tắt tài liệu dài. | Dán vào Description |
| **Model** | `Auto` | |
| **Instructions** | Copy từ `03_translation_email/instructions.md` | |
| **Skills (+)** | Thêm 4 skill trong `03_translation_email/skills/` | `glossary-translate`, `business-email-draft`, `doc-executive-summary`, **`mailbox-digest-all-folders`** |
| **Tools (+)** | Gắn 3 tool trong `03_translation_email/tools/` | **Tất cả đặt `End user account`:** `Read All Folders Emails` *(Workflow 3 bước — `GET`)* • `Create Outlook Draft Email` • `Send Translation Summary to Teams` |
| **Triggers (+)** | **XÓA / ĐỂ TRỐNG** *(trên bản dùng chung)* | Trigger trong Copilot Studio luôn chạy bằng tài khoản Maker, không cá nhân hóa cho từng End User được |
| **Knowledge (+)** | Upload `denso_glossary_template.csv` và `email_templates_vi_ja_en.md` (cập nhật thuật ngữ & mẫu email thật của DENSO) | Nên **tắt `Search all websites`** để AI bám chặt Glossary nội bộ |
| **Memory** | `Off` | |

> **Starter Prompt khuyên dùng:** `📬 Tóm tắt email mới chưa đọc hôm nay` → giúp End User bấm 1 click trên Teams là quét toàn bộ thư mục (kể cả thư mục có Rule như `DMVN`).
