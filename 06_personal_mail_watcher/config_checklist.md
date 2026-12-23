# Checklist cấu hình: S3-My-Mail-Watcher (Chạy ngầm 24/7 cá nhân)

> **Lưu ý kiến trúc:** Agent này chạy **độc lập hoàn toàn** cho hộp thư cá nhân của bạn — **KHÔNG gắn vào `Connected agents` của Orchestrator chung** để giữ hệ thống chung 100% `End user account`.

| Mục trên Copilot Studio | Giá trị thiết lập | Ghi chú quan trọng |
| :--- | :--- | :--- |
| **Agent Name** | `S3-My-Mail-Watcher` | Agent cá nhân chạy ngầm 24/7 |
| **Description** | Trợ lý chạy ngầm 24/7 tự động theo dõi thư mục `DMVN` và `Inbox`, tóm tắt email mới sang tiếng Việt (bám Glossary DENSO) và nhắn báo ngay qua Microsoft Teams. | |
| **Model** | `Auto` *(hoặc model nhanh/tiết kiệm quota vì chạy mỗi khi có mail)* | Nếu mail về nhiều, ưu tiên model tốc độ nhanh |
| **Instructions** | Copy từ `06_personal_mail_watcher/instructions.md` | |
| **Triggers (+)** | Thêm **2 Triggers** trong `triggers/watch-dmvn-and-inbox.md` | Trigger 1: Folder **`DMVN`** • Trigger 2: Folder **`Inbox` / `Hộp thư`** |
| **Skills (+)** | *(Không bắt buộc)* Có thể tái dùng `glossary-translate` và `doc-executive-summary` của S3 | Instructions đã bao trọn khung tóm tắt chuẩn |
| **Tools (+)** | Gắn tool `Notify Me on Teams` trong `tools/teams-notify-me.md` *(+ tùy chọn `Create Personal Outlook Draft`)* | **BẮT BUỘC đặt `Authentication = Maker-provided credentials`** (tài khoản của bạn) để chạy ngầm khi tắt máy/tắt tab |
| **Knowledge (+)** | Upload `03_translation_email/knowledge_templates/denso_glossary_template.csv` | **Xóa `Search all websites`** |
| **Connected agents** | **Để trống** | Không gắn chéo vào Orchestrator |
| **Memory** | `Off` | Mỗi email mới được xử lý độc lập, sạch sẽ |

## Lưu ý chia sẻ cho đồng nghiệp khác
- Vì Event Trigger gắn chặt vào hộp thư Outlook của người tạo (Maker), nếu đồng nghiệp cũng muốn có bot tóm tắt mail 24/7 cho riêng họ, bạn chỉ cần hướng dẫn họ tạo bản sao riêng (hoặc import template) và đăng nhập bằng chính tài khoản Outlook của họ.
