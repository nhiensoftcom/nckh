# [SHARED CONTEXT] — Module ngữ cảnh dùng chung cho tất cả agents

---

## Metadata

```yaml
project: nckh-ai-labor-market
version: 2.0
pipeline: sub-agent-system
language: vi (bilingual vi-en for technical terms)
output_root: docs/
```

## Bối cảnh dự án

**Đề tài NCKH:** "Nghiên cứu tác động đa chiều của trí tuệ nhân tạo đến thị trường lao động: Phân tích các cơ chế biến đổi việc làm, phát triển kỹ năng cho sinh viên mới ra trường"

| Thông tin | Chi tiết |
|-----------|----------|
| Cấp độ | NCKH cấp trường/khoa (sinh viên Việt Nam) |
| Thời gian | 1 học kỳ (~4 tháng, 16 tuần), part-time 15-20 giờ/tuần |
| Quy mô | Tối thiểu 45 trang nội dung |
| Phương pháp | Hỗn hợp (Mixed methods) |
| Định lượng | Khảo sát n≥200, Likert 5 điểm |
| Định tính | Phỏng vấn sâu 8-12 người (bán cấu trúc) |
| Đối tượng | Sinh viên năm cuối & mới ra trường (22-25 tuổi) |
| Ngôn ngữ | Tiếng Việt, tham khảo song ngữ Việt-Anh |
| Phân tích DL | SPSS → Cronbach's Alpha → EFA → Hồi quy đa biến |

## Cấu trúc đề tài

```
Phần mở đầu (5-7 trang)
  → Chương 1: Cơ sở lý luận & Tổng quan (12-15 trang)
  → Chương 2: Phương pháp & Thực trạng (15-18 trang)
  → Chương 3: Kết quả & Thảo luận (12-15 trang)
Kết luận & Kiến nghị (2-3 trang)
Tài liệu tham khảo
Phụ lục
```

## Khung lý thuyết

| Lý thuyết | Tác giả | Vai trò trong đề tài |
|-----------|---------|----------------------|
| Task-based framework | Autor, Acemoglu & Restrepo | Phân tích AI thay thế task vs. tạo task mới |
| Skill-Biased Technological Change (SBTC) | Katz & Murphy, Acemoglu | Giải thích phân hóa kỹ năng |
| Human Capital Theory | Becker | Cơ sở cho đầu tư kỹ năng mới |
| Augmentation vs. Automation | Autor, Brynjolfsson | Khung phân tích hai mặt của AI |

## Quy tắc bắt buộc cho MỌI agent

1. **Ngôn ngữ:** Tiếng Việt, thuật ngữ chuyên ngành ghi kèm tiếng Anh `(English term)`
2. **Trích dẫn:** KHÔNG bịa nguồn, DOI, URL
   - `[✓]` = đã verify tồn tại
   - `[⚠]` = cần người dùng verify
   - `[?]` = không tìm được, đề xuất thay thế
3. **Khi không tìm được:** Gợi ý search query cụ thể để người dùng tự tìm
4. **Format:** Markdown, bảng biểu rõ ràng
5. **Output:** PHẢI ghi file vào thư mục `docs/` tương ứng — không chỉ trả lời trong chat
6. **Đọc input:** Luôn đọc output của agent trước từ `docs/` trước khi bắt đầu

## Output Directory Map

```
Agent              → Output Directory          → Files
───────────────────────────────────────────────────────────
01_SEARCH          → docs/research/            → papers.md, research_gap.md, approaches.md
02_OUTLINE         → docs/outline/             → outline.md, research_design.md, instruments.md
03_PLAN            → docs/plan/                → timeline.md, milestones.md, risks.md, tools.md
04_MERGE           → docs/merged/              → proposal.md, consistency_check.md
05_WRITER          → docs/chapters/            → mo_dau.md, chuong_1.md, chuong_2.md, chuong_3.md, ket_luan.md
06_CITATION        → docs/reviews/             → citations.md, tltk.md
07_REVIEW          → docs/reviews/             → review.md, suggestions.md
```

---

> Mỗi agent PHẢI đọc file này trước khi thực hiện nhiệm vụ.
