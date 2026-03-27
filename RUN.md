# Hướng dẫn Chạy Pipeline NCKH Sub-Agent System v2.0

## Tổng quan

Hệ thống gồm **7 agents** chạy theo **3 phase**. Mỗi agent đọc input từ file, ghi output ra file — không cần copy-paste thủ công.

```
PHASE 1: Research & Planning    (Agents 01, 02, 03)
PHASE 2: Integration            (Agent 04)
PHASE 3: Writing & Review       (Agents 05, 06, 07)
```

---

## Cách chạy

### Cách 1: Chạy từng agent

Nói với Claude Code:

```
Đọc file agents/01_SEARCH.md và thực hiện tất cả nhiệm vụ trong đó.
Ghi kết quả vào các file output tương ứng.
```

### Cách 2: Chạy toàn bộ phase

```
Chạy phase 1
```
Claude sẽ tự động:
1. Chạy 01_SEARCH → docs/research/
2. Chạy 02_OUTLINE → docs/outline/ (đọc từ research/)
3. Chạy 03_PLAN → docs/plan/ (đọc từ outline/)

```
Chạy phase 2
```
Claude sẽ chạy 04_MERGE → docs/merged/ (đọc từ research/ + outline/ + plan/)

```
Chạy phase 3
```
Claude sẽ:
1. Chạy 05_WRITER → docs/chapters/
2. Chạy 06_CITATION + 07_REVIEW song song → docs/reviews/

### Cách 3: Chạy full pipeline

```
Chạy full pipeline NCKH
```

---

## Thứ tự phụ thuộc

```
01_SEARCH ─────────┐
                    ├──> 02_OUTLINE ──> 03_PLAN ──> 04_MERGE ──> 05_WRITER ──┬──> 06_CITATION
                    │                                                         └──> 07_REVIEW
                    └─────────────────────────────────────────────────────────────────────────
```

| Agent | Phụ thuộc | Có thể song song với |
|-------|-----------|---------------------|
| 01_SEARCH | (không) | (không) |
| 02_OUTLINE | 01_SEARCH | — |
| 03_PLAN | 02_OUTLINE | — |
| 04_MERGE | 01, 02, 03 | (không) |
| 05_WRITER | 04_MERGE | (không) |
| 06_CITATION | 05_WRITER | 07_REVIEW |
| 07_REVIEW | 05_WRITER | 06_CITATION |

---

## Kiểm tra tiến độ

Nói: `kiểm tra tiến độ` để xem các file output đã có trong docs/:

```
docs/
├── research/    [01_SEARCH]    papers.md, research_gap.md, approaches.md
├── outline/     [02_OUTLINE]   outline.md, research_design.md, instruments.md
├── plan/        [03_PLAN]      timeline.md, milestones.md, risks.md, tools.md
├── merged/      [04_MERGE]     proposal.md, consistency_check.md
├── chapters/    [05_WRITER]    mo_dau.md, chuong_1.md, chuong_2.md, chuong_3.md, ket_luan.md
└── reviews/     [06+07]        citations.md, tltk.md, review.md, suggestions.md
```

---

## Cấu trúc thư mục

```
nckh/
├── CLAUDE.md           ← Orchestrator (đọc đầu tiên)
├── RUN.md              ← File này
├── todo-list.md        ← Theo dõi tiến độ
├── agents/
│   ├── 00_CONTEXT.md   ← Shared context
│   ├── 01_SEARCH.md    ← Research Scout
│   ├── 02_OUTLINE.md   ← Outline Architect
│   ├── 03_PLAN.md      ← Project Planner
│   ├── 04_MERGE.md     ← Merger & QA
│   ├── 05_WRITER.md    ← Chapter Writer
│   ├── 06_CITATION.md  ← Citation Checker
│   └── 07_REVIEW.md    ← Academic Reviewer
├── docs/               ← Output từ các agents
│   ├── research/
│   ├── outline/
│   ├── plan/
│   ├── merged/
│   ├── chapters/
│   └── reviews/
└── examples/           ← Báo cáo mẫu tham khảo
```

---

## Mẹo sử dụng

1. **Bắt đầu từ Phase 1** — không nhảy qua bước
2. **Review sau mỗi phase** — đọc output trước khi chạy phase tiếp theo
3. **Có thể chạy lại** — nếu không hài lòng, chạy lại agent bất kỳ
4. **Chương 3 có PLACEHOLDER** — cần dữ liệu thực tế từ khảo sát/PVS để điền vào
5. **Citation [⚠]** — cần người dùng tự verify các trích dẫn đánh dấu [⚠]
