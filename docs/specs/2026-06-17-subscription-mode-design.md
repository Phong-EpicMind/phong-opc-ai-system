# Design Spec — Subscription Mode (skill-driven)

> Branch: `subscription-mode` · Ngày: 2026-06-17 · Trạng thái: CHỜ CEO DUYỆT
> Mục tiêu MVP (P0). Các hạng mục P1+ (i18n, template repo, chuẩn OSS đầy đủ) nằm ngoài phạm vi spec này.

## 1. Vấn đề

Bản gốc (`vn-business-os`) định vị "chạy qua subscription, không cần API key" nhưng thực tế:

- **Gãy trên Claude Code:** MCP sampling (`create_message`) trả lỗi `Method not found` — Claude Code không hỗ trợ sampling. Mọi tool gọi LLM (`vn_run`, `vn_meeting`) đều fail.
- **Gãy trên Cowork:** task nặng (`vn_meeting` 60-180s, 30-40 LLM calls) vượt timeout 60s/tool-call.
- **Tốn token khủng:** 1 task complex ≈ 30-40 sampling calls. Pro plan ≈ 45 msg/5h → ~1 task/5h. Không dùng được thực tế.

Nguyên nhân gốc: **engine debate gọi LLM bên trong Python** (router → gap → questions → research → perspectives ×N → Pro/Con 2-3 vòng → synthesizer → translator → citation validator), mỗi call dump lại toàn bộ Brain (8 sections) + transcript.

## 2. Mục tiêu MVP

1. Chạy thật trên **Claude Code Pro/Max** (và Cowork) **không cần API key, không sampling**.
2. **Cắt token mạnh:** từ 30-40 LLM calls/task xuống còn ~1 lượt agent.
3. Giữ giá trị cốt lõi: 12 phòng ban debate đa chiều → decision report → execution plan → render `.docx/.xlsx`, mọi thứ lưu Obsidian vault.
4. Không phá bản gốc: engine Python cũ **giữ nguyên** cho người có API key (path "power mode").

## 3. Nguyên tắc kiến trúc

> **Không một dòng Python nào gọi LLM. Toàn bộ reasoning do agent (Claude Code/Cowork) thực hiện trong lượt của nó.**

Vì reasoning nằm trong lượt agent (không phải callback qua MCP, không phải LLM call trong Python):
- Không bao giờ chạm `Method not found` (không dùng sampling).
- Không chạm timeout 60s của Cowork (mỗi MCP tool chỉ là thao tác file <1s; reasoning không bị giới hạn này).

## 4. Thành phần

### 4.1 MCP tools mới (LLM-free) — module `core/subscription/`

| Tool | Input | Output | LLM? |
|---|---|---|---|
| `vn_status` | vault | Brain summary (giữ nguyên bản gốc) | Không |
| `vn_scaffold_task` | brief, vault | tạo task folder + `00-brief.md`; trả về task_folder + danh sách phòng ban (router rule-based keyword) | Không |
| `vn_get_context` | task_folder | Brain (lọc theo phòng) + system prompt từng phòng + template áp dụng | Không |
| `vn_search` | query | Tavily passthrough (chỉ gọi API search, không LLM) | Không |
| `vn_render` | task_folder, doc_spec | render markdown/struct → `.docx/.xlsx` vào `03-Outputs/` (tái dùng renderer cũ) | Không |

### 4.2 Skill viết lại — `adapters/claude-code/skill.md`

Điều phối luồng, agent tự làm phần reasoning:

```
1. vn_scaffold_task(brief, vault) → task_folder + phòng ban liên quan
2. Agent đọc brief + Brain → hỏi CEO clarification trong chat (ghi 03-clarification.md để lưu vết)
3. (nếu cần) vn_search → data luật/đối thủ → 03b-research.md
4. Agent tự đóng vai từng phòng (LEAN: 1 lượt/phòng, có cấu trúc) → 04-meeting-perspectives.md
5. Agent tổng hợp → 07-decision-report.md   [STOP 1 — CEO duyệt]
6. CEO duyệt → 08-execution-plan.md          [STOP 2 — CEO duyệt]
7. vn_render → .docx/.xlsx vào 03-Outputs/
```

## 5. Cắt token — các đòn cụ thể

1. **Skill-driven 1 lượt** thay 30-40 round-trip (giảm ~80-90% calls).
2. **Lọc Brain theo `required_refs`** của từng phòng (đã có metadata, chưa tận dụng) — không dump cả 8 section.
3. **LEAN mode mặc định:** 1 vòng debate thay vì 2-3 vòng Pro/Con.
4. **Output ngắn, có cấu trúc** theo format mỗi agent (đã định nghĩa sẵn trong agent prompts).
5. **(Khi chạy qua API) prompt caching** cho system prompt + Brain — ngoài phạm vi MVP, ghi nhận sau.

## 6. Tương thích & phụ thuộc

- **Claude Code:** chạy ngay (có sẵn Read/Write/Edit/Bash để ghi vault). Đã test thủ công 2026-06-17, OK.
- **Cowork:** chạy được VỚI ĐIỀU KIỆN máy có đường ghi vault (Obsidian CLI + obsidian-skills, hoặc filesystem MCP). **PHẢI test thật trên Cowork trước khi dùng cho lớp dạy** — chưa xác nhận.

