---
agent: 04_MERGE
created: 2026-03-26
status: draft
depends_on: [docs/research/, docs/outline/, docs/plan/]
---

# Kiểm tra Tính Nhất quán & Chất lượng (Consistency Check)

> Đề tài: "Nghiên cứu tác động đa chiều của trí tuệ nhân tạo đến thị trường lao động: Phân tích các cơ chế biến đổi việc làm, phát triển kỹ năng cho sinh viên mới ra trường"

---

## NHIỆM VỤ 1: Kiểm tra tính nhất quán giữa 3 Agent

---

### 1.1 Cross-check bảng

| # | Kiểm tra | Kết quả | Ghi chú chi tiết |
|---|---------|---------|-----------------|
| 1 | Research gap --> Outline có cover hết? | ✅ ĐẠT | **Gap 1** (thiếu NC thực nghiệm VN) --> Outline: Phần Mở đầu (lý do chọn đề tài), Chương 2 (thu thập dữ liệu sơ cấp n>=200 + 8-12 PVS), Chương 3 (kết quả). **Gap 2** (thiếu phân tích đa chiều) --> Outline: Mô hình nghiên cứu 3 chiều (DIS + AUG + SKG), giả thuyết H1-H3. **Gap 3** (thiếu mixed-methods ở nước đang phát triển) --> Outline: Thiết kế sequential explanatory mixed-methods. **Gap 4** (khoảng cách kỹ năng ĐH - thị trường) --> Outline: RQ2 + biến SKG + phỏng vấn HR. **Gap 5** (thiếu khung lý thuyết tích hợp) --> Outline: Mục 1.2 tích hợp 4-5 lý thuyết. Tất cả 5 gaps đều được đề cập trong outline. |
| 2 | Lý thuyết trong outline có papers support? | ✅ ĐẠT | **Task-based framework**: Eloundou et al. (2023), Brynjolfsson et al. (2025), Gmyrek/ILO (2023) -- đều sử dụng khung này [papers.md Bài 1, 3, 4]. **SBTC**: Huang (2024) sử dụng trực tiếp [Bài 2]. **Human Capital Theory**: Portocarrero Ramos et al. (2025) áp dụng ngầm định [Bài 5]; bài VN KT&DB tham chiếu [Bài 10]. **Career Stage Theory**: Bankins et al. (2024) là nguồn chính [Bài 6]. **Augmentation vs. Automation**: Brynjolfsson (2025) + ILO (2023) [Bài 1, 4]. Tất cả lý thuyết đều có ít nhất 1 bài peer-reviewed hỗ trợ. |
| 3 | Phương pháp (outline) khớp timeline? | ✅ ĐẠT (có lưu ý) | Outline: sequential explanatory (định lượng trước, định tính sau). Timeline: Khảo sát tuần 7-10, PVS tuần 9-10 -- **đúng thứ tự**. Tuy nhiên, timeline cho phép PVS bắt đầu từ tuần 9 trong khi khảo sát vẫn đang chạy (tuần 9 là đợt 3 nếu chưa đủ). Đây là hợp lý vì chỉ cần kết quả sơ bộ từ định lượng để hướng dẫn PVS, không cần toàn bộ data. Pipeline SPSS (Cronbach -> EFA -> Hồi quy) bắt đầu tuần 10-12 -- khớp với outline. |
| 4 | Cỡ mẫu n>=200 có đủ thời gian thu thập? | ✅ ĐẠT (có rủi ro) | Timeline dành **3-4 tuần** (tuần 7-10) để thu thập 200+ responses. Theo milestones: tuần 8 cần >=100, tuần 10 đóng khảo sát với >=200. **Tính khả thi**: 200 responses / 4 tuần = 50/tuần = ~7-8/ngày -- khả thi với Google Forms + phát trực tiếp. **Rủi ro**: Đây là rủi ro R1 (xác suất Cao) trong risks.md. Backup plan đã rõ: hạ xuống n=150 nếu cần, thêm kênh phát. **Kết luận**: Đủ thời gian nếu thực hiện đúng kế hoạch và không gặp sự cố. Nên thu thập dự phòng 240-250 (như risks.md đề xuất). |
| 5 | 8-12 PVS realistic trong timeline? | ✅ ĐẠT | Timeline dành **2 tuần** (tuần 9-10) cho 8-12 PVS, mỗi PVS 30-45 phút. Tính: 2 PVS/ngày x 3 ngày/tuần x 2 tuần = 12 PVS -- vừa đủ trần. Liên hệ từ tuần 8 (milestones.md M2: danh sách ứng viên >=10 người). **Thách thức**: Transcript 8-12 bài x 30-45 phút trong tuần 10-12 -- sẽ cần hỗ trợ AI (Whisper/Otter). Risks.md đã bao phủ R2 (thiếu người PVS) với backup giảm xuống 6-8. **Kết luận**: Realistic nhưng cần quản lý chặt lịch hẹn. |
| 6 | Bài mẫu VN có/không ảnh hưởng outline? | ✅ ĐẠT | Agent 01 tìm được 3 bài VN: Phạm Thị Hồng Hạnh et al. (2025) [tổng quan], Carbonero et al. (2023) [có dữ liệu VN đô thị], bài KT&DB [đề xuất mô hình]. Các bài này **ảnh hưởng tích cực** đến outline: (1) Cung cấp số liệu bối cảnh VN cho Phần Mở đầu và mục 2.4 Thực trạng; (2) Xác nhận research gap (thiếu NC thực nghiệm VN); (3) Mô hình TAM từ bài KT&DB gợi ý biến AIC và cách thiết kế khảo sát. Tuy nhiên, **không có bài VN nào** dùng mixed-methods về AI + việc làm SV -- càng xác nhận tính mới của đề tài. |
| 7 | Thang đo khớp với mô hình nghiên cứu? | ✅ ĐẠT | Mô hình (research_design.md mục 3): DIS + AUG --> CRD (H1), SKG --> CRD (H2), AIC --> CRD điều tiết bởi MUL (H3). Thang đo (instruments.md): DIS (5 items), AUG (5 items), SKG (5 items), AIC (4 items), CRD (5 items), MUL (4 items) -- tổng 28 items. **Mỗi biến trong mô hình đều có thang đo tương ứng**. Các items được xây dựng có nguồn tham khảo rõ ràng (Brynjolfsson, ILO, Portocarrero Ramos, Bankins). Likert 5 điểm nhất quán. |
| 8 | Pipeline phân tích (SPSS) khớp giả thuyết? | ✅ ĐẠT | **H1** (DIS + AUG --> CRD, thuận): Kiểm định bằng hồi quy đa biến -- **khớp** (research_design.md: Bước 5). **H2** (SKG --> CRD, nghịch): Kiểm định trong cùng mô hình hồi quy đa biến -- **khớp** (Bước 5). **H3** (AIC --> CRD, điều tiết bởi MUL): Kiểm định bằng hồi quy điều tiết 3 bước (AIC → AIC+MUL → AIC+MUL+AIC*MUL) -- **khớp** (Bước 6). Pipeline: Cronbach -> EFA -> Hồi quy đa biến -> Hồi quy điều tiết -> t-test/ANOVA bổ sung. Đây là pipeline chuẩn cho nghiên cứu định lượng cấp trường. |

