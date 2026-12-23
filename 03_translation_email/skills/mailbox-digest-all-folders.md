# Skill: mailbox-digest-all-folders

## 1. Khi nào dùng (Trigger / Scope)
Khi nhân viên yêu cầu kiểm tra, lọc hoặc tóm tắt nhanh các email mới / chưa đọc trong hộp thư Outlook cá nhân của họ (ví dụ: *"Hôm nay có mail nào quan trọng chưa đọc không?"*, *"Tóm tắt 5 mail mới nhất từ đồng nghiệp Nhật"*).

## 2. Thông tin cần hỏi (Inputs)
- Phạm vi muốn xem (mặc định nếu người dùng không nói rõ: **10 email chưa đọc mới nhất trên toàn bộ hộp thư**, không phân biệt thư mục).
- Bộ lọc thêm nếu người dùng có nhắc (theo người gửi, tên miền `@jp.denso.com`, hoặc mốc ngày hôm nay).

## 3. Các bước xử lý (Steps)
1. Gọi tool `Read All Folders Emails` (`GET` trên `/me/messages`) để lấy danh sách email trên **toàn bộ hộp thư** của người đang chat — bỏ qua giới hạn thư mục để không bị sót email đã chạy qua Outlook Rule.
2. Loại bỏ các thư nháp (`isDraft eq false`) và ưu tiên các thư chưa đọc (`isRead eq false`) nếu người dùng yêu cầu kiểm tra thư mới.
3. Đối chiếu bảng thuật ngữ DENSO trong `Knowledge` (`denso_glossary_template.csv`) để dịch chuẩn nội dung tiếng Nhật / tiếng Anh sang Tiếng Việt.
4. Phân loại từng email theo 3 mức độ:
   - **🔴 KHẨN:** Sự cố chất lượng (`異常`, `NG`), gấp (`ASAP`, `至急`), trễ tiến độ hoặc cần phản hồi trong ngày.
   - **🟡 CẦN XỬ LÝ:** Giao việc, xin duyệt, mời họp, yêu cầu gửi báo cáo có hạn chót.
   - **🟢 FYI:** Thông báo chung, chỉ CC, thư tự động.
5. Cuối bản tóm tắt, hỏi ngắn: *"Bạn muốn mình soạn sẵn bản nháp trả lời (lưu vào Outlook Drafts) cho email số mấy không?"*

## 4. Mẫu kết quả (Output)
```markdown
### Tóm tắt hộp thư (Toàn bộ thư mục) — [Số lượng] email mới/chưa đọc

| STT | Mức độ | Người gửi | Tiêu đề (Gốc / Dịch) | Tóm tắt & Việc cần làm |
| :--- | :--- | :--- | :--- | :--- |
| 1 | 🔴 KHẨN | ... | ... | ... (Deadline: ...) |
| 2 | 🟡 CẦN XỬ LÝ | ... | ... | ... |
| 3 | 🟢 FYI | ... | ... | Chỉ để biết |

> Bạn muốn mình soạn sẵn email nháp trả lời (lưu vào Outlook Drafts) cho mục số mấy không?
```
