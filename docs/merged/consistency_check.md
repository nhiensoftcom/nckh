---
agent: 04_MERGE
created: 2026-03-26
status: draft
depends_on: [docs/research/, docs/outline/, docs/plan/]
---

# Kiem tra Tinh Nhat quan & Chat luong (Consistency Check)

> De tai: "Nghien cuu tac dong da chieu cua tri tue nhan tao den thi truong lao dong: Phan tich cac co che bien doi viec lam, phat trien ky nang cho sinh vien moi ra truong"

---

## NHIEM VU 1: Kiem tra tinh nhat quan giua 3 Agent

---

### 1.1 Cross-check bang

| # | Kiem tra | Ket qua | Ghi chu chi tiet |
|---|---------|---------|-----------------|
| 1 | Research gap --> Outline co cover het? | ✅ DAT | **Gap 1** (thieu NC thuc nghiem VN) --> Outline: Phan Mo dau (ly do chon de tai), Chuong 2 (thu thap du lieu so cap n>=200 + 8-12 PVS), Chuong 3 (ket qua). **Gap 2** (thieu phan tich da chieu) --> Outline: Mo hinh nghien cuu 3 chieu (DIS + AUG + SKG), gia thuyet H1-H3. **Gap 3** (thieu mixed-methods o nuoc dang phat trien) --> Outline: Thiet ke sequential explanatory mixed-methods. **Gap 4** (khoang cach ky nang DH - thi truong) --> Outline: RQ2 + bien SKG + phong van HR. **Gap 5** (thieu khung ly thuyet tich hop) --> Outline: Muc 1.2 tich hop 4-5 ly thuyet. Tat ca 5 gaps deu duoc de cap trong outline. |
| 2 | Ly thuyet trong outline co papers support? | ✅ DAT | **Task-based framework**: Eloundou et al. (2023), Brynjolfsson et al. (2025), Gmyrek/ILO (2023) -- deu su dung khung nay [papers.md Bai 1, 3, 4]. **SBTC**: Huang (2024) su dung truc tiep [Bai 2]. **Human Capital Theory**: Portocarrero Ramos et al. (2025) ap dung ngam dinh [Bai 5]; bai VN KT&DB tham chieu [Bai 10]. **Career Stage Theory**: Bankins et al. (2024) la nguon chinh [Bai 6]. **Augmentation vs. Automation**: Brynjolfsson (2025) + ILO (2023) [Bai 1, 4]. Tat ca ly thuyet deu co it nhat 1 bai peer-reviewed ho tro. |
| 3 | Phuong phap (outline) khop timeline? | ✅ DAT (co luu y) | Outline: sequential explanatory (dinh luong truoc, dinh tinh sau). Timeline: Khao sat tuan 7-10, PVS tuan 9-10 -- **dung thu tu**. Tuy nhien, timeline cho phep PVS bat dau tu tuan 9 trong khi khao sat van dang chay (tuan 9 la dot 3 neu chua du). Day la hop ly vi chi can ket qua so bo tu dinh luong de huong dan PVS, khong can toan bo data. Pipeline SPSS (Cronbach -> EFA -> Hoi quy) bat dau tuan 10-12 -- khop voi outline. |
| 4 | Co mau n>=200 co du thoi gian thu thap? | ✅ DAT (co rui ro) | Timeline danh **3-4 tuan** (tuan 7-10) de thu thap 200+ responses. Theo milestones: tuan 8 can >=100, tuan 10 dong khao sat voi >=200. **Tinh kha thi**: 200 responses / 4 tuan = 50/tuan = ~7-8/ngay -- kha thi voi Google Forms + phat truc tiep. **Rui ro**: Day la rui ro R1 (xac suat Cao) trong risks.md. Backup plan da ro: ha xuong n=150 neu can, them kenh phat. **Ket luan**: Du thoi gian neu thuc hien dung ke hoach va khong gap su co. Nen thu thap du phong 240-250 (nhu risks.md de xuat). |
| 5 | 8-12 PVS realistic trong timeline? | ✅ DAT | Timeline danh **2 tuan** (tuan 9-10) cho 8-12 PVS, moi PVS 30-45 phut. Tinh: 2 PVS/ngay x 3 ngay/tuan x 2 tuan = 12 PVS -- vua du tran. Lien he tu tuan 8 (milestones.md M2: danh sach ung vien >=10 nguoi). **Thach thuc**: Transcript 8-12 bai x 30-45 phut trong tuan 10-12 -- se can ho tro AI (Whisper/Otter). Risks.md da bao phu R2 (thieu nguoi PVS) voi backup giam xuong 6-8. **Ket luan**: Realistic nhung can quan ly chat lich hen. |
| 6 | Bai mau VN co/khong anh huong outline? | ✅ DAT | Agent 01 tim duoc 3 bai VN: Pham Thi Hong Hanh et al. (2025) [tong quan], Carbonero et al. (2023) [co du lieu VN do thi], bai KT&DB [de xuat mo hinh]. Cac bai nay **anh huong tich cuc** den outline: (1) Cung cap so lieu boi canh VN cho Phan Mo dau va muc 2.4 Thuc trang; (2) Xac nhan research gap (thieu NC thuc nghiem VN); (3) Mo hinh TAM tu bai KT&DB goi y bien AIC va cach thiet ke khao sat. Tuy nhien, **khong co bai VN nao** dung mixed-methods ve AI + viec lam SV -- cang xac nhan tinh moi cua de tai. |
| 7 | Thang do khop voi mo hinh nghien cuu? | ✅ DAT | Mo hinh (research_design.md muc 3): DIS + AUG --> CRD (H1), SKG --> CRD (H2), AIC --> CRD dieu tiet boi MUL (H3). Thang do (instruments.md): DIS (5 items), AUG (5 items), SKG (5 items), AIC (4 items), CRD (5 items), MUL (4 items) -- tong 28 items. **Moi bien trong mo hinh deu co thang do tuong ung**. Cac items duoc xay dung co nguon tham khao ro rang (Brynjolfsson, ILO, Portocarrero Ramos, Bankins). Likert 5 diem nhat quan. |
| 8 | Pipeline phan tich (SPSS) khop gia thuyet? | ✅ DAT | **H1** (DIS + AUG --> CRD, thuan): Kiem dinh bang hoi quy da bien -- **khop** (research_design.md: Buoc 5). **H2** (SKG --> CRD, nghich): Kiem dinh trong cung mo hinh hoi quy da bien -- **khop** (Buoc 5). **H3** (AIC --> CRD, dieu tiet boi MUL): Kiem dinh bang hoi quy dieu tiet 3 buoc (AIC → AIC+MUL → AIC+MUL+AIC*MUL) -- **khop** (Buoc 6). Pipeline: Cronbach -> EFA -> Hoi quy da bien -> Hoi quy dieu tiet -> t-test/ANOVA bo sung. Day la pipeline chuan cho nghien cuu dinh luong cap truong. |

