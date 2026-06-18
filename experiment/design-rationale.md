# Experiment Design Rationale — GPT-4 zero-shot unit test cho hàm Java/Python ở complexity trung bình

Ngày: 2026-06-09 | GAP source: `SLR/gap-analysis.md`

> Baseline = **comparative chính** (vs test sinh viên) **+ threshold phụ** (sanity, Case 2 floor). Thứ tự derive: **Dataset (3D) → Metric (3E) → Threshold (3B) → Baseline (3A) → Pipeline (3C) → Hypothesis (5B) → Statistical Test (5B)**.

## Phân biệt 3 cặp hay nhầm (theo BƯỚC 3)
- **Baseline ≠ Threshold:** Baseline = *test sinh viên viết tay* (đối tượng so sánh). Threshold = *con số sanity* (vd ≥40% line cov).
- **Metric ≠ Threshold:** Metric = *cách đo* (line coverage by JaCoCo). Threshold = *mức đủ tốt* (≥40%).
- **Hypothesis ≠ RQ:** RQ là câu hỏi (xem `01_rq.md`). Hypothesis = phát biểu testable gồm Metric + Threshold + Statistical test (xem `hypotheses-draft.md`).

## Bảng Quyết định (7 yếu tố)

| # | Yếu tố | Giá trị | Nguồn gốc (evidence table cell) |
|---|------|---------|----------|
| 1 | **Dataset** | **Hàm Java + Python ở CC TRUNG BÌNH** (5 ≤ CC ≤ 10), N≈30–40/ngôn ngữ; Java từ **Defects4J v2.0.1** subset, Python từ OSS đo bằng `radon 6.x` lọc CC | GAP-D: không benchmark sẵn đúng medium CC; #10 ở CC cao (14.87) |
| 2 | **Pipeline** | Base = **#10 (Huang, TOSEM 2025)**, thích nghi (xem mục Pipeline bên dưới) | Cột Tool/LLM + Metric #10: evaluation paradigm gần nhất (function-level, coverage+mutation+pass cùng nhau) |
| 3 | **Baseline** | **Human (comparative)** = test sinh viên viết tay (3 SV/hàm, blind) **+ absolute threshold (sanity)** | Claim type RQ = comparative (`01_rq.md`) |
| 4a | **Metric chính 1** | **Line coverage** — tool: **`coverage.py 7.x`** (Python), **JaCoCo 0.8.12** (Java) | Consensus ≥4 paper (#20, #49, #121, #170); GAP-M coverage axis |
| 4b | **Metric chính 2** | **Mutation score** — tool: **PIT 1.16.x** (Java) với DEFAULTS mutator group; **mutmut 2.5.x** (Python) | GAP-M: fault-detection (#10, #49) |
| 4c | **Metric phụ** | **Compile-and-run pass rate** — tool: **JUnit 5.10.x** + Maven Surefire (Java); **pytest 8.x** + `subprocess` capture (Python) | Consensus (#1, #49, #20) |
| 5a | **Threshold line cov** | **≥ 40%** — Case 2: floor=36% từ #121 (GPT-4 zero-shot baseline line cov 0.36) | Cột Kết quả #121 → Case 2 |
| 5b | **Threshold mutation** | **≥ 40%** — Case 2: floor=40.21% từ #10 | Cột Kết quả #10 → Case 2 |
| 5c | **Threshold pass rate** | **≥ 66%** — Case 2: floor=66.5% từ #1 (function-level, comparable) | Cột Kết quả #1 → Case 2 |
| 6 | **Hypothesis** | 4 RQ × H0/H1 testable | xem `hypotheses-draft.md` (derive sau khi có Metric + Threshold) |
| 7 | **Statistical Test** | RQ1/RQ2 = **Wilcoxon signed-rank** (paired, one-sided); RQ3 = **Binomial exact test** (one-sided, p0=0.66); RQ4 = **Mann-Whitney U** (independent, two-sided); α=0.05, Holm–Bonferroni cho 4 RQ | Bước 3E Bước 2: output liên tục paired → Wilcoxon; binary → Binomial; 2 nhóm độc lập → Mann-Whitney |

## 3C. Pipeline components (chi tiết)

| Thành phần | Giá trị | Nguồn |
|---|---|---|
| LLM/Tool | **GPT-4** pinned `gpt-4-0613` (snapshot ổn định, hỗ trợ ≥ 06/2026) | GAP-T — cột Tool/LLM (#1, #141) |
| Prompt strategy | **Zero-shot direct** — system: "You are a unit test engineer", user: chỉ kèm signature + docstring/Javadoc + yêu cầu "Generate JUnit5/pytest tests" | #1 (GPT-4 zero-shot Java), #141 (GPT-4o zero-shot Python) |
| Temperature | **0** (n=3 runs để đo non-determinism) | Reproducibility — GAP-S (#1, #49, #141 đều nêu non-determinism) |
| Max tokens | 2048 output | Đủ cho test class trung bình |
| Metric tool | JaCoCo 0.8.12, coverage.py 7.x, PIT 1.16.x, mutmut 2.5.x | GAP-M — cột Metric |
| Baseline type | Human (comparative) + absolute threshold sanity | Claim type RQ (3A) |

## Lý giải threshold (đều là sanity phụ — mốc chính là test sinh viên)

- **Line coverage ≥ 40% — Case 2 — floor=36% từ #121 (Ryan'24).** #121 báo cáo GPT-4 zero-shot baseline line coverage = 0.36 (trước khi áp SymPrompt). Đây là mức GPT-4 zero-shot thực tế gần nhất → floor=36%, làm tròn lên 40%.
- **Mutation score ≥ 40% — Case 2 — floor=40.21% từ #10 (Huang'25).** #10 đo mutation trung bình 12 LLM = 40.21% trên hàm complexity cao → dùng làm floor, làm tròn 40%.
- **Compile-and-run pass rate ≥ 66% — Case 2 — floor=66.5% từ #1 (Antal'25).** #1 báo cáo GPT-4 syntactic correctness 66.5% ở function-level (loại #49 7.2% vì class-level, không comparable). Floor=66.5% → 66%.

## Pipeline (base #10 — liệt kê thay đổi)

**Base paper #10 (Huang, TOSEM 2025):** function-level, đo coverage + mutation + pass@1 cùng nhau, kiểm soát cyclomatic complexity, Python. (Prompt recipe GPT-4 zero-shot kế thừa từ #1 & #141.)

**Thay đổi so với base:**
1. **Đổi model sang GPT-4 zero-shot** (base dùng 12 LLM open-weight, KHÔNG có GPT-4) — đúng GAP-T.
2. **Thêm Java** (base chỉ Python) → so sánh cross-language (GAP-T secondary).
3. **Phân tầng theo complexity TRUNG BÌNH** (base kiểm soát ở mức CAO, mean 14.87) — đúng GAP-M.
4. **Thêm baseline con người = test sinh viên viết tay** (base không có) → claim comparative.
5. Giữ **đo đồng thời coverage + mutation + pass** (kế thừa điểm mạnh của base) — lấp GAP-M "đo cả hai cùng lúc".

**Các bước:** (1) curate hàm Java+Python medium CC (đo CC bằng `lizard`/`radon`) → (2) sinh viên viết test tay (baseline) + GPT-4 zero-shot sinh test (temp=0) → (3) chạy test: JUnit5/pytest → compile-and-run pass rate → (4) JaCoCo/coverage.py → line coverage → (5) PIT/mutmut → mutation score → (6) so sánh **paired** GPT-4 vs sinh viên trên từng hàm; so sánh **Java vs Python** (independent).
