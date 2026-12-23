# Tool S4-3: Lưu Nháp Báo Cáo Tuần vào Outlook (`outlook-draft-weekly-report`)

> **Mục tiêu:** Khi S4 tổng hợp xong **Báo cáo tuần / tháng** và người dùng xác nhận, S4 tự tạo 1 email nháp trong mục **Drafts** của Outlook với bảng tiến độ định dạng đẹp — bạn chỉ cần mở Outlook kiểm tra 10 giây rồi bấm Send cho quản lý.

---

## 1. Cách bấm nút gắn Tool trên Copilot Studio

1. Mở agent **`DENSO-S4-Meeting-Reporting`** → cột phải bấm **`Tools` (+)**.
2. Tìm connector **`Office 365 Outlook`** → chọn action **`Draft an email message`** *(xem phương án dự phòng trong `03_translation_email/tools/outlook-draft-email.md` nếu tenant không hiển thị action này)*.
3. **Authentication:** Chọn **`End user credentials`**.
4. Đặt tên hiển thị (Name): `Create Weekly Report Draft`
5. Dán mô tả (Description):
   ```text
   Lưu bản nháp Báo cáo tuần/tháng vào thư mục Drafts trong Outlook của người dùng. CHỈ gọi tool này sau khi đã hiển thị bản báo cáo hoàn chỉnh và người dùng xác nhận đồng ý lưu nháp.
   ```

---

## 2. Cấu hình từng ô Input (Inputs Mapping)

| Tên tham số (Input) | Cách điền (`Fill using`) | Giá trị / Mô tả cho AI |
| :--- | :--- | :--- |
| **`To`** | `Dynamically fill with AI` | Email quản lý trực tiếp (để trống nếu người dùng chưa cung cấp). |
| **`CC`** | `Dynamically fill with AI` | Email đồng nghiệp/nhóm cần CC (mặc định để trống). |
| **`Subject`** | `Dynamically fill with AI` | Ví dụ: `[Weekly Report - Week XX] Báo cáo tuần - [Tên / Nhóm]` |
| **`Body`** | `Dynamically fill with AI` | Nội dung báo cáo tuần định dạng HTML sạch đẹp (`<h3>`, `<ul>`, `<table>` có border nhẹ để bảng tiến độ không bị vỡ khi mở trên Outlook). |