**Tong ket: 8/8 muc dat.** Khong co van de nhat quan nghiem trong giua 3 agents. Co mot so diem can luu y (chi tiet o muc 1.2).

---

### 1.2 Phat hien mau thuan va diem can luu y

#### Mau thuan 1: So luong cau hoi nghien cuu

| Agent | Noi dung |
|-------|---------|
| **Context (00_CONTEXT.md)** | De cap "4 RQ" |
| **Agent 01 (approaches.md)** | Goi y 3 cau hoi nghien cuu chinh |
| **Agent 02 (outline.md, research_design.md)** | 4 RQ ro rang (RQ1-RQ4) |

**Phan tich:** Agent 01 de cap "3 cau hoi NC" trong tuan 1 cua approaches.md (goc tiep can 2), nhung Agent 02 da thiet ke 4 RQ day du trong outline va research_design. Day khong phai mau thuan thuc su -- Agent 01 la giai doan de xuat ban dau, Agent 02 da hoan thien thanh 4 RQ. RQ4 (giai phap) la cau hoi ung dung, khong co gia thuyet di kem, duoc tra loi chu yeu bang dinh tinh.

**Giai phap:** Giu 4 RQ nhu Agent 02 da thiet ke. Khong can dieu chinh.

---

#### Mau thuan 2: Timeline tuan 1 -- "3 cau hoi NC" vs "4 RQ da xac dinh"