## 7. Tuân thủ pháp lý (mang theo khi tách repo riêng sau này)

- Code: Apache 2.0 (andyluu98) — giữ LICENSE + NOTICE + ghi rõ file đã sửa.
- Template: MIT (MODORO Technology Corporation — Quốc MODORO) — giữ copyright + text MIT.
- Engine pattern: TradingAgents (Apache 2.0); vai trò: agency-agents (MIT) — giữ trong NOTICE.
- Branch này KHÔNG xóa credit nào của bản gốc.

## 8. Ngoài phạm vi MVP (làm sau)

- i18n / đa quốc gia (tách compliance pack theo nước)
- Template repo + "Use this template"
- Chuẩn OSS đầy đủ (CI/CD, semver, CONTRIBUTING, SECURITY.md, issue templates)
- README song ngữ + demo GIF/video
- Thay bộ template MODORO bằng template clean-room Phong tự sở hữu

## 9. Cách kiểm thử

- Giữ 261 test bản gốc xanh (không phá engine cũ).
- Test mới cho các tool LLM-free (`vn_scaffold_task`, `vn_get_context`, `vn_render`): pure function, dễ test, không cần LLM.
- Test end-to-end thủ công: 1 brief thật → đủ file trong `02-Tasks/` → render `.docx`.

## 10. Quyết định CEO (2026-06-17) — đã chốt

1. **Tên branch:** giữ `subscription-mode`. ✅
2. **Render `.docx/.xlsx`:** KHÔNG cần cho MVP. Giai đoạn dạy đầu chỉ cần file `.md` trong vault là đủ. → **Bỏ `vn_render` khỏi MVP.**
3. **2 path:** (CEO giao em quyết) → **Giữ song song.** Engine Python cũ giữ nguyên cho power-mode (API key); skill-driven là path chính cho subscription. Không xóa gì.

### Tinh chỉnh kiến trúc theo quyết định trên

Vì (a) chỉ cần `.md` và (b) Claude Code đã có sẵn Read/Write/Bash, MVP **không cần viết thêm bất kỳ Python/MCP tool nào**. MVP = **một Skill tự chứa**:

- Gói sẵn định nghĩa 12 phòng ban (bản rút gọn của default-speaker mỗi phòng).
- Hướng dẫn agent điều phối: scaffold task folder → lean meeting (1 lượt/phòng) → `07-decision-report.md` (STOP 1) → `08-execution-plan.md` (STOP 2). Tất cả ghi `.md` vào vault.
- Router (chọn phòng) = chỉ dẫn trong skill, agent tự quyết theo brief. Không cần Python.
- Lọc Brain theo phòng = chỉ dẫn trong skill.

Lợi ích: học viên chỉ cài 1 skill, **không clone repo, không chạy Python, không MCP server, không API key.** Tiện lợi + token nhẹ nhất.

## 10b. Sửa hướng (2026-06-17, theo phản hồi CEO) — BẢN ĐẦY ĐỦ

CEO làm rõ: KHÔNG muốn bản rút gọn. Muốn **bản đầy đủ y bản gốc** (đủ vault scaffold, 15 phòng
prompt đầy đủ, 192 template, văn bản pháp lý), **chỉ đổi cơ chế vận hành** để chạy trên subscription.

Điều chỉnh:
- SKILL.md **không tự ôm bản phòng ban rút gọn nữa**. Thay vào đó: dùng `vn_onboard` (file-only, chạy
  được) tạo vault đầy đủ; agent **đọc prompt phòng ban ĐẦY ĐỦ từ `01-Departments/<mã>/agents/*.md`**.
- Tận dụng các MCP tool **file-only** (`vn_status`, `vn_onboard`, `vn_execute`) vốn KHÔNG gọi LLM nên
  vẫn chạy trên Claude Code. Chỉ thay phần LLM (`vn_run`/`vn_meeting`) bằng suy luận của agent.
- **Đổ 192 template** (`templates-vn/` → `00-Templates-Custom/`) vào vault để hiện trong Obsidian + dùng được.
  Kèm `_LICENSE-MODORO.md` (MIT).
- Render `.docx/.xlsx` qua `vn_execute` (file-only) thành tùy chọn; MVP có thể dừng ở `.md`.

→ Bản chất: giữ TRỌN tài sản, chỉ thay engine debate. Không còn là "bản nhẹ mất tính năng".

## 11. Build checklist (MVP)

- [ ] `skills/subscription-mode/SKILL.md` — skill tự chứa, hướng dẫn điều phối + 2 CEO stops
- [ ] Gói 12 phòng ban (rút gọn default-speaker: vai trò + chuyên môn + format phát biểu) vào skill (file kèm hoặc inline)
- [ ] Hướng dẫn router rule-based (keyword → phòng) trong skill
- [ ] Hướng dẫn lọc Brain theo `required_refs` từng phòng
- [ ] `docs/COWORK-SETUP.md` — điều kiện ghi vault trên Cowork (Obsidian CLI / filesystem MCP) + checklist test
- [ ] Test end-to-end thủ công trên Claude Code: 1 brief → đủ `.md` trong `02-Tasks/`
- [ ] (Chờ CEO) Test thật trên Cowork trước khi dùng cho lớp dạy
