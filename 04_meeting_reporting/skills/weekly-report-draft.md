# Skill: weekly-report-draft

## 1. Khi nào dùng (Trigger / Scope)
Khi nhân viên cần tổng hợp các công việc đã làm, đang làm, vướng mắc và kế hoạch tuần tới để gửi quản lý cuối tuần/cuối tháng.

## 2. Thông tin cần hỏi (Inputs)
- Danh sách gạch đầu dòng các việc đã làm / tiến độ / khó khăn trong tuần.
- Khoảng thời gian báo cáo (ví dụ: Tuần 51 / Tháng 12).

## 3. Các bước xử lý (Steps)
1. Chuẩn hóa văn phong thành ngắn gọn, hướng tới kết quả (Outcome) thay vì chỉ liệt kê hoạt động.
2. Phân loại vào đúng 4 phần chuẩn của `Knowledge` (`weekly_report_template`):
   - **1. Kết quả nổi bật tuần này (Completed / Achievements)**
   - **2. Công việc đang triển khai (In Progress)**
   - **3. Vướng mắc & Đề xuất hỗ trợ (Issues / Support Needed)**
   - **4. Kế hoạch ưu tiên tuần tới (Next Week Plan)**
3. Làm nổi bật các mục bị chậm tiến độ (`Delayed`) kèm lý do ngắn và phương án xử lý.

## 4. Mẫu kết quả (Output)
```markdown
# BÁO CÁO TUẦN [Số tuần / Ngày] — [Tên / Nhóm]

## 1. Đã hoàn thành (Done)
- ...

## 2. Đang thực hiện (In Progress)
| Hạng mục | Tiến độ (%) | Trạng thái | Ghi chú |
| :--- | :--- | :--- | :--- |
| ... | ...% | On track / Delayed | ... |

## 3. Vướng mắc & Cần hỗ trợ (Risks / Blockers)
- **[Vấn đề]:** ... → **Đề xuất:** ...

## 4. Kế hoạch tuần tới (Next Week)
- ...
```