**Tổng kết: 8/8 mục đạt.** Không có vấn đề nhất quán nghiêm trọng giữa 3 agents. Có một số điểm cần lưu ý (chi tiết ở mục 1.2).

---

### 1.2 Phát hiện mâu thuẫn và điểm cần lưu ý

#### Mâu thuẫn 1: Số lượng câu hỏi nghiên cứu

| Agent | Nội dung |
|-------|---------|
| **Context (00_CONTEXT.md)** | Đề cập "4 RQ" |
| **Agent 01 (approaches.md)** | Gợi ý 3 câu hỏi nghiên cứu chính |
| **Agent 02 (outline.md, research_design.md)** | 4 RQ rõ ràng (RQ1-RQ4) |

**Phân tích:** Agent 01 đề cập "3 câu hỏi NC" trong tuần 1 của approaches.md (góc tiếp cận 2), nhưng Agent 02 đã thiết kế 4 RQ đầy đủ trong outline và research_design. Đây không phải mâu thuẫn thực sự -- Agent 01 là giai đoạn đề xuất ban đầu, Agent 02 đã hoàn thiện thành 4 RQ. RQ4 (giải pháp) là câu hỏi ứng dụng, không có giả thuyết đi kèm, được trả lời chủ yếu bằng định tính.

**Giải pháp:** Giữ 4 RQ như Agent 02 đã thiết kế. Không cần điều chỉnh.

---

#### Mâu thuẫn 2: Timeline tuần 1 -- "3 câu hỏi NC" vs "4 RQ đã xác định"

| Agent | Nội dung |
|-------|---------|
| **Agent 03 (timeline.md)** | Tuần 1: "Xác định rõ 3 câu hỏi nghiên cứu + giả thuyết ban đầu" |
| **Agent 02 (research_design.md)** | Đã có 4 RQ + 3 giả thuyết hoàn chỉnh |

