# Tool S4-2: Gửi Biên Bản Họp lên Microsoft Teams (`teams-post-minutes`)

> **Mục tiêu:** Sau khi hoàn thiện Biên bản họp (MoM) và người dùng duyệt xong, S4 tự đăng gọn gàng vào kênh Teams của nhóm (hoặc chat cá nhân) thay vì phải copy-paste thủ công.

---

## 1. Cách bấm nút gắn Tool trên Copilot Studio

1. Mở agent **`DENSO-S4-Meeting-Reporting`** → cột phải bấm **`Tools` (+)**.
2. Tìm connector **`Microsoft Teams`** → chọn action **`Post message in a chat or channel`**.
3. **Authentication:**
   - Gửi từ chat tương tác: chọn **`End user credentials`**.
   - Nếu gắn cùng **Trigger nhắc báo cáo chiều Thứ 6**: chọn **`Maker-provided credentials`**.
4. Đặt tên hiển thị (Name): `Post Meeting Minutes to Teams`
5. Dán mô tả (Description):
   ```text
   Đăng biên bản cuộc họp hoặc tin nhắn nhắc báo cáo tuần lên kênh/khung chat Microsoft Teams. Luôn hiển thị bản xem trước và xin xác nhận của người dùng trước khi đăng lên kênh chung.
   ```

---

## 2. Cấu hình từng ô Input (Inputs Mapping)

### Cách A (Khuyên dùng cho phòng ban): Đăng cố định vào 1 kênh Teams của nhóm
| Tên tham số (Input) | Cách điền (`Fill using`) | Giá trị thiết lập |
| :--- | :--- | :--- |
| **`Post as`** | `Custom value` | `Flow bot` *(hoặc `User` để hiện đúng tên người gửi)* |
| **`Post in`** | `Custom value` | `Channel` |
| **`Team`** | `Custom value` | Chọn Team của phòng ban từ dropdown |
| **`Channel`** | `Custom value` | Chọn kênh (ví dụ: `Meeting-Minutes` hoặc `General`) |
| **`Message`** | `Dynamically fill with AI` | Nội dung biên bản họp đã chuẩn hóa (tiêu đề, quyết định chốt, bảng Action Items). |

### Cách B (Dùng cá nhân / Trigger nhắc chiều T6): Nhắn riêng tư
- Đổi **`Post in`** = `Chat with Flow bot`, **`Recipient`** = email người dùng.
- *(Mẹo: Nếu muốn vừa đăng kênh họp vừa nhắn nhắc riêng thứ 6, tạo thành 2 Tool tách biệt trên S4 để không nhầm đích gửi!)*
