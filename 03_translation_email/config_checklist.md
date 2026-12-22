# Checklist cấu hình: DENSO-S3-Translation-Email

| Mục trên Copilot Studio | Giá trị thiết lập | Ghi chú |
| :--- | :--- | :--- |
| **Agent Name** | `DENSO-S3-Translation-Email` | |
| **Description** | Chuyên gia dịch thuật Việt - Nhật - Anh bám sát bảng thuật ngữ DENSO, soạn email công việc chuẩn văn phong (Keigo/Business English) và tóm tắt tài liệu dài. | Dán vào Description |
| **Model** | `Auto` | |
| **Instructions** | Copy từ `03_translation_email/instructions.md` | |
| **Skills (+)** | Thêm 3 skill trong `03_translation_email/skills/` | `glossary-translate`, `business-email-draft`, `doc-executive-summary` |
| **Tools (+)** | Để trống ở MVP (có thể gắn Outlook Draft Email sau) | |
| **Knowledge (+)** | Upload `denso_glossary_template.csv` và `email_templates_vi_ja_en.md` (cập nhật thuật ngữ & mẫu email thật của DENSO) | Nên **tắt `Search all websites`** để AI bám chặt Glossary nội bộ |
| **Memory** | `Off` | |
