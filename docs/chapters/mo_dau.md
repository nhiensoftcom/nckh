---
agent: 05_WRITER
chapter: Phần Mở đầu
created: 2026-03-26
status: draft
word_count: 3200
depends_on: [docs/merged/proposal.md, docs/outline/outline.md, docs/outline/research_design.md, docs/research/papers.md]
---

# PHẦN MỞ ĐẦU

## 1. Lý do chọn đề tài

Trí tuệ nhân tạo (Artificial Intelligence - AI) đang tạo ra một trong những cuộc cách mạng công nghệ có tác động sâu rộng nhất trong lịch sử nhân loại. Kể từ sự xuất hiện của các mô hình ngôn ngữ lớn (Large Language Models - LLMs) vào cuối năm 2022 với sự ra mắt của ChatGPT, AI tạo sinh (Generative AI) đã nhanh chóng thâm nhập vào hầu hết các lĩnh vực của đời sống kinh tế - xã hội. Tốc độ phát triển và ứng dụng của công nghệ này đã vượt xa mọi dự báo trước đó, đặt ra những thách thức và cơ hội chưa từng có tiền lệ đối với thị trường lao động toàn cầu.

Trên bình diện quốc tế, các nghiên cứu gần đây đã cung cấp những bằng chứng thực nghiệm đáng chú ý về tác động của AI đến việc làm. Nghiên cứu của Eloundou và cộng sự (2023) được công bố trên tạp chí Science cho thấy khoảng 80% lực lượng lao động tại Hoa Kỳ có ít nhất 10% nhiệm vụ công việc bị ảnh hưởng bởi các mô hình ngôn ngữ lớn, trong đó khoảng 19% lao động có hơn 50% nhiệm vụ bị tác động. Đáng chú ý hơn, Brynjolfsson và cộng sự (2025) sử dụng dữ liệu bảng lương thực tế từ hơn 25 triệu người lao động tại Hoa Kỳ giai đoạn 2021-2025 đã phát hiện rằng nhóm lao động trẻ từ 22 đến 25 tuổi trong các nghề nghiệp có mức độ phơi nhiễm AI cao đã giảm tới 13% việc làm tương đối, trong đó lập trình viên trẻ giảm gần 20%. Trong khi đó, lao động trên 30 tuổi trong cùng nhóm nghề nghiệp vẫn tăng trưởng từ 6 đến 12%. Những phát hiện này cho thấy tác động của AI không đồng đều mà mang tính bất đối xứng rõ rệt theo độ tuổi và kinh nghiệm, trong đó nhóm lao động trẻ mới bước vào thị trường chịu ảnh hưởng nặng nề nhất.

Tuy nhiên, tác động của AI đến thị trường lao động không chỉ đơn thuần là "mất việc". Tổ chức Lao động Quốc tế (International Labour Organization - ILO) thông qua nghiên cứu của Gmyrek và cộng sự (2023) đã chỉ ra rằng tác động chủ yếu của AI tạo sinh là hỗ trợ và nâng cao năng suất (augmentation) chứ không phải tự động hóa hoàn toàn (full automation). Chỉ có nhóm nghề thư ký và hành chính (clerical work) có mức độ phơi nhiễm cao, với 24% nhiệm vụ bị phơi nhiễm ở mức cao và 58% ở mức trung bình. Các nhóm nghề nghiệp khác chủ yếu trải nghiệm tác động mang tính hỗ trợ. Điều này cho thấy AI tạo ra một bức tranh đa chiều (multi-dimensional), vừa có thể thay thế một số nhiệm vụ, vừa có thể bổ sung và tạo ra những cơ hội mới cho người lao động.

Trong bối cảnh khu vực Đông Nam Á (ASEAN), báo cáo của Forbes và cộng sự (2025) hợp tác với LinkedIn ước tính rằng khoảng 164 triệu lao động — tương đương hơn 50% lực lượng lao động ASEAN — sẽ bị gián đoạn bởi AI tạo sinh. Đặc biệt, kỹ năng cần thiết cho việc làm tại khu vực này dự kiến sẽ thay đổi tới 72% trong giai đoạn 2016-2030, tăng đáng kể so với mức 40% của giai đoạn 2016-2025. Khoảng 66% lãnh đạo doanh nghiệp ASEAN cho biết sẽ không tuyển dụng ứng viên thiếu kỹ năng AI, phản ánh sự chuyển dịch mạnh mẽ trong yêu cầu của thị trường lao động.

