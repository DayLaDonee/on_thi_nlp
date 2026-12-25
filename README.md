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
| `00_LATEST_UPDATE/` | **Bảng theo dõi cập nhật mới nhất** *(nằm đầu danh sách khi crawl bằng `repomix` để biết chính xác file nào vừa đổi)* |
| `docs/copilot_studio_setup_guide.md` | Hướng dẫn từng bước bấm nút tạo agent trên giao diện Copilot Studio |
| `docs/git_versioning_guide.md` | Hướng dẫn lưu phiên bản, tạo tag, so sánh và khôi phục bản cũ (rollback) |
| `docs/HANDOVER_FOR_SUCCESSOR.md` | **Tài liệu bàn giao cho người kế nhiệm** *(Sơ đồ 3 tầng, lưu ý DLP, checklist xin quyền IT & nhân rộng)* |
| `00_orchestrator/` | **Parent Agent** — điều phối yêu cầu đến đúng Sub-agent |
| `01_data_excel/` | **S1** — Công thức Excel, làm sạch dữ liệu, đọc KPI |
| `02_it_helpdesk/` | **S2** — Hỗ trợ xử lý lỗi IT văn phòng & tạo nháp ticket |
| `03_translation_email/` | **S3** — Dịch VI–JA–EN, email, tóm tắt + **Đọc toàn hộp thư (mọi thư mục), Outlook Draft, Teams — 100% End-User** |
| `04_meeting_reporting/` | **S4** — Biên bản họp, Action Items, báo cáo tuần + **Tools (Planner, Teams, Outlook Draft) — 100% End-User** |
| `05_kaizen_a3/` | **S5** — Phân tích 5W1H/PDCA, nháp báo cáo A3 & viết SOP văn phòng |
| `06_personal_mail_watcher/` | **Tầng 2 — Autonomous Mail Watcher 24/7** — Quét định kỳ 30 phút **TOÀN BỘ hộp thư (mọi thư mục)** + nhân bản bằng **Power Automate `Send a copy`** |
| `07_pre_meeting_intelligence/` | **Tầng 3 — Pre-Meeting Intelligence Engine** — Tự động ping Teams trước **5 phút** (đã lọc lịch hủy) với **3 nhánh song song** (Lịch họp + 5 Email liên quan + Planner Tasks → AI Briefing) |
| `08_team_calendar_radar/` | **Tầng 4 — Team Calendar Radar (Shared Calendar)** — **1 Bot duy nhất** đọc lịch share cả nhóm + phòng họp (`POST /me/calendar/getSchedule`), ping trước **5 phút**, tự tắt ping khi nghỉ phép (`OOF/AL`), ẩn lịch nghỉ Manager khỏi cấp dưới & cấm báo ngược lịch cá nhân |

---

## 3. Quy trình triển khai nhanh

1. Đọc [Hướng dẫn bấm nút trên Copilot Studio](docs/copilot_studio_setup_guide.md) và [Tài liệu bàn giao](docs/HANDOVER_FOR_SUCCESSOR.md).
2. Tạo trước 5 Sub-agents (`01_data_excel` → `05_kaizen_a3`) và gắn **Tools (+)** (**100% `End user account`** cho S3 & S4).
3. Tạo **Orchestrator** (`00_orchestrator/`), gắn đủ 5 Sub-agents, bật **Memory = On**, thêm 4 **Starter Prompts 1-click** rồi **Publish** lên Teams.
4. *(Tầng 2, 3, 4 — Chạy ngầm 24/7 tại `AP-VN_KnowHow01`)* Dựng các Flow từ `06_personal_mail_watcher/`, `07_pre_meeting_intelligence/` và `08_team_calendar_radar/`.

---

## 4. Lịch sử phiên bản (Releases / Tags)

- `v0.1-scaffold`: Khởi tạo toàn bộ khung kiến trúc Orchestrator + 5 Sub-agents, 17 Skills và bộ Knowledge Templates mẫu.
- `v0.2-automation-s3-s4`: Bổ sung tầng tự động hóa **Tools (Outlook Draft, Teams, MS Planner)** và **Triggers** cho S3 & S4 kèm quy tắc xác nhận an toàn (Human-in-the-loop).
- `v0.3-end-user-first`: Tuyệt đối hóa cho **End User** — gỡ bỏ `Triggers` chạy bằng tài khoản Maker trên bản dùng chung, ép 100% `Tools` dùng `End user credentials`.
- `v0.4-personal-mail-watcher`: Tách riêng agent chạy ngầm 24/7 cá nhân **`S3-My-Mail-Watcher`** (`06_personal_mail_watcher/`).
- `v0.5-all-folders-mail`: Loại bỏ hoàn toàn hardcode tên thư mục (`DMVN`), dùng Graph `GET /v1.0/me/messages` (`Office 365 Outlook → Send an HTTP request`) quét **100% mọi thư mục** cho cả **S3 dùng chung (`End user account`)** và **Watcher 24/7 (`Recurrence` 30 phút)**. Thêm thư mục `00_LATEST_UPDATE/` tối ưu tra cứu trên `repomix`.
- `v0.6-colleague-self-deploy`: Triển khai hoàn chỉnh **Cách 1 (1 người = 1 bản chạy ngầm 24/7 riêng)** bằng **Power Automate `Send a copy`** + `Get my profile (V2)` + `AI Builder Run a prompt` (chạy xanh lá tại `AP-VN_KnowHow01`).
- `v0.7-s3-workflow-end-user`: Chuẩn hóa **Phương án 2 (phủ 100% toàn công ty không vướng DLP)** — gắn **Workflow 3 bước `Read All Folders Emails`** (`End user account`) trực tiếp vào **S3 dùng chung** + thêm **Starter Prompts 1-click** trên Teams cho Orchestrator.
- `v1.0-enterprise-architecture`: Hoàn thiện **Kiến trúc 3 Tầng Enterprise** — bổ sung **Tầng 3: Pre-Meeting Intelligence Engine** (`07_pre_meeting_intelligence/`) và **Tài liệu Bàn Giao (`docs/HANDOVER_FOR_SUCCESSOR.md`)**.
- `v1.1-team-calendar-radar`: Bổ sung **Tầng 4: Team Calendar Radar** (`08_team_calendar_radar/`, 1 Bot đọc Shared Calendar cả nhóm & phòng họp) + nâng cấp ping **5 phút**, lọc sạch **lịch bị hủy**, **tự tắt ping khi nghỉ phép (`OOF/AL`)**, **ẩn lịch nghỉ Manager khỏi cấp dưới** và **cấm thông báo ngược lịch cá nhân**.

