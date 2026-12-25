# Kiến trúc Hệ thống: DENSO Pre-Meeting Intelligence Engine (Auto-Ping Teams trước 5 phút)

> **Mục tiêu:** Xây dựng một **hệ thống tự động hóa đa nguồn (Multi-Source Context Fusion)** trên Power Automate (`AP-VN_KnowHow01`). Trước mỗi cuộc họp **5 phút**, hệ thống tự thức dậy, **lọc bỏ lịch bị hủy (`Đã hủy:` / `Canceled:` / `isCancelled`)**, chạy **3 nhánh song song** để gom toàn bộ ngữ cảnh (Lịch họp + 5 Email liên quan trên mọi thư mục + Task đang mở trên Planner), đưa qua **AI Briefing Engine** phân tích, rồi bắn thẳng **Thẻ Briefing chuyên nghiệp** vào Microsoft Teams của người dùng!

---

## 1. Sơ đồ Kiến trúc Đa Nhánh (Parallel Context Fusion)

```mermaid
flowchart TD
    T["⏰ Trigger: Office 365 Outlook\nWhen an upcoming event is starting soon (V3)\n(Trước giờ họp 5 phút)"] --> Guard{"🛡️ Condition: Lọc lịch hợp lệ\nisCancelled = false &\nKhông bắt đầu bằng 'Đã hủy:' / 'Canceled:'"}
    Guard -- "Đã hủy / Free" --> Stop["⏭️ Dừng im lặng"]
    Guard -- "Hợp lệ" --> B1
    Guard -- "Hợp lệ" --> B2
    Guard -- "Hợp lệ" --> B3

    subgraph Parallel["3 Nhánh Thu Thập Ngữ Cảnh Song Song (Parallel Branches)"]
        B1["👤 Nhánh 1: Identity\nOffice 365 Users\nGet my profile (V2)"]
        B2["📧 Nhánh 2: Email Context (Mọi thư mục)\nOffice 365 Outlook: Send an HTTP request\nGET /me/messages?$search=Subject"]
        B3["✅ Nhánh 3: Open Tasks\nMicrosoft Planner\nList my tasks"]
    end

    B1 --> AI["🧠 AI Synthesis Engine\nAI Builder: Run a prompt\n(DENSO Pre-Meeting Briefing Prompt)"]
    B2 --> AI
    B3 --> AI

    AI --> Teams["💬 Delivery: Microsoft Teams\nPost message / Adaptive Card in a chat\n(Ping trực tiếp trước 5 phút kèm Link họp)"]
```

---

## 2. Hướng dẫn bấm nút dựng Flow 3 nhánh song song (`make.powerautomate.com`)

Truy cập **https://make.powerautomate.com** (chọn đúng môi trường **`AP-VN_KnowHow01`**) → **`+ Create`** → **`Automated cloud flow`**:
- **Flow name:** `DENSO - Pre-Meeting Intelligence Engine (Template)`
- **Trigger:** Tìm và chọn **`When an upcoming event is starting soon (V3)`** (`Office 365 Outlook`).
  - `Calendar id`: **`Calendar`**
  - `Look-Ahead Time (Minutes)`: **`5`** *(báo trước 5 phút)*.

### Bước Chặn Lịch Bị Hủy (Ngay dưới Trigger — trước khi rẽ 3 nhánh)
- Thêm **`Condition`** (chọn `And`) với 3 dòng điều kiện (dùng tab **`fx`** cho ô bên trái):
  1. `equals(triggerOutputs()?['body/isCancelled'], false)` `is equal to` `true`
  2. `startsWith(toLower(coalesce(triggerOutputs()?['body/subject'], '')), 'đã hủy')` `is equal to` `false`
  3. `startsWith(toLower(coalesce(triggerOutputs()?['body/subject'], '')), 'canceled')` `is equal to` `false`
- *(Chỉ dựng 3 nhánh song song bên trong nhánh **`True`**; nhánh **`False`** để trống để tự bỏ qua mọi lịch đã hủy!)*

---

### Tạo 3 nhánh song song ngay bên dưới Trigger
*(Mẹo tạo nhánh song song trong Power Automate: Tạo xong **Nhánh 1**, bấm vào dấu **`+`** ngay dưới Trigger → chọn **`Add a parallel branch`** để rẽ ra **Nhánh 2**, làm tương tự để rẽ ra **Nhánh 3** — sơ đồ sẽ xòe ra 3 cột song song cực kỳ đẹp mắt!)*

