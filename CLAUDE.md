# NCKH Research Project — Agent Orchestrator

## Dự án

**Đề tài:** "Nghiên cứu tác động đa chiều của trí tuệ nhân tạo đến thị trường lao động: Phân tích các cơ chế biến đổi việc làm, phát triển kỹ năng cho sinh viên mới ra trường"

- Cấp độ: NCKH cấp trường/khoa (sinh viên Việt Nam)
- Thời gian: 16 tuần, part-time 15-20 giờ/tuần
- Quy mô: Tối thiểu 45 trang
- Phương pháp: Hỗn hợp (khảo sát n≥200 + phỏng vấn sâu 8-12 người)
- Ngôn ngữ: Tiếng Việt, thuật ngữ kèm tiếng Anh

## Hệ thống Sub-Agent Pipeline

### Cấu trúc thư mục

```
agents/          → Prompt definitions cho từng agent
docs/
├── research/    → Output từ 01_SEARCH (papers, gaps, approaches)
├── outline/     → Output từ 02_OUTLINE (dàn ý, RQ, thang đo)
├── plan/        → Output từ 03_PLAN (timeline, milestones, risks)
├── merged/      → Output từ 04_MERGE (bản tổng hợp)
├── chapters/    → Output từ 05_WRITER (nội dung từng chương)
└── reviews/     → Output từ 06_CITATION + 07_REVIEW
```

### Pipeline 3 Phase

```
PHASE 1: RESEARCH & PLANNING
─────────────────────────────
  01_SEARCH ──→ docs/research/
       │
       ├──→ 02_OUTLINE ──→ docs/outline/    (đọc research/)
       └──→ 03_PLAN    ──→ docs/plan/       (đọc outline/)

PHASE 2: INTEGRATION
─────────────────────
  04_MERGE ──→ docs/merged/
  (đọc research/ + outline/ + plan/)

PHASE 3: WRITING & REVIEW
──────────────────────────
  05_WRITER ──→ docs/chapters/    (đọc merged/ + outline/)
       │
       ├──→ 06_CITATION ──→ docs/reviews/citations.md
       └──→ 07_REVIEW   ──→ docs/reviews/review.md
```

### Cách chạy pipeline

**Chạy toàn bộ Phase 1 (khuyến nghị bắt đầu từ đây):**
```
Chạy agent 01_SEARCH trước, sau đó chạy 02_OUTLINE và 03_PLAN song song
```

**Chạy từng agent riêng lẻ:**
```
Đọc file agents/XX_NAME.md, thực hiện các nhiệm vụ, ghi output vào docs/ tương ứng
```

**Chạy Phase 2-3:**
```
Chỉ chạy sau khi Phase trước đã hoàn thành (kiểm tra docs/ có output)
```

## Quy tắc chung cho TẤT CẢ agents

1. **Ngôn ngữ:** Tiếng Việt, thuật ngữ chuyên ngành ghi kèm tiếng Anh trong ngoặc
2. **Trích dẫn:** KHÔNG bịa nguồn/DOI/URL. Đánh dấu [✓] nếu đã verify, [⚠] nếu cần verify
3. **Output:** Luôn ghi kết quả vào file trong `docs/` — KHÔNG chỉ trả lời trong chat
4. **Format:** Markdown, bảng biểu rõ ràng, heading có đánh số
5. **Khi không tìm được thông tin:** Gợi ý search query cụ thể thay vì bịa
6. **Khung lý thuyết:** Task-based framework, SBTC, Human Capital Theory, Augmentation vs. Automation

## Lệnh nhanh

- `chạy phase 1` — Chạy Search → Outline + Plan
- `chạy phase 2` — Chạy Merge (cần Phase 1 xong)
- `chạy phase 3` — Chạy Writer → Citation + Review (cần Phase 2 xong)
- `chạy agent XX` — Chạy một agent cụ thể (vd: `chạy agent 01`)
- `kiểm tra tiến độ` — Xem output nào đã có trong docs/
- `review chương X` — Chạy agent 07 cho một chương cụ thể
