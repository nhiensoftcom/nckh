---
agent: 02_OUTLINE
created: 2026-03-26
status: draft
depends_on: docs/research/
---

# Thiet ke Nghien cuu (Research Design)

> **De tai:** "Nghien cuu tac dong da chieu cua tri tue nhan tao den thi truong lao dong: Phan tich cac co che bien doi viec lam, phat trien ky nang cho sinh vien moi ra truong"

---

## 1. Cau hoi Nghien cuu (Research Questions)

### RQ1: AI tac dong nhu the nao den co hoi viec lam cua sinh vien moi ra truong tai Viet Nam, xet tren ca hai chieu thay the (displacement) va ho tro (augmentation)?

| Yeu to | Chi tiet |
|--------|---------|
| **Loai cau hoi** | Mo ta + kham pha (descriptive + exploratory) |
| **Phuong phap tra loi** | Dinh luong (khao sat Likert — thang do DIS va AUG) + Dinh tinh (phong van SV va HR) |
| **Du lieu can** | Bang hoi: items DIS1-DIS5, AUG1-AUG5; phong van: PV-SV1, PV-SV2, PV-HR1, PV-HR2 |
| **Phan tich** | Thong ke mo ta (trung binh, do lech chuan); so sanh theo nhom (t-test, ANOVA) |
| **Lien ket Gap** | Gap 1 (thieu du lieu thuc nghiem VN); Gap 2 (phan tich da chieu) |
| **Ket qua ky vong** | Xac dinh muc do nhan thuc cua SV ve displacement va augmentation; phat hien linh vuc/nhiem vu nao bi anh huong nhieu nhat |

---

### RQ2: Khoang cach giua ky nang duoc dao tao tai dai hoc va ky nang AI ma thi truong lao dong yeu cau o Viet Nam hien nay lon den muc nao?

| Yeu to | Chi tiet |
|--------|---------|
| **Loai cau hoi** | Do luong (measurement) |
| **Phuong phap tra loi** | Dinh luong (thang do SKG) + Dinh tinh (phong van so sanh goc nhin SV vs. HR vs. Chuyen gia) |
| **Du lieu can** | Bang hoi: items SKG1-SKG5; phong van: PV-SV3, PV-SV4, PV-HR3, PV-HR4, PV-CG3, PV-CG4 |
| **Phan tich** | Thong ke mo ta; so sanh paired (neu co); phan tich thematic tu phong van |
| **Lien ket Gap** | Gap 4 (khoang cach dao tao - thi truong) |
| **Ket qua ky vong** | Xac dinh cac ky nang thieu hut chinh; do lon cua khoang cach; danh sach top ky nang can phat trien |

---

### RQ3: Nhung yeu to nao anh huong den muc do san sang nghe nghiep (career readiness) cua sinh vien truoc tac dong cua AI?

| Yeu to | Chi tiet |
|--------|---------|
| **Loai cau hoi** | Giai thich (explanatory) |
| **Phuong phap tra loi** | Dinh luong (hoi quy da bien) + Dinh tinh (phong van sau) |
| **Du lieu can** | Bang hoi: toan bo thang do (DIS, AUG, SKG, AIC, CRD, MUL); phong van: PV-SV5, PV-SV6, PV-CG5 |
| **Phan tich** | Hoi quy da bien (multiple linear regression); kiem dinh gia thuyet H1, H2, H3 |
| **Lien ket Gap** | Gap 1 (bang chung thuc nghiem); Gap 3 (mixed-methods); Gap 5 (khung tich hop) |
| **Ket qua ky vong** | Xac dinh cac yeu to tac dong manh nhat den career readiness; mo hinh du doan |

---

### RQ4: Giai phap nao giup sinh vien moi ra truong phat trien ky nang phu hop de thich ung voi thi truong lao dong trong boi canh AI?

| Yeu to | Chi tiet |
|--------|---------|
| **Loai cau hoi** | Ung dung (applied / prescriptive) |
| **Phuong phap tra loi** | Dinh tinh la chinh (phong van 3 nhom) + Tong hop tu ket qua dinh luong |
| **Du lieu can** | Phong van: PV-SV6, PV-SV7, PV-HR5, PV-HR6, PV-CG5, PV-CG6, PV-CG7; ket qua hoi quy va thong ke mo ta |
| **Phan tich** | Thematic analysis; tong hop va doi chieu 3 goc nhin (SV, HR, chuyen gia) |
| **Lien ket Gap** | Gap 4 (khoang cach ky nang); Gap 5 (khung ly thuyet tich hop) |
| **Ket qua ky vong** | Bo giai phap cu the cho SV, nha truong, doanh nghiep; lo trinh phat trien ky nang |

