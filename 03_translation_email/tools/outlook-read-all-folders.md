# Tool S3-3: Workflow Đọc Email Toàn Hộp Thư — Mọi Thư Mục (`Read All Folders Emails`)

> **Mục tiêu (100% End-User, triển khai được cho toàn công ty không vướng DLP):**
> Gắn 1 **Workflow (Agent Flow)** 3 bước vào **`DENSO-S3-Translation-Email`** với **`Authentication = End user account`**.
> Khi bất kỳ nhân viên nào mở Teams bấm nút **`📬 Tóm tắt email mới chưa đọc hôm nay`**, S3 tự quét **TOÀN BỘ hộp thư Outlook của chính nhân viên đó** (bao gồm `Inbox` và mọi thư mục tự tạo như `DMVN`, `Sếp Nhật`, `Dự án`...).

> **Tại sao phải tạo qua `Workflow` thay vì chọn trực tiếp ở `Connectors`?**
> Trong giao diện Copilot Studio mới, action `Office 365 Outlook → Send an HTTP request` bị ẩn khỏi ô tìm kiếm nhanh ở `Connectors`, nhưng hiển thị đầy đủ 100% bên trong **Workflow Designer** (đã kiểm thử chạy thành công 597ms).

---

## 1. Tạo Workflow 3 bước ngay trong `DENSO-S3-Translation-Email` (3 phút)

1. Mở agent **`DENSO-S3-Translation-Email`** (trong môi trường `AP-VN_KnowHow01`).
2. Cột phải bấm **`Tools` (+)** → bấm nút **`+ Add`** (góc phải ô tìm kiếm) → chọn tạo **Workflow / Agent flow** mới.
3. Góc trên bên trái, đổi tên `Untitled workflow` thành **`Read All Folders Emails`**.
4. Dựng đúng **3 node** sau trên sơ đồ:

### Node 1 (có sẵn): `When an agent calls the flow`
- Giữ nguyên mặc định (không cần thêm input để AI gọi nhanh, không bao giờ lỗi tham số).

### Node 2: `Office 365 Outlook` → `Send an HTTP request`
- Bấm **`+`** → chọn **`Connector`** → tìm **`Office 365 Outlook`** (**icon phong bì màu xanh dương**, KHÔNG chọn icon chữ O đỏ `Office 365 Users`) → chọn **`Send an HTTP request`**.
- Đổi tên node (nếu muốn): `Get Unread All Folders`
- Cấu hình đúng 3 ô:
  - **`Method *`:** `GET`
  - **`URI *`:**
    ```text
    https://graph.microsoft.com/v1.0/me/messages?$filter=isRead eq false and isDraft eq false&$orderby=receivedDateTime desc&$top=15&$select=subject,from,receivedDateTime,bodyPreview,importance
    ```
  - **`Body`:** **Để trống hoàn toàn** *(tuyệt đối không gõ `*Nothing` hay bất kỳ ký tự nào)*.

### Node 3: `Respond to the agent`
- Bấm vào node `Respond to the agent` → bấm **`+ Add an output`**.
- Ô tên bên trái (`Text`): đổi thành **`EmailsJson`**.
- Ô giá trị bên phải (`Enter a value...`): bấm biểu tượng **tia sét (`⚡`)** → chọn **`Body`** nằm dưới mục Node 2 (`Send an HTTP request` / `Get Unread All Folders`).
- Đóng popup (`↘↙`) → bấm **Save** → bấm nút **`▶` (Test)** chạy thử xem cả 3 node xanh lá không → bấm **`Publish`**.

---

## 2. Gắn Auth **`End user account`** (BẮT BUỘC cho toàn công ty!)

1. Bấm tên **`DENSO-S3-Translation-Email`** ở góc trên trái để quay về màn hình Build của Agent.
2. Ở cột phải mục **`Tools`**, bấm vào **`Read All Folders Emails`** vừa tạo:
   - **Authentication (Cực kỳ quan trọng):** Kiểm tra đang chọn **`End user account`** (*Each user signs in with their own account*) — **TUYỆT ĐỐI KHÔNG chọn `Shared account`** để đảm bảo mỗi nhân viên chỉ đọc được Outlook của chính họ!
   - **Description for AI:**
     ```text
     Đọc tối đa 15 email mới chưa đọc trên TOÀN BỘ hộp thư Outlook của chính người dùng đang chat (bao gồm Inbox và mọi thư mục tự tạo bởi Outlook Rule). Chỉ đọc (GET), gọi ngay khi người dùng yêu cầu kiểm tra hoặc tóm tắt hộp thư.
     ```
3. Bấm **`Done`** → kiểm tra nút **`Review`** không còn lỗi đỏ → bấm **`Publish`** cho cả **S3** và **Orchestrator**!

---

## 3. Trải nghiệm của End User trên Microsoft Teams (0 cần quyền vào `AP-VN_KnowHow01`)
1. End User mở bot **`DENSO Office AI`** trên Microsoft Teams.
2. Bấm 1 click vào nút gợi ý **`📬 Tóm tắt email mới chưa đọc hôm nay`**.
3. **Lần đầu duy nhất:** Teams hiện thẻ nhỏ yêu cầu bấm **`Allow / Connect`** xác nhận quyền đọc Outlook bằng tài khoản DENSO của chính họ.
4. Ngay sau đó, S3 quét sạch mọi thư mục (kể cả thư mục có Rule như `DMVN`), phân loại `🔴 KHẨN / 🟡 CẦN XỬ LÝ / 🟢 FYI`, tóm tắt tiếng Việt bám Glossary DENSO và hỏi xem có muốn soạn nháp trả lời lưu vào `Drafts` không!
