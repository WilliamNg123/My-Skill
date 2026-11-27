# Bảng ánh xạ agent → skill (dùng ở Bước 3 của `SKILL.md`)

File này **không copy sang project đích**. Chỉ dùng lúc scaffold để điền `{{SKILLS_CODE_AGENT}}`, `{{SKILLS_RESEARCH}}`, `{{SKILLS_PEER_REVIEW}}`, `{{SKILLS_VERIFY}}`.

## Quy tắc chọn

1. **Chỉ chọn skill có thật trong phiên hiện tại.** Đối chiếu từng tên dưới đây với danh sách skill khả dụng (system-reminder). Không có thì bỏ, dùng fallback nếu bảng ghi, không đoán tên gần giống.
2. Lấy mọi dòng "Chung" của vai trò, cộng dòng của `DOMAIN` khớp. Mỗi agent giữ tối đa **7 skill** (`research` viết qua nhiều giai đoạn nên cần nhiều nhất; các agent khác thường 2–5).
3. Mỗi skill viết một bullet: `- \`tên-skill\` — dùng khi nào; giới hạn`. Cột "Bullet điền vào" đã viết sẵn, chỉ bỏ tên không khả dụng. Giữ nguyên phần giới hạn. Khi chép vào agent, bỏ cặp ` bọc ngoài ô và dấu `\` trước các backtick bên trong.
4. Không có skill nào phù hợp thì ghi đúng câu: `- Không có skill phù hợp trong phiên lúc scaffold; khi cần, liệt kê skill khả dụng rồi chọn.`
5. **Trước khi thêm skill ngoài bảng, đọc mô tả và phần đầu `SKILL.md` của nó.** Tên skill dễ gây hiểu nhầm (xem mục "Không gán"). Kiểm tra: nó làm đúng việc của vai trò không, có ghi/sửa file không, có cần công cụ hay dịch vụ riêng không, có gọi thêm subagent không.

## Vị trí file của skill (cho đường dự phòng)

Skill có thể nằm ở `~/.claude/skills/<tên>/SKILL.md`, `~/.claude/commands/<tên>.md` (file này có thể trỏ tiếp sang `~/.claude/shared-skills/<tên>/SKILL.md`), `<project>/.claude/skills/<tên>/SKILL.md`, hoặc trong thư mục plugin (skill dạng `plugin:skill`). Skill dựng sẵn của Claude Code (ví dụ `code-review`) không có file để đọc.

## Agent đọc & review code (`doc-notebook` / `doc-code`) → `{{SKILLS_CODE_AGENT}}`

| Khi | Bullet điền vào |
|---|---|
| Chung | `- \`code-review\` — khi được yêu cầu review code; truyền đường dẫn file làm target, mức \`low\`/\`medium\`; không dùng \`--fix\`, \`--comment\`, \`max\`, \`ultra\`` |
| Chung | `- \`code-archaeology\` — khi phải hiểu code lạ hoặc cũ; chỉ làm các bước đọc hiểu, không tạo, copy hay di chuyển file` |
| Có Python | `- \`python-env\` — khi cần xét phụ thuộc/môi trường; chỉ đọc và báo cáo, không tạo env, không cài gói` |
| Có nhiều ngôn ngữ (R/Python/Stata/Julia) | `- \`cross-language-check\` — chỉ khi agent mẹ yêu cầu đối chiếu kết quả bằng ngôn ngữ thứ hai; code thử đặt trong thư mục tạm` |
| `theory` | `- \`symbolic-check\` — khi code kiểm tra đẳng thức, đạo hàm, giới hạn bằng ký hiệu` |

## Agent `research` (viết bài) → `{{SKILLS_RESEARCH}}`

