# My-Skill

Các skill cá nhân cho [Claude Code](https://claude.com/claude-code).

| Skill | Công dụng |
|---|---|
| [`new-paper-project`](new-paper-project/SKILL.md) | Dựng thư mục `.claude/` cho một dự án nghiên cứu / viết bài mới |

## new-paper-project

Dựng bộ `.claude/` cho dự án tái hiện bài báo, ý tưởng mới hoặc mở rộng công trình có sẵn, thuộc các lĩnh vực ML/DL, thống kê/kinh tế lượng, lý thuyết/toán, định tính hay lĩnh vực khác.

Skill tạo ra:

- `CLAUDE.md`, `CLAUDE.local.md` và `rules/` tách theo chủ đề;
- 4 agent: `research`, `peer-review`, `verify-workflow` và một agent đọc code (`doc-notebook` hoặc `doc-code`);
- `memory/` (quyết định bền vững) và `progress/` (nhật ký theo ngày);
- quy ước thí nghiệm theo tag/seed, chỉ khi dự án có chạy thí nghiệm;
- `settings.json` và hook quanh auto-compact.

### Cài đặt

Chép thư mục `new-paper-project` vào thư mục skill của user.

macOS, Linux, Git Bash:

```bash
git clone https://github.com/WilliamNg123/My-Skill.git
mkdir -p ~/.claude/skills
cp -r My-Skill/new-paper-project ~/.claude/skills/
```

Windows PowerShell:

```powershell
git clone https://github.com/WilliamNg123/My-Skill.git
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Copy-Item -Recurse My-Skill\new-paper-project "$HOME\.claude\skills\"
```

Nếu đã có bản cũ ở đích, xoá hoặc đổi tên bản đó trước khi chép. Sau đó mở phiên Claude Code mới.

### Sử dụng

Mở Claude Code trong thư mục dự án mới và gõ:

```
/new-paper-project
```

Skill hỏi thông tin dự án (loại, lĩnh vực, bài toán, dữ liệu, phương pháp, cách đánh giá, dạng code), chọn skill cho từng agent rồi mới tạo file. Skill không ghi đè `.claude/` đã có nếu chưa được đồng ý, và không tự commit/push.

### Cấu trúc

```
new-paper-project/
├── SKILL.md              quy trình scaffold
└── templates/
    ├── PLACEHOLDERS.md   bảng biến dùng trong template
    ├── SKILL-MAP.md      ánh xạ agent → skill
    ├── agents/           các agent
    ├── rules/            rule theo chủ đề
    ├── skills/           skill đi kèm dự án
    ├── hooks/            hook PreCompact / SessionStart
    ├── memory/
    ├── progress/
    └── ...               CLAUDE.md, CLAUDE.local.md, settings.json
```

### Yêu cầu

- Claude Code.
- Python để chạy hook.
- Các skill trong `templates/SKILL-MAP.md` là tuỳ chọn và **không** nằm trong repo này. Khi scaffold, chỉ skill đang có trong phiên mới được gán cho agent.

### Trạng thái

Template đã được dựng thử bằng một script render riêng với vài cấu hình. Chưa chạy thử trọn vẹn `/new-paper-project` trên một dự án thật, và chưa kiểm chứng việc agent được tạo ra gọi skill khi chạy như subagent.

Nội dung viết bằng tiếng Việt, giữ thuật ngữ kỹ thuật tiếng Anh.