Đối với Việt Nam, tác động của AI đến thị trường lao động càng trở nên cấp thiết khi đất nước đang trong quá trình chuyển đổi số mạnh mẽ. Nghiên cứu của Phạm Thị Hồng Hạnh và cộng sự (2025) trên Tạp chí Kinh tế và Dự báo cho thấy khoảng 70% công việc truyền thống tại Việt Nam sẽ bị ảnh hưởng đáng kể bởi AI trong thập kỷ tới. Đáng lo ngại hơn, 76% lãnh đạo doanh nghiệp Việt Nam — cao hơn mức trung bình toàn cầu 66% — tuyên bố sẽ không tuyển dụng ứng viên thiếu kỹ năng AI. Đồng thời, hơn 60% doanh nghiệp gặp khó khăn trong việc tìm kiếm nhân sự có kỹ năng số (digital skills). Những số liệu này phản ánh một khoảng cách lớn giữa năng lực của người lao động, đặc biệt là sinh viên mới ra trường, và yêu cầu ngày càng cao của thị trường.

Nghiên cứu của Carbonero và cộng sự (2023) trên Journal of Evolutionary Economics — một trong số ít nghiên cứu trực tiếp phân tích bối cảnh Việt Nam — đã chỉ ra rằng lao động đô thị Việt Nam tập trung nhiều hơn ở các nghề nghiệp bị ảnh hưởng bởi AI so với Lào, và tác động này mang tính đa dạng (heterogeneous), với nhiều người có nguy cơ bị thay thế cao. Tuy nhiên, nghiên cứu này sử dụng dữ liệu trước khi AI tạo sinh xuất hiện và chưa phân tích theo nhóm tuổi hay giai đoạn sự nghiệp.

Thực tế cho thấy, mặc dù có nhiều nghiên cứu quốc tế về tác động của AI đến thị trường lao động, vẫn còn một khoảng trống đáng kể trong tài liệu học thuật: chưa có nghiên cứu thực nghiệm nào tại Việt Nam tập trung phân tích tác động đa chiều của AI đến nhóm đối tượng sinh viên mới ra trường — nhóm lao động trẻ được Brynjolfsson và cộng sự (2025) xác định là chịu tác động nặng nề nhất. Sinh viên mới ra trường, thuộc giai đoạn "career entry" theo lý thuyết giai đoạn sự nghiệp (career stage theory) của Bankins và cộng sự (2024), là nhóm đặc biệt tổn thương trước biến động thị trường do chưa có kinh nghiệm và mạng lưới nghề nghiệp. Việc tìm hiểu nhận thức, mức độ sẵn sàng, và khoảng cách kỹ năng của nhóm đối tượng này trước tác động của AI là vấn đề có tính cấp thiết cả về lý luận lẫn thực tiễn.

Xuất phát từ những lý do trên, đề tài "Nghiên cứu tác động đa chiều của trí tuệ nhân tạo đến thị trường lao động: Phân tích các cơ chế biến đổi việc làm, phát triển kỹ năng cho sinh viên mới ra trường" được lựa chọn nhằm góp phần lấp đầy khoảng trống nghiên cứu, cung cấp bằng chứng thực nghiệm cho bối cảnh Việt Nam, và đề xuất giải pháp thiết thực cho sinh viên, nhà trường và doanh nghiệp.

## 2. Mục tiêu nghiên cứu

### 2.1. Mục tiêu tổng quát

Phân tích tác động đa chiều của trí tuệ nhân tạo đến thị trường lao động và đề xuất giải pháp phát triển kỹ năng cho sinh viên mới ra trường tại Việt Nam.

### 2.2. Mục tiêu cụ thể

Đề tài hướng đến bốn mục tiêu cụ thể sau:

**Thứ nhất,** đánh giá nhận thức của sinh viên mới ra trường về mức độ AI thay thế (displacement) và hỗ trợ (augmentation) đối với các công việc đầu vào (entry-level), qua đó làm rõ bức tranh đa chiều về tác động của AI từ góc nhìn của nhóm lao động trẻ.

**Thứ hai,** đo lường khoảng cách kỹ năng (skill gap) giữa những gì sinh viên được đào tạo tại đại học và những kỹ năng liên quan đến AI mà thị trường lao động đang yêu cầu, nhằm xác định các lĩnh vực kỹ năng cần được ưu tiên phát triển.

