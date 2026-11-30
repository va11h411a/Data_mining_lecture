# Valorant Tournament View Prediction (Full Google Colab Pipeline)

Proyek analisis dan prediksi jumlah **views** siaran turnamen Valorant di YouTube untuk menentukan **hari dan jam tayang terbaik** guna memaksimalkan penonton. Seluruh eksekusi dijalankan 100% di **Google Colab** dengan **Google Drive** sebagai penyimpanan bersama antar-notebook.

## Arsitektur Pipeline

1. **Tahap 1 — Data Mining:** [`01_youtube_mining.ipynb`](https://colab.research.google.com/github/va11h411a/Data_mining_lecture/blob/main/01_youtube_mining.ipynb)
   - Mengambil metadata livestream dari 5 channel resmi VCT (`@ValorantEsports`, `@VCTPacific`, `@valorant_americas`, `@vctemea`, `@VALORANTEsportsCN`) menggunakan **YouTube Data API v3**.
   - Menyimpan waktu mulai siaran (`actualStartTime` / `scheduledStartTime` / `publishedAt`) dalam UTC untuk analisis hari dan jam tayang.
   - Menyimpan output ke Google Drive: `MyDrive/Polines/Polines Semester 5/Data Mining/Valorant Prediction/data/raw/raw_youtube_vct_valorant.csv`.
2. **Tahap 2 — Preprocessing, Modeling & Rekomendasi Jadwal:** [`02_preprocess_modeling_schedule.ipynb`](https://colab.research.google.com/github/va11h411a/Data_mining_lecture/blob/main/02_preprocess_modeling_schedule.ipynb)
   - Membaca raw CSV dari Google Drive, membersihkan & menerjemahkan judul, mengekstrak fitur waktu per region (`REGION_TZ_MAP`) dan WIB (`Asia/Jakarta`), membandingkan beragam model ML + ensemble (`VotingRegressor`, `StackingRegressor`, `WeightedBlendRegressor`), dan mencari kombinasi **hari & jam terbaik per region**.
   - Menyimpan output ke Google Drive: `data/processed/vct_preprocessed.csv`, `artifacts/best_view_predictor.joblib`, dan `artifacts/schedule_recommendations.csv`.

> Notebook praktikum awal tetap tersimpan di `Praktikum_Analisis_Data_Video.ipynb` sebagai referensi.

## Cara Menjalankan di Google Colab (Tanpa Lokal)

1. Buat API Key **YouTube Data API v3** di [Google Cloud Console](https://console.cloud.google.com/).
2. Push perubahan lokal ke GitHub:
   ```powershell
   git add .
   git commit -m "Add Stage 1 mining notebook"
   git push origin main
   ```
3. Buka [`01_youtube_mining.ipynb` di Google Colab](https://colab.research.google.com/github/va11h411a/Data_mining_lecture/blob/main/01_youtube_mining.ipynb).
4. Di Colab, buka menu **Secrets** (ikon kunci di panel kiri), tambahkan `YOUTUBE_API_KEY`, dan aktifkan **Notebook access**.
5. Jalankan **Runtime -> Run all** dan izinkan akses Google Drive saat diminta.