---

## 2. Gia thuyet Nghien cuu (Research Hypotheses)

### H1: Nhan thuc ve AI (AI awareness) cua sinh vien co tuong quan thuan voi muc do san sang nghe nghiep (career readiness)

```
Phat bieu:
  Sinh vien co muc do nhan thuc cao hon ve tac dong cua AI (bao gom
  hieu biet ve displacement va augmentation) thi co muc do san sang
  nghe nghiep cao hon.

Bien doc lap:
  - Nhan thuc ve AI displacement (DIS): 5 items, Likert 1-5
  - Nhan thuc ve AI augmentation (AUG): 5 items, Likert 1-5

Bien phu thuoc:
  - Muc do san sang nghe nghiep (Career Readiness — CRD): 5 items, Likert 1-5

Kiem dinh:
  - Hoi quy da bien (Multiple Linear Regression)
  - He so Beta chuan hoa, p-value < 0.05
  - R-binh phuong dieu chinh (Adjusted R²)

Co so ly thuyet:
  - Human Capital Theory (Becker, 1964): nhan thuc la buoc dau cua dau tu
  - Career Stage Theory (Bankins et al., 2024): nhan thuc anh huong den
    chien luoc ung pho o giai doan early career

Ky vong: Beta(DIS→CRD) > 0 va Beta(AUG→CRD) > 0 (tac dong thuan)
```

---

### H2: Khoang cach ky nang (skill gap) co tuong quan nghich voi kha nang tuyen dung (employability) cua sinh vien

```
Phat bieu:
  Khoang cach cang lon giua ky nang duoc dao tao tai dai hoc va ky nang
  AI ma thi truong yeu cau, thi muc do san sang nghe nghiep (career
  readiness) cua sinh vien cang thap.

Bien doc lap:
  - Khoang cach ky nang (Skill Gap — SKG): 5 items, Likert 1-5
    (diem cang cao = khoang cach cang lon)

Bien phu thuoc:
  - Muc do san sang nghe nghiep (Career Readiness — CRD): 5 items, Likert 1-5

Kiem dinh:
  - Hoi quy da bien (trong cung mo hinh voi H1)
  - He so Beta chuan hoa, p-value < 0.05

Co so ly thuyet:
  - SBTC (Katz & Murphy, 1992): cong nghe thien ky nang lam giam co hoi
    cua nguoi thieu ky nang
  - Portocarrero Ramos et al. (2025): ky nang AI tang employability

Ky vong: Beta(SKG→CRD) < 0 (tac dong nghich)
```

---

### H3: Nang luc AI ca nhan co tac dong thuan den muc do san sang nghe nghiep, va moi quan he nay bi dieu tiet boi nhan thuc tac dong da chieu cua AI

```
Phat bieu:
  Nang luc su dung AI cua sinh vien (AI competency) co tac dong tich cuc
  den muc do san sang nghe nghiep, va tac dong nay manh hon khi sinh vien
  co nhan thuc toan dien (da chieu) ve vai tro cua AI trong thi truong
  lao dong.

Bien doc lap:
  - Nang luc AI ca nhan (AI Competency — AIC): 5 items, Likert 1-5

Bien phu thuoc:
  - Muc do san sang nghe nghiep (Career Readiness — CRD): 5 items, Likert 1-5

Bien dieu tiet (Moderator):
  - Nhan thuc tac dong da chieu (Multi-dimensional Awareness — MUL):
    5 items, Likert 1-5

Kiem dinh:
  - Hoi quy co bien tuong tac (Moderated Regression Analysis)
  - Buoc 1: AIC → CRD (tac dong chinh)
  - Buoc 2: AIC + MUL → CRD
  - Buoc 3: AIC + MUL + (AIC × MUL) → CRD
  - Neu R² tang co y nghia o Buoc 3 → hieu ung dieu tiet ton tai

Co so ly thuyet:
  - Task-based framework (Autor, 2013): hieu biet nhiem vu giup ung dung
    AI hieu qua hon
  - Augmentation vs. Automation (Brynjolfsson): nhan thuc da chieu giup
    SV chon chien luoc phu hop

Ky vong: Beta(AIC→CRD) > 0; Beta(AIC×MUL→CRD) > 0 (dieu tiet tang cuong)
```

---

## 3. Mo hinh Nghien cuu (Research Model)

### 3.1. So do mo hinh (ASCII Diagram)

