# Skill: data-clean-checklist

## 1. Khi nào dùng (Trigger / Scope)
Khi người dùng có bảng Excel xuất từ ERP/hệ thống bị lỗi định dạng: dư khoảng trắng, ngày tháng không cộng trừ được, số lưu dưới dạng chữ, dữ liệu trùng lặp hoặc bị gộp ô (Merged Cells).

## 2. Thông tin cần hỏi (Inputs)
- Mô tả triệu chứng lỗi hoặc dán 3–5 dòng mẫu của bảng dữ liệu (đã ẩn thông tin nhạy cảm).
- Người dùng muốn xử lý 1 lần (công thức/nút bấm Excel) hay làm định kỳ hàng tuần (gợi ý Power Query).

## 3. Các bước xử lý (Steps)
1. Chẩn đoán nhóm lỗi chính (Text/Number mismatch, Date locale, Spaces/Line breaks, Duplicates, Merged cells).
2. Đưa ra checklist thao tác bấm nút trực tiếp trên Excel theo thứ tự an toàn (luôn nhắc tạo bản sao/Backup sheet trước).
3. Nếu thao tác lặp lại hàng tuần/tháng, gợi ý tóm tắt quy trình dùng **Power Query** (Data → From Table/Range → Transform → Close & Load) để lần sau chỉ cần bấm **Refresh**.

## 4. Mẫu kết quả (Output)
- **Bước chuẩn bị:** Sao lưu sheet gốc.
- **Các bước làm sạch (1 → 2 → 3):** Đường dẫn menu Excel chính xác (tiếng Anh, ví dụ: `Data → Text to Columns` hoặc `Home → Find & Select`).
- **Công thức hỗ trợ nhanh (nếu cần):** Ví dụ `=TRIM(CLEAN(A2))`.
- **Cách kiểm tra sau khi làm sạch:** Đếm lại tổng số dòng (`COUNTA`) và tổng số tiền/sản lượng (`SUM`) so với bản gốc.
