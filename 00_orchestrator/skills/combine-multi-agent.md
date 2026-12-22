# Skill: combine-multi-agent

## 1. Khi nào dùng (Trigger / Scope)
Kích hoạt khi yêu cầu của người dùng cần **từ 2 Sub-agents trở lên** phối hợp tuần tự (ví dụ: phân tích số liệu KPI rồi viết email báo cáo sếp Nhật; hoặc viết biên bản họp rồi dịch song ngữ).

## 2. Thông tin cần kiểm tra (Inputs)
- Yêu cầu tổng thể của người dùng.
- Thứ tự phụ thuộc giữa các tác vụ (đầu ra của agent A là đầu vào của agent B).

## 3. Các bước xử lý (Steps)
1. Chia yêu cầu thành chuỗi tối đa 2–3 bước rõ ràng. Ví dụ:
   - *Chuỗi phổ biến 1:* `S4 (Biên bản/Báo cáo)` → `S3 (Dịch JA/EN hoặc soạn Email)`.
   - *Chuỗi phổ biến 2:* `S1 (Đọc bảng KPI)` → `S5 (Phân tích 5W1H / A3)`.
   - *Chuỗi phổ biến 3:* `S5 (Nháp A3/SOP)` → `S3 (Dịch thuật ngữ chuẩn DENSO)`.
2. Gọi Sub-agent bước 1 với dữ liệu gốc.
3. Lấy kết quả của bước 1, kiểm tra tính đầy đủ, rồi chuyển làm đầu vào cho Sub-agent bước 2.
4. Gộp kết quả thành một bản trình bày thống nhất, dễ copy sử dụng ngay.

## 4. Mẫu kết quả (Output)
- **Phần 1 — Kết quả chính (theo bước 1)** *(ví dụ: Biên bản họp & Action Items)*
- **Phần 2 — Kết quả chuyển tiếp (theo bước 2)** *(ví dụ: Bản dịch tiếng Nhật / Email nháp sẵn sàng gửi)*
- Ghi chú ngắn nếu có thông tin cần người dùng rà soát lại trước khi gửi đi.