#### Nhánh 1 (Trái) — Lấy thông tin chính chủ
- Thêm action **`Office 365 Users` → `Get my profile (V2)`**.
- Không cần điền tham số.

#### Nhánh 2 (Giữa) — Quét 5 email gần nhất liên quan đến cuộc họp trên MỌI thư mục
- Thêm action **`Office 365 Outlook` → `Send an HTTP request`**:
  - **`Method`:** `GET`
  - **`URI`:** *(Dùng `$search` của Microsoft Graph để tìm xuyên mọi thư mục kể cả `DMVN`)*
    ```text
    https://graph.microsoft.com/v1.0/me/messages?$search="@{encodeUriComponent(triggerOutputs()?['body/subject'])}"&$top=5&$select=subject,from,receivedDateTime,bodyPreview
    ```
  - **`Body`:** **Để trống hoàn toàn**.
  - *(Mẹo chống lỗi: Vào tab **`Settings`** của node này → mục `Configure run after` ở node AI phía dưới nhớ tích cả `Succeeded` và `Has failed` để nếu không tìm thấy email nào thì Flow vẫn chạy tiếp bình thường!)*

#### Nhánh 3 (Phải) — Lấy danh sách đầu việc đang mở trên Planner
- Thêm action **`Planner` → `List my tasks`**.
- Không cần điền tham số.

---

### Bước Hợp nhất (Join 3 nhánh) — AI Synthesis Engine
- Bấm dấu **`+`** bên dưới 3 nhánh song song để gom về 1 điểm → tìm **`AI Builder` → `Run a prompt`**.
- Chọn **`New custom prompt`**, đặt tên **`DENSO Pre-Meeting Briefing`**.
- Tạo **4 biến đầu vào (`Text`)**:
  1. `MeetingInfo`
  2. `RelatedEmails`
  3. `MyOpenTasks`
  4. `UserName`
- Copy toàn bộ nội dung file **`07_pre_meeting_intelligence/prompts/pre_meeting_briefing_prompt.md`** dán vào khung Prompt (chèn đúng 4 thẻ biến) → `Test` → `Save`.
- Quay lại Flow, điền 4 ô input của `Run a prompt` bằng tab **`fx` (Expression)**:
  - `UserName`: `outputs('Get_my_profile_(V2)')?['body/displayName']`
  - `MeetingInfo`: `concat('Subject: ', triggerOutputs()?['body/subject'], ' | Start: ', triggerOutputs()?['body/start'], ' | Organizer: ', triggerOutputs()?['body/organizer'], ' | Attendees: ', triggerOutputs()?['body/requiredAttendees'], ' | Body: ', triggerOutputs()?['body/body'])`
  - `RelatedEmails`: `string(coalesce(outputs('Send_an_HTTP_request')?['body']?['value'], json('[]')))`
  - `MyOpenTasks`: `string(coalesce(outputs('List_my_tasks')?['body/value'], json('[]')))`

---

### Bước Cuối — Ping thẳng Microsoft Teams trước 15 phút
- Bấm **`+`** ngay dưới `Run a prompt` → chọn **`Microsoft Teams` → `Post message in a chat or channel`**:
  - **`Post as`:** `Flow bot`
  - **`Post in`:** `Chat with Flow bot`
  - **`Recipient`:** Chọn Dynamic Content **`Mail`** từ **`Get my profile (V2)`**
  - **`Message`:** Chọn Dynamic Content **`Text`** từ **`Run a prompt`**
- *(Tùy chọn nâng cao: Nếu muốn hiển thị dạng thẻ đồ họa có nút bấm `Tham gia họp ngay`, dùng action **`Post card in a chat or channel`** và dán JSON mẫu trong `templates/meeting_briefing_adaptive_card.json`.)*

---

## 3. Nhân rộng cho đồng nghiệp (Send a copy)
1. Bấm **`Save`** → **`Test`** bằng cách tạo 1 cuộc họp nháp trên Outlook bắt đầu sau 16 phút.
2. Vào **`AI hub → Prompts`** → **`Share`** prompt `DENSO Pre-Meeting Briefing` quyền **`User`** cho đồng nghiệp.
3. Ra trang chi tiết Flow → bấm **`Send a copy`** gửi cho đồng nghiệp (đã có quyền `AP-VN_KnowHow01`).