| Agent | Noi dung |
|-------|---------|
| **Agent 03 (timeline.md)** | Tuan 1: "Xac dinh ro 3 cau hoi nghien cuu + gia thuyet ban dau" |
| **Agent 02 (research_design.md)** | Da co 4 RQ + 3 gia thuyet hoan chinh |

**Phan tich:** Timeline noi "3 cau hoi NC" nhung research_design da co 4 RQ. Day la loi nho (minor inconsistency) -- co the Agent 03 tham chieu approaches.md (3 RQ goi y) thay vi outline.md (4 RQ chinh thuc). Khong anh huong den tien do thuc te vi RQ4 la cau hoi ung dung/dinh tinh.

**Giai phap:** Cap nhat timeline tuan 1 thanh "4 cau hoi nghien cuu". Tuy nhien, vi day chi la van de van ban, khong can hanh dong khan cap.

---

#### Mau thuan 3: Doi tuong phong van -- Outline vs. Context

| Agent | Noi dung |
|-------|---------|
| **Context (00_CONTEXT.md)** | "Phong van sau 8-12 nguoi (ban cau truc)" -- khong chi ro nhom |
| **Agent 02 (research_design.md)** | 3 nhom: SV/Cuu SV (4-5), HR (2-3), Chuyen gia/GV (2-3) |

**Phan tich:** Context chi noi 8-12 nguoi phong van noi chung. Agent 02 mo rong thanh 3 nhom doi tuong (SV, HR, Chuyen gia) -- day la **cai tien tot** vi tao ra goc nhin da chieu (triangulation). Tong so van la 8-12 (4-5 + 2-3 + 2-3 = 8-11). Tuy nhien, viec tiep can HR va chuyen gia **kho hon** SV -- risks.md R2 da bao phu nhung chi de cap SV va alumni, chua nhan manh kho khan tiep can HR.

**Giai phap:** Giu thiet ke 3 nhom cua Agent 02. Bo sung vao backup plan R2: "Neu khong du HR/chuyen gia, tang so SV/cuu SV len 6-7 de bu."

---

#### Mau thuan 4: Nguong Cronbach's Alpha

| Agent | Noi dung |
|-------|---------|
| **Agent 02 (research_design.md)** | "Cronbach's Alpha >= 0.6" (buoc 3 pipeline) |
| **Agent 03 (milestones.md)** | M2: "Alpha >= 0.6 cho pilot"; M3: "Alpha >= 0.7 cho chinh thuc" |

**Phan tich:** Research_design chi ghi nguong 0.6 chung cho ca pilot va chinh thuc. Milestones phan biet ro hon: 0.6 cho pilot (chap nhan duoc vi co mau nho) va 0.7 cho chinh thuc (chuan thong thuong). Day khong phai mau thuan ma la **Agent 03 cai tien** chi tiet hon.

**Giai phap:** Thong nhat: Alpha >= 0.6 cho pilot test, Alpha >= 0.7 cho phan tich chinh thuc. Cap nhat research_design phan biet 2 nguong.

---

#### Diem can luu y 5: Bien AIC chi co 4 items (it hon cac bien khac)

**Phan tich:** Cac bien DIS, AUG, SKG, CRD deu co 5 items; chi AIC (Nang luc AI Ca nhan) va MUL (Nhan thuc Da chieu) co 4 items. Theo quy tac chung, moi bien nen co toi thieu 3-4 items de dam bao do tin cay -- 4 items la DAT nhung sat nguong. Neu EFA loai 1 item thi chi con 3, co the anh huong Alpha.

**Giai phap:** Can nhac them 1 item cho AIC va MUL (tong tang tu 28 len 30 items). Vi du: AIC5 -- "Toi co the ung dung AI de giai quyet van de thuc te trong linh vuc chuyen mon cua minh"; MUL5 -- "Toi nhan thuc rang tac dong cua AI thay doi theo thoi gian va con phat trien manh hon trong tuong lai." Tuy nhien, day la tuy chon, khong bat buoc.

---

#### Diem can luu y 6: Tong gio timeline vuot 280 gio du kien

**Phan tich:** Context ghi 15-20 gio/tuan x 16 tuan = 240-320 gio. Timeline tong hop: 351 gio (~18 gio/tuan trung binh). Con nam trong khoang 15-20 gio/tuan nhung sat gioi han tren. Mot so tuan (tuan 1: 22 gio, tuan 12-13: 20+ gio) se vuot 20 gio.

