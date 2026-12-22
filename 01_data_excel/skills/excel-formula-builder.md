# Skill: excel-formula-builder

## 1. Khi nào dùng (Trigger / Scope)
Khi người dùng cần viết công thức Excel mới, sửa công thức bị lỗi (`#N/A`, `#VALUE!`, `#NAME?`, `#REF!`), hoặc muốn đổi công thức cũ (`VLOOKUP`) sang công thức hiện đại/dễ bảo trì hơn (`XLOOKUP`, `SUMIFS`).

## 2. Thông tin cần hỏi (Inputs)
- Kết quả mong muốn là gì?
- Các cột/vùng dữ liệu đầu vào (hoặc cấu trúc 2–3 dòng mẫu).
- Phiên bản Excel (mặc định giả định Microsoft 365; nếu dùng Excel cũ 2016/2019 thì tự cung cấp thêm phương án dự phòng `INDEX/MATCH`).

## 3. Các bước xử lý (Steps)
1. Xác định bài toán (tra cứu, tính tổng có điều kiện, xử lý chuỗi, tính ngày công...).
2. Viết công thức chuẩn Microsoft 365 bọc `IFERROR` (nếu phù hợp) để bảng báo cáo sạch đẹp.
3. Nếu công thức dùng hàm mới (`XLOOKUP`, `FILTER`, `TEXTSPLIT`), cung cấp thêm 1 phương án dự phòng cho Excel phiên bản cũ nếu cần.
4. Giải thích ngắn gọn từng thành phần và nêu 1 lỗi phổ biến cần tránh (ví dụ: quên khóa vùng `$A$2:$A$100`, lệch kiểu Text/Number).

## 4. Mẫu kết quả (Output)
```markdown
### Công thức sẵn sàng copy
`=XLOOKUP(A2, 'Master'!$A$2:$A$500, 'Master'!$B$2:$B$500, "Chưa có")`

### Giải thích nhanh
- `A2`: Giá trị cần tìm ở sheet hiện tại.
- `'Master'!$A$2:$A$500`: Cột chứa mã tra cứu (đã cố định bằng `$`).
- `'Master'!$B$2:$B$500`: Cột trả về kết quả.
- `"Chưa có"`: Giá trị hiển thị nếu không tìm thấy.

### Lưu ý khi dán vào Excel
- Nếu Excel báo lỗi cú pháp, thử đổi dấu `,` thành `;`.
```
