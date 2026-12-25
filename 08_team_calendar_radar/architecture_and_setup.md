# Kiến trúc Hệ thống: DENSO Team Calendar Radar (1 Bot Chạy Ngầm Phục Vụ Cả Nhóm — Phân Cấp Quyền & Bảo Mật)

> **Mục tiêu:** Xây dựng **1 Power Automate Flow chạy ngầm duy nhất** tại `AP-VN_KnowHow01` (dùng 1 tài khoản đã được chia sẻ lịch cả nhóm & phòng họp như `Team: Nguyen Thi Phuong...`, `Le Si Hong Tan`, `AP_DMVN_Meeting Room 3/4/5`).
> **Điểm đột phá:** Nhân viên trong nhóm **KHÔNG cần quyền vào `AP-VN_KnowHow01`**, **KHÔNG cần cài đặt gì**, vẫn nhận được ping nhắc họp **trước 5 phút** và bản tin đầu ngày theo **đúng luật phân cấp bảo mật**!

---

## 1. Bộ 5 Luật Nghiệp Vụ & Bảo Mật Cốt Lõi (Bắt buộc tuân thủ 100%)

| # | Quy tắc | Cách hệ thống thực thi |
| :--- | :--- | :--- |
| **1** | **Ping trước 5 phút** | Trigger `Recurrence` chạy mỗi **5 phút** (giờ hành chính `07:30–17:30`, T2–T6), quét các cuộc họp bắt đầu trong khung `[Hiện tại → +5 phút]`. |
| **2** | **Lọc sạch 100% lịch bị hủy** | Bỏ qua mọi event có `status = "free"`, `isCancelled = true`, hoặc tiêu đề bắt đầu bằng `Đã hủy:`, `Canceled:`, `Cancelled:`, `キャンセル`. |
| **3** | **Tự động tắt ping khi nghỉ phép (`OOF/AL`)** | Nếu **Manager, Supervisor (hoặc bất kỳ thành viên nào)** đang có lịch nghỉ phép (`status = "oof"` hoặc tiêu đề chứa `AL`, `Nghỉ phép`, `Leave`, `休暇`) → **tự động TẮT toàn bộ ping nhắc họp 5 phút** cho người đó để không làm phiền! |
| **4** | **Phân cấp ẩn lịch nghỉ của Manager** | **Manager nghỉ phép** → **ẨN HOÀN TOÀN**, không thông báo xuống cấp dưới (Supervisor/Staff) hay kênh chung. **Supervisor nghỉ phép** → hiển thị bình thường, không ảnh hưởng. **Staff nghỉ phép** → chỉ báo cho Manager & Supervisor nắm quân số. |
| **5** | **TUYỆT ĐỐI KHÔNG thông báo ngược / rò rỉ lịch cá nhân** | • Lịch riêng của **Staff** → **CHỈ ping đúng Staff đó** (KHÔNG báo lên Supervisor/Manager).<br>• Lịch cá nhân của **Supervisor** → **CHỈ ping đúng Supervisor** (KHÔNG báo lên Manager hay xuống Staff).<br>• Lịch cá nhân của **Manager** → **CHỈ ping đúng Manager** (KHÔNG báo xuống cấp dưới). |

---

## 2. Sơ đồ Kiến trúc Tổng thể

```mermaid
flowchart TD
    T["⏰ Trigger: Recurrence\n(Mỗi 5 phút, T2–T6, 07:30–17:30)"] --> R["📋 Variable: TeamRoster\n(Manager > Supervisor > Staff)"]
    R --> G["📅 Office 365 Outlook: Send an HTTP request\nPOST /v1.0/me/calendar/getSchedule\n(1 cú gọi đọc lịch cả nhóm + phòng họp)"]

    G --> Loop["🔁 Apply to each (Từng thành viên trong schedules)"]
    Loop --> Filter1{"1. Đang nghỉ phép?\n(status=oof / AL / Nghỉ phép)"}
    Filter1 -- "Có (Đang nghỉ)" --> Mute["🔕 TẮT PING cho người này\n(Không làm phiền ngày nghỉ)"]
    Filter1 -- "Không (Đang đi làm)" --> Filter2{"2. Có lịch họp trong 5p tới\n& KHÔNG bị hủy?"}
    Filter2 -- "Không" --> Skip["⏭️ Bỏ qua"]
    Filter2 -- "Có" --> DM["💬 Teams: Post message (Flow bot)\nCHỈ gửi riêng tới đúng email của người đó\n(Cấm gửi chéo / cấm báo ngược!)"]
```

---

## 3. Hướng dẫn bấm nút dựng Flow (`make.powerautomate.com` — `AP-VN_KnowHow01`)

### Luồng A — Flow Ping Nhắc Họp Cá Nhân Trước 5 Phút (`DENSO - Team 5-Min Meeting Ping`)