**Thứ ba,** xác định các yếu tố ảnh hưởng đến mức độ sẵn sàng nghề nghiệp (career readiness) của sinh viên trước tác động của AI, bao gồm nhận thức về AI, khoảng cách kỹ năng, năng lực AI cá nhân, và nhận thức tác động đa chiều.

**Thứ tư,** đề xuất khung phát triển kỹ năng và các khuyến nghị cụ thể cho sinh viên, cơ sở đào tạo, doanh nghiệp và cơ quan hoạch định chính sách nhằm giúp sinh viên mới ra trường thích ứng hiệu quả với thị trường lao động trong kỷ nguyên AI.

## 3. Câu hỏi nghiên cứu

Đề tài được định hướng bởi bốn câu hỏi nghiên cứu chính:

**RQ1:** Trí tuệ nhân tạo tác động như thế nào đến cơ hội việc làm của sinh viên mới ra trường tại Việt Nam, xét trên cả hai chiều thay thế (displacement) và hỗ trợ (augmentation)?

**RQ2:** Khoảng cách giữa kỹ năng được đào tạo tại đại học và kỹ năng AI mà thị trường lao động yêu cầu ở Việt Nam hiện nay lớn đến mức nào?

**RQ3:** Những yếu tố nào ảnh hưởng đến mức độ sẵn sàng nghề nghiệp (career readiness) của sinh viên trước tác động của AI?

**RQ4:** Giải pháp nào giúp sinh viên mới ra trường phát triển kỹ năng phù hợp để thích ứng với thị trường lao động trong bối cảnh AI?

Bốn câu hỏi nghiên cứu này được xây dựng từ các khoảng trống nghiên cứu (research gaps) đã được xác định trong quá trình tổng quan tài liệu, trong đó RQ1 liên kết với Gap 1 và Gap 2 (thiếu nghiên cứu thực nghiệm tại Việt Nam và thiếu phân tích đa chiều), RQ2 liên kết với Gap 4 (khoảng cách đào tạo và thị trường), RQ3 liên kết với Gap 1 và Gap 3 (thiếu bằng chứng và thiếu nghiên cứu hỗn hợp), và RQ4 liên kết với Gap 4 và Gap 5 (khoảng cách kỹ năng và thiếu khung lý thuyết tích hợp).

## 4. Đối tượng và phạm vi nghiên cứu

**Đối tượng nghiên cứu:** Tác động đa chiều của trí tuệ nhân tạo đến thị trường lao động và kỹ năng nghề nghiệp của sinh viên mới ra trường.

**Đối tượng khảo sát:** Đối tượng khảo sát chính là sinh viên năm cuối và cựu sinh viên mới tốt nghiệp trong vòng 0-2 năm, độ tuổi từ 22 đến 25, đang học tập hoặc làm việc tại các thành phố lớn ở Việt Nam. Bên cạnh đó, nghiên cứu cũng khảo sát hai nhóm đối tượng bổ sung gồm nhà tuyển dụng/quản lý nhân sự (HR) tại các doanh nghiệp đã ứng dụng AI và chuyên gia/giảng viên trong lĩnh vực công nghệ thông tin, kinh tế lao động hoặc giáo dục.

**Phạm vi không gian:** Nghiên cứu được thực hiện tại các trường đại học ở Thành phố Hồ Chí Minh và Hà Nội — hai trung tâm kinh tế và giáo dục lớn nhất Việt Nam, nơi có mức độ ứng dụng AI và chuyển đổi số cao nhất cả nước.

**Phạm vi thời gian:** Dữ liệu sơ cấp được thu thập trong năm 2026.

**Phạm vi nội dung:** Nghiên cứu tập trung vào bốn chiều tác động chính của AI: (1) thay thế (displacement) — AI thay thế các nhiệm vụ/công việc; (2) hỗ trợ (augmentation) — AI nâng cao năng suất và tạo cơ hội mới; (3) chuyển đổi kỹ năng (skill transformation) — yêu cầu kỹ năng mới và khoảng cách kỹ năng; (4) phản ứng cảm xúc (emotional response) — lo âu nghề nghiệp trước nguy cơ bị thay thế và mức độ tự tin học hỏi kỹ năng mới. Nghiên cứu tiếp cận từ góc độ nhận thức và trải nghiệm của sinh viên, không đo lường tác động kinh tế vĩ mô.

## 5. Phương pháp nghiên cứu (tóm tắt)

Nghiên cứu sử dụng thiết kế nghiên cứu hỗn hợp tuần tự giải thích (Sequential Explanatory Mixed-Methods Design) theo hướng dẫn của Creswell (2014) [⚠], bao gồm ba giai đoạn:

