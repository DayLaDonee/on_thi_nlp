# Tool S4-1: Tự Động Tạo Task từ Action Items lên MS Planner (`planner-create-task`)

> **Mục tiêu:** Sau khi S4 bóc tách xong bảng Action Items (`PIC - Việc gì - Deadline`) từ biên bản họp và người dùng bấm xác nhận, S4 tự gọi Planner tạo từng thẻ công việc đúng hạn, đúng người phụ trách.

---

## 1. Chuẩn bị trước trên Microsoft Planner
- Tạo sẵn (hoặc chọn) 1 **Basic Plan** của nhóm/phòng ban trên MS Planner (ví dụ: `DENSO Office Tasks`).
- Tạo sẵn 1 Bucket (cột) mặc định tên là **`From Meetings`** (để dễ phân biệt task sinh ra từ cuộc họp).
- *Lưu ý kỹ thuật từ Microsoft:* Connector Planner hiện hỗ trợ **Basic Plan** (chưa hỗ trợ Premium Plan).

---

## 2. Cách bấm nút gắn Tool trên Copilot Studio

1. Mở agent **`DENSO-S4-Meeting-Reporting`** → cột phải bấm **`Tools` (+)**.
2. Tìm connector **`Planner`** → chọn action **`Create a task`**.
3. **Authentication:** Chọn **`End user credentials`** (chạy dưới quyền người đang họp để đảm bảo đúng phân quyền nhóm).
4. Đặt tên hiển thị (Name): `Create Planner Action Item`
5. Dán mô tả (Description):
   ```text
   Tạo 1 thẻ công việc (task) trên Microsoft Planner từ danh sách Action Items của cuộc họp. CHỈ gọi tool này sau khi đã hiển thị bảng Action Items và người dùng xác nhận đồng ý đẩy lên Planner.
   ```

---

## 3. Cấu hình từng ô Input (Inputs Mapping)

> **Mẹo chống lỗi cực quan trọng:** Phải **cố định (`Custom value`)** 3 ô `Group Id`, `Plan Id`, `Bucket Id` bằng dropdown ngay trong màn hình cấu hình Tool — **KHÔNG** để AI tự đoán vì AI không biết mã GUID của Plan.

| Tên tham số (Input) | Cách điền (`Fill using`) | Giá trị / Mô tả cho AI |
| :--- | :--- | :--- |
| **`Group Id`** | `Custom value` (Cố định) | Chọn đúng Microsoft 365 Group của phòng ban từ dropdown |
| **`Plan Id`** | `Custom value` (Cố định) | Chọn đúng Plan (vd: `DENSO Office Tasks`) từ dropdown |
| **`Bucket Id`** | `Custom value` (Cố định) | Chọn đúng Bucket `From Meetings` từ dropdown |
| **`Title`** | `Dynamically fill with AI` | Tên công việc ngắn gọn, rõ hành động (tối đa 255 ký tự, ví dụ: `[Họp tuần 51] Cập nhật bảng KPI NG Rate`). |
| **`Due Date Time`** | `Dynamically fill with AI` | Hạn hoàn thành chuẩn ISO 8601 (`YYYY-MM-DDT17:00:00Z`). Nếu chưa có deadline thì để trống, không tự bịa. |
| **`Assigned User Ids`** | `Dynamically fill with AI` | Địa chỉ email công ty của người phụ trách (nếu nhiều người cách nhau bằng dấu `;`). Nếu người dùng chỉ ghi tên ngắn mà chưa có email, để trống hoặc hỏi trước khi tạo. |

---

## 4. Kiểm thử nhanh (Tab Preview)
Gõ thử:
> *"Từ ghi chú này hãy lọc Action Items rồi đẩy lên Planner giúp mình: Anh Nam (`nam.nv@denso.com`) chốt file giá trước 26/12/2026; Chị Hoa (`hoa.lt@denso.com`) gửi mẫu A3 trước 27/12/2026."*

**Kết quả đúng:**
1. S4 hiện bảng 2 đầu việc + hỏi: *"Bạn xác nhận đẩy 2 đầu việc này lên MS Planner không?"*
2. Bạn gõ `"OK"` → S4 gọi tool 2 lần tạo 2 thẻ task đúng người, đúng hạn trong cột `From Meetings`.
