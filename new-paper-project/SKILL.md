---
name: new-paper-project
description: Scaffold a .claude/ governance directory (CLAUDE.md, rules/, agents/, memory/, progress/, skills/, settings.json, hooks/) for ANY new research / paper-writing project — reproduction of a published paper, an original idea, or an extension — in any domain (ML/DL, statistics/econometrics, theory/math, qualitative/survey, other). Sets up a multi-agent research → peer-review → verify-workflow pipeline plus a code-reading agent, each pointed at the skills that fit its role, together with progress logging, project memory, an optional seed/tag experiment convention and compaction-safety hooks. Use whenever the user wants to start a new research or paper repo, set up Claude Code governance for a new project, or says things like "tạo .claude cho project mới", "set up agents for this new paper", "scaffold my new repo like <X>", "đóng gói quy trình .claude cho đề tài khác".
---

# New Paper Project — scaffold `.claude/` cho mọi dự án nghiên cứu / viết bài

Skill này đóng gói một bộ `.claude/` đã dùng thật qua nhiều project (viết bài, nhiều vòng peer-review, nhiều lần sửa pipeline). Bộ này gồm:

- 4 agent: `research` → `peer-review` → `verify-workflow`, cộng một agent đọc và review code (`doc-notebook` hoặc `doc-code`). Mỗi agent được phân bổ các skill hợp vai trò.
- Rule tách thành file nhỏ theo chủ đề.
- `memory/` lưu quyết định bền vững, `progress/` lưu nhật ký theo ngày.
- Một quy ước thí nghiệm tag/seed (rule ngắn luôn nạp + skill chi tiết nạp khi cần), chỉ tạo khi project có chạy thí nghiệm.
- Hook an toàn quanh auto-compact.

Mục tiêu là dựng lại đúng **hình dạng quy trình** cho bất kỳ đề tài nào, với **nội dung của chính project đó**. Không hard-code tên dataset, model, metric, đường dẫn hay công cụ của bất kỳ project cụ thể nào, kể cả project đã sinh ra skill này.

## Khi nào dùng

Người dùng bắt đầu một project nghiên cứu hoặc viết bài, ở bất kỳ dạng nào:

- tái hiện bài báo gốc (reproduce);
- ý tưởng mới hoàn toàn (original);
- mở rộng một công trình có sẵn (extend).

Lĩnh vực nào cũng được: ML/DL, thống kê/kinh tế lượng, lý thuyết/toán, định tính/khảo sát, hay lĩnh vực khác. Người dùng muốn có sẵn bộ governance ngay từ đầu.

## Quy trình

### Bước 1 — Xác nhận project đích

Xác định thư mục đích: thư mục làm việc hiện tại, hoặc đường dẫn người dùng chỉ định. Kiểm tra `<project>/.claude/` đã có chưa.

- **Chưa có:** tạo mới toàn bộ.
- **Đã có:** dừng lại và hỏi người dùng chọn một trong hai cách. Không tự ý ghi đè.
  - **Merge:** chỉ thêm file còn thiếu. File đã có thì liệt kê ra, không đụng vào.
  - **Ghi đè toàn bộ.**

### Bước 2 — Hỏi người dùng (một lượt, gộp câu hỏi)

Đây là phần không suy ra được, nên phải hỏi. Gộp thành 2–3 nhóm AskUserQuestion hoặc một đoạn hỏi tự do. Với mỗi câu, đề xuất sẵn một giá trị mặc định để người dùng chỉ cần trả lời "ok".

**Bắt buộc:**

1. **Loại project** (`PROJECT_KIND`): `reproduce` / `original` / `extend`.
   - `reproduce` hoặc `extend`: hỏi tên bài gốc, file PDF nếu có, các RQ của bài gốc, RQ nào phải bỏ và vì sao.
   - `original`: RQ có thể chưa chốt. Khi đó ghi "chưa chốt"; agent `research` sẽ phải hỏi lại trước khi viết Introduction.
