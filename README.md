# DENSO Office Multi-Agent System (Microsoft Copilot Studio)

Kho lưu trữ thiết kế **Hệ thống AI đa tác nhân (Orchestrator + 5 Sub-agents)** dành cho nhân viên văn phòng **DENSO**, xây dựng thuần giao diện kéo-thả / bấm nút trên **Microsoft Copilot Studio**.

> Mục tiêu: Repo này đóng vai trò **nguồn chân lý (Single Source of Truth)** lưu toàn bộ `Instructions`, `Skills`, `Knowledge Templates`, và hướng dẫn cấu hình cho từng tác tử, có quản lý phiên bản bằng Git để dễ dàng quay lại bản cũ khi cần.

---

## 1. Sơ đồ hệ thống (Architecture Tree)

```mermaid
flowchart TD
    Root["<b>DENSO Office AI</b><br/>(Orchestrator - Bộ điều phối)"]

    Root --> S1["<b>S1. Data & Excel</b>"]
    Root --> S2["<b>S2. IT Helpdesk</b>"]
    Root --> S3["<b>S3. Dịch thuật & Email</b>"]
    Root --> S4["<b>S4. Họp & Báo cáo</b>"]
    Root --> S5["<b>S5. Kaizen & A3</b>"]

    S1 --> S1a["excel-formula-builder"]
    S1 --> S1b["data-clean-checklist"]
    S1 --> S1c["kpi-quick-insight"]

    S2 --> S2a["troubleshoot-step-by-step"]
    S2 --> S2b["ticket-intake-draft"]

    S3 --> S3a["glossary-translate"]
    S3 --> S3b["business-email-draft"]
    S3 --> S3c["doc-executive-summary"]

    S4 --> S4a["meeting-minutes-format"]
    S4 --> S4b["action-items-extractor"]
    S4 --> S4c["weekly-report-draft"]

    S5 --> S5a["5w1h-problem-frame"]
    S5 --> S5b["a3-pdca-draft"]
    S5 --> S5c["sop-writer"]
```

---

## 2. Cấu trúc thư mục

| Thư mục / File | Vai trò |
| :--- | :--- |
| `docs/copilot_studio_setup_guide.md` | Hướng dẫn từng bước bấm nút tạo agent trên giao diện Copilot Studio |
| `docs/git_versioning_guide.md` | Hướng dẫn lưu phiên bản, tạo tag, so sánh và khôi phục bản cũ (rollback) |
| `00_orchestrator/` | **Parent Agent** — điều phối yêu cầu đến đúng Sub-agent |
| `01_data_excel/` | **S1** — Công thức Excel, làm sạch dữ liệu, đọc KPI |
| `02_it_helpdesk/` | **S2** — Hỗ trợ xử lý lỗi IT văn phòng & tạo nháp ticket |
| `03_translation_email/` | **S3** — Dịch VI–JA–EN, email, tóm tắt + **Tools (Outlook Draft, Teams) — 100% End-User** |
| `04_meeting_reporting/` | **S4** — Biên bản họp, Action Items, báo cáo tuần + **Tools (Planner, Teams, Outlook Draft) — 100% End-User** |
| `05_kaizen_a3/` | **S5** — Phân tích 5W1H/PDCA, nháp báo cáo A3 & viết SOP văn phòng |
| `06_personal_mail_watcher/` | **Standalone 24/7 (Cá nhân)** — Tự động theo dõi 2 thư mục `DMVN` + `Inbox`, tóm tắt tiếng Việt nhắn Teams (`Maker-provided credentials`, không gắn vào Orchestrator chung) |

---

## 3. Quy trình triển khai nhanh

1. Đọc [Hướng dẫn bấm nút trên Copilot Studio](docs/copilot_studio_setup_guide.md).
2. Tạo trước 5 Sub-agents (`01_data_excel` → `05_kaizen_a3`):
   - Copy `instructions.md` dán vào ô **Instructions** (hoặc bấm nút **Upload**).
   - Tạo từng mục trong thư mục `skills/` vào cột **Skills (+)**.
   - Điền dữ liệu thật vào các file trong `knowledge_templates/` rồi upload vào **Knowledge (+)**.
   - Gắn **Tools (+)** theo hướng dẫn trong thư mục `tools/` (**100% `End user credentials`** cho S3 & S4).
3. Tạo **Orchestrator** (`00_orchestrator/`):
   - Dán `instructions.md`, thêm các `skills/`, bật **Memory = On**.
   - Vào **Connected agents (+)** gắn cả 5 Sub-agents vừa tạo.
4. *(Tùy chọn cá nhân 24/7)* Tạo riêng agent **`S3-My-Mail-Watcher`** từ `06_personal_mail_watcher/` để tóm tắt email tự động từ thư mục `DMVN` + `Inbox`.
5. Test trên tab **Preview**, sau đó bấm **Publish**.

---

## 4. Lịch sử phiên bản (Releases / Tags)

- `v0.1-scaffold`: Khởi tạo toàn bộ khung kiến trúc Orchestrator + 5 Sub-agents, 17 Skills và bộ Knowledge Templates mẫu.
- `v0.2-automation-s3-s4`: Bổ sung tầng tự động hóa **Tools (Outlook Draft, Teams, MS Planner)** và **Triggers** cho S3 & S4 kèm quy tắc xác nhận an toàn (Human-in-the-loop).
- `v0.3-end-user-first`: Tuyệt đối hóa cho **End User** — gỡ bỏ `Triggers` chạy bằng tài khoản Maker trên bản dùng chung, ép 100% `Tools` dùng `End user credentials`.
- `v0.4-personal-mail-watcher`: Tách riêng agent chạy ngầm 24/7 cá nhân **`S3-My-Mail-Watcher`** (`06_personal_mail_watcher/`) theo dõi đồng thời thư mục **`DMVN`** + **`Inbox`** và tự nhắn tóm tắt tiếng Việt vào Teams (`Maker-provided credentials`).