1. Tạo **`Scheduled cloud flow`**:
   - **Repeat every:** `5` `Minute`
   - *(Tiết kiệm quota)* Thêm **`Condition`** đầu tiên kiểm tra giờ hành chính Việt Nam (`dayOfWeek` từ 1 đến 5, `hour` từ 7 đến 17) → ngoài giờ thì dừng ngay.
2. **Bước 1 — Khai báo danh sách nhóm (`Initialize variable` — kiểu `Array`, tên `TeamEmails`):**
   - Điền mảng email các thành viên đã share lịch (cập nhật theo file `templates/team_roster_template.json`):
     ```json
     [
       "le.si.hong.tan.a7r@ap.denso.com",
       "nguyen.thi.phuong.thao.a9j@ap.denso.com",
       "do.thi.tuyet.a6k@ap.denso.com",
       "nguyen.thi.quy.a0u@ap.denso.com"
     ]
     ```
3. **Bước 2 — Gọi Graph đọc lịch cả nhóm trong 1 lần (`Office 365 Outlook → Send an HTTP request`):**
   - **`Method`:** `POST`
   - **`URI`:** `https://graph.microsoft.com/v1.0/me/calendar/getSchedule`
   - **`Content-Type`:** `application/json`
   - **`Body`:** *(Quét cả ngày hôm nay để vừa biết ai đang nghỉ `AL/OOF` cả ngày, vừa lọc cuộc họp trong 5 phút tới)*
     ```json
     {
       "schedules": @{variables('TeamEmails')},
       "startTime": {
         "dateTime": "@{formatDateTime(convertFromUtc(utcNow(), 'SE Asia Standard Time'), 'yyyy-MM-ddT00:00:00')}",
         "timeZone": "SE Asia Standard Time"
       },
       "endTime": {
         "dateTime": "@{formatDateTime(convertFromUtc(utcNow(), 'SE Asia Standard Time'), 'yyyy-MM-ddT23:59:59')}",
         "timeZone": "SE Asia Standard Time"
       },
       "availabilityViewInterval": 15
     }
     ```
4. **Bước 3 — Lặp từng thành viên (`Apply to each` trên `outputs('Send_an_HTTP_request')?['body']?['value']`):**
   - Bên trong vòng lặp, truyền `item()` (chỉ chứa đúng lịch của **1 người duy nhất** — đảm bảo 100% **không bao giờ rò rỉ hay báo ngược sang người khác!**) vào **`AI Builder → Run a prompt`** (`DENSO 5-Min Strict Filter Prompt` trong `prompts/five_min_ping_filter_prompt.md`).
   - Prompt trả về đúng chữ **`NONE`** nếu:
     - Người này đang nghỉ phép (`oof`, `AL`, `Nghỉ phép`, `Leave`, `休暇`), HOẶC
     - Không có cuộc họp nào bắt đầu trong **5 phút tới**, HOẶC
     - Cuộc họp đã bị hủy (`status = free`, `Đã hủy:`, `Canceled:`, `キャンセル`).
   - Ngược lại, prompt trả về tin nhắn nhắc họp 3 dòng gọn đẹp!
5. **Bước 4 — Kiểm tra `Condition` (`Text` từ `Run a prompt` `does not contain` `NONE`):**
   - Nhánh **`True`:** Gọi **`Microsoft Teams → Post message in a chat or channel`**:
     - `Post as`: `Flow bot` | `Post in`: `Chat with Flow bot`
     - **`Recipient`:** `items('Apply_to_each')?['scheduleId']` *(CHỈ gửi đúng chủ nhân của lịch đó — tuyệt đối không báo ngược lên cấp trên hay xuống cấp dưới!)*
     - **`Message`:** `Text` từ `Run a prompt`.

---

### Luồng B (Tùy chọn) — Bản Tin Sáng 08:00 Theo Phân Cấp (`DENSO - 08:00 Role-Based Morning Digest`)
1. Tạo **`Scheduled cloud flow`** chạy đúng **1 lần/ngày lúc 08:00** (T2–T6, giờ Việt Nam).
2. Gọi `POST /v1.0/me/calendar/getSchedule` cho cả nhóm + các phòng họp (`AP_DMVN_Meeting Room 3/4/5`).
3. Gọi **`AI Builder → Run a prompt`** dùng file `prompts/morning_digest_hierarchy_prompt.md` (truyền kèm `TeamRoster` có rõ vai trò `Manager / Supervisor / Staff`):
   - **Bản tin cho Kênh chung / Staff:** Chỉ tổng hợp lịch phòng họp trống/bận + tình hình chung — **TUYỆT ĐỐI ẨN** lịch nghỉ phép của **Manager** và **TUYỆT ĐỐI KHÔNG** liệt kê lịch họp cá nhân riêng của từng người.
   - **Bản tin riêng gửi Manager & Supervisor:** Chỉ tổng hợp quân số **Staff nghỉ phép hôm nay** (để nắm nhân sự), không báo lịch cá nhân riêng tư của Supervisor lên Manager hay lịch riêng của Staff lên Supervisor.
