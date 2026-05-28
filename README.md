# Pemodelan Kausal — Causal Inference

**Nama:** Rezka Mulya  
**NIM:** 25907123  
**Tools:** R Studio + dagitty, ggdag, mediation, CausalImpact, ggplot2, dplyr

---

## Daftar Latihan

| No | Topik | Metode Utama |
|----|-------|-------------|
| 1 | Identifikasi Backdoor Path | DAG dengan `dagitty` |
| 2 | Simpson's Paradox | Stratifikasi + DAG confounder/mediator |
| 3 | Backdoor Adjustment Manual | Backdoor adjustment formula |
| 4 | Counterfactual Individu | Structural Causal Model (SCM) |
| 5 | CausalImpact — Interpretasi Output | Bayesian structural time series |
| 6 | Mediation Analysis Lengkap | Baron-Kenny + Bootstrap |

---

## Package yang Dibutuhkan

```r
install.packages(c(
  "dagitty",
  "ggdag",
  "ggplot2",
  "dplyr",
  "mediation",
  "CausalImpact",
  "zoo",
  "diagram"
))
```

---

## Latihan 1: Identifikasi Backdoor Path

**Tujuan:** Mengidentifikasi semua path dari R ke K pada DAG sederhana dan menentukan adjustment set yang diperlukan.

**DAG:**
```
R → T → K
R → K
```

**Temuan Utama:**
- Terdapat dua path dari R ke K: langsung (R → K) dan melalui mediator (R → T → K).
- Tidak ada backdoor path karena tidak ada panah yang masuk ke R.
- Efek total teridentifikasi **tanpa adjustment** (`adjustmentSets = {}`).
- Untuk mengestimasi **direct effect** R → K, variabel T (mediator) harus dikontrol — namun ini berisiko membuka collider bias.

**Kode Kunci:**
```r
library(dagitty)

dag <- dagitty('dag {
  R -> T
  T -> K
  R -> K
}')

# Efek total: tidak perlu adjustment
adjustmentSets(dag, X = "R", Y = "K", effect = "total")  # {}

# Direct effect: kontrol mediator T
adjustmentSets(dag, X = "R", Y = "K", effect = "direct") # { T }
```

---

## Latihan 2: Simpson's Paradox

**Tujuan:** Mendeteksi Simpson's Paradox menggunakan data kesembuhan yang distratifikasi berdasarkan jenis kelamin.

**Data:**

| Jenis Kelamin | Treatment | Sembuh | Total | % |
|---|---|---|---|---|
| Pria | Ya | 70 | 100 | 70% |
| Pria | Tidak | 60 | 100 | 60% |
| Wanita | Ya | 80 | 100 | 80% |
| Wanita | Tidak | 60 | 100 | 60% |

**Marginal:** Treatment Ya = 75%, Treatment Tidak = 60%

**Temuan Utama:**
- **Tidak terjadi Simpson's Paradox** — arah hubungan konsisten di semua level (marginal maupun per subkelompok).
- Paradoks baru terjadi jika arah hubungan *berbalik* antara data agregat dan data per subkelompok.
- Jenis kelamin berperan sebagai **confounder** (DAG 1) atau **mediator** (DAG 2) tergantung asumsi kausal yang diyakini.
- Pilihan data yang "benar" bergantung pada struktur DAG, bukan sekadar statistik deskriptif.

**Dua DAG yang Mungkin:**
```
# DAG 1 — Confounder
JenisKelamin → Treatment
JenisKelamin → Sembuh
Treatment → Sembuh

# DAG 2 — Mediator
Treatment → JenisKelamin → Sembuh
Treatment → Sembuh
```

---

## Latihan 3: Backdoor Adjustment Manual

**Tujuan:** Menghitung Average Causal Effect (ACE) menggunakan backdoor adjustment formula secara manual.

**Formula Backdoor Adjustment:**

$$P(Y=Ya \mid do(X=x)) = \sum_z P(Y=Ya \mid X=x, Z=z) \cdot P(Z=z)$$

**Hasil:**

| Metode | Estimasi |
|--------|----------|
| P(Y=Ya \| do(X=Ya)) | 0.2900 |
| P(Y=Ya \| do(X=Tidak)) | 0.2717 |
| **ACE** | **0.0183** |
| Estimasi Naif | 0.0400 |
| Bias (naive − ACE) | 0.0217 |