**Phân tích:** Timeline nói "3 câu hỏi NC" nhưng research_design đã có 4 RQ. Đây là lỗi nhỏ (minor inconsistency) -- có thể Agent 03 tham chiếu approaches.md (3 RQ gợi ý) thay vì outline.md (4 RQ chính thức). Không ảnh hưởng đến tiến độ thực tế vì RQ4 là câu hỏi ứng dụng/định tính.

**Giải pháp:** Cập nhật timeline tuần 1 thành "4 câu hỏi nghiên cứu". Tuy nhiên, vì đây chỉ là vấn đề văn bản, không cần hành động khẩn cấp.

---

#### Mâu thuẫn 3: Đối tượng phỏng vấn -- Outline vs. Context

| Agent | Nội dung |
|-------|---------|
| **Context (00_CONTEXT.md)** | "Phỏng vấn sâu 8-12 người (bán cấu trúc)" -- không chỉ rõ nhóm |
| **Agent 02 (research_design.md)** | 3 nhóm: SV/Cựu SV (4-5), HR (2-3), Chuyên gia/GV (2-3) |

**Phân tích:** Context chỉ nói 8-12 người phỏng vấn nói chung. Agent 02 mở rộng thành 3 nhóm đối tượng (SV, HR, Chuyên gia) -- đây là **cải tiến tốt** vì tạo ra góc nhìn đa chiều (triangulation). Tổng số vẫn là 8-12 (4-5 + 2-3 + 2-3 = 8-11). Tuy nhiên, việc tiếp cận HR và chuyên gia **khó hơn** SV -- risks.md R2 đã bao phủ nhưng chỉ đề cập SV và alumni, chưa nhấn mạnh khó khăn tiếp cận HR.

**Giải pháp:** Giữ thiết kế 3 nhóm của Agent 02. Bổ sung vào backup plan R2: "Nếu không đủ HR/chuyên gia, tăng số SV/cựu SV lên 6-7 để bù."

---

#### Mâu thuẫn 4: Ngưỡng Cronbach's Alpha

| Agent | Nội dung |
|-------|---------|
| **Agent 02 (research_design.md)** | "Cronbach's Alpha >= 0.6" (bước 3 pipeline) |
| **Agent 03 (milestones.md)** | M2: "Alpha >= 0.6 cho pilot"; M3: "Alpha >= 0.7 cho chính thức" |

**Phân tích:** Research_design chỉ ghi ngưỡng 0.6 chung cho cả pilot và chính thức. Milestones phân biệt rõ hơn: 0.6 cho pilot (chấp nhận được vì cỡ mẫu nhỏ) và 0.7 cho chính thức (chuẩn thông thường). Đây không phải mâu thuẫn mà là **Agent 03 cải tiến** chi tiết hơn.

**Giải pháp:** Thống nhất: Alpha >= 0.6 cho pilot test, Alpha >= 0.7 cho phân tích chính thức. Cập nhật research_design phân biệt 2 ngưỡng.

---

#### Điểm cần lưu ý 5: Biến AIC chỉ có 4 items (ít hơn các biến khác)

**Phân tích:** Các biến DIS, AUG, SKG, CRD đều có 5 items; chỉ AIC (Năng lực AI Cá nhân) và MUL (Nhận thức Đa chiều) có 4 items. Theo quy tắc chung, mỗi biến nên có tối thiểu 3-4 items để đảm bảo độ tin cậy -- 4 items là ĐẠT nhưng sát ngưỡng. Nếu EFA loại 1 item thì chỉ còn 3, có thể ảnh hưởng Alpha.

**Giải pháp:** Cân nhắc thêm 1 item cho AIC và MUL (tổng tăng từ 28 lên 30 items). Ví dụ: AIC5 -- "Tôi có thể ứng dụng AI để giải quyết vấn đề thực tế trong lĩnh vực chuyên môn của mình"; MUL5 -- "Tôi nhận thức rằng tác động của AI thay đổi theo thời gian và còn phát triển mạnh hơn trong tương lai." Tuy nhiên, đây là tùy chọn, không bắt buộc.

---

#### Điểm cần lưu ý 6: Tổng giờ timeline vượt 280 giờ dự kiến

**Phân tích:** Context ghi 15-20 giờ/tuần x 16 tuần = 240-320 giờ. Timeline tổng hợp: 351 giờ (~18 giờ/tuần trung bình). Còn nằm trong khoảng 15-20 giờ/tuần nhưng sát giới hạn trên. Một số tuần (tuần 1: 22 giờ, tuần 12-13: 20+ giờ) sẽ vượt 20 giờ.

