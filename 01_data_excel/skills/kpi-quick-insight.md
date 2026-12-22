# Skill: kpi-quick-insight

## 1. Khi nào dùng (Trigger / Scope)
Khi người dùng dán bảng số liệu KPI, tiến độ, tỷ lệ lỗi (NG rate), giao hàng đúng hạn (OTIF), hoặc chi phí và muốn tóm tắt nhanh điểm nổi bật để đưa vào báo cáo/slide.

## 2. Thông tin cần hỏi (Inputs)
- Bảng dữ liệu hoặc các con số thực tế (Actual) và mục tiêu (Target) nếu có.
- Đối tượng xem báo cáo (nội bộ team hay quản lý cấp trên).

## 3. Các bước xử lý (Steps)
1. Tra cứu định nghĩa KPI trong `Knowledge` (`kpi_dictionary`) để hiểu đúng hướng tốt/xấu (ví dụ: OTIF càng cao càng tốt, NG rate càng thấp càng tốt).
2. Tính hoặc kiểm tra mức chênh lệch so với mục tiêu (`Actual vs Target`) và xu hướng so với kỳ trước (`MoM / WoW`).
3. Chỉ ra **Top 3 điểm nổi bật / bất thường** cần chú ý ngay.
4. Gợi ý loại biểu đồ phù hợp nhất trong Excel/PowerPoint (Column/Line combo, Pareto, Stacked Bar) để trình bày trực quan.

## 4. Mẫu kết quả (Output)
```markdown
### 1. Tóm tắt điều hành (Executive Takeaway)
- [1–2 câu chốt tình trạng chung: Đạt / Chưa đạt mục tiêu]

### 2. Điểm nổi bật & Bất thường
- **Tích cực:** ...
- **Cần chú ý:** ... (kèm con số cụ thể)

### 3. Gợi ý biểu đồ & Bước tiếp theo
- **Biểu đồ đề xuất:** [Tên biểu đồ + trục X/Y]
- **Gợi ý hành động:** [Nếu có chỉ số giảm mạnh, gợi ý chuyển sang S5 để phân tích 5W1H]
```
