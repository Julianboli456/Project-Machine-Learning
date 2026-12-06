# Prediksi Harga Rumah di Ames, Iowa

Proyek individu mata kuliah Pembelajaran Mesin (S2 Teknik Informatika, Universitas Hasanuddin).
Memprediksi `SalePrice` dari 79 fitur pada dataset Kaggle *House Prices: Advanced Regression Techniques*.

**Penulis:** Julian Eugenio Boli (D082261029)

## Ringkasan
- Tugas: regresi pada log harga. Metrik utama RMSLE; pendukung MAE (dolar) dan R².
- Validasi: hold-out 20% (292 baris, dibuka satu kali) + 5-fold CV pada data latih. Seluruh praproses berada di dalam pipeline (tanpa kebocoran).
- Model: Dummy, regresi linear (baseline), Ridge (L2), Lasso (L1), ElasticNet, HistGradientBoosting.
- Hasil: Ridge terpilih. RMSLE CV 0,107 ± 0,007; RMSLE hold-out 0,126 (95% CI 0,103–0,153), MAE 14.191 dolar, R² 0,915.
- Pengaruh transformasi log target dan pembuangan outlier belum diuji secara eksperimen (lihat bagian keterbatasan di notebook).

## Cara menjalankan
1. Unduh `train.csv` dari Kaggle: https://www.kaggle.com/c/house-prices-advanced-regression-techniques/data (perlu akun Kaggle). Berkas data tidak disertakan di repositori ini.
2. Letakkan `train.csv` di folder yang sama dengan notebook.
3. Pasang pustaka: `pip install -r requirements.txt`
4. Jalankan notebook dari sel pertama sampai terakhir (Restart & Run All, sekitar 10 menit). Seed acak = 42.

Notebook membuat `holdout_ids.csv` sendiri saat dijalankan.

## Versi pustaka yang dipakai
Python 3.13.9, numpy 2.3.5, pandas 2.3.3, scikit-learn 1.7.2 (matplotlib dan jupyter versi terbaru).

## Sumber data
De Cock, D. (2011). Ames, Iowa: Alternative to the Boston Housing Data as an end of semester regression project. *Journal of Statistics Education, 19*(3). Data dari Kaggle tunduk pada ketentuan kompetisinya.
