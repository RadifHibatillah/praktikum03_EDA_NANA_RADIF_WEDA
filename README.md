# Analisis Pola Dropout dan Keberhasilan Akademik Mahasiswa Pendidikan Tinggi

Repositori Proyek Kelompok **Kelompok 1 (Triaxis)** — Mata Kuliah **Exploratory Data Analysis (KMTI21133, 3 SKS)**, Semester Ganjil 2026/2027, Program Studi Teknik Informatika, STT Terpadu Nurul Fikri.

---

## 1. Tujuan & Latar Belakang Proyek
Tingkat putus kuliah (*dropout*) di perguruan tinggi berdampak langsung pada efisiensi institusi pendidikan dan keberlanjutan studi mahasiswa. Proyek ini mengeksplorasi sejauh mana faktor kesulitan finansial (tunggakan biaya kuliah dan status debitur) berkaitan dengan risiko mahasiswa mengalami *dropout*, dibandingkan dengan faktor dukungan beasiswa, performa akademik semester awal (semester 1 dan 2), serta usia mahasiswa saat pertama kali mendaftar. Hasil analisis diharapkan menjadi rujukan berbasis bukti bagi pengelola program studi dan bagian kemahasiswaan dalam merancang intervensi dini bagi mahasiswa berisiko tinggi.

---

## 2. Pertanyaan Analisis

### Pertanyaan Payung
> *"Bagaimana pola keterkaitan antara kesulitan finansial (tunggakan SPP dan status debitur), dukungan beasiswa, performa akademik semester awal, dan usia saat mendaftar terhadap tingginya risiko mahasiswa mengalami Dropout di perguruan tinggi, serta apa implikasinya bagi kebijakan intervensi akademik institusi?"*

### Pertanyaan Turunan & Variabel Terkait
1. **Dampak Dukungan Beasiswa terhadap Kelulusan dan Dropout**
   - **Pertanyaan:** Bagaimana perbedaan proporsi kelulusan (`Graduate`) dan putus kuliah (`Dropout`) antara mahasiswa penerima beasiswa dan non-beasiswa, serta bagaimana kaitannya dengan status pembayaran SPP?
   - **Variabel yang digunakan:** `Scholarship holder`, `Tuition fees up to date`, `Debtor`, `Target`
2. **Pola Performa Akademik Semester 1 dan Semester 2**
   - **Pertanyaan:** Bagaimana perbandingan capaian nilai dan kelulusan mata kuliah di semester 1 dan semester 2 antara mahasiswa yang `Dropout` dan `Graduate`, serta apakah penurunan capaian antarsemester menjadi indikator kuat risiko `Dropout`?
   - **Variabel yang digunakan:** `Curricular units 1st sem (grade)`, `Curricular units 2nd sem (grade)`, `Curricular units 1st sem (approved)`, `Curricular units 2nd sem (approved)`, `Target`
3. **Kerentanan Dropout Berdasarkan Usia Saat Mendaftar**
   - **Pertanyaan:** Apakah mahasiswa yang mendaftar pada kelompok usia lebih tua memiliki tingkat kerentanan `Dropout` yang lebih besar dibandingkan mahasiswa reguler yang mendaftar di usia muda?
   - **Variabel yang digunakan:** `Age at enrollment`, `Daytime/evening attendance`, `Marital status`, `Target`

---

## 3. Sumber Data, Lisensi, & Penanganan Data Pribadi
- **Nama Dataset:** *Predict Students' Dropout and Academic Success*
- **Sumber Primer:** UCI Machine Learning Repository — Realinho et al. (Instituto Politécnico de Portalegre, Portugal)
- **Tautan Akses:** https://archive.ics.uci.edu/dataset/697/predict+students+dropout+and+academic+success
- **Lisensi:** Creative Commons Attribution 4.0 International (CC BY 4.0)
- **Ukuran & Komposisi Data:** 4.424 baris × 35 variabel (34 variabel prediktor numerik dan kategorikal terkode, serta 1 variabel target kategorikal: `Graduate` = 2.209, `Dropout` = 1.421, `Enrolled` = 794).
- **Aturan Integritas Data Mentah (`data/raw/`):** Berkas `data/raw/dataset.csv` bersifat *read-only* dan tidak pernah diubah, ditimpa, atau dirapikan secara manual. Seluruh proses pembersihan dijalankan melalui kode di `notebooks/02_cleaning.ipynb` dan disimpan ke `data/processed/cleaned_dataset.csv`.
- **Penanganan Data Pribadi:** Seluruh kolom telah dipetakan ke dalam 3 kategori privasi pada `data_dictionary.md`. Dataset sudah teranonimisasi penuh dari sumber primer dan tidak memuat pengenal langsung (nama, NIM, alamat, maupun kontak pribadi).

---

## 4. Struktur Repositori
Struktur direktori mengikuti standar repositori proyek mata kuliah Exploratory Data Analysis (M1–M5):

```text
praktikum03_EDA_NANA_RADIF_WEDA-main/
├── README.md                                  # Dokumentasi utama, pertanyaan analisis, panduan, & rotasi peran
├── requirements.txt                           # Daftar pustaka Python beserta versinya
├── data_dictionary.md                         # Kamus data (nama, tipe, satuan, deskripsi, sumber, kategori privasi)
├── cleaning_log.md                            # Log keputusan pembersihan data & justifikasinya (M2)
├── AI_usage_log.md                            # Log transparansi penggunaan AI generatif (M1–M5)
├── data/
│   ├── raw/
│   │   └── dataset.csv                        # Data mentah asli (4.424 × 35, dilarang diubah/ditimpa)
│   └── processed/
│       └── cleaned_dataset.csv                # Data bersih hasil pemrosesan notebook (M2)
├── notebooks/
│   ├── 01_quality.ipynb                       # Diagnosis 5 dimensi kualitas data & pola missing values (M2)
│   ├── 02_cleaning.ipynb                      # Pembersihan data, validasi sebelum-sesudah, & ekspor (M2)
│   ├── 03_univariate.ipynb                    # Analisis univariat: distribusi, sebaran, & outlier (M3)
│   ├── 04_multivariate.ipynb                  # Analisis bivariat & multivariat: korelasi, crosstab, faceting (M3)
│   └── 05_advanced.ipynb                      # Analisis lanjut: regresi eksploratif, clustering, & PCA (M5)
├── knime/
│   └── M4_Workflow_Kelompok1_EDA.knwf         # Workflow KNIME & validasi silang Python vs KNIME (M4)
└── reports/
    ├── M1_Proposal_Kelompok1.pdf              # Proposal proyek & bukti lisensi sumber data (M1)
    ├── Data_Quality_Report_M2.pdf             # Laporan diagnosis & pembersihan kualitas data (M2)
    ├── M3_Slide_Progres_Kelompok1.pdf         # Slide presentasi progres EDA tahap 1 (M3)
    ├── M4_Catatan_Perbandingan_Kelompok1.pdf  # Catatan perbandingan pendekatan Python & KNIME (M4)
    ├── M5_Laporan_Akhir_Kelompok1.pdf         # Laporan akhir lengkap 12–20 halaman (M5)
    ├── M5_Slide_Akhir_Kelompok1.pdf           # Slide presentasi akhir (M5)
    └── figures/
        ├── boxplot.png                        # Visualisasi Box Plot distribusi variabel utama
        ├── heatmap.png                        # Visualisasi Heatmap korelasi Pearson & Spearman
        ├── scatterplot.png                    # Visualisasi Scatter Plot hubungan performa akademik
        └── workflow_knime.png                 # Tangkapan layar kanvas workflow KNIME (M4)