**Temuan Utama:**
- Z (Kolesterol Tinggi) **tidak memenuhi** backdoor criterion karena merupakan **descendant dari X** (mediator, bukan confounder).
- Mengkondisikan Z memblokir indirect path X → Z → Y sehingga hanya direct effect yang tersisa → estimasi *under*.
- Estimasi naif justru lebih tepat karena tidak ada confounder dalam DAG ini.

---

## Latihan 4: Counterfactual Individu

**Tujuan:** Menghitung Individual Treatment Effect (ITE) menggunakan framework Structural Causal Model (SCM) dengan tiga langkah: Abduction → Action → Prediction.

**Data Pasien (Sari):**
- Usia = 35, X = 1 (minum obat), Y = 20
- SCM: `Y = 12X − 0.1·Usia² + U_Y`

**Langkah-langkah:**

```
1. Abduction  → Hitung U_Y dari data nyata Sari → U_Y = 130.5
2. Action     → Intervensi: ganti X = 0, pertahankan Usia & U_Y
3. Prediction → Y_cf = 12(0) − 0.1(35²) + 130.5 = 8
```

**Hasil:**

| Metrik | Nilai |
|--------|-------|
| Y Aktual | 20 |
| Y Kontrafaktual (X=0) | 8 |
| **ITE** | **12** |
| ATE (Populasi) | 12 |

**Catatan:** ITE = ATE pada model linear-aditif ini karena tidak ada efek interaksi. Pada model non-linear, ITE tiap individu bisa sangat berbeda dari ATE.

---

## Latihan 5: CausalImpact — Interpretasi Output

**Tujuan:** Mengestimasi efek kausal intervensi pada data time series menggunakan CausalImpact, serta memahami dampak bila variabel kontrol ikut terdampak intervensi.

**Setup:**
- 200 titik waktu mingguan (2024–2028), intervensi dimulai di periode ke-150.
- Efek nyata yang ditanamkan: **+8 unit**.

**Perbandingan Hasil:**

| Metrik | Skenario Ideal | Skenario Bias |
|--------|:--------------:|:-------------:|
| Estimasi Efek Rata-rata | **8.1** | 4.5 |
| Efek Kumulatif | 412.0 | 228.4 |
| p-value | 0.00127 | 0.00127 |
| Prob. of Effect | 99.87% | 99.87% |

**Temuan Utama:**
- Skenario ideal menghasilkan estimasi 8.1 — sangat akurat mendekati nilai nyata.
- Skenario bias (kontrol terdampak +5) menyebabkan **underestimation** menjadi 4.5, hampir separuh nilai aslinya.
- Penyebab: model menaikkan prediksi kontrafaktual karena "mengira" kenaikan kontrol adalah tren alami.
- **Asumsi kunci CausalImpact:** variabel kontrol tidak boleh terdampak intervensi.

---

## Latihan 6: Mediation Analysis Lengkap

**Tujuan:** Mendekomposisi efek total framing berita terhadap aksi politik melalui mediator emosi, menggunakan prosedur Baron-Kenny dan bootstrapping.

**Variabel (Dataset `framing`):**

| Peran | Variabel | Deskripsi |
|-------|----------|-----------|
| Treatment (X) | `treat` | Framing berita |
| Mediator (M) | `emo` | Reaksi emosional negatif |
| Outcome (Y) | `cong_mesg` | Aksi politik (kirim pesan ke Kongres) |
| Kovariat | `age, educ, gender, income` | Kontrol confounding |

**Hasil Baron-Kenny:**

| Jalur | Koefisien |
|-------|-----------|
| Path a (X → M) | 1.339 |
| Path b (M → Y) | 0.064 |
| Direct Effect c' (X → Y) | 0.019 |
| Total Effect c | 0.105 |

**Hasil Bootstrapping (1000 simulasi):**

| Estimasi | Nilai | 95% CI | p-value |
|----------|-------|--------|---------|
| ACME (Indirect Effect) | 0.0856 | [0.035, 0.142] | < 0.001 |
| ADE (Direct Effect) | 0.0192 | [−0.105, 0.147] | 0.760 |
| Proportion Mediated | **81.7%** | — | — |

**Temuan Utama:**
- Terjadi **full mediation** — hanya ACME yang signifikan, ADE tidak.
- 81.7% efek framing bekerja melalui pembangkitan emosi.
- Sensitivity analysis: efek mediasi bertahan hingga ρ ≈ 0.35 (ketahanan moderat).

**Diagram Jalur:**
```
        a = 1.339          b = 0.064
Framing ──────────► Emosi ──────────► Aksi Politik
  (X)                (M)                  (Y)
   │                                       ▲
   └───────────── c' = 0.019 ─────────────┘
```

---
