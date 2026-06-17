---
name: vn-business-os-subscription
description: >
  Hệ điều hành AI ĐẦY ĐỦ cho doanh nghiệp Việt Nam (one person company) — bản chạy trên
  subscription Claude Code/Cowork, KHÔNG cần API key. Giữ TRỌN tính năng bản gốc: vault
  Obsidian đầy đủ (Brain, 15 phòng ban, 192 template nghiệp vụ, văn bản pháp lý, Tasks,
  Outputs, Archive). Chỉ đổi CƠ CHẾ VẬN HÀNH: agent tự đóng vai các phòng ban (thay vì
  Python gọi LLM qua MCP sampling — vốn lỗi "Method not found" trên Claude Code). Kích hoạt
  khi CEO nói về quyết định/việc kinh doanh: "có nên...", "lập kế hoạch...", "soạn JD/hợp
  đồng/SOP...", "tính ngân sách...", "ra mắt...", "phân tích đối thủ...", "setup doanh nghiệp".
---

# VN Business OS — Subscription Mode (bản đầy đủ)

> **Đây là bản ĐẦY ĐỦ, không phải bản rút gọn.** Giữ nguyên mọi tài sản của bản gốc
> (`andyluu98/vn-one-person-company`). Khác biệt DUY NHẤT: engine debate chạy bằng
> suy luận của chính agent (Claude Code/Cowork) thay vì Python gọi LLM qua MCP sampling.
>
> **Vì sao đổi:** trên Claude Code, MCP sampling trả lỗi `Method not found` → `vn_run`/`vn_meeting`
> (các tool gọi LLM) fail. Các tool chỉ thao tác file (`vn_status`, `vn_onboard`, `vn_execute`)
> KHÔNG gọi LLM nên VẪN dùng được. Skill này: dùng tiếp các tool file-only đó + để agent tự
> làm phần "suy nghĩ" (router, clarify, debate, synthesize). Không sampling → không lỗi,
> không cần API key, không chạm timeout 60s của Cowork.

## Tài sản đầy đủ skill này vận hành

- **Vault scaffold:** `00-Brain/`, `00-Templates-Custom/`, `01-Departments/`, `02-Tasks/`, `03-Outputs/`, `99-Archive/`
- **15 phòng ban** (12 core + 3 pack) trong `01-Departments/`, mỗi phòng có prompt agent ĐẦY ĐỦ tại `01-Departments/<mã>/agents/*.md` — xem/sửa được trong Obsidian
- **192 template nghiệp vụ VN** (Business Builder của MODORO, MIT) trong `00-Templates-Custom/`, phân theo 12 nhóm phòng ban
- **Văn bản pháp lý:** `00-Brain/laws.md` + phòng `01-governance` + các template điều lệ/nội quy/hợp đồng

## Khi nào dùng

CEO nêu quyết định/việc cần nhiều góc nhìn hoặc cần sinh tài liệu DN. Việc đơn giản 1 phòng
(chỉ hỏi 1 con số) → trả lời trực tiếp, không cần triệu tập họp.

## Cơ chế: tool nào dùng, phần nào agent tự làm

| Việc | Cách làm trên subscription |
|---|---|
| Kiểm tra vault | `vn_status(vault)` — MCP, file-only, OK |
| Tạo vault đầy đủ (lần đầu) | `vn_onboard(vault)` — MCP, file-only, OK (copy scaffold + 15 phòng) |
| Router (chọn phòng) | **Agent tự làm** theo bảng Router bên dưới (thay phần LLM của `vn_run`) |
| Clarify (hỏi CEO) | **Agent tự làm** trong chat (thay phần LLM của `vn_run`) |
| Research (luật/đối thủ) | **Agent tự làm** bằng web search của host |
| Debate 15 phòng | **Agent tự đóng vai**, đọc prompt đầy đủ từ `01-Departments/` (thay `vn_meeting`) |
| Synthesize → báo cáo | **Agent tự làm** |
| Render .docx/.xlsx | `vn_execute(task_folder)` — MCP, file-only, OK (tùy chọn; MVP có thể để `.md`) |

## Quy trình đầy đủ (7 bước, 2 điểm dừng CEO)

### Bước 0 — Setup vault (đảm bảo ĐẦY ĐỦ)
1. `vn_status(vault)` kiểm tra vault + Brain.
2. Nếu CHƯA có vault → `vn_onboard(vault, packs=[...])` tạo scaffold đầy đủ + 15 phòng. Hướng dẫn CEO điền `00-Brain/`.
3. **Kiểm tra template:** nếu `00-Templates-Custom/` trống (chỉ có README) → copy bộ template từ repo `templates-vn/` vào `00-Templates-Custom/` (giữ file `_LICENSE-MODORO.md`). Để 192 template hiện trong Obsidian + dùng được.
4. Nếu Brain chưa điền → hướng dẫn CEO điền `strategy.md`, `products.md`, `budget.md`, `headcount.md`, `state.md`, `laws.md` trước.

### Bước 1 — Scaffold task
Tạo `<vault>/02-Tasks/YYYY-MM-DD-HHMM-<slug>/`, ghi `00-brief.md` (brief + bối cảnh cite Brain).