**Giai phap:** Chap nhan duoc. Cac tuan "nang" co the dieu chinh bang viec su dung ban ho tro hoac doi cong viec sang tuan sau. Nen theo doi thuc te va dieu chinh.

---

### 1.3 Danh gia Coverage

| Tieu chi | Trang thai | Chi tiet |
|----------|-----------|---------|
| [x] Co du 4 RQ? | ✅ DAT | RQ1 (tac dong displacement + augmentation), RQ2 (skill gap), RQ3 (yeu to anh huong career readiness), RQ4 (giai phap). Day du, bao quat 4 khia canh chinh cua de tai. |
| [x] Co >=3 gia thuyet? | ✅ DAT | H1 (DIS+AUG --> CRD, thuan), H2 (SKG --> CRD, nghich), H3 (AIC --> CRD dieu tiet boi MUL). 3 gia thuyet, moi gia thuyet co bien ro rang, co so ly thuyet, va phuong phap kiem dinh cu the. |
| [x] Mixed methods ro rang? | ✅ DAT | Sequential explanatory design: Dinh luong (n>=200, Likert, SPSS) --> Dinh tinh (8-12 PVS, thematic analysis) --> Tich hop. Co so do quy trinh, co giai thich ly do chon thiet ke (Creswell, 2014). |
| [x] Doi tuong + pham vi cu the? | ✅ DAT | Doi tuong: SV nam cuoi va cuu SV 22-25 tuoi. Pham vi: TP.HCM va Ha Noi. Thoi gian: 2026. Noi dung: 3 chieu (displacement, augmentation, skill transformation). Ro rang va gioi han hop ly cho cap truong. |
| [x] Dong gop moi xac dinh? | ✅ DAT | 4 dong gop: (1) Khung phan tich tich hop da chieu (ly luan); (2) Bang chung thuc nghiem dau tien tai VN (ly luan); (3) Bo ky nang cu the cho SV VN (thuc tien); (4) Giai phap cho nha truong/DN (thuc tien). Lien ket truc tiep voi 5 Research Gaps. |

**Tong ket Coverage: 5/5 dat.** De cuong bao quat day du yeu cau NCKH cap truong.

---

### 1.4 Danh gia chat luong tung agent

| Agent | Diem manh | Diem yeu | Diem tong (1-5) |
|-------|-----------|----------|-----------------|
| **01 (Research)** | 10 bai da dang (quoc te + VN + ASEAN); tat ca [✓] verify; 5 gaps ro rang; 3 goc tiep can co so sanh | Thieu bai peer-reviewed VN (cac bai VN chu yeu la desk research/de xuat mo hinh); chua co bai ve phuong phap mixed-methods de tham khao | 4.5/5 |
| **02 (Outline)** | Cau truc chuan NCKH; mo hinh NC ro rang; thang do day du 28 items; bo cau hoi PVS bao quat; lien ket RQ-Gap-H nhat quan | AIC va MUL chi co 4 items (sat nguong); chua co muc ve dao duc NC trong outline chinh (chi co trong instruments.md); thieu cau attention check trong thang do | 4.5/5 |
| **03 (Plan)** | Timeline thuc te, chi tiet tung tuan; 7 rui ro co ma tran va backup plan; 4 milestones co tieu chi pass/fail ro rang; lich gap GVHD 8 lan | De cap "3 cau hoi NC" (thay vi 4); tong gio 351 sat gioi han; chua co file tools.md (du directory map yeu cau) | 4/5 |

---

## Tong ket Nhiem vu 1

**Tinh nhat quan tong the: TOT (8/8 cross-check dat; 4 diem can luu y nho; khong co mau thuan nghiem trong)**

Cac diem can dieu chinh:
1. Thong nhat so RQ = 4 trong toan bo tai lieu
2. Phan biet nguong Alpha: 0.6 (pilot) va 0.7 (chinh thuc)
3. Can nhac them item cho AIC va MUL (4 --> 5 items)
4. Bo sung backup plan cho truong hop khong du HR/chuyen gia phong van

---

*Agent 04/07 -- Merger & QA | Pipeline NCKH v2.0*
