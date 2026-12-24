# Checklist cấu hình: DENSO-Office-Orchestrator

| Mục trên Copilot Studio | Giá trị thiết lập | Ghi chú |
| :--- | :--- | :--- |
| **Agent Name** | `DENSO-Office-Orchestrator` | Tên hiển thị trên Teams/Web |
| **Description** | Trợ lý AI điều phối trung tâm cho nhân viên văn phòng DENSO (Excel/KPI, IT Helpdesk, Dịch thuật VI-JA-EN & Email, Họp & Báo cáo, Kaizen & A3). | Bấm biểu tượng cây bút bên cạnh tên để dán |
| **Model** | `Auto` | Dùng mặc định hoặc model cao nhất được cấp |
| **Instructions** | Copy từ `00_orchestrator/instructions.md` | Có thể bấm nút `Upload` |
| **Triggers** | Để trống (mặc định chat) | Mở rộng sau nếu cần trigger tự động |
| **Skills (+)** | Thêm 3 file trong `00_orchestrator/skills/` | `route-request`, `clarify-before-delegate`, `combine-multi-agent` |
| **Tools (+)** | Để trống ở bản MVP | Hành động cụ thể nằm ở từng Sub-agent |
| **Knowledge (+)** | **Xóa `Search all websites`** | Không gắn knowledge trực tiếp ở Orchestrator |
| **Connected agents (+)** | Gắn đủ 5 Sub-agents (`DENSO-S1` → `DENSO-S5`) | Phải tạo xong 5 Sub-agents trước |
| **Computer use** | `Off` | Chưa dùng |
| **Memory** | **`On`** | Ghi nhớ phòng ban & ngôn ngữ ưu tiên của nhân viên |

## Starter Prompts (Nút bấm 1-click trên Teams cho End User)
Thêm vào mục **Suggested / Starter prompts** (giao diện chào trên Teams) để nhân viên không cần tự gõ:
1. **`📬 Tóm tắt email mới chưa đọc hôm nay`** → *"Tóm tắt giúp mình các email mới chưa đọc trên toàn bộ hộp thư Outlook hôm nay (kể cả thư trong thư mục riêng) và phân loại độ khẩn."*
2. **`✍️ Soạn email tiếng Nhật (Keigo)`** → *"Giúp mình soạn một email tiếng Nhật lịch sự gửi sếp Nhật và lưu sẵn vào Outlook Drafts."*
3. **`📝 Viết biên bản họp & Action Items`** → *"Chuyển ghi chú cuộc họp sau thành biên bản chuẩn DENSO kèm bảng Action Items (PIC - Việc - Deadline)."*
4. **`🔧 Nháp phân tích 5W1H / Báo cáo A3`** → *"Giúp mình phân tích sự cố sau theo 5W1H / 5 Why và dựng nháp báo cáo A3."*

## Câu test kiểm thử trên tab Preview
1. *(Đơn lẻ S1)*: "Viết giúp mình công thức XLOOKUP tìm tên nhà cung cấp theo mã ở cột A, không thấy thì báo 'Chưa có'."
2. *(Đơn lẻ S2)*: "Laptop mình kết nối VPN công ty bị báo lỗi không vào được mạng nội bộ, xử lý sao?"
3. *(Đơn lẻ S3 — Đọc toàn hộp thư)*: "Tóm tắt giúp mình các email mới chưa đọc trên toàn bộ hộp thư Outlook hôm nay."
4. *(Liên hoàn S4 → S3)*: "Biến ghi chú cuộc họp này thành biên bản có bảng Action Items, sau đó dịch phần Action Items sang tiếng Nhật giúp mình: [dán 5 dòng note]."