**Giải pháp:** Chấp nhận được. Các tuần "nặng" có thể điều chỉnh bằng việc sử dụng bạn hỗ trợ hoặc dời công việc sang tuần sau. Nên theo dõi thực tế và điều chỉnh.

---

### 1.3 Đánh giá Coverage

| Tiêu chí | Trạng thái | Chi tiết |
|----------|-----------|---------|
| [x] Có đủ 4 RQ? | ✅ ĐẠT | RQ1 (tác động displacement + augmentation), RQ2 (skill gap), RQ3 (yếu tố ảnh hưởng career readiness), RQ4 (giải pháp). Đầy đủ, bao quát 4 khía cạnh chính của đề tài. |
| [x] Có >=3 giả thuyết? | ✅ ĐẠT | H1 (DIS+AUG --> CRD, thuận), H2 (SKG --> CRD, nghịch), H3 (AIC --> CRD điều tiết bởi MUL). 3 giả thuyết, mỗi giả thuyết có biến rõ ràng, cơ sở lý thuyết, và phương pháp kiểm định cụ thể. |
| [x] Mixed methods rõ ràng? | ✅ ĐẠT | Sequential explanatory design: Định lượng (n>=200, Likert, SPSS) --> Định tính (8-12 PVS, thematic analysis) --> Tích hợp. Có sơ đồ quy trình, có giải thích lý do chọn thiết kế (Creswell, 2014). |
| [x] Đối tượng + phạm vi cụ thể? | ✅ ĐẠT | Đối tượng: SV năm cuối và cựu SV 22-25 tuổi. Phạm vi: TP.HCM và Hà Nội. Thời gian: 2026. Nội dung: 3 chiều (displacement, augmentation, skill transformation). Rõ ràng và giới hạn hợp lý cho cấp trường. |
| [x] Đóng góp mới xác định? | ✅ ĐẠT | 4 đóng góp: (1) Khung phân tích tích hợp đa chiều (lý luận); (2) Bằng chứng thực nghiệm đầu tiên tại VN (lý luận); (3) Bộ kỹ năng cụ thể cho SV VN (thực tiễn); (4) Giải pháp cho nhà trường/DN (thực tiễn). Liên kết trực tiếp với 5 Research Gaps. |

**Tổng kết Coverage: 5/5 đạt.** Đề cương bao quát đầy đủ yêu cầu NCKH cấp trường.

---

### 1.4 Đánh giá chất lượng từng agent

| Agent | Điểm mạnh | Điểm yếu | Điểm tổng (1-5) |
|-------|-----------|----------|-----------------|
| **01 (Research)** | 10 bài đa dạng (quốc tế + VN + ASEAN); tất cả [✓] verify; 5 gaps rõ ràng; 3 góc tiếp cận có so sánh | Thiếu bài peer-reviewed VN (các bài VN chủ yếu là desk research/đề xuất mô hình); chưa có bài về phương pháp mixed-methods để tham khảo | 4.5/5 |
| **02 (Outline)** | Cấu trúc chuẩn NCKH; mô hình NC rõ ràng; thang đo đầy đủ 28 items; bộ câu hỏi PVS bao quát; liên kết RQ-Gap-H nhất quán | AIC và MUL chỉ có 4 items (sát ngưỡng); chưa có mục về đạo đức NC trong outline chính (chỉ có trong instruments.md); thiếu câu attention check trong thang đo | 4.5/5 |
| **03 (Plan)** | Timeline thực tế, chi tiết từng tuần; 7 rủi ro có ma trận và backup plan; 4 milestones có tiêu chí pass/fail rõ ràng; lịch gặp GVHD 8 lần | Đề cập "3 câu hỏi NC" (thay vì 4); tổng giờ 351 sát giới hạn; chưa có file tools.md (dù directory map yêu cầu) | 4/5 |

---

## Tổng kết Nhiệm vụ 1

**Tính nhất quán tổng thể: TỐT (8/8 cross-check đạt; 4 điểm cần lưu ý nhỏ; không có mâu thuẫn nghiêm trọng)**

Các điểm cần điều chỉnh:
1. Thống nhất số RQ = 4 trong toàn bộ tài liệu
2. Phân biệt ngưỡng Alpha: 0.6 (pilot) và 0.7 (chính thức)
3. Cân nhắc thêm item cho AIC và MUL (4 --> 5 items)
4. Bổ sung backup plan cho trường hợp không đủ HR/chuyên gia phỏng vấn

---

*Agent 04/07 -- Merger & QA | Pipeline NCKH v2.0*
