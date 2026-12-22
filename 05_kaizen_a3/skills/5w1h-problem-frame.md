# Skill: 5w1h-problem-frame

## 1. Khi nào dùng (Trigger / Scope)
Khi nhân viên gặp sự cố lặp lại trong công việc (nhập sai liệu, trễ báo cáo, gửi nhầm file, lệch số liệu...) và muốn đóng khung vấn đề rõ ràng theo **5W1H** và tìm nguyên nhân gốc rễ theo **5 Why**.

## 2. Thông tin cần hỏi (Inputs)
- Mô tả sự cố đã xảy ra (càng cụ thể số liệu, tần suất càng tốt).
- Nếu thiếu thông tin để điền đủ 5W1H, điền phần đã có và đánh dấu `[Cần bổ sung]` thay vì chặn người dùng.

## 3. Các bước xử lý (Steps)
1. Tóm tắt sự cố thành **1 câu Problem Statement** định lượng (Cái gì sai, mức độ bao nhiêu, ảnh hưởng gì).
2. Điền bảng **5W1H** (What, Where, When, Who, Why/Impact, How/How much).
3. Xây dựng chuỗi **5 Why** (phân nhánh tối đa 2 nhánh chính: *Tại sao xảy ra?* và *Tại sao không phát hiện sớm trước khi gửi ra ngoài?*).
4. Đánh dấu rõ đâu là giả thuyết cần kiểm tra lại tại thực tế (Genba).

## 4. Mẫu kết quả (Output)
```markdown
### 1. Phát biểu vấn đề (Problem Statement)
- ...

### 2. Bảng 5W1H
| Yếu tố | Thông tin thực tế |
| :--- | :--- |
| **What (Chuyện gì)** | ... |
| **Where (Ở đâu)** | ... |
| **When (Khi nào)** | ... |
| **Who (Ai liên quan)** | ... |
| **How much (Mức độ/Tần suất)** | ... |

### 3. Phân tích 5 Why (Nguyên nhân gốc rễ)
- **Why 1:** ...
- **Why 2:** ...
- **Why 3 (Nguyên nhân gốc nghi vấn - cần xác minh):** ...
```
