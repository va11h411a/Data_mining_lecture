# Valorant Tournament View Prediction & Schedule Optimization

Proyek *Data Mining* untuk memprediksi jumlah **views** siaran turnamen Valorant di YouTube berdasarkan metadata pra-tayang, guna membantu menentukan **hari dan jam tayang terbaik** (per region maupun ekuivalen **WIB**) agar memperoleh jumlah penonton maksimal saat turnamen diselenggarakan secara online.

Seluruh pipeline dirancang berjalan **100% di Google Colab** tanpa proses lokal, dengan **Google Drive** sebagai *shared storage* antar-notebook.

---

## Tim Penyusun

| No | Nama | NIM | Kelas |
|---|---|---|---|
| 1 | Cezar Nareswara Respati | `4.33.24.2.05` | `TI-3C` |
| 2 | Paulus Ale Kristiawan | `4.33.24.2.17` | `TI-3C` |

---

## Latar Belakang & Tujuan Proyek

Penyelenggaraan turnamen esports secara online sangat bergantung pada ketepatan jadwal tayang. Menayangkan pertandingan di luar jam *prime time* audiens berisiko menurunkan jangkauan penonton secara signifikan.

**Tujuan utama proyek ini:**
1. **Akuisisi Data Otomatis & Presisi Waktu:** Mengumpulkan metadata historis siaran livestream turnamen Valorant beserta timestamp mulai tayang (`actualStartTime` / `scheduledStartTime`) menggunakan **YouTube Data API v3**.
2. **Prediksi Jumlah Views:** Membangun model regresi dan *ensemble learning* untuk memprediksi potensi `view_count` turnamen hanya dari fitur yang tersedia **sebelum siaran berlangsung** (region, tier turnamen, fase pertandingan, hari, jam, durasi estimasi, dan kontrol umur video).
3. **Optimasi Jadwal Tayang:** Mensimulasikan kombinasi **7 hari × 24 jam (`168` slot)** untuk setiap region guna menemukan hari dan jam dengan prediksi views dan persentase *uplift* tertinggi.

---

## Arsitektur Pipeline (Full Google Colab)

```text
[YouTube Data API v3]
        │
        ▼
01_youtube_mining.ipynb
  • Mount Google Drive & baca YOUTUBE_API_KEY dari Colab Secrets
  • Ambil daftar uploads & metadata batch (50 video/request) dari 5 channel VCT
  • Simpan timestamp stream_start_utc & extracted_at_utc
        │
        ▼  Google Drive: .../data/raw/raw_youtube_vct_valorant.csv
02_preprocess_modeling_schedule.ipynb
  • Cleaning, validasi target & translasi judul Mandarin (VCT_CN_DICT + MarianMT)
  • Feature engineering waktu lokal per region (REGION_TZ_MAP) & WIB (Asia/Jakarta)
  • Cyclical encoding (sin/cos), tournament_tier, match_stage (anti data leakage)
  • EDA heatmap historis + benchmark 19 model (16 base + 3 ensemble)
  • Simulasi 7x24 per region -> Rekomendasi Hari & Jam Terbaik
        │
        ▼  Google Drive: .../data/processed/ & .../artifacts/
```

