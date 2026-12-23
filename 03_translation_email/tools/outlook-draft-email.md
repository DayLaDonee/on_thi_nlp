# Tool S3-1: Tạo Email Nháp trong Outlook (`outlook-draft-email`)

> **Mục tiêu:** Sau khi S3 soạn xong email (Nhật / Anh / Việt) và nhân viên bấm xác nhận, S3 tự lưu thẳng vào thư mục **Drafts (Thư nháp)** của Outlook để nhân viên rà soát lần cuối rồi bấm Send. **Tuyệt đối không gửi thẳng.**

---

## 1. Cách bấm nút gắn Tool trên Copilot Studio

1. Mở agent **`DENSO-S3-Translation-Email`** → cột phải bấm **`Tools` (+)**.
2. Tìm connector **`Office 365 Outlook`** → chọn action **`Draft an email message`** *(nếu môi trường của bạn không có action này, xem mục 4 bên dưới)*.
3. **Authentication (Quan trọng):** Chọn **`End user credentials`** (Tài khoản người dùng cuối) để mail nháp được lưu đúng vào hộp thư Outlook của chính nhân viên đang chat.
4. Đặt tên hiển thị (Name): `Create Outlook Draft Email`
5. Dán mô tả (Description) cho AI hiểu khi nào gọi:
   ```text
   Lưu bản nháp email (tiếng Nhật, Anh hoặc Việt) vào thư mục Drafts trong Outlook của người dùng. CHỈ gọi tool này sau khi đã hiển thị nội dung email xem trước và người dùng xác nhận đồng ý tạo nháp.
   ```

---

## 2. Cấu hình từng ô Input (Inputs Mapping)

| Tên tham số (Input) | Cách điền (`Fill using`) | Giá trị / Mô tả cho AI |
| :--- | :--- | :--- |
| **`To`** | `Dynamically fill with AI` | Địa chỉ email người nhận (để trống nếu người dùng chưa cung cấp, không tự bịa email). |
| **`CC`** | `Dynamically fill with AI` | Địa chỉ CC (nếu người dùng có yêu cầu, mặc định để trống). |
| **`Subject`** | `Dynamically fill with AI` | Tiêu đề email hoàn chỉnh (ví dụ: `【ご報告】...`). |
| **`Body`** | `Dynamically fill with AI` | Nội dung email định dạng HTML gọn gàng (dùng `<br>` xuống dòng, `<ul><li>` cho gạch đầu dòng để hiển thị đẹp trong Outlook). |

---

## 3. Kiểm thử nhanh (Tab Preview)
Gõ thử:
> *"Soạn email tiếng Nhật báo cáo sếp Tanaka là file KPI tháng 12 đã hoàn thành, rồi lưu nháp vào Outlook giúp mình."*

**Kết quả đúng:**
1. S3 hiện bản nháp email + bản tóm tắt tiếng Việt trước.
2. S3 hỏi: *"Bạn xác nhận lưu email này vào mục Drafts trong Outlook không?"*
3. Bạn gõ `"OK"` → S3 gọi tool → Mở Outlook kiểm tra thư mục **Drafts** thấy có sẵn email.

---

## 4. Phương án dự phòng (Nếu tenant không hiện action `Draft an email message`)
Một số tenant chỉ mở action **`Send an email (V2)`**. Khi đó vẫn giữ an toàn bằng cách:
- Chọn **`Send an email (V2)`**.
- Gắn cứng ô **`To`** = email của chính người đang dùng (hoặc hỏi email người dùng), đặt tiền tố Subject là `[DRAFT - CHỜ GỬI]`.
- Nhân viên mở mail trong Inbox của mình, bấm Forward/Copy để gửi cho sếp → vẫn đảm bảo 100% không bao giờ gửi nhầm ra ngoài.
