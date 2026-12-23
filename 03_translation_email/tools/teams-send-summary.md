# Tool S3-2: Gửi Bản Dịch / Tóm Tắt qua Microsoft Teams (`teams-send-summary`)

> **Mục tiêu:** Đẩy nhanh bản dịch song ngữ hoặc bản tóm tắt tài liệu dài vào khung chat Microsoft Teams của nhân viên (dùng khi chạy ngầm từ Trigger có mail tiếng Nhật mới, hoặc khi nhân viên yêu cầu gửi cho đồng nghiệp).

---

## 1. Cách bấm nút gắn Tool trên Copilot Studio

1. Mở agent **`DENSO-S3-Translation-Email`** → cột phải bấm **`Tools` (+)**.
2. Tìm connector **`Microsoft Teams`** → chọn action **`Post message in a chat or channel`**.
3. **Authentication:**
   - Nếu chạy qua chat trực tiếp: chọn **`End user credentials`**.
   - Nếu dùng cho **Trigger chạy ngầm** (không có người chat): chọn **`Maker-provided credentials`** (tài khoản người tạo agent).
4. Đặt tên hiển thị (Name): `Send Translation Summary to Teams`
5. Dán mô tả (Description):
   ```text
   Gửi bản dịch, bản tóm tắt email tiếng Nhật hoặc bản tóm tắt tài liệu vào tin nhắn Microsoft Teams. Khi chạy theo yêu cầu chat, luôn xác nhận người nhận trước khi gửi.
   ```

---

## 2. Cấu hình từng ô Input (Inputs Mapping)

| Tên tham số (Input) | Cách điền (`Fill using`) | Giá trị thiết lập |
| :--- | :--- | :--- |
| **`Post as`** | `Custom value` (Cố định) | `Flow bot` |
| **`Post in`** | `Custom value` (Cố định) | `Chat with Flow bot` *(nhắn riêng tư cho cá nhân, tránh làm ồn kênh chung)* |
| **`Recipient`** | `Dynamically fill with AI` *(hoặc cố định email của bạn khi dùng với Trigger cá nhân)* | Địa chỉ email DENSO của người nhận bản tóm tắt. |
| **`Message`** | `Dynamically fill with AI` | Nội dung bản tóm tắt / bản dịch ngắn gọn (tiêu đề, người gửi gốc, 3 ý chính, việc cần làm & deadline). |

---

## 3. Kiểm thử nhanh (Tab Preview)
Gõ thử:
> *"Tóm tắt đoạn thông báo tiếng Nhật này sang tiếng Việt rồi gửi vào Teams của mình (`ten.ban@denso.com`): [dán 1 đoạn tiếng Nhật]."*

**Kết quả đúng:** S3 tóm tắt → hỏi xác nhận gửi Teams → bấm OK → nhận được tin nhắn gọn gàng từ Flow bot trên Teams.
