# Bảng placeholder dùng trong `templates/*.tmpl`

Khi scaffold, thay toàn bộ các placeholder dạng `{{TEN_BIEN}}` bằng câu trả lời thật của người dùng ở Bước 2 của `SKILL.md`. Không để sót placeholder nào trong file thật được viết ra `.claude/`.

Ví dụ trong bảng chỉ để minh hoạ **định dạng**, cố ý lấy từ nhiều lĩnh vực khác nhau. Không copy nguyên văn vào project thật.

## Cú pháp điều kiện

- `{{#if X}}…{{/if}}`: giữ nội dung khi `X` có giá trị (chuỗi không rỗng, hoặc boolean đúng), ngược lại xoá cả khối.
- `{{#if X}}…{{else}}…{{/if}}`: giữ đúng một nhánh.
- Khối điều kiện có thể lồng nhau. Xử lý từ trong ra ngoài.
- Sau khi xử lý, xoá dòng trống thừa do khối bị bỏ để lại (tối đa một dòng trống liên tiếp).

## Thông tin đề tài

| Placeholder | Ý nghĩa | Ví dụ |
|---|---|---|
| `{{PROJECT_NAME}}` | Tên ngắn của project/đề tài | `Tác động của lương tối thiểu lên việc làm thanh niên` |
| `{{PROJECT_KIND}}` | `reproduce` / `original` / `extend` | `original` |
| `{{PROJECT_KIND_REPRODUCE}}`, `{{PROJECT_KIND_ORIGINAL}}`, `{{PROJECT_KIND_EXTEND}}` | Boolean suy từ `PROJECT_KIND`, chỉ dùng trong `{{#if}}` | `PROJECT_KIND_ORIGINAL` = đúng |
| `{{DOMAIN}}` | `ml` / `stats` / `theory` / `qual` / `other` | `stats` |
| `{{DOMAIN_ML}}`, `{{DOMAIN_STATS}}`, `{{DOMAIN_THEORY}}`, `{{DOMAIN_QUAL}}` | Boolean suy từ `DOMAIN`, chỉ dùng trong `{{#if}}`. `other` thì bốn biến này đều sai | `DOMAIN_STATS` = đúng |
| `{{DOMAIN_OTHER}}` | Boolean: đúng khi `DOMAIN = other` | sai |
| `{{PAPER_TITLE}}` | Bài gốc đang tái hiện/mở rộng. Với `original`: bỏ trống (khối điều kiện tự xử lý) | `Card & Krueger (1994), AER` |
| `{{PAPER_FILE}}` | Đường dẫn PDF bài gốc trong repo (nếu có) | `paper_goc/card1994.pdf` |
| `{{PROBLEM_STATEMENT}}` | Một câu: đầu vào → đầu ra, hoặc câu hỏi cần trả lời | `ước lượng tác động của tăng lương tối thiểu lên số giờ làm của lao động 16–24 tuổi` |
| `{{RQ_LIST}}` | Danh sách RQ (RQ1, RQ2...). `original` chưa chốt thì ghi `chưa chốt` | `RQ1 — ..., RQ2 — ...` |
| `{{RQ_DROPPED}}` | RQ nào bị bỏ và vì sao, hoặc "không RQ nào bị bỏ". Chỉ dùng khi reproduce/extend; để trống với `original` | `RQ3 — bỏ vì dữ liệu thay thế không có biến vùng` |

## Dữ liệu và phương pháp

| Placeholder | Ý nghĩa | Ví dụ |
|---|---|---|
| `{{DATASET_NAME}}` | Tên dữ liệu (hoặc `không có dữ liệu` với project lý thuyết thuần) | `Current Population Survey 2010–2019` |
| `{{DATASET_SOURCE}}` | Nguồn dữ liệu | `IPUMS-CPS` |
| `{{DATASET_PATH}}` | Đường dẫn local trong repo | `data/cps_extract.parquet` |
| `{{DATASET_PUBLIC}}` | Public hay cần tải riêng / bảo mật | `public, cần tải riêng (gitignore)` |
| `{{DATASET_SPLIT}}` | Split/phiên bản cố định nếu có, hoặc `không áp dụng` | `split cố định trong splits/*.json` |
| `{{BASELINE_MODELS}}` | Baseline / phương pháp so sánh | `OLS hai chiều cố định, synthetic control` |
| `{{PROPOSED_MODEL_NAME}}` | Tên phương pháp đề xuất (có thể `chưa đặt tên`) | `chưa đặt tên` |
| `{{PROPOSED_MODEL_IDEA}}` | Ý tưởng chính, 1–2 câu | `dùng DiD với điều trị so le và trọng số theo nhóm` |
| `{{EVAL_PROTOCOL}}` | Quy trình đánh giá/ước lượng cụ thể, hoặc `chưa chốt`. Chỉ điền vào `rules/danh-gia-mo-hinh.md` | `sai số chuẩn cụm theo bang, kiểm định pre-trend` |
| `{{MAIN_METRIC}}` | Metric/tiêu chí chính | `hệ số ATT kèm CI 95%` |

## Code và môi trường

