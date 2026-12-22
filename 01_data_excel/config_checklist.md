# Checklist cấu hình: DENSO-S1-Data-Excel

| Mục trên Copilot Studio | Giá trị thiết lập | Ghi chú |
| :--- | :--- | :--- |
| **Agent Name** | `DENSO-S1-Data-Excel` | Đặt đúng tên để Orchestrator dễ nhận diện |
| **Description** | Chuyên gia hỗ trợ viết/sửa công thức Excel, làm sạch dữ liệu bảng, hướng dẫn Pivot/Power Query và đọc nhanh chỉ số KPI văn phòng DENSO. | Dán vào phần Description |
| **Model** | `Auto` | Mặc định |
| **Instructions** | Copy từ `01_data_excel/instructions.md` | |
| **Skills (+)** | Thêm 3 skill trong `01_data_excel/skills/` | `excel-formula-builder`, `data-clean-checklist`, `kpi-quick-insight` |
| **Tools (+)** | Để trống ở bản MVP | Có thể gắn Excel Online / Power Automate sau |
| **Knowledge (+)** | Upload `kpi_dictionary_template.csv` (sau khi điền KPI thật của phòng) | Có thể **giữ** hoặc **tắt** `Search all websites` (nếu chỉ muốn dùng định nghĩa KPI nội bộ thì tắt) |
| **Memory** | `Off` | Chỉ bật Memory ở Orchestrator |
