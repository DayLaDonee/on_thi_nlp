# Hướng dẫn Quản lý Phiên bản & Quay lại Bản cũ (Git Rollback)

Repo này dùng Git + Git Tag để đảm bảo bạn luôn có thể quay lại bất kỳ phiên bản prompt/skill nào từng hoạt động tốt hơn trên Copilot Studio.

---

## 1. Quy ước đặt tên phiên bản (Tag)

- `v0.1-scaffold`: Khung hệ thống ban đầu (Orchestrator + S1–S5 + 17 skills).
- `v0.2-mvp-tested`: Sau khi test trên Copilot Studio Preview và tinh chỉnh đợt 1.
- `v1.0-prod`: Phiên bản chính thức đưa lên Microsoft Teams cho văn phòng DENSO.
- Mỗi lần thay đổi lớn prompt/skill, hãy gắn tag mới (`v1.1`, `v1.2`...).

---

## 2. Xem lại lịch sử & các phiên bản đã lưu

```bash
# Xem danh sách các phiên bản (tag)
git tag -l -n1

# Xem lịch sử commit ngắn gọn
git log --oneline -n 20
```

---

## 3. Các cách quay lại phiên bản cũ an toàn

### Cách A: Xem lại 1 file cụ thể ở bản cũ (khuyên dùng khi chỉ muốn lấy lại 1 prompt/skill)
```bash
# Xem nội dung file instructions.md của Orchestrator ở bản v0.1-scaffold
git show v0.1-scaffold:00_orchestrator/instructions.md

# Khôi phục riêng 1 file đó về bản v0.1-scaffold (không ảnh hưởng các file khác)
git checkout v0.1-scaffold -- 00_orchestrator/instructions.md
git commit -m "revert: restore orchestrator instructions to v0.1-scaffold"
git push origin main
```

### Cách B: Hoàn tác (revert) 1 commit gần nhất gây giảm chất lượng (an toàn, giữ lịch sử)
```bash
# Thay <commit-hash> bằng mã commit muốn hoàn tác
git revert <commit-hash>
git push origin main
```

### Cách C: So sánh sự khác nhau giữa bản hiện tại và bản cũ
```bash
git diff v0.1-scaffold HEAD -- 03_translation_email/
```

---

## 4. Thử nghiệm prompt mới không ảnh hưởng bản đang chạy tốt

```bash
# Tạo nhánh thử nghiệm riêng
git checkout -b exp/improve-s3-keigo

# Chỉnh sửa file -> test trên Copilot Studio
git add .
git commit -m "exp: refine Japanese Keigo rules for S3"

# Nếu tốt hơn -> gộp vào main
git checkout main
git merge exp/improve-s3-keigo
git tag -a v0.2 -m "Improved S3 Keigo email rules"
git push origin main --tags

# Nếu kém hơn -> quay lại main và bỏ nhánh thử nghiệm
git checkout main
git branch -D exp/improve-s3-keigo
```
