# Tool S3-3: Đọc & Tóm Tắt Email Toàn Hộp Thư — Mọi Thư Mục (`outlook-read-all-folders`)

> **Mục tiêu (100% End-User, miễn nhiễm mọi Outlook Rule):**
> Cho phép bất kỳ nhân viên DENSO nào gõ *"Tóm tắt giúp mình các email chưa đọc hôm nay"* (hoặc *"Kiểm tra xem có mail nào mới từ @jp.denso.com không"*), và S3 tự quét **TOÀN BỘ HỘP THƯ** của chính nhân viên đó — bất kể họ có tạo bao nhiêu thư mục riêng (`DMVN`, `Sếp Nhật`, `Dự án A`, `Khách hàng`...) hay Outlook Rule di chuyển thư đi đâu.

---

## 1. Cách bấm nút gắn Tool trên Copilot Studio

1. Mở agent **`DENSO-S3-Translation-Email`** → cột phải bấm **`Tools` (+)**.
2. Tìm connector **`Office 365 Outlook`** → chọn action chuẩn **`Send an HTTP request`** *(Standard connector, không cần bản Premium)*.
3. **Authentication (Bắt buộc):** Chọn **`End user account`** (tài khoản của chính người đang chat).
4. Đặt tên hiển thị (Name): `Read All Folders Emails`
5. Dán mô tả (Description for AI):
   ```text
   Đọc danh sách email mới hoặc chưa đọc trên TOÀN BỘ hộp thư Outlook của người dùng hiện tại (bao gồm Inbox và mọi thư mục con/thư mục do người dùng tự tạo bằng Outlook Rule). CHỈ dùng phương thức GET để đọc dữ liệu, tuyệt đối không sửa hay xóa email.
   ```

---

## 2. Cấu hình từng ô Input (Inputs Mapping)

| Tên tham số (Input) | Chế độ (`Fill with AI` / `Custom`) | Giá trị / Mô tả thiết lập |
| :--- | :--- | :--- |
| **`URI *`** | **`Fill with AI`** | Mô tả cho AI:<br>`Endpoint Microsoft Graph chỉ dùng để đọc email trên toàn hộp thư. Mặc định dùng: https://graph.microsoft.com/v1.0/me/messages?$filter=isRead eq false and isDraft eq false&$orderby=receivedDateTime desc&$top=10&$select=subject,from,receivedDateTime,bodyPreview,importance,isRead (Có thể đổi $top=5..15 hoặc lọc theo ngày receivedDateTime ge YYYY-MM-DDT00:00:00Z theo yêu cầu người dùng).` |
| **`Method *`** | **`Custom`** *(Cố định cứng!)* | **`GET`** *(chỉ cho phép đọc, đảm bảo 100% an toàn không thể ghi/xóa)* |
| **`Body`** | **`Custom`** | Để trống hoàn toàn |
| **`Content-Type`** | **`Custom`** | `application/json` *(hoặc để trống)* |

> **Mẹo xử lý lỗi URI (nếu gặp khi test lần đầu):**
> Nếu tab `Preview` báo lỗi `Invalid resource, Allowed values: me, users`, bạn chỉ cần bảo AI bỏ tiền tố `https://graph.microsoft.com/v1.0/` và dùng đường dẫn tương đối `me/messages?$filter=isRead eq false and isDraft eq false&$orderby=receivedDateTime desc&$top=10&$select=subject,from,receivedDateTime,bodyPreview,importance,isRead`.

---

## 3. Kiểm thử nhanh (Tab Preview)
Gõ thử trên **`DENSO-S3-Translation-Email`** (hoặc qua **Orchestrator**):
> *"Tóm tắt giúp mình 5 email chưa đọc mới nhất trong toàn bộ hộp thư Outlook (kể cả thư đã bị Rule chuyển vào thư mục riêng)."*

**Kết quả đúng:**
1. Lần đầu chạy, hệ thống hỏi bấm **Allow / Connect** bằng tài khoản Outlook của chính người đang chat.
2. S3 gọi `GET .../me/messages` → đọc được cả thư ở `Inbox` lẫn thư đã bị Rule chuyển vào `DMVN` hay bất kỳ thư mục nào khác → xuất bảng tóm tắt tiếng Việt phân loại mức độ khẩn.
