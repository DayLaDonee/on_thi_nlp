# TÀI LIỆU BÀN GIAO HỆ THỐNG (HANDOVER GUIDE FOR SUCCESSOR)
**Hệ thống:** DENSO Office Enterprise Multi-Agent & Autonomous Automation Suite  
**Nền tảng:** Microsoft Copilot Studio + Power Automate + Microsoft Graph + AI Builder  
**Môi trường triển khai chuẩn:** `AP-VN_KnowHow01`

---

## 1. Sơ đồ Kiến trúc Tổng thể (3 Tầng — Enterprise Architecture)

```mermaid
flowchart TD
    subgraph L1["TẦNG 1: TƯƠNG TÁC CHỦ ĐỘNG (100% End-User Account — Phủ toàn công ty)"]
        U["Nhân viên DENSO (MS Teams)\n1-Click Starter Prompts"] --> Orch["🎯 DENSO-Office-Orchestrator\n(Memory: On)"]
        Orch --> S1["S1. Data & Excel\n(Công thức, KPI, Clean Data)"]
        Orch --> S2["S2. IT Helpdesk\n(Tier-1 Support & Ticket Draft)"]
        Orch --> S3["S3. Translation & Email\n(VI-JA-EN, Glossary, Drafts,\nWorkflow đọc 100% mọi thư mục)"]
        Orch --> S4["S4. Meeting & Reporting\n(Biên bản, Planner Tasks,\nWeekly Report Drafts)"]
        Orch --> S5["S5. Kaizen & A3\n(5W1H, PDCA, A3, SOP)"]
    end

    subgraph L2["TẦNG 2: CHẠY NGẦM 24/7 — AUTONOMOUS MAIL WATCHER (Power Automate)"]
        M1["⏰ Recurrence (30 phút)"] --> M2["Get my profile + Graph /me/messages\n(Quét 100% mọi thư mục, miễn nhiễm Rule)"]
        M2 --> M3["AI Builder: Run a prompt\n(Phân loại 🔴/🟡/🟢)"]
        M3 --> M4["💬 Ping riêng Teams (Flow bot)"]
    end

    subgraph L3["TẦNG 3: CHẠY NGẦM 24/7 — PRE-MEETING INTELLIGENCE ENGINE (Đa nhánh)"]
        P1["⏰ Event starting soon (5 phút)\n+ Lọc bỏ lịch bị hủy"] --> P2["3 Nhánh song song:\nLịch họp + 5 Email liên quan + Planner Tasks"]
        P2 --> P3["🧠 AI Builder: Run a prompt\n(Hợp nhất đa nguồn -> Briefing 20s)"]
        P3 --> P4["💬 Ping Teams / Adaptive Card trước 5 phút"]
    end

    subgraph L4["TẦNG 4: TEAM CALENDAR RADAR (1 Bot dùng Shared Calendar phục vụ cả nhóm)"]
        C1["⏰ Recurrence 5p (T2–T6) + 08:00 sáng"] --> C2["POST /me/calendar/getSchedule\n(Đọc lịch share cả nhóm + phòng họp)"]
        C2 --> C3["🛡️ Bộ lọc phân cấp & bảo mật:\n• Tắt ping nếu nghỉ phép (OOF/AL)\n• Ẩn lịch nghỉ Manager khỏi cấp dưới\n• Bỏ lịch bị hủy • CẤM báo ngược lịch cá nhân"]
        C3 --> C4["💬 Ping riêng đúng chủ lịch trước 5 phút\n+ Bản tin phòng họp 08:00"]
    end
```

---

## 2. Danh sách Quyền & Chính sách DLP cần lưu ý (Bắt buộc đọc trước khi mở rộng)

1. **Môi trường `AP-VN_KnowHow01` vs `DENSO (default)`:**
   - **Tầng 1 (Copilot Studio Orchestrator + S1–S5):** Xây tại `AP-VN_KnowHow01`, Publish lên Microsoft Teams. Nhân viên toàn công ty **KHÔNG cần quyền vào `AP-VN_KnowHow01`** vẫn chat được bình thường vì toàn bộ Tools đều chạy bằng **`End user account`**.
   - **Tầng 2 & Tầng 3 (Power Automate chạy ngầm 24/7 dùng `AI Builder: Run a prompt`):** Bị chặn DLP ở môi trường `DENSO (default)` (`Default Environment Baseline Policy` cấm ghép M365 với Dataverse).
   - **Việc người kế nhiệm cần làm với IT:** Gửi yêu cầu IT cấp quyền truy cập môi trường **`AP-VN_KnowHow01`** cho danh sách nhân viên pilot/sử dụng Tầng 2 & Tầng 3. Sau khi có quyền, chỉ cần bấm **`Send a copy`** + **`Share` AI Prompt (quyền `User`)** là mỗi nhân viên tự kích hoạt trong 30 giây!

---

## 3. Checklist Kiểm tra & Vận hành cho Người Kế Nhiệm

- [ ] **Quản lý phiên bản Git:** Toàn bộ `Instructions`, `Skills`, `Workflows`, `Prompts` và `Knowledge Templates` đều được lưu trên repo này kèm Git Tags (`v0.1` → `v1.0`). Xem `docs/git_versioning_guide.md` nếu cần rollback.
- [ ] **Tối ưu tốc độ & Credits:** Luôn để `Model = Auto` (tránh chọn bậc `Max` trên môi trường production để giữ tốc độ phản hồi ~10–15s và tiết kiệm Copilot Credits).
- [ ] **Cập nhật tri thức nội bộ (`Knowledge`):** Định kỳ bổ sung thuật ngữ mới vào `03_translation_email/knowledge_templates/denso_glossary_template.csv`, FAQ IT mới vào `02_it_helpdesk/knowledge_templates/it_faq_template.csv` và mẫu A3/SOP vào `05_kaizen_a3/knowledge_templates/`.
- [ ] **Bảo mật tuyệt đối:** Không bao giờ chia sẻ (Share) Agent có bật `Shared account` cho người khác; mọi Agent dùng chung phải giữ 100% `End user account`.