**Giai đoạn 1 — Nghiên cứu định lượng (QUANT):** Khảo sát bằng bảng hỏi tự điền (self-administered questionnaire) sử dụng thang đo Likert 5 điểm với 36 items (30 items đo lường 6 biến chính + 6 items đo lường 2 biến bổ sung: lo âu nghề nghiệp và tự tin học hỏi), kèm theo ma trận kỹ năng (Skills Matrix) 8 kỹ năng x 2 chiều đo lường, phục vụ 8 biến nghiên cứu (6 chính + 2 bổ sung). Cỡ mẫu tối thiểu n = 200, đối tượng là sinh viên năm cuối và cựu sinh viên 22-25 tuổi tại Thành phố Hồ Chí Minh và Hà Nội. Phương pháp chọn mẫu thuận tiện kết hợp phân tầng theo trường và ngành học (convenience sampling combined with stratified sampling). Dữ liệu được phân tích bằng phần mềm SPSS theo pipeline: thống kê mô tả, kiểm định độ tin cậy (Cronbach's Alpha), phân tích nhân tố khám phá (Exploratory Factor Analysis - EFA), và hồi quy đa biến (Multiple Linear Regression) để kiểm định các giả thuyết.

**Giai đoạn 2 — Nghiên cứu định tính (qual):** Phỏng vấn sâu bán cấu trúc (semi-structured interview) với 8-12 người tham gia từ ba nhóm: sinh viên/cựu sinh viên (4-5 người), nhà tuyển dụng/HR (2-3 người), và chuyên gia/giảng viên (2-3 người). Phương pháp chọn mẫu có mục đích (purposive sampling). Dữ liệu được phân tích bằng phương pháp mã hóa chủ đề (thematic analysis) theo 6 bước của Braun và Clarke (2006) [⚠].

**Giai đoạn 3 — Tích hợp (Integration):** Đối chiếu và tổng hợp kết quả định lượng và định tính để trả lời toàn diện các câu hỏi nghiên cứu, đặc biệt là RQ4 về giải pháp phát triển kỹ năng.

## 6. Giả thuyết nghiên cứu

Dựa trên khung lý thuyết và tổng quan tài liệu, nghiên cứu đề xuất ba giả thuyết sau:

**H1:** Mức độ nhận thức về AI (AI awareness), bao gồm nhận thức về displacement và augmentation, của sinh viên có tương quan thuận với mức độ sẵn sàng nghề nghiệp (career readiness). Cụ thể, sinh viên có mức độ nhận thức cao hơn về tác động của AI (bao gồm hiểu biết về displacement và augmentation) thì có mức độ sẵn sàng nghề nghiệp cao hơn. Giả thuyết này được xây dựng trên cơ sở lý thuyết vốn nhân lực (Human Capital Theory) của Becker (1964) [⚠] — nhận thức là bước đầu của đầu tư — và lý thuyết giai đoạn sự nghiệp (Career Stage Theory) của Bankins và cộng sự (2024) — nhận thức ảnh hưởng đến chiến lược ứng phó ở giai đoạn early career.

**H2:** Khoảng cách kỹ năng (skill gap) giữa đào tạo đại học và yêu cầu thị trường có tương quan nghịch với mức độ sẵn sàng nghề nghiệp (career readiness) của sinh viên. Nói cách khác, khoảng cách kỹ năng càng lớn thì mức độ sẵn sàng nghề nghiệp càng thấp. Giả thuyết này dựa trên lý thuyết thay đổi công nghệ thiên kỹ năng (Skill-Biased Technological Change — SBTC): công nghệ mới làm giảm cơ hội của người lao động thiếu kỹ năng phù hợp (Katz & Murphy, 1992 [⚠]; Acemoglu, 2002 [⚠]).

**H3:** Năng lực AI cá nhân (AI competency) của sinh viên có tác động thuận đến mức độ sẵn sàng nghề nghiệp (career readiness), và mối quan hệ này bị điều tiết (moderate) bởi nhận thức tác động đa chiều của AI. Các sinh viên có năng lực AI cao hơn và đồng thời có nhận thức toàn diện (đa chiều) về vai trò của AI sẽ có mức độ sẵn sàng nghề nghiệp cao nhất. Giả thuyết này được xây dựng trên khung phân tích theo nhiệm vụ (Task-based Framework) của Autor (2013) [⚠] và khung tăng cường đối lập tự động hóa (Augmentation vs. Automation) của Brynjolfsson và McAfee (2014) [⚠].

## 7. Đóng góp mới của đề tài

### 7.1. Đóng góp về lý luận

**Thứ nhất,** đề tài tích hợp khung phân tích đa chiều (displacement + augmentation + skill gap + emotional response) từ nhiều lý thuyết nền tảng (Task-based Framework, SBTC, Human Capital Theory, Career Stage Theory) cho bối cảnh nước đang phát triển. Hiện tại chưa có nghiên cứu nào thực hiện sự tích hợp này cho đối tượng sinh viên mới ra trường tại các quốc gia đang phát triển như Việt Nam.

**Thứ hai,** đề tài cung cấp bằng chứng thực nghiệm đầu tiên về tác động của AI lên sinh viên mới ra trường tại Việt Nam thông qua phương pháp nghiên cứu hỗn hợp (mixed methods), góp phần lấp đầy khoảng trống nghiên cứu đã được xác định trong tài liệu học thuật.

**Thứ ba (về lý luận),** đề tài bổ sung chiều đo lường cảm xúc (emotional dimension) — cụ thể là lo âu nghề nghiệp (career anxiety) và tự tin học hỏi (learning self-efficacy) — vào nghiên cứu tác động của AI đến sinh viên. Đây là khía cạnh mà hầu hết các nghiên cứu trước đây chưa đề cập, dù phản ứng cảm xúc có thể là cơ chế trung gian quan trọng giữa nhận thức về AI và mức độ sẵn sàng nghề nghiệp.

### 7.2. Đóng góp về thực tiễn

**Thứ tư,** đề tài xác định bộ kỹ năng cụ thể (skill taxonomy) mà sinh viên Việt Nam cần phát triển để thích ứng với thị trường lao động trong bối cảnh AI, dựa trên cả dữ liệu định lượng (đo lường khoảng cách kỹ năng qua ma trận 8 kỹ năng AI) và dữ liệu định tính (góc nhìn từ sinh viên, nhà tuyển dụng và chuyên gia).

**Thứ năm,** đề tài đề xuất các giải pháp cụ thể, có cơ sở thực nghiệm, cho bốn nhóm đối tượng: sinh viên, cơ sở đào tạo đại học, doanh nghiệp và cơ quan hoạch định chính sách.

## 8. Kết cấu đề tài

Ngoài phần Mở đầu và Kết luận, đề tài được kết cấu thành ba chương chính:

**Chương 1 — Cơ sở lý luận và Tổng quan nghiên cứu:** Trình bày các khái niệm cơ bản (trí tuệ nhân tạo, thị trường lao động, kỹ năng nghề nghiệp, sinh viên mới ra trường), các lý thuyết nền tảng (Task-based Framework, SBTC, Human Capital Theory, Career Stage Theory, Augmentation vs. Automation), tổng quan các nghiên cứu trong và ngoài nước, xác định khoảng trống nghiên cứu, và đề xuất mô hình nghiên cứu.

**Chương 2 — Phương pháp nghiên cứu và Thực trạng:** Mô tả chi tiết thiết kế nghiên cứu hỗn hợp, quy trình thu thập dữ liệu (khảo sát định lượng và phỏng vấn sâu), pipeline phân tích dữ liệu (SPSS và thematic analysis), phân tích thực trạng AI và thị trường lao động (toàn cầu, ASEAN, Việt Nam, sinh viên mới ra trường), và trình bày các thang đo và biến nghiên cứu.

**Chương 3 — Kết quả nghiên cứu và Thảo luận:** Trình bày kết quả phân tích định lượng (mô tả mẫu, kiểm định thang đo, hồi quy, kiểm định giả thuyết), kết quả phỏng vấn sâu (các chủ đề chính), thảo luận và đối chiếu với các nghiên cứu trước, và đề xuất giải pháp cho sinh viên, nhà trường, doanh nghiệp và chính sách.

Phần **Kết luận và Kiến nghị** tóm tắt các phát hiện chính, đóng góp, hạn chế của nghiên cứu, và đưa ra các kiến nghị cho thực tiễn cùng như hướng nghiên cứu tương lai.

---

*Chuyển tiếp: Phần Mở đầu đã trình bày tổng quan về lý do, mục tiêu, phương pháp và cấu trúc đề tài. Chương 1 tiếp theo sẽ đi sâu vào cơ sở lý luận và tổng quan các nghiên cứu liên quan, làm nền tảng cho thiết kế nghiên cứu được trình bày ở Chương 2.*