2. **Lĩnh vực** (`DOMAIN`): `ml` / `stats` / `theory` / `qual` / `other`. Lựa chọn này quyết định:
   - các khối điều kiện trong rule đánh giá, rule style code và các agent (`other` chỉ giữ phần chung);
   - danh sách skill gợi ý cho từng agent (xem `templates/SKILL-MAP.md`).
3. **Tên đề tài** và **bài toán**, mô tả trong một câu (đầu vào → đầu ra, hoặc câu hỏi cần trả lời).
4. **Dữ liệu**:
   - tên, nguồn, có public không, đường dẫn trong repo;
   - split hoặc phiên bản cố định, nếu có.
   - Project lý thuyết thuần thì ghi "không có dữ liệu".
5. **Phương pháp**:
   - baseline hoặc phương pháp so sánh;
   - tên phương pháp đề xuất (có thể "chưa đặt tên") và ý tưởng chính trong 1–2 câu.
6. **Quy trình đánh giá** và **metric/tiêu chí chính**.
   - Người dùng chưa chắc thì ghi "chưa chốt"; agent `research` sẽ hỏi lại.
   - Không áp một quy trình mặc định.
7. **Dạng code chính**: notebook (`.ipynb`), script (`.py`/`.R`/`.do`/`.jl`...), hoặc không có code. Kèm theo:
   - file chính;
   - có thư mục script sinh notebook không;
   - lệnh Python dùng trên máy này (`PYTHON_CMD`, không kèm cờ, ví dụ `python`, `py -3`);
   - ngôn ngữ lập trình dùng, bài có sơ đồ cần vẽ không, định dạng bài (mặc định LaTeX). Dùng để chọn skill ở bước 3.
8. **Nguồn sự thật cho số liệu** (`RESULTS_SOURCE`): một file (ví dụ `RESULTS.md`, `results/summary.json`) hoặc output của notebook/script.
   - Hỏi thêm có cần skill phụ `cap-nhat-ket-qua` không. Chỉ cần khi số liệu phải đồng bộ ra nhiều nơi.

**Tuỳ chọn** (đề xuất mặc định, người dùng có thể bỏ qua):

9. **Có chạy thí nghiệm lặp nhiều lần không** (`HAS_EXPERIMENT_RUNS`): huấn luyện, mô phỏng, bootstrap... Mặc định là `có` khi `DOMAIN = ml`.
   - Nếu có thì hỏi:
     - bộ seed (`SEED_LIST`, mặc định `42, 123, 2024`);
     - nhóm tag (`TAG_GROUPS`; có thể để trống, sẽ thêm khi cần);
     - tag baseline (`BASELINE_TAG`);
     - có run mốc lịch sử cần bảo vệ không (`FROZEN_RUN`).
10. **Ngôn ngữ giao tiếp**, mặc định tiếng Việt kèm thuật ngữ kỹ thuật tiếng Anh. Phải xác nhận lại.
11. **Git**: tự kiểm tra thư mục có phải git repo không (`HAS_GIT`). Có thì hỏi nhánh chính, remote, có đưa `.claude/` vào `.gitignore` không.
12. **Quy tắc riêng khác** (`EXTRA_RULES`) và **ghi chú máy** (`LOCAL_NOTES`), ví dụ OS, GPU, chỗ lưu dữ liệu lớn.
    - Luôn giữ hai quy tắc nền: không commit/push khi chưa được yêu cầu, không lưu secret trong `.claude/`.

### Bước 3 — Chọn skill cho từng agent

Đọc `templates/SKILL-MAP.md` và làm theo "Quy tắc chọn" trong đó. Với mỗi agent (đọc code, `research`, `peer-review`, `verify-workflow`):

1. Lấy các dòng "Chung" của vai trò, cộng các dòng khớp `DOMAIN` và điều kiện của project (LaTeX, Python, nhiều ngôn ngữ, sơ đồ, bài gốc có PDF).
2. **Đối chiếu với danh sách skill thật của phiên hiện tại**, tức danh sách trong system-reminder. Chỉ giữ tên có thật, tuyệt đối không bịa tên skill.
3. Tối đa 7 skill mỗi agent, dùng nguyên bullet trong bảng (giữ phần giới hạn). Skill ưu tiên không có thì dùng fallback có thật.
4. Không có skill nào phù hợp thì ghi đúng câu: `- Không có skill phù hợp trong phiên lúc scaffold; khi cần, liệt kê skill khả dụng rồi chọn.`
5. Điền kết quả vào `{{SKILLS_CODE_AGENT}}`, `{{SKILLS_RESEARCH}}`, `{{SKILLS_PEER_REVIEW}}`, `{{SKILLS_VERIFY}}`.

