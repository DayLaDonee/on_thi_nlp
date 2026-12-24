# Triển khai Cách 1: Nhân Bản Bot Tóm Tắt Mail 24/7 Cho Đồng Nghiệp (30 Giây / Người)

> **⚠️ Lưu ý chính sách DLP thực tế tại DENSO:**
> - Flow này chạy **xanh lá 100%** tại môi trường **`AP-VN_KnowHow01`**, nhưng bị chặn DLP (`Default Environment Baseline Policy`: cấm ghép `Office 365 Users` với `Dataverse / Run a prompt`) nếu chạy ở **`DENSO (default)`**.
> - **Phạm vi áp dụng:** Chỉ dùng cho nhân sự đã được IT cấp quyền vào **`AP-VN_KnowHow01`**. Với **toàn bộ nhân viên DENSO khác** (không cần quyền `KnowHow01`), hãy dùng **Phương án 2** — gắn Workflow `Read All Folders Emails` (`End user account`) vào **`DENSO-S3-Translation-Email`** và dùng trực tiếp trên Teams bằng 1 click (xem `03_translation_email/tools/outlook-read-all-folders.md`).

> **Tại sao dùng Power Automate `Send a copy` thay vì Export/Import Agent trên Copilot Studio?**
> 1. Trên cùng 1 môi trường (Environment) DENSO, import lại Solution của Copilot Studio sẽ **ghi đè bản gốc** thay vì tạo bản thứ 2.
> 2. Với **`Send a copy` trên Power Automate**, bạn chỉ dựng **1 Flow mẫu duy nhất**, sau đó bấm 1 nút gửi cho bất kỳ đồng nghiệp nào (chị Tuyết, team QA, sếp...).
> 3. **Bảo mật 100%:** Đồng nghiệp nhận link → tự đăng nhập Outlook & Teams của **chính họ** → Flow chạy ngầm hoàn toàn trên tài khoản của họ, bạn **không bao giờ** nhìn thấy email của họ.
> 4. **Quét mọi thư mục (miễn nhiễm Outlook Rule `DMVN`...):** Dùng `Office 365 Outlook → Send an HTTP request` (`GET /v1.0/me/messages`) nên đồng nghiệp tạo bao nhiêu thư mục riêng cũng quét được hết.

---

## Kiến trúc luồng hoạt động

```mermaid
flowchart LR
    T["1. Recurrence\n(Mỗi 30 phút)"] --> P["2. Office 365 Users\nGet my profile (V2)\n(Tự lấy email chính chủ)"]
    P --> G["3. Office 365 Outlook\nSend an HTTP request (GET)\n(Quét toàn bộ thư mục 30p qua)"]
    G --> C{"4. Condition\nCó email mới > 0?"}
    C -- "Không (0 mail)" --> Stop["Dừng im lặng\n(Không spam Teams)"]
    C -- "Có (>= 1 mail)" --> AI["5. Gọi AI tóm tắt\n(Execute Agent and wait -> S3\nhoặc AI Prompt)"]
    AI --> Teams["6. Microsoft Teams\nPost message in a chat\n(Gửi thẳng tới Mail của Bước 2)"]
```

---

## PHẦN A — Bạn (Maker) dựng Flow mẫu 1 lần duy nhất (`make.powerautomate.com`)

Truy cập **https://make.powerautomate.com** → menu trái bấm **`+ Create`** → chọn **`Scheduled cloud flow`**:
- **Flow name:** `DENSO - Auto Mail Summary 24/7 (Template)`
- **Repeat every:** `30` `Minute` (lúc test để tạm `5` `Minute`, xong đổi lại `30`) → bấm **Create**.

Sau đó thêm lần lượt **5 bước** bên dưới Trigger `Recurrence`:

### Bước 1: Tự lấy email của chủ tài khoản (để KHÔNG phải sửa tay Recipient cho từng đồng nghiệp!)
- Bấm **`+`** → tìm **`Office 365 Users`** → chọn **`Get my profile (V2)`**.
- Không cần điền tham số nào. *(Flow tự biết ai đang chạy Flow để gửi Teams đúng cho người đó!)*

### Bước 2: Đọc toàn bộ email chưa đọc trong 30 phút qua trên MỌI thư mục
- Bấm **`+`** → tìm **`Office 365 Outlook`** (icon phong bì xanh dương) → chọn **`Send an HTTP request`**.
- Cấu hình đúng 3 ô:
  - **`Method`:** `GET`
  - **`URI`:** Dán biểu thức sau *(bấm tab `fx` / Expression hoặc dán phần tĩnh + chèn Expression `addMinutes(utcNow(), -30)` ngay sau `ge `)*:
    ```text
    https://graph.microsoft.com/v1.0/me/messages?$filter=isRead eq false and isDraft eq false and receivedDateTime ge @{addMinutes(utcNow(), -30)}&$orderby=receivedDateTime desc&$top=15&$select=subject,from,receivedDateTime,bodyPreview,importance
    ```
    *(Mẹo: Nếu lúc test chạy 5 phút/lần thì đổi `-30` thành `-5`.)*
  - **`Body`:** **Để trống hoàn toàn**.

