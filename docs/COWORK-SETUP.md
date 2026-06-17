# Chạy Subscription Mode trên Claude Cowork

> Skill `vn-business-os-subscription` chạy được trên cả Claude Code và Cowork.
> Khác biệt duy nhất: **đường ghi file vào vault Obsidian.**

## Vì sao có khác biệt

- **Claude Code** (terminal/IDE): có sẵn công cụ Read/Write/Edit + Bash → ghi thẳng vào vault. Không cần cấu hình gì thêm. ✅
- **Cowork** (Claude Desktop): KHÔNG có Write tích hợp như Claude Code. Cần một "đường" ghi file. Reasoning 12 phòng ban thì chạy bình thường (nằm trong lượt agent, không chạm timeout 60s), nhưng phải có cách ghi `.md` xuống vault.

## 2 cách bật đường ghi file trên Cowork

### Cách A — Obsidian CLI + plugin obsidian-skills (khuyến nghị)
Đây là cách đã tài liệu hóa trong hướng dẫn cài đặt Claude Code × Obsidian:
1. Obsidian ≥ 1.12.7, bật **Command line interface** trong Settings → General.
2. Cài plugin `obsidian@obsidian-skills` (marketplace `kepano/obsidian-skills`).
3. Cowork dùng `obsidian` CLI để đọc/ghi vault.

### Cách B — Filesystem MCP
1. Thêm một filesystem MCP server vào Claude Desktop config, trỏ vào thư mục vault.
2. Restart Claude Desktop.
3. Cowork dùng filesystem MCP để ghi `.md`.

## ⚠️ Bắt buộc test trước khi dùng cho lớp dạy

Chưa xác nhận 100% Cowork ghi vault tới đâu trên từng máy. **Phải test thật:**

- [ ] Mở Cowork, kích hoạt skill với 1 brief đơn giản.
- [ ] Kiểm tra agent có tạo được `02-Tasks/<slug>/00-brief.md` trong vault không.
- [ ] Chạy đủ tới `07-decision-report.md`.
- [ ] Nếu ghi được → học viên dùng Cowork OK. Nếu không → bổ sung Cách A hoặc B vào hướng dẫn cài cho học viên.

> Mỗi MCP tool call trên Cowork có giới hạn 60s. Skill này chỉ dùng thao tác file (<1s/lần)
> nên không chạm giới hạn. Phần "nặng" (debate) là suy luận trong lượt agent, không bị giới hạn 60s.