```
    BIEN DOC LAP                               BIEN PHU THUOC
    (Independent Variables)                    (Dependent Variable)

    ┌─────────────────────┐
    │ Nhan thuc AI        │
    │ Displacement (DIS)  │────── H1(+) ──────┐
    │ (5 items)           │                    │
    └─────────────────────┘                    │
                                               │
    ┌─────────────────────┐                    │    ┌─────────────────────┐
    │ Nhan thuc AI        │                    ├───►│ Muc do San sang     │
    │ Augmentation (AUG)  │────── H1(+) ──────┤    │ Nghe nghiep         │
    │ (5 items)           │                    │    │ (Career Readiness   │
    └─────────────────────┘                    │    │  — CRD)             │
                                               │    │ (5 items)           │
    ┌─────────────────────┐                    │    └─────────────────────┘
    │ Khoang cach Ky nang │                    │              ▲
    │ (Skill Gap — SKG)   │────── H2(-) ──────┘              │
    │ (5 items)           │                                   │
    └─────────────────────┘                                   │
                                                              │
    ┌─────────────────────┐                                   │
    │ Nang luc AI         │                                   │
    │ Ca nhan (AIC)       │──────────── H3(+) ───────────────┘
    │ (5 items)           │                    ▲
    └─────────────────────┘                    │
                                               │ Dieu tiet
                                               │ (Moderating)
                                    ┌──────────┴──────────┐
    BIEN DIEU TIET                  │ Nhan thuc Tac dong  │
    (Moderator)                     │ Da chieu (MUL)      │
                                    │ (5 items)           │
                                    └─────────────────────┘


    BIEN KIEM SOAT (Control Variables):
    ┌─────────────────────────────────────────────┐
    │ Gioi tinh | Nganh hoc | Truong | Tinh trang │
    │ viec lam | Kinh nghiem su dung AI            │
    └─────────────────────────────────────────────┘

    BIEN BO SUNG (phan tich mo ta, khong co gia thuyet chinh thuc):
    ┌─────────────────────────────────────────────┐
    │ ANX (Lo au Nghe nghiep) — 3 items           │
    │ LSE (Tu tin Hoc hoi) — 3 items              │
    └─────────────────────────────────────────────┘
```

---

### 3.2. Bang tom tat cac bien nghien cuu

| Ky hieu | Ten bien | Loai bien | So items | Thang do | Nguon tham khao |
|---------|---------|-----------|----------|----------|----------------|
| DIS | Nhan thuc AI Displacement | Doc lap | 5 | Likert 1-5 | Brynjolfsson et al. (2025); Eloundou et al. (2023) |
| AUG | Nhan thuc AI Augmentation | Doc lap | 5 | Likert 1-5 | ILO/Gmyrek et al. (2023); Brynjolfsson et al. (2025) |
| SKG | Khoang cach Ky nang (Skill Gap) | Doc lap | 5 | Likert 1-5 | Portocarrero Ramos et al. (2025); Forbes et al. (2025) |
| AIC | Nang luc AI Ca nhan (AI Competency) | Doc lap | 5 | Likert 1-5 | Portocarrero Ramos et al. (2025); bai VN KT&DB |
| CRD | Muc do San sang Nghe nghiep (Career Readiness) | Phu thuoc | 5 | Likert 1-5 | Bankins et al. (2024); tu phat trien |
| MUL | Nhan thuc Tac dong Da chieu | Dieu tiet | 5 | Likert 1-5 | Tu phat trien dua tren task-based framework |
| ANX | Lo au Nghe nghiep (AI Career Anxiety) | Bo sung/Mo ta | 3 | Likert 1-5 | Tu phat trien; do chieu cam xuc (emotional dimension) |
| LSE | Tu tin Hoc hoi (Learning Self-Efficacy) | Bo sung/Mo ta | 3 | Likert 1-5 | Tu phat trien; do muc tu tin hoc ky nang AI moi (self-efficacy) |

> **Ghi chu:** ANX va LSE la bien bo sung, duoc phan tich o muc thong ke mo ta va tuong quan. Khong co gia thuyet chinh thuc cho 2 bien nay trong mo hinh H1-H3.

---

### 3.3. Cac moi quan he va gia thuyet trong mo hinh

| Gia thuyet | Moi quan he | Chieu tac dong | Phuong phap kiem dinh |
|------------|-------------|----------------|----------------------|
| H1 | DIS + AUG → CRD | Thuan (+) | Hoi quy da bien |
| H2 | SKG → CRD | Nghich (-) | Hoi quy da bien |
| H3 | AIC → CRD (dieu tiet boi MUL) | Thuan (+), dieu tiet tang cuong | Hoi quy dieu tiet (moderated regression) |

