# Prediksi Churn 90 Hari pada Toko Online — UAS Sains Data & Pembelajaran Mesin

[![Buka di Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cristinsiringo9-dev/Project-UAS-SDPM-/blob/main/21S23060_Cristin%20R.%20Siringoringo_NotebookUAS.ipynb)

Proyek UAS **21S4104 Sains Data dan Pembelajaran Mesin** (S-1 Manajemen Rekayasa), jalur **Digital/Jasa**.
Penulis: **Cristin R. Siringoringo** · NIM **21S23060** · TA 2026/2027

## Ringkasan
Toko online ingin tahu **pelanggan aktif mana yang tidak akan membeli lagi dalam 90 hari** (churn) agar kampanye retensi tidak boros. Proyek ini membersihkan data transaksi publik, merancang evaluasi temporal bebas *data leakage*, membandingkan **Logistic Regression, ANN/MLP, LSTM, dan GRU**, menjalankan **15 eksperimen** terdokumentasi, dan menerjemahkan hasilnya menjadi tiga keputusan bisnis beserta analisis risiko dan keamanan.

## Hasil utama
| Model | Parameter | ROC-AUC uji | PR-AUC uji |
|---|---|---|---|
| Logistic Regression (C=0,001) | 12 | 0,7539 | 0,672 |
| ANN/MLP | 929 | 0,7543 ± 0,005 | 0,669 |
| LSTM | 1.873 | 0,7544 ± 0,009 | 0,670 |
| GRU | 1.569 | 0,7548 ± 0,009 | 0,672 |

- **Keempat model setara** (selisih lebih kecil dari simpangan baku antar-seed); urutan bulanan tidak menambah informasi di atas fitur agregat. Dipilih Logistic Regression: sederhana, cepat, dapat dijelaskan.
- Dalam **simulasi berbasis asumsi** (bukan dampak terukur), memilih pelanggan hanya dari probabilitas churn kalah dari memilih acak; memeringkat dengan *nilai terancam* (probabilitas × nilai belanja) jauh lebih baik.
- Model lebih lemah pada pelanggan bernilai rendah (ROC-AUC 0,60 vs 0,77) sehingga akun besar memerlukan tinjauan manusia.

## Cara menjalankan
**Dataset tidak disertakan.** Unduh `online_retail_II.xlsx` dari https://archive.ics.uci.edu/dataset/502/online+retail+ii.

1. Klik badge **Buka di Colab** di atas.
2. Pilih **Runtime → Run all**; saat muncul tombol **Choose Files**, pilih `online_retail_II.xlsx`.

Lokal:
```bash
git clone https://github.com/cristinsiringo9-dev/Project-UAS-SDPM-.git
cd Project-UAS-SDPM-
pip install -r requirements.txt
# letakkan online_retail_II.xlsx di folder ini
python "21S23060_Cristin R. Siringoringo_SourceCode.py"
```

## Isi repository
| Berkas | Isi |
|---|---|
| `21S23060_Cristin R. Siringoringo_NotebookUAS.ipynb` | Notebook lengkap beserta output |
| `21S23060_Cristin R. Siringoringo_SourceCode.py` | Kode yang sama dalam bentuk skrip |
| `21S23060_CristinSiringoringo_SlidePresentasi.pptx` | Slide presentasi |
| `dashboard/` | Dashboard Excel |
| `experiments/experiment_log.csv` | Catatan 15 eksperimen (diambil dari dashboard) |
| `outputs/metrics/` | Perbandingan model dan audit kelompok (diambil dari dashboard, nilai dibulatkan sesuai hasil yang tercatat) |
| `outputs/figures/` | Grafik dari output notebook |
| `requirements.txt`, `requirements-freeze.txt` | Kebutuhan lingkungan |

## Data
- **Sumber:** Chen, D. (2012). *Online Retail II*. UCI Machine Learning Repository. https://doi.org/10.24432/C5CG6D — transaksi toko online Inggris, 1 Des 2009 – 9 Des 2011. Lisensi **CC BY 4.0** menurut halaman UCI (mirror lain dapat berbeda).
- **Pembersihan:** 1.067.371 baris → 776.577 baris penjualan valid dari 5.852 pelanggan (dedup sheet yang tumpang tindih, buang baris tanpa Customer ID, kode non-produk, harga ≤ 0).
- **Desain:** unit analisis pelanggan pada cutoff akhir bulan; riwayat 6 bulan; target churn = tidak ada pembelian 90 hari sesudah cutoff; split temporal dengan *purging* (train Mei–Nov 2010, validasi Feb–Mar 2011, uji Jun–Agu 2011); scaler dipelajari dari train saja.
- **Privasi:** Customer ID anonim, tetapi tetap data perilaku. Jangan meng-commit dataset atau berkas hasil skoring pelanggan.

## Keamanan dan etika
Tidak ada kredensial atau dataset di repository. Model bukan untuk keputusan otomatis bernilai besar tanpa tinjauan manusia dan tidak membuktikan sebab-akibat.

## Keterbatasan
Satu peritel UK dan dua tahun data (satu siklus musiman); baris tanpa Customer ID dibuang; prevalensi churn bergeser antar periode; model sekuensial tidak mengungguli baseline; **nilai uang adalah simulasi berbasis asumsi** (uplift 15%, £3 per kontak, margin 30%) dan perlu uji A/B; penjelasan fitur tidak stabil pada fitur berkorelasi.

## Penggunaan AI
Asisten AI digunakan untuk membantu menyusun kerangka kode dan dokumen proyek ini.

## Lisensi
Kode dan dokumen: MIT (lihat [`LICENSE`](LICENSE)). Dataset: milik UCI (CC BY 4.0 menurut halaman UCI), tidak disertakan; wajib atribusi.
