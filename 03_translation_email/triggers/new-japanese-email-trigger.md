# Trigger S3: Tự Động Dịch & Tạo Nháp Trả Lời Khi Có Mail Tiếng Nhật Mới

> **Mục tiêu (Autonomous Agent):** Khi bạn kéo 1 email tiếng Nhật (hoặc tạo Outlook Rule tự lọc mail sếp/khách hàng Nhật) vào thư mục **`AI-Translate-JP`**, agent **S3 tự chạy ngầm**:
> 1. Tóm tắt nội dung tiếng Nhật → tiếng Việt (bám Glossary DENSO).
> 2. Nhắn bản tóm tắt vào **Microsoft Teams** của bạn.
> 3. Tạo sẵn **1 email nháp trả lời bằng tiếng Nhật (Keigo)** trong mục **Drafts** của Outlook.

---

## 1. Chuẩn bị 1 phút trên Outlook (Rất quan trọng để tiết kiệm Quota)
- Tạo 1 thư mục con trong Outlook tên là **`AI-Translate-JP`**.
- **Tại sao không theo dõi cả `Inbox`?** Vì mỗi email vào sẽ gọi Trigger 1 lần (tốn quota message của Copilot Studio và bị spam bởi mail quảng cáo/thông báo hệ thống). Chỉ theo dõi thư mục riêng giúp bạn kiểm soát 100% chi phí và bảo mật.

---

## 2. Cách bấm nút gắn Trigger trên Copilot Studio

1. Mở agent **`DENSO-S3-Translation-Email`** → cột phải bấm **`Triggers` (+)**.
2. Chọn **`When a new email arrives (V3)`** (connector `Office 365 Outlook`) → bấm **Next**.
3. Đăng nhập kết nối Outlook (lưu ý: Trigger chạy bằng tài khoản của người tạo agent).
4. Cấu hình tham số Trigger:

| Tham số Trigger | Giá trị thiết lập | Ghi chú |
| :--- | :--- | :--- |
| **`Folder`** | `AI-Translate-JP` | Chọn đúng thư mục vừa tạo ở Bước 1 |
| **`Only with Attachments`** | `No` | Nhận cả email có và không có file đính kèm |
| **`Include Attachments`** | `No` | Để `No` ở bản MVP để tránh lỗi quá tải kích thước |
| **`Importance`** | `Any` | |

5. Dán đoạn **Trigger Prompt / Payload Instructions** sau vào phần hướng dẫn của Trigger:
```text
Một email mới vừa đến thư mục AI-Translate-JP.
- Người gửi: {From}
- Tiêu đề: {Subject}
- Nội dung: {Body}

Hãy thực hiện tuần tự 3 bước sau (KHÔNG gửi email ra ngoài):
1. Dùng skill `doc-executive-summary` và `glossary-translate` tóm tắt nội dung email sang tiếng Việt (nêu rõ: Người gửi, Tóm tắt 3 ý chính, Việc cần làm & Deadline nếu có).
2. Gọi tool `Send Translation Summary to Teams` gửi bản tóm tắt tiếng Việt này cho tôi.
3. Nếu email có yêu cầu phản hồi, dùng skill `business-email-draft` soạn 1 bản nháp trả lời lịch sự bằng tiếng Nhật (Keigo) và gọi tool `Create Outlook Draft Email` lưu vào mục Drafts (chừa `[Điền thông tin]` cho phần cần tôi tự điền).
```

---

## 3. Lưu ý triển khai cho nhiều người dùng
- Trong Copilot Studio, **Event Trigger luôn chạy dưới quyền tài khoản của người tạo agent (Maker)**.
- Do đó:
  - Dùng cho **cá nhân bạn** hoặc **hộp thư dùng chung của phòng (Shared Mailbox)**: Bật Trigger này hoạt động cực tốt.
  - Dùng cho **nhiều nhân viên khác nhau**: Để nhân viên gọi S3 chủ động qua chat Teams (dùng `Tools` với `End user credentials` sẽ tự nhận đúng Outlook của từng người).
