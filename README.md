# Superstore Indonesia — Data Analytics & Predictive Modeling

![Program](https://img.shields.io/badge/Dicoding-Analisis_Data_%26_Data_Science-2F81F7?style=flat-square)
![Google Sheets](https://img.shields.io/badge/Google_Sheets-QUERY-555555?style=flat-square&logo=googlesheets&logoColor=white)
![Looker Studio](https://img.shields.io/badge/Looker_Studio-Dashboard-555555?style=flat-square&logo=looker&logoColor=white)
![Orange](https://img.shields.io/badge/Orange-3.40+-555555?style=flat-square)
[![Live](https://img.shields.io/badge/Live-Looker_Studio-2EA44F?style=flat-square)](https://datastudio.google.com/reporting/990d2cf9-ad53-46f0-8bd2-410997248f67/page/txn9F)

Analisis data penjualan ritel Superstore Indonesia periode 2014–2017, mulai dari pembersihan data di Google Sheets, dashboard Looker Studio, hingga model regresi di Orange Data Mining untuk memprediksi keuntungan. Model terbaik (Random Forest) menjelaskan sekitar **65%** variasi keuntungan.

| | |
|---|---|
| **Program** | Dicoding — Submission Analisis Data & Data Science |
| **Jenis** | Individu |
| **Tautan** | [Google Sheets](https://docs.google.com/spreadsheets/d/1hvxayeVmkll0JhXxbFSp-mjeTiAX0RmNx7uF1DzMCsw/edit?gid=1657195239#gid=1657195239) · [Dashboard Looker Studio](https://datastudio.google.com/reporting/990d2cf9-ad53-46f0-8bd2-410997248f67/page/txn9F) |

## Ringkasan

Proyek ini membantu manajemen toko memahami performa penjualan historis dan memperkirakan keuntungan transaksi. Pekerjaannya dibagi menjadi tiga tahap: pembersihan dan analisis data, *business intelligence dashboard*, serta analisis prediktif.

**Pertanyaan / tujuan analisis:**

1. Bagaimana tren penjualan, sebaran wilayah, kategori produk, kota, metode pengiriman, dan pola musiman selama 2014–2017?
2. Berapa perkiraan keuntungan yang didapat dari sebuah transaksi penjualan?

## Dataset

| | |
|---|---|
| **Sumber** | Dataset Superstore Indonesia (sintetis) dari Dicoding |
| **Cakupan** | Transaksi penjualan 2014–2017 dengan 24 kolom pada sheet `sources` |
| **Fitur utama** | `tanggal_pemesanan`, `metode_pengiriman`, `segmen`, `clean_kota`, `provinsi`, `wilayah`, `kategori`, `sub_kategori`, `penjualan`, `kuantitas`, `diskon`, `keuntungan` |

## Struktur Repositori

```text
.
├── synthetic_store_indonesia.xlsx                       # Dataset, pembersihan, dan analisis (Google Sheets)
├── informasi_penjualan_super_market_indonesia (3).pdf   # Ekspor 2 halaman dashboard Looker Studio
├── analisis-prediktif-supermarket.ows                   # Workflow Orange Data Mining
├── url.txt                                              # Tautan Google Sheets dan Looker Studio
└── README.md
```

Sheet pada `synthetic_store_indonesia.xlsx`: `README`, `sources`, `reference_province_to_city`, `reference_postal_code`, `basic_analysis`, `query_analysis`, dan `top_lima_produk`.

## Metodologi

1. **Pembersihan data (Google Sheets)**: menghapus baris duplikat dan transaksi bernilai 0, lalu membuat kolom bersih `clean_tanggal_pengiriman`, `clean_kota`, dan `clean_kode_pos` dengan bantuan sheet referensi. Kolom asli tetap dipertahankan.
2. **Analisis data**: menjawab pertanyaan bisnis dengan formula spreadsheet (`basic_analysis`), fungsi `=QUERY()` berbasis SQL (`query_analysis`), dan 5 produk terlaris (`top_lima_produk`).
3. **Dashboard (Looker Studio)**: dua halaman berisi tren penjualan, penjualan per wilayah, kategori, kota, metode pengiriman, dan bulan.
4. **Analisis prediktif (Orange)**: memprediksi `keuntungan` dari 5 fitur, yaitu penjualan, kuantitas, dan diskon (numerik) serta kota dan metode pengiriman (kategorikal). Tiga model (Linear Regression, Tree, dan Random Forest) dibandingkan dengan *10-fold cross validation*.

## Hasil Utama

**Dashboard penjualan 2014–2017:**

- Total penjualan mencapai **Rp34,7 miliar**.
- Wilayah Central memiliki penjualan tertinggi.
- Porsi kategori: Technology 36,3%, Furniture 32,3%, dan Office Supplies 31,4%.
- Balikpapan menjadi kota dengan penjualan tertinggi (lebih dari Rp4 miliar), disusul Denpasar dan Surabaya.
- Standard Class paling banyak dipilih (59,8%), diikuti Second Class (19,4%), First Class (15,4%), dan Same Day (5,4%).
- Penjualan memuncak pada November, disusul Desember dan September.

**Model prediksi keuntungan (10-fold cross validation):**

| Model | R² | RMSE (Rp) | MAE (Rp) |
|---|---|---|---|
| Random Forest | **0,650** | **2.078.212,93** | **388.840,82** |
| Tree | 0,404 | 2.712.773,24 | 484.396,38 |
| Linear Regression | 0,219 | 3.103.983,55 | 878.934,77 |

Random Forest unggul jauh atas Linear Regression, menandakan hubungan antara diskon, penjualan, kuantitas, kota, dan metode pengiriman terhadap keuntungan bersifat nonlinear.

## Rekomendasi

1. Mengevaluasi kebijakan diskon per rentang nilai, karena diskon besar cenderung berasosiasi dengan keuntungan rendah atau rugi.
2. Menambahkan fitur kategori, sub-kategori, dan wilayah pada iterasi model berikutnya untuk meningkatkan akurasi prediksi.

## Cara Menjalankan

1. **Spreadsheet**: buka tautan Google Sheets atau berkas `synthetic_store_indonesia.xlsx`, lalu periksa sheet `sources` dan sheet analisis.
2. **Dashboard**: buka tautan Looker Studio, atau lihat versi PDF di repositori.
3. **Workflow Orange**: instal Orange Data Mining versi 3.40 atau lebih baru, buka `analisis-prediktif-supermarket.ows`, arahkan widget `File` ke sheet `sources`, lalu lihat hasilnya di widget `Test and Score`.

## Teknologi

![Google Sheets](https://img.shields.io/badge/Google%20Sheets-34A853?style=for-the-badge&logo=googlesheets&logoColor=white)
![Looker Studio](https://img.shields.io/badge/Looker%20Studio-4285F4?style=for-the-badge&logo=looker&logoColor=white)
![Orange Data Mining](https://img.shields.io/badge/%F0%9F%8D%8A%20Orange%20Data%20Mining-FF8C00?style=for-the-badge)

## Penulis

**Gabriel Jel Blessly Aipassa** — [GitHub @BlesslyA](https://github.com/BlesslyA)
