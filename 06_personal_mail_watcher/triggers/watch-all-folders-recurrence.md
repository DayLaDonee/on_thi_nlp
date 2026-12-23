# Trigger 24/7: Quét Toàn Hộp Thư Định Kỳ (`watch-all-folders-recurrence`)

> **Tại sao bỏ `When a new email arrives (V3)` theo tên folder?**
> Vì End User thường tự tạo nhiều Outlook Rule `Di chuyển tới` (ví dụ: `DMVN`, `Sếp Nhật`, `Dự án A`...). Trigger theo folder chỉ nhìn được 1 folder cố định và bỏ sót toàn bộ folder khác.
> Dùng **1 Trigger `Recurrence` duy nhất + Microsoft Graph `/me/messages`** sẽ quét sạch **100% mọi thư mục** mà không cần biết tên folder là gì!

---

## 1. Cách bấm nút gắn Trigger trên Copilot Studio

1. Mở agent **`S3-My-Mail-Watcher`** → cột phải bấm **`Triggers` (+)**.
2. Chọn **`Recurrence`** (lịch định kỳ) → bấm **Next**.
3. Cấu hình lịch chạy:

| Tham số Trigger | Giá trị khuyến nghị | Ghi chú |
| :--- | :--- | :--- |
| **`Interval`** | `30` *(hoặc `15` nếu muốn nhanh hơn)* | 30 phút là điểm cân bằng tốt nhất giữa tốc độ và tiết kiệm quota |
| **`Frequency`** | `Minute` | |
| **`Time zone`** | `(UTC+07:00) Bangkok, Hanoi, Jakarta` | Giờ Việt Nam |

4. Dán đoạn **Trigger Prompt / Payload Instructions** sau vào phần hướng dẫn của Trigger:
```text
Đến chu kỳ kiểm tra hộp thư 30 phút. Hãy thực hiện đúng 3 bước sau:
1. Xác định mốc thời gian 30 phút trước tính từ thời điểm hiện tại theo chuẩn UTC (YYYY-MM-DDTHH:MM:SSZ).
2. Gọi tool `Poll All Folders Emails` với tham số lọc các email chưa đọc, không phải thư nháp, và có `receivedDateTime ge <mốc 30 phút trước UTC>` trên TOÀN BỘ hộp thư (không giới hạn thư mục).
3. Nếu không có email mới nào → dừng ngay, KHÔNG gọi tool Teams. Nếu có từ 1 email mới trở lên → phân loại mức độ (🔴 KHẨN / 🟡 CẦN XỬ LÝ / 🟢 FYI), tóm tắt ngắn gọn tiếng Việt bám Glossary DENSO, và gộp thành 1 tin nhắn duy nhất gửi qua tool `Notify Me on Teams`.
```

---

## 2. Phương án thay thế nếu muốn báo tức thì 1 giây (không chờ 30 phút)
Nếu bạn muốn **real-time từng giây** bằng `When a new email arrives (V3)` trên `Inbox`:
- Vào **Outlook → Settings → Mail → Rules** (như rule chia thư vào `DMVN` của bạn).
- Đổi hành động từ **`Di chuyển tới (Move to)`** sang **`Gắn danh mục (Categorize)`** (ví dụ gắn nhãn màu `DMVN`) để email vẫn giữ nguyên trong `Inbox`.
- Khi đó, chỉ cần 1 trigger trên `Inbox` là bắt tức thì 100% mọi email mà vẫn phân loại màu sắc gọn đẹp.