### Bước 2 — Clarify
Đọc Brain liên quan. Thiếu thông tin then chốt → hỏi CEO 1-3 câu NGẮN trong chat (cite Brain), ghi `03-clarification.md`. Đủ thông tin → bỏ qua.

### Bước 3 — Research (tùy chọn)
Cần luật VN/đối thủ/benchmark → web search, ghi `03b-research.md` kèm nguồn.

### Bước 4 — Meeting (đọc prompt phòng ban ĐẦY ĐỦ)
- Chọn phòng theo Router. **Đọc prompt đầy đủ từ `01-Departments/<mã>/agents/<agent>.md`** (vai trò, chuyên môn, format, anti-patterns) — KHÔNG dùng bản tóm tắt.
- Mỗi phòng phát biểu theo đúng format trong prompt của nó. Phòng được phản biện/tham chiếu chéo (debate thật).
- Chỉ đọc Brain theo `required_refs` của từng agent (tiết kiệm token).
- Mặc định LEAN (1 lượt/phòng). Quyết định lớn/CEO yêu cầu sâu → có thể chạy thêm 1 vòng Pro/Con.
- Ghi `04-meeting-perspectives.md`.

### Bước 5 — Synthesize → Decision Report  [STOP 1]
Ghi `07-decision-report.md`: TL;DR · Khuyến nghị (GO/GO with revisions/NO-GO) · Chốt điểm chính · ⛔ BLOCKERS · 🎯 KPI gates · ⚠️ Rủi ro · ❓ Câu hỏi cần CEO quyết.
→ Dừng. Đợi CEO: approve / revise / reject.

### Bước 6 — Execution Plan  [STOP 2]
Sau khi CEO approve. Ghi `08-execution-plan.md`: việc cụ thể, thứ tự, ai làm, thời hạn, KPI. Nếu task cần sinh tài liệu (HĐLĐ, JD, nội quy...) → dùng template phù hợp trong `00-Templates-Custom/` làm khung. Dừng đợi CEO duyệt.

### Bước 7 — Render tài liệu (tùy chọn)
Cần file Word/Excel → `vn_execute(task_folder)` render vào `03-Outputs/`. (File-only, chạy được trên subscription.) MVP có thể dừng ở `.md`.

## Router — chọn phòng theo brief

| Từ khóa | Triệu tập thêm |
|---|---|
| giá, doanh thu, ngân sách, chi phí, thuế, lợi nhuận | 03-finance |
| hợp đồng, pháp lý, giấy phép, tuân thủ, quảng cáo, bản quyền | 01-governance |
| tuyển, nhân sự, lương, JD, đào tạo nội bộ | 04-people |
| bán, sales, pipeline, chốt deal | 06-sales |
| marketing, thương hiệu, nội dung, quảng bá, social | 07-marketing |
| sản phẩm, tính năng, roadmap, công nghệ, app | 09-product-tech (+ 13-engineering, 14-product-design, 15-data nếu có pack) |
| khóa học, đào tạo, curriculum, học viên | 10-training |
| vận hành, quy trình, SOP, nhà cung cấp | 05-operations |
| chăm sóc KH, hỗ trợ, retention, NPS | 08-customer |
| tăng trưởng, scale, gọi vốn | 12-growth |
| báo cáo, KPI, dashboard | 11-reporting |

**Luôn có mặt:** 02-strategy + 11-reporting. Quyết định lớn → triệu tập đủ. Việc hẹp → 3-5 phòng (tiết kiệm token).

## Dùng template & văn bản pháp lý

- Khi cần sinh tài liệu nghiệp vụ (điều lệ, nội quy, HĐLĐ, JD, SOP, hợp đồng, BCTC...): tìm template phù hợp trong `00-Templates-Custom/<nhóm>/`, dùng làm khung, điền nội dung theo Brain + kết luận cuộc họp.
- Văn bản pháp lý: phòng `01-governance` cite `00-Brain/laws.md` + số hiệu văn bản (Luật DN 2020, BLLĐ 2019, Luật QC 16/2012, NĐ 13/2023...). KHÔNG kết luận pháp lý mà không cite.

## Nguyên tắc chung

- LUÔN tiếng Việt; format CEO-friendly (ngắn, TL;DR). Thuật ngữ quốc tế (OKR, ROI, CAC...) giữ tiếng Anh.
- LUÔN cite file Brain/template khi trích.
- KHÔNG bịa số liệu — thiếu thì hỏi CEO hoặc ghi "giả định".
- Tiết kiệm token: chỉ triệu tập phòng cần, đọc đúng Brain refs, output ngắn có cấu trúc.
- Đổi 1 dữ liệu trong Brain → các phòng phải điều chỉnh logic theo (giá trị cốt lõi của hệ thống).
- File-based state: dừng giữa chừng được, mở lại đọc `02-Tasks/<folder>/` để tiếp.

## Credits (giữ nguyên)

Phái sinh từ `andyluu98/vn-one-person-company` (Apache 2.0). Engine debate tham khảo
TradingAgents (Apache 2.0); vai trò tham khảo agency-agents (MIT); 192 template từ
MODORO Technology Corporation — Quốc MODORO (MIT, repo `modoro-digital/VietNam-Business-Builder`).
Giữ nguyên mọi credit này.