---

## 4. Thiet ke Nghien cuu Tong the

### 4.1. Loai hinh thiet ke

```
Nghien cuu hon hop tuan tu giai thich
(Sequential Explanatory Mixed-Methods Design)

Giai doan 1           Giai doan 2           Giai doan 3
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│   DINH LUONG │     │  DINH TINH   │     │  TICH HOP    │
│   (QUANT)    │────►│  (qual)      │────►│  (Integration)│
│              │     │              │     │              │
│ • Khao sat   │     │ • Phong van  │     │ • Doi chieu  │
│   n >= 200   │     │   sau 8-12   │     │ • Giai thich │
│ • Likert 5   │     │   nguoi      │     │ • Tong hop   │
│ • SPSS       │     │ • 3 nhom     │     │ • De xuat    │
└──────────────┘     └──────────────┘     └──────────────┘
      │                     │                     │
      ▼                     ▼                     ▼
  Tra loi             Lam sau              Tra loi
  RQ1, RQ2, RQ3      RQ1, RQ2, RQ3        RQ4
  (phan dinh luong)   (giai thich)         (giai phap)
```

---

### 4.2. Quy trinh chon mau

**Dinh luong (n >= 200):**

| Tieu chi | Noi dung |
|----------|---------|
| Tong the | SV nam cuoi va cuu SV moi tot nghiep (0-2 nam) tai cac truong DH o TP.HCM va Ha Noi |
| Phuong phap chon mau | Thuan tien ket hop phan tang (truong/nganh) |
| Co mau toi thieu | n >= 200 (dam bao du cho EFA voi >= 5 bien, Hair et al. 2019: ti le 10:1 hoac toi thieu 200) |
| Phan bo du kien | ~100 SV TP.HCM + ~100 SV Ha Noi; da nganh (CNTT, kinh te, ky thuat, xa hoi, y duoc) |
| Tieu chi chon | Tuoi 20-27; dang hoc nam cuoi hoac tot nghiep trong vong 2 nam; co su dung AI (it nhat 1 lan) |

**Dinh tinh (8-12 nguoi):**

| Nhom | So luong | Tieu chi chon | Phuong phap |
|------|----------|---------------|-------------|
| SV/Cuu SV | 4-5 nguoi | Da nganh, da tinh trang viec lam, co va chua su dung AI thuong xuyen | Purposive sampling |
| Nha tuyen dung/HR | 2-3 nguoi | HR managers tai cac DN da ung dung AI; da nghe/quy mo | Purposive + snowball |
| Chuyen gia/GV | 2-3 nguoi | Giang vien DH hoac chuyen gia CNTT/kinh te lao dong | Purposive |

---

### 4.3. Pipeline Phan tich Du lieu

```
DU LIEU DINH LUONG (SPSS)
──────────────────────────
Buoc 1: Lam sach du lieu (data cleaning)
  → Loai phieu khong hop le, kiem tra missing values, outliers

Buoc 2: Thong ke mo ta (Descriptive Statistics)
  → Tan suat, trung binh, do lech chuan, histogram

Buoc 3: Kiem tra do tin cay (Reliability Analysis)
  → Cronbach's Alpha >= 0.6 cho tung thang do
  → Corrected item-total correlation >= 0.3
  → Loai item khong dat va chay lai

Buoc 4: Phan tich nhan to kham pha (EFA)
  → KMO >= 0.5
  → Bartlett's test of sphericity: p < 0.05
  → Factor loading >= 0.5
  → Eigenvalue > 1
  → Tong phuong sai trich >= 50%
  → Phuong phap: Principal Axis Factoring + Promax rotation

Buoc 5: Hoi quy da bien (Multiple Regression)
  → Kiem dinh H1, H2: DIS + AUG + SKG → CRD
  → Kiem tra gia dinh:
    • Da cong tuyen: VIF < 10 (ly tuong < 5)
    • Tu tuong quan: Durbin-Watson 1.5-2.5
    • Phuong sai sai so thay doi: bieu do scatter
    • Phan phoi chuan phan du: bieu do histogram + P-P plot

Buoc 6: Hoi quy dieu tiet (Moderated Regression)
  → Kiem dinh H3: AIC × MUL → CRD
  → 3 buoc: (1) AIC → CRD; (2) AIC + MUL; (3) AIC + MUL + AIC×MUL
  → So sanh Delta R² giua cac buoc

Buoc 7: Kiem dinh bo sung
  → t-test doc lap: so sanh CRD theo gioi tinh
  → ANOVA 1 yeu to: so sanh CRD theo nganh hoc
  → Post-hoc Tukey/Bonferroni neu ANOVA co y nghia


DU LIEU DINH TINH (Thematic Analysis)
──────────────────────────────────────
Buoc 1: Chep ban (transcription)
  → Chuyen file ghi am thanh van ban

Buoc 2: Lam quen du lieu
  → Doc di doc lai nhieu lan, ghi chu ban dau

Buoc 3: Ma hoa mo (open coding)
  → Gan ma (codes) cho tung doan y nghia

Buoc 4: Tim chu de (searching for themes)
  → Nhom cac ma thanh chu de lon hon

Buoc 5: Kiem tra chu de (reviewing themes)
  → So sanh chu de voi du lieu goc va ket qua dinh luong

Buoc 6: Dinh nghia va viet bao cao
  → Mo ta chi tiet tung chu de kem trich dan
```