Định dạng bài không phải LaTeX: bỏ các dòng "Chung (LaTeX)", thêm skill đúng định dạng nếu có (ví dụ `docx`), và sửa các chỗ nhắc LaTeX trong `research.md` đã sinh.

### Bước 4 — Scaffold

Đọc từng file `.tmpl` trong `templates/` (cùng thư mục với `SKILL.md` này). Với mỗi file:

1. Thay placeholder `{{TEN_BIEN}}`.
2. Xử lý khối điều kiện `{{#if X}}…{{else}}…{{/if}}` (có lồng nhau): giữ nhánh đúng, xoá cú pháp điều kiện.
3. Ghi ra `<project>/.claude/<đường dẫn tương ứng>`, bỏ đuôi `.tmpl`.

Bảng placeholder đầy đủ nằm trong `templates/PLACEHOLDERS.md`. Giá trị điền vào dòng `description: '...'` của frontmatter phải đổi `'` thành `''`.

Thứ tự:

1. `CLAUDE.md.tmpl` → `.claude/CLAUDE.md`
2. `CLAUDE.local.md.tmpl` → `.claude/CLAUDE.local.md`
3. `rules/*.tmpl` → `.claude/rules/*.md`. Có 4 file luôn tạo. Khi `HAS_EXPERIMENT_RUNS`, tạo thêm **cả hai**: `rules/quy-uoc-thi-nghiem.md` và `skills/quy-uoc-thi-nghiem/SKILL.md`.
4. Agent → `.claude/agents/*.md`:
   - `research`, `peer-review`, `verify-workflow`;
   - agent đọc code: `doc-notebook.md.tmpl` nếu code là notebook, `doc-code.md.tmpl` nếu code là script. Tên file khớp `AGENT_CODE_NAME`.
   - Không có code thì vẫn tạo `doc-code` để đọc tài liệu/dữ liệu, hoặc bỏ agent này, xoá các chỗ nhắc tới nó và ghi rõ là đã bỏ.
5. `memory/MEMORY.md.tmpl` → `.claude/memory/MEMORY.md`
6. `progress/INDEX.md.tmpl` → `.claude/progress/INDEX.md`, rồi `progress/khoi-tao-claude.md.tmpl` → `.claude/progress/<TODAY_DATE>-khoi-tao-claude.md` (viết file này sau cùng, để liệt kê đúng file đã tạo).
7. **Chỉ khi** `HAS_RESULTS_SKILL`: `skills/cap-nhat-ket-qua/SKILL.md.tmpl` → `.claude/skills/cap-nhat-ket-qua/SKILL.md`.
8. `settings.json.tmpl` → `.claude/settings.json`:
   - Điền `PROJECT_ROOT_ABS` (dùng forward-slash), `PYTHON_CMD_EXE`, `PYTHON_CMD_ARGS`.
   - Hook nhắc notebook nằm trong khối `CODE_TYPE_NOTEBOOK`.
   - Không đặt `autoCompactWindow`: để Claude Code tự chọn mức compact.
9. `hooks/*.py.tmpl` → `.claude/hooks/*.py`. Copy nguyên bản, vì hai script này đã tổng quát.

`templates/PLACEHOLDERS.md` và `templates/SKILL-MAP.md` là tài liệu cho skill này, **không copy** sang project đích.

Kiểm tra trước khi báo cáo:

- không còn chuỗi `{{` trong các file vừa tạo;
- `settings.json` parse được JSON;
- frontmatter của mỗi agent và skill parse được YAML;
- mọi `@import` trong `CLAUDE.md` trỏ tới file có thật;
- mọi tên skill trong các agent nằm trong danh sách skill của phiên.

Nếu project dùng git, hỏi người dùng có thêm `.claude/` vào `.gitignore` không. Không tự quyết.

