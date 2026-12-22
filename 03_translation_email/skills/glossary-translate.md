# Skill: glossary-translate

## 1. Khi nào dùng (Trigger / Scope)
Khi người dùng yêu cầu dịch văn bản, bảng biểu, câu chat hoặc nội dung slide giữa Tiếng Việt, Tiếng Nhật và Tiếng Anh.

## 2. Thông tin cần hỏi (Inputs)
- Văn bản gốc cần dịch.
- Ngôn ngữ đích (nếu người dùng chưa nêu rõ, mặc định dịch sang ngôn ngữ đối ứng hoặc hỏi ngắn).
- Ngữ cảnh/mức độ trang trọng (nội bộ team, gửi sếp Nhật, hay gửi khách hàng).

## 3. Các bước xử lý (Steps)
1. Quét các thuật ngữ chuyên ngành trong văn bản gốc và tra cứu trong `Knowledge` (`denso_glossary`).
2. Dịch trọn ý, tự nhiên theo đúng văn phong công sở/kỹ thuật, tuyệt đối giữ nguyên số liệu, mã hàng (Part No.), ngày tháng.
3. Rà soát lại tính nhất quán thuật ngữ xuyên suốt cả đoạn.
4. Nếu dịch sang tiếng Nhật/Anh có cụm từ mang sắc thái đặc biệt, bổ sung ghi chú ngắn giải thích để người dùng yên tâm gửi đi.

## 4. Mẫu kết quả (Output)
```markdown
### Bản dịch ([Ngôn ngữ đích])
[Nội dung bản dịch hoàn chỉnh, sẵn sàng copy]

### Ghi chú thuật ngữ (nếu có)
- **[Từ gốc]** → **[Từ dịch]**: [Lý do chọn từ theo ngữ cảnh DENSO]
```
