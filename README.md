# Analisis Pola Dropout dan Keberhasilan Akademik Mahasiswa Pendidikan Tinggi

Repositori Proyek Kelompok **Triaxis (Kelompok 1)** — Mata Kuliah **Exploratory Data Analysis (KMTI21133)**, Program Studi Teknik Informatika, STT Terpadu Nurul Fikri.

## 1. Tujuan & Latar Belakang Proyek
Tingkat putus kuliah (*dropout*) di perguruan tinggi berdampak langsung pada efisiensi institusi pendidikan dan keberlanjutan studi mahasiswa. Proyek ini mengeksplorasi sejauh mana faktor kesulitan finansial (tunggakan biaya kuliah dan status debitur) berkaitan dengan risiko mahasiswa mengalami *dropout*, dibandingkan dengan faktor dukungan beasiswa, performa akademik semester awal (semester 1 dan 2), serta usia mahasiswa saat pertama kali mendaftar.

## 2. Pertanyaan Analisis

### Pertanyaan Payung
> *"Apakah masalah kesulitan finansial—khususnya tunggakan SPP dan status debitur—merupakan faktor yang paling berkaitan dengan tingginya risiko mahasiswa Dropout, jika dibandingkan dengan faktor dukungan beasiswa, performa akademik, dan usia saat mendaftar?"*

### Pertanyaan Turunan & Kolom Terkait
1. **Dampak Dukungan Beasiswa terhadap Kelulusan dan Dropout**
   - **Pertanyaan:** Apakah intervensi berupa pemberian beasiswa menghasilkan persentase kelulusan (`Graduate`) yang lebih tinggi sekaligus menekan angka `Dropout` pada mahasiswa dibandingkan mahasiswa non-beasiswa?
   - **Kolom yang digunakan:** `Scholarship holder`, `Tuition fees up to date`, `Debtor`, `Target`
2. **Pola Performa Akademik Semester 1 dan Semester 2**
   - **Pertanyaan:** Bagaimana perbandingan performa akademik di semester 1 dan semester 2 antara mahasiswa yang `Dropout` dan `Graduate`, serta apakah penurunan nilai antarsemester merupakan indikator kuat sebelum mahasiswa `Dropout`?
   - **Kolom yang digunakan:** `Curricular units 1st sem (grade)`, `Curricular units 2nd sem (grade)`, `Curricular units 1st sem (approved)`, `Curricular units 2nd sem (approved)`, `Target`
3. **Kerentanan Dropout Berdasarkan Usia Saat Mendaftar**
   - **Pertanyaan:** Apakah mahasiswa yang mendaftar pada usia yang lebih tua memiliki tingkat kerentanan `Dropout` yang lebih besar dibandingkan mahasiswa reguler yang mendaftar di usia muda?
   - **Kolom yang digunakan:** `Age at enrollment`, `Daytime/evening attendance`, `Marital status`, `Target`

## 3. Sumber Data & Akses
- **Nama Dataset:** Predict Students' Dropout and Academic Success
- **Sumber Primer:** UCI Machine Learning Repository / Realinho et al. (Instituto Politécnico de Portalegre, Portugal)
- **Lisensi:** Creative Commons Attribution 4.0 International (CC BY 4.0)
- **Ukuran Dataset:** 4.424 baris × 35 variabel (34 variabel prediktor numerik/kategorikal terkode dan 1 variabel target kategorikal: `Graduate` = 2.209, `Dropout` = 1.421, `Enrolled` = 794).
- **Penanganan Privasi:** Dataset sudah teranonimisasi penuh dari sumber primer dan tidak memuat kolom identitas langsung (nama, nomor induk mahasiswa, alamat, maupun kontak pribadi).

## 4. Struktur Repositori
```text
praktikum03_EDA_NANA_RADIF_WEDA-main/
├── README.md                                  # Dokumentasi utama, pertanyaan analisis, panduan, & pembagian peran
├── requirements.txt                           # Daftar pustaka Python beserta versinya
├── data_dictionary.csv                        # Kamus data (nama, tipe, skala, satuan, deskripsi, privasi)
├── cleaning_log_tim.md                        # Log keputusan pembersihan data (M2)
├── AI_usage_log.md                            # Log transparansi penggunaan AI generatif (M1–M4)
├── data/
│   ├── raw/
│   │   └── dataset.csv                        # Data mentah asli (4.424 × 35, dilarang diubah/ditimpa)
│   └── processed/
│       └── cleaned_dataset.csv                # Data bersih hasil pemrosesan notebook (M2)
├── notebooks/
│   ├── 01_quality.ipynb                       # Diagnosis kualitas data (M2)
│   ├── 02_cleaning.ipynb                      # Pembersihan, validasi, & ekspor dataset bersih (M2)
│   ├── 03_univariate.ipynb                    # Analisis univariat: distribusi, sebaran, & outlier (M3)
│   └── 04_multivariate.ipynb                  # Analisis bivariat & multivariat (M3)
├── knime/
│   └── M4_Workflow_Kelompok1_EDA.knwf         # Workflow KNIME & validasi silang Python vs KNIME (M4)
└── reports/
    ├── Data_Quality_Report_M2.pdf             # Laporan kualitas data (M2)
    ├── M4_Catatan_Perbandingan_Kelompok1.pdf  # Laporan perbandingan pipeline Python dan KNIME (M4)
    └── figures/
        ├── boxplot.png                        # Visualisasi Box Plot distribusi variabel utama
        ├── heatmap.png                        # Visualisasi Heatmap korelasi antarvariabel numerik
        └── scatterplot.png                    # Visualisasi Scatter Plot hubungan performa akademik
