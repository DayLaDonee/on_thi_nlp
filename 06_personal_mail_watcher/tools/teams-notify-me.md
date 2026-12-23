# Tool 24/7: Nhắn Tóm Tắt Email Thẳng Vào Teams Cá Nhân (`teams-notify-me`)

> **Lưu ý cực kỳ quan trọng:** Khác với S3 dùng chung (`End user account`), tool này phục vụ **Trigger chạy ngầm 24/7** (lúc không có ai mở chat) nên **BẮT BUỘC** chọn **`Maker-provided credentials`** (tài khoản của người tạo agent).

---

## 1. Cách bấm nút gắn Tool trên Copilot Studio

1. Mở agent **`S3-My-Mail-Watcher`** → cột phải bấm **`Tools` (+)**.
2. Tìm connector **`Microsoft Teams`** → chọn đúng action **`Post message in a chat or channel`** *(KHÔNG chọn Adaptive Card)*.
3. **Authentication:** Chọn **`Maker-provided credentials`** (hoặc `Creator's account`).
4. Đặt tên hiển thị (Name): `Notify Me on Teams`
5. Dán mô tả (Description for AI):
   ```text
   Gửi bản tóm tắt tiếng Việt của các email mới nhận được trên toàn bộ hộp thư Outlook (mọi thư mục) vào khung chat Teams cá nhân của chủ hộp thư.
   ```

---

## 2. Cấu hình từng ô Input (Inputs Mapping)

| Tên tham số (Input) | Chế độ (`Fill with AI` / `Custom`) | Giá trị thiết lập |
| :--- | :--- | :--- |
| **`Post as *`** | **`Custom`** | `Flow bot` |
| **`Post in *`** | **`Custom`** | `Chat with Flow bot` |
| **`Recipient *`** | **`Custom`** *(Cố định cứng!)* | **Điền thẳng email DENSO của chính bạn** (vd: `ten.cua.ban@denso.com`) để 100% không bao giờ gửi nhầm sang người khác |
| **`Message *`** | **`Fill with AI`** | Bản tóm tắt gộp các email mới bằng tiếng Việt theo đúng mẫu gồm: Mức độ khẩn, Người gửi, Tiêu đề, 1–2 ý chính và Việc cần làm / Deadline. |

---

## 3. *(Tùy chọn mở rộng)* Tool tạo sẵn Email Nháp trả lời (`Create Personal Outlook Draft`)
Nếu bạn muốn những mail **🔴 KHẨN** hoặc **🟡 CẦN XỬ LÝ** tự có sẵn bản nháp trả lời trong Outlook `Drafts`:
1. Bấm `Tools (+)` → `Office 365 Outlook` → **`Draft an email message`**.
2. **Authentication:** Chọn **`Maker-provided credentials`**.
3. Tên hiển thị: `Create Personal Outlook Draft`.
4. `To`, `Subject`, `Body`: để `Fill with AI`; tắt/để trống `From (Send as)`, `BCC`, `Attachments`, `Sensitivity`.

---

## 4. Cách kiểm thử nhanh trong 1 phút
1. Bấm **`Publish`** agent `S3-My-Mail-Watcher`.
2. Tự gửi 1 email test (bằng tiếng Nhật hoặc tiếng Việt) cho chính bạn (dù bị Outlook Rule chuyển vào bất kỳ thư mục nào).
3. Chờ đến chu kỳ Trigger tiếp theo (hoặc bấm **Test trigger** trong Copilot Studio) → kiểm tra mục **Chat** trên Microsoft Teams (`Flow bot`) sẽ thấy tin nhắn tóm tắt gộp hiện lên!
4. Nếu chưa thấy, vào tab **`Monitor`** trên Copilot Studio để xem log chạy chi tiết của Trigger.
