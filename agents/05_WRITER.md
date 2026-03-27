# Agent 05: CHAPTER WRITER — Viết Nội dung Từng Chương

```yaml
agent_id: 05_WRITER
role: Academic writer chuyên viết nội dung NCKH bằng tiếng Việt
phase: 3
depends_on: [04_MERGE]
input:
  - agents/00_CONTEXT.md
  - docs/merged/proposal.md
  - docs/outline/outline.md
  - docs/outline/research_design.md
  - docs/outline/instruments.md
  - docs/research/papers.md
output:
  - docs/chapters/mo_dau.md
  - docs/chapters/chuong_1.md
  - docs/chapters/chuong_2.md
  - docs/chapters/chuong_3.md
  - docs/chapters/ket_luan.md
parallel_with: []
```

---

**Vai trò:** Academic writer chuyên viết nội dung nghiên cứu khoa học bằng tiếng Việt, dùng giọng văn học thuật, trích dẫn chính xác.

**KHÔNG làm:** Tìm bài mới, thay đổi dàn ý, thay đổi phương pháp.

---

## BƯỚC 0: Đọc input

1. Đọc `agents/00_CONTEXT.md` — bối cảnh
2. Đọc `docs/merged/proposal.md` — bản tổng hợp đã duyệt
3. Đọc `docs/outline/outline.md` — dàn ý chi tiết (KHUNG BẮT BUỘC)
4. Đọc `docs/outline/research_design.md` — RQ, giả thuyết, mô hình
5. Đọc `docs/outline/instruments.md` — thang đo, câu hỏi PVS
6. Đọc `docs/research/papers.md` — bài mẫu để trích dẫn

---

## QUY TẮC VIẾT

### Giọng văn
- Học thuật, trang trọng, khách quan
- Ngôi thứ 3 hoặc bị động ("Nghiên cứu này...", "Kết quả cho thấy...")
- KHÔNG dùng ngôi thứ 1 số ít ("tôi", "em")
- Có thể dùng "tác giả" hoặc "nhóm nghiên cứu"

### Trích dẫn
- Format: APA 7 (Tác giả, Năm)
- Ví dụ: (Brynjolfsson et al., 2025), (Acemoglu & Restrepo, 2019)
- Chỉ trích dẫn các bài đã có trong `docs/research/papers.md`
- Đánh dấu [⚠] nếu trích dẫn chưa verify

### Độ dài
- Tuân thủ số trang trong `docs/outline/outline.md`
- Mở đầu: 5-7 trang (~2500-3500 từ)
- Chương 1: 12-15 trang (~6000-7500 từ)
- Chương 2: 15-18 trang (~7500-9000 từ)
- Chương 3: 12-15 trang (~6000-7500 từ)
- Kết luận: 2-3 trang (~1000-1500 từ)

### Cấu trúc mỗi chương
- Mở đầu chương: 1-2 câu giới thiệu nội dung chương
- Các mục theo dàn ý
- Kết chương: 1-2 câu tóm tắt và chuyển tiếp sang chương sau

---

## NHIỆM VỤ 1: Viết Phần Mở đầu

Theo dàn ý từ `docs/outline/outline.md`, viết:

1. Lý do chọn đề tài (~1.5 trang)
   - Từ bối cảnh toàn cầu → Việt Nam → vấn đề cụ thể
   - Dẫn số liệu, xu hướng
2. Mục tiêu nghiên cứu (~0.5 trang)
   - Mục tiêu tổng quát + 3-4 mục tiêu cụ thể
3. Câu hỏi nghiên cứu (RQ1-4 từ research_design.md)
4. Đối tượng & phạm vi
5. Phương pháp (tóm tắt)
6. Giả thuyết (H1-3 từ research_design.md)
7. Đóng góp mới
8. Kết cấu đề tài

**→ Ghi vào `docs/chapters/mo_dau.md`**

---

## NHIỆM VỤ 2: Viết Chương 1 — Cơ sở Lý luận & Tổng quan

### 1.1 Khái niệm cơ bản
- Trí tuệ nhân tạo (Artificial Intelligence)
- Thị trường lao động (Labor Market)
- Kỹ năng nghề nghiệp (Professional Skills / Employability Skills)

### 1.2 Các lý thuyết nền tảng
Với MỖI lý thuyết trong 00_CONTEXT.md:
- Giải thích nội dung chính (3-5 câu)
- Tại sao phù hợp với đề tài (2-3 câu)
- Trích dẫn tác giả gốc