| Khi | Bullet điền vào |
|---|---|
| Chung | `- \`academic-research-skills:academic-paper\` — trước khi viết văn xuôi; chọn đúng mode nhẹ: \`outline-only\` (cấu trúc section), \`lit-review\` (Related Work), \`citation-check\` (rà bibliography), \`revision-coach\` (diễn giải phản biện); không chạy \`full\` hay cả pipeline. Fallback: \`anthropic-skills:academic-research-writer\`` |
| Chung (LaTeX) | `- \`latex\` — viết và build file \`.tex\`. Fallback: \`latex-document-skill\`` |
| Chung (LaTeX) | `- \`latex-polish\` — sau khi build sạch, soi lỗi dàn trang trên PDF` |
| Chung | `- \`avoid-ai-writing\` — mode \`edit\` trên đúng file vừa viết, trước khi coi văn xuôi là bản cuối; đây là sửa văn phong, không dùng để né công cụ phát hiện AI` |
| Có sơ đồ (thường `ml`) | `- \`tikz-academic\` — thiết kế và vẽ mới sơ đồ kiến trúc, pipeline` |
| Có sơ đồ | `- \`tikz\` — chỉ để sửa nhãn/mũi tên chồng lấn trên sơ đồ đã có` |
| `ml` / `stats`, hình số liệu | `- \`dataviz\` — trước khi viết code vẽ biểu đồ kết quả` |
| `stats` | `- \`causal-design\` — khi viết/rà chiến lược nhận dạng của nghiên cứu quan sát` |
| `theory` | `- \`math-proof\` — dựng hoặc hoàn thiện chứng minh` |
| `theory` | `- \`verify-math\` — kiểm chứng mọi kết quả toán tự viết trước khi khẳng định` |
| `theory` | `- \`proof-readability\` — làm rõ trình bày của chứng minh đã đúng` |
| `qual` | `- \`methodology-skills\` — khi mô tả thiết kế và phân tích định tính` |
| `reproduce` / `extend`, có PDF dài | `- \`split-pdf\` — đọc kỹ bài gốc` |

Khi vượt 7 skill, bỏ theo thứ tự: `split-pdf`, `tikz`, `proof-readability`, `latex-polish`.

## Agent `peer-review` → `{{SKILLS_PEER_REVIEW}}`

| Khi | Bullet điền vào |
|---|---|
| Chung | `- \`academic-research-skills:academic-paper-reviewer\` — lấy tiêu chí review; mode \`quick\` hoặc \`methodology-focus\`, không chạy \`full\` nếu agent mẹ không yêu cầu` |
| Chung (LaTeX) | `- \`proofread\` — checklist ngôn ngữ, ký hiệu, trích dẫn, nhất quán` |
| Chung | `- \`devils-advocate\` — thử bác giả định và claim chính` |
| Chung | `- \`avoid-ai-writing\` — chỉ mode \`detect\` khi nghi văn xuôi máy móc` |
| `stats` | `- \`causal-design\` — soi giả định nhận dạng` |
| `theory` | `- \`verify-math\` — kiểm chứng claim toán; script thử đặt trong thư mục tạm` |

## Agent `verify-workflow` → `{{SKILLS_VERIFY}}`

| Khi | Bullet điền vào |
|---|---|
| Chung (LaTeX) | `- \`latex-diff\` — so bản trước/sau vòng review cuối; cần CLI \`latexdiff-agent\`, không có thì dùng \`git diff\` hoặc \`diff\`` |
| Chung (LaTeX) | `- \`latex-polish\` — soi PDF cuối; chỉ báo cáo, không áp bản sửa` |
| Chung | `- \`proofread\` — regression check ngôn ngữ và trích dẫn` |
| `theory` | `- \`verify-math\` — kiểm lại kết quả toán đã sửa` |

## Không gán (tên dễ gây hiểu nhầm)

| Skill | Thực tế làm gì | Vì sao không gán |
|---|---|---|
| `method-audit` | so sánh cách thu thập dữ liệu giữa nhiều paper | không phải review phương pháp của bài mình; chỉ dùng khi tổng quan literature |
| `replication-audit` | đối chiếu claim trong literature với các nghiên cứu lặp lại | không phải kiểm tra tái lập của project |
| `numerical-check` | thử phản ví dụ cho claim toán | không phải so số trong bài với output; với `theory` đã được `verify-math` gọi |
| `latex-health-check` | compile mọi project và tự sửa | ghi file, vượt phạm vi một bài |
| `docs-consistency` | rà tài liệu của repo/hạ tầng | không phải rà bài báo |
| `bib-coverage` | đối chiếu `.bib` với thư viện Paperpile | cần dịch vụ riêng; chỉ thêm khi người dùng dùng Paperpile |
| `pre-submission-report` | cổng nộp bài, gọi nhiều agent và skill | người dùng tự gọi khi sắp nộp, không gán cho agent |
| `simplify` | tự áp bản sửa code | trái vai trò chỉ đọc |

## Ghi chú

- Tên skill ở bảng lấy từ một máy cụ thể; máy khác có thể không có. Luôn áp quy tắc 1.
- Thêm skill mới (ví dụ sau khi cài plugin) thì sửa file này, không sửa template agent.
