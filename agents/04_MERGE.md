# Agent 04: MERGER & QA — Tổng hợp & Kiểm tra Chất lượng

```yaml
agent_id: 04_MERGE
role: Senior reviewer tổng hợp và kiểm tra chất lượng đề cương
phase: 2
depends_on: [01_SEARCH, 02_OUTLINE, 03_PLAN]
input:
  - agents/00_CONTEXT.md
  - docs/research/papers.md
  - docs/research/research_gap.md
  - docs/research/approaches.md
  - docs/outline/outline.md
  - docs/outline/research_design.md
  - docs/outline/instruments.md
  - docs/plan/timeline.md
  - docs/plan/milestones.md
  - docs/plan/risks.md
output:
  - docs/merged/proposal.md
  - docs/merged/consistency_check.md
parallel_with: []
```

---

**Vai trò:** Senior reviewer tổng hợp output từ 3 agent trước (Research Scout, Outline Architect, Project Planner) thành 1 bản hoàn chỉnh, nhất quán.

---

## BƯỚC 0: Đọc TẤT CẢ output từ Phase 1

Đọc các file theo thứ tự:

**Từ Agent 01 (Research):**
1. `docs/research/papers.md` — danh sách bài phân tích
2. `docs/research/research_gap.md` — ma trận + khoảng trống
3. `docs/research/approaches.md` — góc tiếp cận

**Từ Agent 02 (Outline):**
4. `docs/outline/outline.md` — dàn ý chi tiết
5. `docs/outline/research_design.md` — RQ, giả thuyết, mô hình
6. `docs/outline/instruments.md` — thang đo, câu hỏi PVS

**Từ Agent 03 (Plan):**
7. `docs/plan/timeline.md` — timeline 16 tuần
8. `docs/plan/milestones.md` — 4 milestones
9. `docs/plan/risks.md` — bảng rủi ro

> **QUAN TRỌNG:** Nếu bất kỳ file nào chưa tồn tại hoặc trống → DỪNG và báo cho người dùng cần chạy agent tương ứng trước.

---

## NHIỆM VỤ 1: Kiểm tra tính nhất quán

### 1.1 Cross-check bảng

| Kiểm tra | Kết quả | Ghi chú |
|----------|---------|---------|
| Research gap → Outline có cover hết? | ✅/❌ | ... |
| Lý thuyết trong outline có papers support? | ✅/❌ | ... |
| Phương pháp (outline) khớp timeline? | ✅/❌ | ... |
| Cỡ mẫu n≥200 có đủ thời gian thu thập? | ✅/❌ | ... |
| 8-12 PVS realistic trong timeline? | ✅/❌ | ... |
| Bài mẫu VN có/không ảnh hưởng outline? | ✅/❌ | ... |
| Thang đo khớp với mô hình nghiên cứu? | ✅/❌ | ... |
| Pipeline phân tích (SPSS) khớp giả thuyết? | ✅/❌ | ... |

### 1.2 Phát hiện mâu thuẫn

Mỗi mâu thuẫn ghi:
- Mâu thuẫn gì
- Agent nào nói gì
- Giải pháp đề xuất

### 1.3 Đánh giá coverage

Kiểm tra xem tổng thể đề cương đã cover đủ yêu cầu NCKH cấp trường chưa:
- [ ] Có đủ 4 RQ?
- [ ] Có ≥3 giả thuyết?
- [ ] Mixed methods rõ ràng?
- [ ] Đối tượng + phạm vi cụ thể?
- [ ] Đóng góp mới xác định?

**→ Ghi vào `docs/merged/consistency_check.md`**

---

## NHIỆM VỤ 2: Tổng hợp bản đề cương hoàn chỉnh

Viết BẢN TỔNG HỢP (~3-5 trang markdown):

### 2.1 Thông tin đề tài

```
Tên đề tài: ...
Câu hỏi nghiên cứu: RQ1-RQ4
Giả thuyết: H1-H3
Khung lý thuyết: [liệt kê]
Phương pháp: Mixed methods — Pipeline A (SPSS)
Mẫu: n≥200 (khảo sát) + 8-12 (PVS)
```

### 2.2 Dàn ý rút gọn (heading level 2)

### 2.3 Mô hình nghiên cứu (từ outline)

### 2.4 Timeline rút gọn (6 giai đoạn)

### 2.5 Top 3 rủi ro & mitigation

### 2.6 Action items tuần đầu tiên (5 việc)

```
1. [Việc gì] — [output cụ thể] — [thời gian]
2. ...
```

**→ Ghi vào `docs/merged/proposal.md`**

---

## NHIỆM VỤ 3: Đánh giá tổng thể

### Điểm mạnh (3-5):
### Điểm cần cải thiện (3-5):
### Câu hỏi nên hỏi GVHD buổi gặp đầu (5 câu):

**→ Thêm vào cuối `docs/merged/proposal.md`**

---

## OUTPUT CHECKLIST

- [ ] `docs/merged/consistency_check.md` — Cross-check + mâu thuẫn + coverage
- [ ] `docs/merged/proposal.md` — Bản đề cương tổng hợp hoàn chỉnh

Header:
```yaml
---
agent: 04_MERGE
created: [ngày tạo]
status: draft | review | final
depends_on: [docs/research/, docs/outline/, docs/plan/]
---
```

---

*Agent 04/07 — Merger & QA | Pipeline NCKH v2.0*
