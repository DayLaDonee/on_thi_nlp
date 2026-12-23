# Triển khai Cách 1: Nhân Bản Bot Tóm Tắt Mail 24/7 Cho Đồng Nghiệp (30 Giây / Người)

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

Chọn **1 trong 2 phương án** tùy cái nào hiển thị sẵn trong Power Automate của DENSO:

#### Phương án 4A (Khuyên dùng — dùng chung bộ não S3 + Glossary DENSO):
- Trong nhánh **`True`**, bấm **`+`** → tìm **`Microsoft Copilot Studio`** → chọn **`Execute Agent and wait`** *(hoặc `Execute Copilot`)*.
- **Agent:** Chọn **`DENSO-S3-Translation-Email`** *(đã Publish sẵn trên Copilot Studio)*.
- **Message / Body:** Dán đoạn sau (chèn Dynamic Content `Body` từ Bước 2 vào cuối):
  ```text
  Đây là danh sách JSON các email mới chưa đọc trên toàn bộ hộp thư trong 30 phút qua. Hãy phân loại mức độ (🔴 KHẨN / 🟡 CẦN XỬ LÝ / 🟢 FYI), tóm tắt siêu ngắn gọn bằng Tiếng Việt (bám Glossary DENSO), nêu rõ Người gửi, Tiêu đề, 1-2 ý chính và Việc cần làm/Deadline. KHÔNG gọi tool tạo draft hay gửi Teams, chỉ trả về nội dung văn bản tóm tắt để tôi hiển thị:

  @{outputs('Send_an_HTTP_request')?['body']?['value']}
  ```

#### Phương án 4B (Dự phòng nếu tenant chưa có `Execute Agent and wait` — 100% chạy độc lập trong Power Automate):
- Trong nhánh **`True`**, bấm **`+`** → tìm **`AI Builder`** (hoặc **`Prompts`**) → chọn **`Create text with GPT using a prompt`** (hoặc **`Run a prompt`**).
- Tạo 1 prompt tên `DENSO Mail Summary` với 1 input `EmailsJson` và nội dung hướng dẫn tóm tắt 3 mức độ `🔴 / 🟡 / 🟢` bằng tiếng Việt → truyền `outputs('Send_an_HTTP_request')?['body']?['value']` vào input `EmailsJson`.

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
