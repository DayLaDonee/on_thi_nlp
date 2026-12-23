# Tool 24/7 (1/2): Quét Email Toàn Hộp Thư (`outlook-poll-all-folders`)

> **Mục tiêu:** Dùng action chuẩn `Office 365 Outlook → Send an HTTP request` gọi thẳng Microsoft Graph `/me/messages` để đọc email mới trên **tất cả các thư mục** (Inbox + mọi thư mục do người dùng tự tạo bằng Outlook Rule).

---

## 1. Cách bấm nút gắn Tool trên Copilot Studio

1. Mở agent **`S3-My-Mail-Watcher`** → cột phải bấm **`Tools` (+)**.
2. Tìm connector **`Office 365 Outlook`** → chọn **`Send an HTTP request`**.
3. **Authentication (Bắt buộc cho chạy ngầm 24/7):** Chọn **`Maker-provided credentials`** (tài khoản Outlook của chính bạn).
4. Đặt tên hiển thị (Name): `Poll All Folders Emails`
5. Dán mô tả (Description for AI):
   ```text
   Đọc danh sách email mới chưa đọc trong 30 phút gần nhất trên TOÀN BỘ hộp thư Outlook (bao gồm Inbox và mọi thư mục con/thư mục tự tạo bởi Outlook Rule). Chỉ dùng phương thức GET để đọc.
   ```

---

## 2. Cấu hình từng ô Input (Inputs Mapping)

| Tên tham số (Input) | Chế độ (`Fill with AI` / `Custom`) | Giá trị / Mô tả thiết lập |
| :--- | :--- | :--- |
| **`URI *`** | **`Fill with AI`** | Mô tả cho AI:<br>`Endpoint Microsoft Graph lọc email chưa đọc nhận trong 30 phút gần nhất trên toàn hộp thư. Mẫu chuẩn: https://graph.microsoft.com/v1.0/me/messages?$filter=isRead eq false and isDraft eq false and receivedDateTime ge YYYY-MM-DDTHH:MM:SSZ&$orderby=receivedDateTime desc&$top=15&$select=subject,from,receivedDateTime,bodyPreview,importance` |
| **`Method *`** | **`Custom`** *(Cố định cứng!)* | **`GET`** |
| **`Body`** | **`Custom`** | Để trống hoàn toàn |
| **`Content-Type`** | **`Custom`** | `application/json` *(hoặc để trống)* |

> **Lưu ý nếu báo lỗi `Invalid resource`:** Bỏ phần `https://graph.microsoft.com/v1.0/` và dùng đường dẫn tương đối bắt đầu bằng `me/messages?$filter=...`.