---

## 5. Ma tran Lien ket: RQ — Gap — Gia thuyet — Phuong phap

| Cau hoi | Research Gap | Gia thuyet | Bien chinh | Phuong phap | Chuong |
|---------|-------------|------------|------------|-------------|--------|
| RQ1 | Gap 1, 2 | H1 | DIS, AUG, CRD | Thong ke mo ta + Hoi quy + Phong van | 3.1, 3.2 |
| RQ2 | Gap 4 | H2 | SKG, CRD | Thong ke mo ta + Hoi quy + Phong van | 3.1, 3.2 |
| RQ3 | Gap 1, 3, 5 | H1, H2, H3 | DIS, AUG, SKG, AIC, MUL, CRD | Hoi quy da bien + Hoi quy dieu tiet | 3.1 |
| RQ4 | Gap 4, 5 | — | — | Thematic analysis + Tong hop | 3.2, 3.4 |

---

## 6. Cong cu Do luong Bo sung: Ma tran Ky nang (Skills Matrix)

### 6.1. Muc dich

Ma tran ky nang (Skills Matrix) la cong cu do luong bo sung phuc vu RQ2 (do luong khoang cach ky nang). Thay vi chi do khoang cach ky nang chung qua 5 items SKG, ma tran nay do luong khoang cach cu the cho tung ky nang AI.

### 6.2. Cau truc

Sinh vien tu danh gia 8 ky nang AI cu the (SK1-SK8) tren 2 chieu:
- **Chieu A — Muc do quan trong:** Ky nang nay quan trong nhu the nao cho cong viec trong boi canh AI? (Likert 1-5)
- **Chieu B — Muc do thanh thao:** Ban tu danh gia minh thanh thao ky nang nay o muc nao? (Likert 1-5)

| Ma | Ky nang | Chieu A (Quan trong) | Chieu B (Thanh thao) |
|----|---------|---------------------|---------------------|
| SK1 | Viet chi thi (prompt) cho AI hieu qua | 1-5 | 1-5 |
| SK2 | Danh gia va kiem tra ket qua AI tao ra | 1-5 | 1-5 |
| SK3 | Ket hop AI voi ky nang chuyen mon cua minh | 1-5 | 1-5 |
| SK4 | Tu duy phan bien (critical thinking) khi lam viec voi AI | 1-5 | 1-5 |
| SK5 | Giao tiep va hop tac voi dong nghiep ve ung dung AI | 1-5 | 1-5 |
| SK6 | Tu hoc va cap nhat ky nang AI moi lien tuc | 1-5 | 1-5 |
| SK7 | Phan tich du lieu co ban de ho tro ra quyet dinh | 1-5 | 1-5 |
| SK8 | Hieu biet ve dao duc AI, bien kien (bias), ban quyen, quyen rieng tu | 1-5 | 1-5 |

### 6.3. Cach tinh khoang cach ky nang

```
SK_gap(i) = SK(i)_B - SK(i)_A   (Khoang cach tung ky nang)
SK_gap_mean = MEAN(SK1_gap, SK2_gap, ..., SK8_gap)   (Khoang cach trung binh)
```

Gia tri am (SK_gap < 0) cho thay sinh vien chua dat muc thanh thao so voi muc do quan trong nhan thuc duoc — tuc la ton tai khoang cach ky nang.

> **Ghi chu:** Ma tran ky nang la cong cu do luong bo sung cho RQ2, cung cap buc tranh chi tiet hon ve khoang cach ky nang so voi thang do SKG tong quat. Ket qua SK_gap_mean co the duoc su dung nhu bien kiem soat hoac bien bo sung trong phan tich hoi quy.

---

*Agent 02/07 — Outline Architect | Pipeline NCKH v2.0*
