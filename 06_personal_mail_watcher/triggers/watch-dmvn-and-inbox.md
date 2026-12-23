# Triggers 24/7: Theo dõi đồng thời thư mục `DMVN` và `Inbox` (Hộp thư)

> **Tại sao cần 2 Trigger?**
> Outlook máy công ty DENSO thường có Rule tự đẩy mail đồng nghiệp nội bộ vào thư mục **`DMVN`** (DENSO Manufacturing Vietnam), trong khi mail bên ngoài / hệ thống vẫn vào **`Inbox` (Hộp thư)**. Gắn 2 trigger giúp bạn không bỏ sót bất kỳ email nào 24/7.

---

## Trigger 1 — Theo dõi thư mục nội bộ `DMVN`

1. Mở agent **`S3-My-Mail-Watcher`** → cột phải bấm **`Triggers` (+)**.
2. Chọn **`When a new email arrives (V3)`** (`Office 365 Outlook`) → đăng nhập tài khoản Outlook DENSO của bạn.
3. Đặt tên Trigger: `Watch DMVN Folder`
4. Cấu hình tham số:

| Tham số | Giá trị thiết lập | Ghi chú |
| :--- | :--- | :--- |
| **`Folder`** | **`DMVN`** *(bấm icon thư mục để chọn đúng folder `DMVN`)* | Bắt toàn bộ email đồng nghiệp nội bộ |
| **`Only with Attachments`** | `No` | |
| **`Include Attachments`** | `No` | Tránh quá tải payload khi có file nặng |
| **`Importance`** | `Any` | |

5. Dán đoạn **Payload / Prompt hướng dẫn cho Trigger 1**:
```text
Có email mới đến thư mục [DMVN]:
- Người gửi (From): {From}
- Người nhận (To): {To}
- Tiêu đề (Subject): {Subject}
- Nội dung (Body): {Body}

Hãy phân loại mức độ (🔴 KHẨN / 🟡 CẦN XỬ LÝ / 🟢 FYI), tóm tắt ngắn gọn bằng tiếng Việt theo đúng mẫu trong Instructions (bám Glossary DENSO), rồi gọi tool `Notify Me on Teams` gửi ngay cho tôi.
```

---

## Trigger 2 — Theo dõi hộp thư chính `Inbox` / `Hộp thư`

Lặp lại y hệt Trigger 1 với 2 điểm khác duy nhất:
1. Đặt tên Trigger: `Watch Inbox Folder`
2. Tham số **`Folder`**: Chọn **`Inbox`** *(hoặc `Hộp thư` tùy ngôn ngữ Outlook)*.
3. Dán đoạn **Payload / Prompt hướng dẫn cho Trigger 2**:
```text
Có email mới đến thư mục [Inbox]:
- Người gửi (From): {From}
- Người nhận (To): {To}
- Tiêu đề (Subject): {Subject}
- Nội dung (Body): {Body}

Hãy phân loại mức độ (🔴 KHẨN / 🟡 CẦN XỬ LÝ / 🟢 FYI), tóm tắt ngắn gọn bằng tiếng Việt theo đúng mẫu trong Instructions (bám Glossary DENSO), rồi gọi tool `Notify Me on Teams` gửi ngay cho tôi.
```

---

## Mẹo kiểm soát Quota Message (nếu hộp thư nhận quá nhiều mail rác/hệ thống)
- Sau 1–2 ngày chạy thử, vào tab **`Monitor`** của agent để xem số lần Trigger chạy.
- Nếu có những loại mail tự động không cần tóm tắt (ví dụ thông báo spam, newsletter), bạn tạo 1 **Outlook Rule** đẩy các mail đó vào thư mục riêng (vd: `Auto-Archive`) để Trigger không bị kích hoạt tốn quota.