### Daftar File Repository
- **[`01_youtube_mining.ipynb`](https://colab.research.google.com/github/va11h411a/Data_mining_lecture/blob/main/01_youtube_mining.ipynb)** — Notebook Tahap 1 untuk ekstraksi metadata YouTube via YouTube Data API v3.
- **[`02_preprocess_modeling_schedule.ipynb`](https://colab.research.google.com/github/va11h411a/Data_mining_lecture/blob/main/02_preprocess_modeling_schedule.ipynb)** — Notebook Tahap 2 untuk preprocessing, EDA, multi-model benchmark & ensemble, serta optimasi jadwal per region.

### Struktur Penyimpanan di Google Drive
```text
MyDrive/Polines/Polines Semester 5/Data Mining/Valorant Prediction/
├── data/
│   ├── raw/
│   │   └── raw_youtube_vct_valorant.csv      # Output Notebook 1 (1.250 video x 29 kolom)
│   └── processed/
│       └── vct_preprocessed.csv              # Output preprocessing (1.250 video x 57 kolom)
└── artifacts/
    ├── best_view_predictor.joblib            # Model ensemble terbaik tersimpan
    └── schedule_recommendations.csv          # Tabel simulasi 7x24 per region
```

---

## Ringkasan Metodologi & Hasil Eksperimen

### 1. Dataset & Preprocessing
- **Sumber Data:** 5 channel resmi VCT (`@ValorantEsports`, `@VCTPacific`, `@valorant_americas`, `@vctemea`, `@VALORANTEsportsCN`) — masing-masing `250` video livestream (`total 1.250 video`), usia tayang `> 7 hari`, durasi `>= 300 detik`.
- **Fitur Input (`19` fitur pra-tayang):** waktu lokal per region (`start_hour_local`, `dow_local`, *cyclical* `sin/cos`, `is_weekend_local`, `start_month_local`), domain turnamen (`tournament_tier`, `match_stage`), panjang judul, `duration_log`, `channel_subscribers_log`, `days_since_stream_log`, dan `query_source`.
- **Anti-Leakage:** Fitur pasca-tayang (`like_count`, `comment_count`, `engagement_rate`, `views_per_day`) tidak digunakan sebagai input model, serta `ColumnTransformer` (`SimpleImputer`, `StandardScaler`, `OneHotEncoder`) hanya di-*fit* pada data training (`1.000` train / `250` test).

### 2. Perbandingan Model Terbaik (5-Fold CV & Hold-Out Test Set)
Dari **19 model** yang diuji (Linear/Regularized, SVR, KNN, MLP, Decision Tree, Bagging, Random Forest, Extra Trees, Gradient Boosting, HistGBR, XGBoost, LightGBM, CatBoost, serta 3 Meta-Ensemble), **3 besar didominasi oleh model ensemble**:

| Peringkat | Model | CV R² (Log) | Test R² (Log) | Test R² (Views Asli) | MAE (Views) | MedAE (Views) |
|---|---|---|---|---|---|---|
| **1** | **`Ensemble: WeightedBlend Top-4`** *(XGBoost, LightGBM, Extra Trees, Bagging)* | **0.8603** | 0.8475 | 0.8518 | 78,803 | 31,299 |
| **2** | **`Ensemble: Stacking (RidgeCV)`** | 0.8568 | 0.8441 | **0.8587** | **75,760** | 26,431 |
| **3** | **`Ensemble: Voting (Sklearn Top-4)`** | 0.8541 | 0.8419 | 0.8532 | 78,618 | 30,148 |
| **4** | `XGBoost` *(model tunggal terbaik CV)* | 0.8523 | **0.8494** | 0.8473 | 83,568 | 27,975 |

### 3. Rekomendasi Jadwal Terbaik #1 Per Region (Simulasi 30 Hari)

| Region | Skenario | Jadwal Terbaik (Lokal) | Ekuivalen WIB | Prediksi Views | Uplift vs Rata-Rata |
|---|---|---|---|---|---|
| **VCT Pacific** | Regional_League \| Playoffs | Minggu 17:00 (`Asia/Seoul`) | **Minggu 15:00 WIB** | 615,117 | **+40.6%** |
| **VCT Americas** | Regional_League \| Playoffs | Minggu 09:00 (`America/Los_Angeles`) | **Minggu 23:00 WIB** | 150,605 | **+61.5%** |
| **VCT EMEA** | Regional_League \| Playoffs | Minggu 17:00 (`Europe/Berlin`) | **Minggu 22:00 WIB** | 184,108 | **+85.9%** |
| **VCT China** | Regional_League \| Playoffs | Selasa 10:00 (`Asia/Shanghai`) | **Selasa 09:00 WIB** | 88,536 | **+85.9%** |
| **VCT Global** | Masters \| Playoffs | Senin 08:00 (`UTC`) | **Senin 15:00 WIB** | 1,349,707 | **+22.8%** |

---

## Cara Menjalankan di Google Colab

1. Buat API Key **YouTube Data API v3** gratis di [Google Cloud Console](https://console.cloud.google.com/).
2. Buka [`01_youtube_mining.ipynb`](https://colab.research.google.com/github/va11h411a/Data_mining_lecture/blob/main/01_youtube_mining.ipynb) di Colab.
3. Buka menu **Secrets** (ikon kunci di sidebar kiri Colab), tambahkan `YOUTUBE_API_KEY`, dan aktifkan toggle **Notebook access**.
4. Jalankan **Runtime → Run all** dan izinkan akses Google Drive.
5. Setelah `raw_youtube_vct_valorant.csv` tersimpan di Drive, buka [`02_preprocess_modeling_schedule.ipynb`](https://colab.research.google.com/github/va11h411a/Data_mining_lecture/blob/main/02_preprocess_modeling_schedule.ipynb) lalu jalankan **Runtime → Run all**.