| Placeholder | Ý nghĩa | Ví dụ |
|---|---|---|
| `{{CODE_TYPE}}` | `notebook` / `script` / `none` | `script` |
| `{{CODE_TYPE_NOTEBOOK}}` | Boolean: đúng khi `CODE_TYPE = notebook` | sai |
| `{{MAIN_CODE_FILES}}` | File/notebook chính | `analysis/main.R` |
| `{{SCRIPTS_DIR}}` | Thư mục script sinh notebook (nếu có), để trống nếu không | `_scripts/` |
| `{{AGENT_CODE_NAME}}` | `doc-notebook` nếu notebook, `doc-code` nếu script hoặc không có code | `doc-code` |
| `{{PYTHON_CMD}}` | Lệnh gọi Python trên máy này, không kèm cờ `-I -X utf8` (template tự thêm) | `python`, `python3`, `py -3` |
| `{{PYTHON_CMD_EXE}}` | Phần chương trình của `PYTHON_CMD` (dùng trong `settings.json`) | `py` |
| `{{PYTHON_CMD_ARGS}}` | Các tham số còn lại của `PYTHON_CMD`, viết thành phần tử JSON có dấu phẩy ở cuối; thường rỗng | `"-3", ` |
| `{{PROJECT_ROOT_ABS}}` | Đường dẫn tuyệt đối project đích (forward-slash, kể cả trên Windows) | `C:/Users/me/projects/minwage` |
| `{{LOCAL_NOTES}}` | Ghi chú riêng của máy (OS, GPU, nơi lưu dữ liệu lớn...). Không chứa secret | `- GPU 1 card; dữ liệu lớn để ngoài repo.` |

## Kết quả và thí nghiệm

| Placeholder | Ý nghĩa | Ví dụ |
|---|---|---|
| `{{RESULTS_SOURCE}}` | Nguồn sự thật cho số liệu: một file, hoặc mô tả output. Là đường dẫn thì bọc sẵn backtick trong giá trị | `results/summary.json` hoặc `output cell của notebook chính` |
| `{{HAS_RESULTS_SKILL}}` | Boolean: người dùng cần skill `cap-nhat-ket-qua` | sai |
| `{{HAS_EXPERIMENT_RUNS}}` | Boolean: có chạy thí nghiệm lặp nhiều lần (huấn luyện, mô phỏng, bootstrap...) | đúng |
| `{{SEED_LIST}}` | Bộ seed dùng chung | `42, 123, 2024` |
| `{{TAG_GROUPS}}` | Bảng nhóm tag (markdown) hoặc rỗng | `\| A \| thay đổi loss \|` |
| `{{BASELINE_TAG}}` | Tag baseline để so sánh nhiều seed | `base` |
| `{{FROZEN_RUN}}` | Run mốc lịch sử không được ghi đè (đường dẫn), hoặc rỗng | `runs/first_submission/` |

## Skill cho từng agent (Bước 3 của `SKILL.md`, xem `SKILL-MAP.md`)

Điền theo "Quy tắc chọn" trong `SKILL-MAP.md`. Mỗi placeholder là một danh sách bullet `- \`tên-skill\` — dùng khi nào`, chỉ gồm skill có thật trong phiên lúc scaffold. Không có skill phù hợp thì ghi đúng câu: `- Không có skill phù hợp trong phiên lúc scaffold; khi cần, liệt kê skill khả dụng rồi chọn.`

| Placeholder | Agent |
|---|---|
| `{{SKILLS_CODE_AGENT}}` | `doc-notebook` / `doc-code` |
| `{{SKILLS_RESEARCH}}` | `research` |
| `{{SKILLS_PEER_REVIEW}}` | `peer-review` |
| `{{SKILLS_VERIFY}}` | `verify-workflow` |

## Khác

| Placeholder | Ý nghĩa | Ví dụ |
|---|---|---|
| `{{COMM_LANGUAGE}}` | Ngôn ngữ giao tiếp | `Tiếng Việt, thuật ngữ kỹ thuật giữ tiếng Anh` |
| `{{MAIN_BRANCH}}` | Nhánh chính của repo | `main` |
| `{{HAS_GIT}}` | Boolean: thư mục đích là git repo | đúng |
| `{{GITHUB_REMOTE}}` | URL remote (nếu có) | `https://github.com/user/repo.git` |
| `{{EXTRA_RULES}}` | Quy tắc/gotcha riêng khác, dạng bullet | `- Không chạy lại bước tải dữ liệu (tốn 3 giờ).` |
| `{{CREATED_FILES}}` | Danh sách bullet các file thật đã tạo (dùng trong file progress khởi tạo) | `- .claude/CLAUDE.md` |
| `{{SKIPPED_ITEMS}}` | Phần bỏ qua và lý do, hoặc "không có" | `- không tạo quy-uoc-thi-nghiem vì không chạy thí nghiệm` |
| `{{OPEN_ITEMS}}` | Việc còn mở, ví dụ mục còn "chưa chốt" | `- chốt quy trình đánh giá` |
| `{{TODAY_DATE}}` | Ngày scaffold, `YYYY-MM-DD` | `2026-01-15` |

Các placeholder không áp dụng (ví dụ không có `{{PAPER_FILE}}`) thì ghi "chưa có" hoặc xoá dòng tương ứng trong file thật — không để lại chữ `{{...}}` trong sản phẩm cuối.