### Bước 3: Kiểm tra xem có email mới không (tránh spam Teams khi không có mail)
- Bấm **`+`** → tìm **`Condition`** (Control):
  - **Ô bên trái** *(chọn tab `fx` Expression)*:
    ```text
    length(outputs('Send_an_HTTP_request')?['body']?['value'])
    ```
    *(Lưu ý: Nếu bạn đổi tên bước 2 khác `Send an HTTP request`, thay đúng tên có dấu `_` vào trong dấu nháy đơn.)*
  - **Điều kiện giữa:** `is greater than` (`>`)
  - **Ô bên phải:** `0`

> Nhánh **`False` (Nếu = 0 email mới):** Để trống hoàn toàn → Flow tự kết thúc trong im lặng, không tốn quota AI và không spam Teams!

### Bước 4 (Trong nhánh `True`): Gọi AI tóm tắt danh sách email sang Tiếng Việt

> **Khuyên dùng số 1 — `AI Builder → Run a prompt`** *(ổn định nhất và không bị lỗi `No items` hay kẹt quyền chia sẻ Agent khi gửi `Send a copy` cho đồng nghiệp)*:
1. Trong nhánh **`True`**, bấm **`+`** → tìm **`Run a prompt`** *(connector `AI Builder`)*.
2. Ở ô **`Prompt`**, chọn **`New custom prompt`**:
   - Đặt tên: **`DENSO Mail Summary 24/7`**.
   - Bấm **`Add content`** (hoặc gõ `/`) thêm 1 biến đầu vào kiểu `Text` tên **`EmailsJson`**.
   - Copy toàn bộ nội dung file **`06_personal_mail_watcher/prompts/denso_mail_summary_prompt.md`** dán vào khung Prompt (thay dòng `[Chèn biến EmailsJson tại đây]` bằng thẻ biến **`EmailsJson`** vừa tạo) → bấm **Save**.
3. Quay lại màn hình Flow, ở ô **`EmailsJson`** bên dưới `Run a prompt`, bấm tab `fx` (Expression) điền:
   ```text
   string(outputs('Send_an_HTTP_request')?['body']?['value'])
   ```

*(Ghi chú: Không nên dùng `Microsoft Copilot Studio → Execute Agent and wait` vì dropdown của action này không liệt kê các Agent tạo trên Microsoft Copilot harness mới.)*

### Bước 5 (Ngay dưới Bước 4 trong nhánh `True`): Nhắn thẳng vào Teams cá nhân của chủ Flow
- Bấm **`+`** → tìm **`Microsoft Teams`** → chọn **`Post message in a chat or channel`**.
- Cấu hình 4 ô:
  - **`Post as`:** `Flow bot`
  - **`Post in`:** `Chat with Flow bot`
  - **`Recipient`:** Chọn Dynamic Content **`Mail`** từ **`Get my profile (V2)`** *(Bước 1)* → **Tự động đúng email của từng đồng nghiệp, KHÔNG hardcode tên ai!**
  - **`Message`:** Chọn Dynamic Content kết quả trả về (`Response` / `Text`) từ **Bước 4**.

### Bước 6: Save & Test trên chính tài khoản của bạn
- Bấm **Save** → bấm **Test → Manually** để chạy thử ngay.
- Nếu chạy ra xanh lá và Teams bạn nổ tin nhắn tóm tắt ngon lành → chuyển sang **Phần B** để phát cho đồng nghiệp!

---

## PHẦN B — Gửi bản sao cho đồng nghiệp (10 giây)

1. Quay ra trang chi tiết của Flow `DENSO - Auto Mail Summary 24/7 (Template)` trên `make.powerautomate.com`.
2. Trên thanh công cụ phía trên, bấm nút **`Send a copy`** *(Gửi bản sao)*.
3. Điền tiêu đề/mô tả ngắn, ở ô **`Send to`** nhập email đồng nghiệp (ví dụ: `do.thi.tuyet.a6k@ap.denso.com`, có thể nhập nhiều người cùng lúc).
4. Bấm **`Send`**!

---

## PHẦN C — Hướng dẫn 30 giây gửi kèm cho đồng nghiệp (Copy gửi qua Teams)

Bạn chỉ cần copy đoạn hướng dẫn siêu ngắn dưới đây gửi cho đồng nghiệp qua Teams:

```text
Mình vừa gửi cho bạn 1 mẫu tự động tóm tắt email 24/7 qua Power Automate (chạy hoàn toàn trên tài khoản riêng của bạn, mình không thấy được email của bạn).
Bạn cài trong 30 giây theo 4 bước sau:
1. Mở email có tiêu đề "Shared a cloud flow template" từ Power Automate → bấm nút "Create my flow".
2. Ở bước xác nhận kết nối (Outlook, Teams, Office 365 Users), bấm dấu "+" / "Sign in" bằng tài khoản DENSO của chính bạn (thấy dấu tích xanh lá là OK).
3. Bấm "Save" (Lưu).
4. Ra màn hình chi tiết Flow, bấm nút "Turn on" (Bật) ở thanh trên cùng.

Xong! Từ giờ cứ 30 phút nếu có email mới chưa đọc (ở bất kỳ thư mục nào kể cả thư mục có Rule riêng), Teams (Flow bot) sẽ tự tóm tắt tiếng Việt gửi riêng cho bạn nhé!
```
