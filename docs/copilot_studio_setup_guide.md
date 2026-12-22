# Hướng dẫn cấu hình từng bước trên Microsoft Copilot Studio

Tài liệu này khớp trực tiếp với giao diện **Build** của Microsoft Copilot Studio (có cột bên phải gồm: `Model`, `Triggers`, `Skills`, `Tools`, `Knowledge`, `Connected agents`, `Computer use`, `Memory`).

---

## Thứ tự tạo (Bắt buộc làm đúng thứ tự)

> **Quan trọng:** Phải tạo **5 Sub-agents (S1 → S5)** trước, rồi mới tạo **Orchestrator** để gắn vào mục `Connected agents`.

### Bước 1: Tạo từng Sub-agent (S1 → S5)

Lặp lại quy trình sau cho từng thư mục `01_data_excel/` đến `05_kaizen_a3/`:

1. Bấm **Create / New Agent** → đặt tên theo `config_checklist.md` (ví dụ: `DENSO-S1-Data-Excel`).
2. **Description (bấm icon cây bút bên cạnh tên Agent):** Dán đoạn mô tả ngắn trong `config_checklist.md`. *Đây là thông tin giúp Orchestrator nhận diện khi nào nên gọi Sub-agent này.*
3. **Instructions (khung giữa):**
   - Copy toàn bộ nội dung file `instructions.md` và dán vào khung **Instructions** (hoặc bấm nút **Upload** ở thanh công cụ phía trên khung).
4. **Model (góc trên bên phải):** Giữ `Auto` (hoặc chọn model mới nhất được công ty cấp phép).
5. **Skills (+):**
   - Với mỗi file trong thư mục `skills/*.md`, bấm `+` ở mục **Skills**, đặt tên trùng tên file (ví dụ: `excel-formula-builder`) và dán nội dung vào.
6. **Knowledge (+):**
   - Mở thư mục `knowledge_templates/`, điền dữ liệu thực tế của DENSO (xóa thông tin bảo mật nhạy cảm nếu chưa phân quyền).
   - Bấm `+` ở mục **Knowledge** → **Upload file** hoặc trỏ tới thư mục **SharePoint** nội bộ.
   - **Lưu ý bảo mật / chống bịa:** Xem trong `config_checklist.md` xem có cần bấm dấu `x` để **tắt `Search all websites`** hay không (khuyến nghị tắt với S2, S4, S5).
7. **Memory:** Để `Off` ở Sub-agent (chỉ bật ở Orchestrator để tránh xung đột ngữ cảnh).
8. Bấm **Preview** test riêng từng Sub-agent với 2–3 câu hỏi mẫu → đạt yêu cầu thì **Save / Publish**.

---

### Bước 2: Tạo Orchestrator (Parent Agent)

1. Tạo Agent mới, đặt tên: `DENSO-Office-Orchestrator`.
2. Dán nội dung `00_orchestrator/instructions.md` vào khung **Instructions**.
3. Thêm 3 skill trong `00_orchestrator/skills/` vào mục **Skills (+)**.
4. Ở mục **Knowledge**: Bấm dấu `x` xóa `Search all websites` (Orchestrator chỉ điều phối, không tự tìm web để trả lời thay Sub-agent).
5. Ở mục **Connected agents (+)**: Lần lượt thêm đủ 5 Sub-agents đã tạo ở Bước 1:
   - `DENSO-S1-Data-Excel`
   - `DENSO-S2-IT-Helpdesk`
   - `DENSO-S3-Translation-Email`
   - `DENSO-S4-Meeting-Reporting`
   - `DENSO-S5-Kaizen-A3`
6. Ở mục **Memory**: Bật **On** để Orchestrator ghi nhớ phòng ban, ngôn ngữ ưu tiên (Việt / Nhật / Anh) và phong cách trình bày của nhân viên.
7. Chuyển sang tab **Preview** để kiểm thử điều phối:
   - Test gọi đơn lẻ từng Sub-agent (5 câu test).
   - Test gọi liên hoàn 2 Sub-agents (ví dụ: *"Tóm tắt ghi chú họp này thành biên bản rồi dịch sang tiếng Nhật gửi sếp"* → gọi S4 rồi gọi S3).
8. Bấm **Publish** và phát hành lên Microsoft Teams (nếu đã sẵn sàng).