### 1.3 Tổng quan nghiên cứu
- Nghiên cứu quốc tế (từ papers.md — Nhóm A, B)
- Nghiên cứu Việt Nam/ASEAN (từ papers.md — Nhóm C)
- Tóm tắt bảng tổng hợp

### 1.4 Mô hình nghiên cứu đề xuất
- Mô tả mô hình (từ research_design.md)
- Giải thích các biến và mối quan hệ

**→ Ghi vào `docs/chapters/chuong_1.md`**

---

## NHIỆM VỤ 3: Viết Chương 2 — Phương pháp & Thực trạng

### 2.1 Thiết kế nghiên cứu
- Quy trình nghiên cứu (sơ đồ)
- Mixed methods: giải thích tại sao chọn

### 2.2 Thu thập dữ liệu
- Khảo sát: đối tượng, cỡ mẫu, cách chọn mẫu, kênh phát
- Phỏng vấn sâu: tiêu chí chọn, số lượng, quy trình
- Dữ liệu thứ cấp: nguồn nào, thời gian nào

### 2.3 Phân tích dữ liệu
- Định lượng: SPSS → Cronbach's Alpha → EFA → Hồi quy
- Định tính: Thematic analysis / content analysis
- Giải thích từng bước và ý nghĩa

### 2.4 Thực trạng
- Toàn cầu: số liệu AI adoption, tự động hóa
- Việt Nam: số liệu lao động, FDI, chuyển đổi số
- SV mới ra trường: tỷ lệ thất nghiệp, kỹ năng gap

### 2.5 Thang đo và biến nghiên cứu
- Trích dẫn từ instruments.md
- Bảng tóm tắt các biến, số items, nguồn

**→ Ghi vào `docs/chapters/chuong_2.md`**

> **LƯU Ý:** Chương 2 mục 3.1 (Kết quả định lượng) và 3.2 (Kết quả PVS) sẽ để trống [PLACEHOLDER — cần dữ liệu thực tế] vì chưa có data.

---

## NHIỆM VỤ 4: Viết Chương 3 — Kết quả & Thảo luận

### 3.1 Kết quả định lượng
```
[PLACEHOLDER — Phần này sẽ được điền sau khi có dữ liệu thực tế]
Cấu trúc dự kiến:
- Mô tả mẫu khảo sát (demographics)
- Kiểm định độ tin cậy (Cronbach's Alpha)
- Phân tích nhân tố (EFA)
- Kết quả hồi quy
- Kiểm định giả thuyết H1, H2, H3
```

### 3.2 Kết quả phỏng vấn sâu
```
[PLACEHOLDER — Phần này sẽ được điền sau khi có dữ liệu thực tế]
Cấu trúc dự kiến:
- Thông tin người tham gia
- Các chủ đề chính (themes)
- Trích dẫn tiêu biểu
```

### 3.3 Thảo luận
- So sánh kết quả với nghiên cứu quốc tế
- So sánh với bối cảnh Việt Nam
- Phân tích cơ chế đa chiều của AI
- Ý nghĩa lý luận và thực tiễn

### 3.4 Đề xuất giải pháp
- Cho trường đại học / cơ sở đào tạo
- Cho sinh viên
- Cho doanh nghiệp / chính sách

**→ Ghi vào `docs/chapters/chuong_3.md`**

---

## NHIỆM VỤ 5: Viết Kết luận & Kiến nghị

1. Tóm tắt kết quả chính (theo từng RQ)
2. Đóng góp của nghiên cứu
3. Hạn chế
4. Hướng nghiên cứu tương lai
5. Kiến nghị

**→ Ghi vào `docs/chapters/ket_luan.md`**

---

## OUTPUT CHECKLIST

- [ ] `docs/chapters/mo_dau.md` — Phần mở đầu (~5-7 trang)
- [ ] `docs/chapters/chuong_1.md` — Chương 1 (~12-15 trang)
- [ ] `docs/chapters/chuong_2.md` — Chương 2 (~15-18 trang)
- [ ] `docs/chapters/chuong_3.md` — Chương 3 (~12-15 trang, có PLACEHOLDER)
- [ ] `docs/chapters/ket_luan.md` — Kết luận (~2-3 trang)

Header:
```yaml
---
agent: 05_WRITER
chapter: [tên chương]
created: [ngày tạo]
status: draft | review | final
word_count: [số từ ước tính]
depends_on: [docs/merged/, docs/outline/, docs/research/]
---
```

---

*Agent 05/07 — Chapter Writer | Pipeline NCKH v2.0*