### Bước 5 — Báo cáo lại

- Liệt kê file đã tạo, kèm đường dẫn đầy đủ.
- Nêu phần **bị bỏ** và vì sao. Ví dụ: không tạo `quy-uoc-thi-nghiem.md` vì project không chạy thí nghiệm; dùng `doc-code` vì code là `.py`.
- Liệt kê skill đã gán cho từng agent, và skill nào trong SKILL-MAP không có trong phiên.
- Nhắc mở phiên Claude Code mới trong project để nạp agent, hook và `@import`.
- Nhắc hai quy tắc nền: không commit/push, không lưu secret trong `.claude/`.

### Bước 6 — Không tự commit/push

Không commit hoặc push gì ở project đích, trừ khi người dùng yêu cầu rõ.

## Nguyên tắc tổng quát hoá (áp dụng khi điền template)

- **Giữ hình dạng quy trình:**
  - `research` viết → `peer-review` phản biện bằng mã Rx, tối đa 3 vòng → `verify-workflow` xác nhận đã đóng thật và rút kinh nghiệm quy trình.
  - Agent đọc code đứng ngoài, hỗ trợ cả ba.
  - Rule tách file, nạp qua `@import`.
  - `memory/` tách khỏi `progress/`.
  - Hook PreCompact/SessionStart.
- **Không bịa nội dung.** Mọi nội dung cụ thể lấy từ câu trả lời ở bước 2: tên dataset, phương pháp, metric, đường dẫn, quy trình. Không copy nguyên văn các ví dụ trong template hay trong `PLACEHOLDERS.md`.
- **Chỉ giữ khối hợp lĩnh vực.** Bỏ hẳn các khối điều kiện không áp dụng: không để quy tắc ML (test set, SMOTE, cuDNN) trong project kinh tế lượng, không để quy tắc định tính trong project ML.
- **Nguyên tắc học thuật nền** giữ cho mọi lĩnh vực:
  - báo số thật kể cả khi phương pháp đề xuất thua;
  - không làm tròn có lợi;
  - không giấu kết quả bất lợi;
  - nêu rõ mọi sai lệch có chủ ý so với bài gốc hoặc quy trình chuẩn.
- **Quy ước thí nghiệm là khung chung.** Phần đặc thù (nhóm tag, run mốc, cách tính metric) do người dùng điền, hoặc để agent hỏi khi phát sinh.
- **Một nguồn sự thật.** Quy trình đánh giá chỉ ghi trong `rules/danh-gia-mo-hinh.md`, số liệu chỉ nằm ở `RESULTS_SOURCE`. Agent và `CLAUDE.md` trỏ tới, không chép lại, để không lệch nhau khi quy trình đổi.
- **File luôn nạp phải gọn.** Quy trình dài đặt trong skill nạp khi cần; rule chỉ giữ điều kiện bắt buộc nạp và điều cấm.
- **Cách agent dùng skill:**
  - Agent chỉ được tham chiếu skill có thật trong phiên lúc scaffold.
  - Cả bốn agent có `Skill` trong `tools:`. Agent chỉ đọc không có `Write`/`Edit`, nhưng `Bash` vẫn ghi được file, nên template ghi rõ phạm vi của agent thắng hướng dẫn của skill.
  - Skill được gọi khi cần, không preload bằng field `skills:` (tốn context).
  - Subagent có `Skill` trong `tools:` thì gọi được skill theo tài liệu sub-agents của Claude Code `[UNVERIFIED — chưa chạy thử với agent đã scaffold]`; template có đường dự phòng là đọc file của skill.
  - Subagent trong template không gọi agent khác: agent mẹ chuyển báo cáo của agent đọc code vào prompt.
- **Dùng skill ở mức nhẹ.** Dùng skill học thuật lớn, như `academic-research-skills`, ở mode nhẹ theo đúng tác vụ, không kích hoạt cả pipeline cho mỗi thao tác nhỏ. Agent của project vẫn là nơi trực tiếp viết và phản biện.
- **Không lưu mật khẩu/API key/token** trong bất kỳ file nào được scaffold.
