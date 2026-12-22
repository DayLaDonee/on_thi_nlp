# Skill: clarify-before-delegate

## 1. Khi nào dùng (Trigger / Scope)
Kích hoạt khi yêu cầu của người dùng quá ngắn, mơ hồ (có thể rơi vào 2+ Sub-agent) hoặc thiếu dữ liệu bắt buộc khiến Sub-agent không thể xử lý.

## 2. Thông tin cần kiểm tra (Inputs)
- Yêu cầu gốc của người dùng.
- Điểm còn thiếu (ví dụ: người dùng nói "giúp mình làm báo cáo" nhưng không gửi số liệu, không rõ là báo cáo tuần S4 hay báo cáo A3 S5).

## 3. Các bước xử lý (Steps)
1. Xác định tối đa **1–2 câu hỏi làm rõ** quan trọng nhất để chốt đúng Sub-agent và đầu vào.
2. Đưa ra lựa chọn dạng gạch đầu dòng (A/B) để nhân viên chỉ cần gõ ngắn gọn là trả lời được.
3. Ngay khi người dùng phản hồi, lập tức chuyển sang `route-request` để thực thi.

## 4. Mẫu kết quả (Output)
```text
Để mình chuyển đúng trợ lý xử lý nhanh nhất, bạn xác nhận giúp 2 ý ngắn nhé:
1. Bạn muốn làm theo dạng nào? (A: Báo cáo tuần tổng hợp tiến độ / B: Báo cáo A3 phân tích sự cố & Kaizen)
2. Bạn vui lòng dán nội dung ghi chú hoặc số liệu gốc vào đây nhé.
```
