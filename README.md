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
praktikum03_EDA_NANA_RADIF_WEDA/
├── README.md                                  # Dokumentasi utama, pertanyaan analisis, panduan, & rotasi peran
├── requirements.txt                           # Daftar pustaka Python beserta versi minimumnya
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
    ├── Data_Quality_Report_M2.pdf             # Laporan diagnosis & pembersihan kualitas data (M2)
    ├── M4_Catatan_Perbandingan_Kelompok1.pdf  # Catatan perbandingan pendekatan Python & KNIME (M4)
    └── figures/
        ├── boxplot.png                        # Visualisasi Box Plot distribusi variabel utama
        ├── heatmap.png                        # Visualisasi Heatmap korelasi Pearson & Spearman
        └── scatterplot.png                    # Visualisasi Scatter Plot hubungan performa akademik
```

---

## 5. Peta Milestone & Validasi Silang Python–KNIME (M4)

### Ringkasan Deliverable per Milestone
| Milestone | Fokus Deliverable | Berkas Utama |
| --- | --- | --- |
| **M1** | Proposal proyek, kamus data awal, lisensi sumber data, & akuisisi data mentah | `data_dictionary.md`, `data/raw/dataset.csv` |
| **M2** | Diagnosis 5 dimensi kualitas data, pembersihan data, & log keputusan | `notebooks/01_quality.ipynb`, `notebooks/02_cleaning.ipynb`, `cleaning_log.md`, `data/processed/cleaned_dataset.csv`, `reports/Data_Quality_Report_M2.pdf` |
| **M3** | Analisis univariat, bivariat, multivariat (*heatmap*, *scatter*, *crosstab*, *faceting*, variabel perancu) | `notebooks/03_univariate.ipynb`, `notebooks/04_multivariate.ipynb`, `reports/figures/` |
| **M4** | Replikasi pipeline di KNIME & analisis *trade-off* pendekatan *code* vs *low-code* | `knime/M4_Workflow_Kelompok1_EDA.knwf`, `reports/M4_Catatan_Perbandingan_Kelompok1.pdf` |
| **M5** | Analisis lanjut (regresi eksploratif, *K-Means clustering*, PCA), laporan akhir, & *oral defense* | `notebooks/05_advanced.ipynb` |

### Hasil Validasi Silang Python vs KNIME (M4)
Pipeline pemrosesan pada `dataset.csv` (4.424 × 35) telah diuji paralel antara Python dan workflow KNIME (`knime/M4_Workflow_Kelompok1_EDA.knwf`) menggunakan node `Joiner` dan `Math Formula` dengan hasil konsisten (`selisih = 0`):

| Metrik Perbandingan | Hasil Python | Hasil KNIME | Selisih |
| --- | :---: | :---: | :---: |
| `jumlah_baris` | 4424 | 4424 | 0 |
| `jumlah_kolom` | 35 | 35 | 0 |
| `jumlah_missing_value` | 0 | 0 | 0 |
| `jumlah_duplikat` | 0 | 0 | 0 |
| `jumlah_target_graduate` | 2209 | 2209 | 0 |
| `jumlah_target_dropout` | 1421 | 1421 | 0 |
| `jumlah_target_enrolled` | 794 | 794 | 0 |
| `rata_rata_grade_sem1` | 10.64 | 10.64 | 0 |

---

## 6. Cara Menjalankan & Uji Reproduktibilitas

Seluruh skrip menggunakan **path relatif** dari root repositori tanpa ketergantungan pada direktori lokal tertentu (`C:\Users\...` atau `/content/drive/...`).

### Prasyarat Lingkungan
- **Python:** Direkomendasikan **Python 3.10 – 3.13** (agar seluruh *prebuilt wheel* pustaka saintifik terpasang langsung tanpa kompilasi manual).
- **Catatan Pengguna Windows:** Jika muncul pesan pemblokiran *Device Guard / Smart App Control* saat menjalankan `venv\Scripts\pip.exe` atau skrip aktivasi lingkungan virtual, nonaktifkan sementara perlindungan *Real-time / App & Browser Control* di **Windows Security** selama proses uji reproduktibilitas berlangsung, dan gunakan perintah `python -m pip` seperti pada panduan di bawah.

### Langkah Eksekusi
1. **Clone repositori & masuk ke direktori proyek:**
   ```bash
   git clone https://github.com/RadifHibatillah/praktikum03_EDA_NANA_RADIF_WEDA.git
   cd praktikum03_EDA_NANA_RADIF_WEDA
   ```

2. **Buat *virtual environment* & pasang pustaka dari `requirements.txt`:**
   ```bash
   python -m venv venv

   # Aktivasi environment:
   # Windows (Command Prompt):
   venv\Scripts\activate
   # Windows (PowerShell — jika ExecutionPolicy membatasi skrip):
   Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass; .\venv\Scripts\Activate.ps1
   # Linux / macOS:
   source venv/bin/activate

   # Pembaruan pip & instalasi pustaka (gunakan python -m pip agar aman dari blokir pip.exe):
   python -m pip install --upgrade pip
   python -m pip install -r requirements.txt
   ```

3. **Jalankan seluruh notebook secara berurutan (*Restart & Run All*):**
   - `notebooks/01_quality.ipynb` — Memeriksa 5 dimensi kualitas data (`kelengkapan`, `keunikan`, `konsistensi`, `validitas`, `akurasi`) dari `data/raw/dataset.csv`.
   - `notebooks/02_cleaning.ipynb` — Membersihkan data, memvalidasi perbandingan sebelum–sesudah, dan menyimpan hasil ke `data/processed/cleaned_dataset.csv`.
   - `notebooks/03_univariate.ipynb` — Menganalisis distribusi, ukuran pemusatan/sebaran, dan *outlier* tiap variabel utama.
   - `notebooks/04_multivariate.ipynb` — Menghasilkan *heatmap* korelasi Pearson & Spearman (`vmin=-1, vmax=1`), *scatter plot*, *crosstab* ternormalisasi beserta *Cramér's V*, *faceting*, dan evaluasi variabel perancu.
   - `notebooks/05_advanced.ipynb` — Menjalankan *feature engineering* rasio kelulusan SKS, regresi eksploratif (linear & logistik), segmentasi *K-Means clustering*, reduksi dimensi PCA 2D, dan uji signifikansi non-parametrik.

4. **Menjalankan Workflow KNIME (M4):**
   - Buka **KNIME Analytics Platform**, pilih **File → Import KNIME Workflow...**, lalu pilih `knime/M4_Workflow_Kelompok1_EDA.knwf`.
   - Arahkan node `CSV Reader` ke berkas `data/raw/dataset.csv` pada repositori lokal, lalu klik **Execute All (`Shift + F7`)**.

---

## 7. Tim, Rotasi Peran, & Kebijakan Kontribusi

### Anggota Kelompok 1 (Triaxis)
| Nama Anggota | NIM | Fokus Analisis & Kontribusi Utama |
| --- | --- | --- |
| **Muhammad Radifah Hibatillah** | 0110225021 | Pipeline *data quality* & *data cleaning* (`01_quality`, `02_cleaning`), desain arsitektur workflow KNIME, pemodelan lanjut (`05_advanced`), pengelolaan Git, serta analisis **Pertanyaan Turunan 2 & 3** |
| **Klaudia Weda** | 0110225169 | Penyusunan dokumen laporan utama (M1–M5), kurasi visualisasi eksplanatori & *data storytelling*, sintesis **Pertanyaan Payung**, serta desain slide presentasi |
| **Anastasya Nadhia Amelia** | 0110225143 | Penyusunan kamus data (`data_dictionary.md`), audit log transparansi AI (`AI_usage_log.md`), validasi angka perbandingan M4, serta analisis **Pertanyaan Turunan 1** |

### Rotasi Peran Resmi per Milestone (M1–M5)
Sesuai ketentuan proyek, peran **Koordinator**, **Data Engineer**, **Analis**, dan **Penulis / Visual Designer** digilir pada setiap milestone agar seluruh anggota menguasai keseluruhan alur proyek menjelang *oral defense*:

| Milestone | Koordinator | Data Engineer | Analis | Penulis / Visual Designer |
| --- | --- | --- | --- | --- |
| **M1** (Proposal & Akuisisi) | M. Radifah Hibatillah | Anastasya Nadhia Amelia | M. Radifah Hibatillah | Klaudia Weda |
| **M2** (Data Quality Report) | Klaudia Weda | M. Radifah Hibatillah | Anastasya Nadhia Amelia | Klaudia Weda |
| **M3** (EDA Tahap 1) | Anastasya Nadhia Amelia | M. Radifah Hibatillah | M. Radifah Hibatillah & Anastasya Nadhia Amelia | Klaudia Weda |
| **M4** (Workflow KNIME) | M. Radifah Hibatillah | Anastasya Nadhia Amelia | Klaudia Weda | M. Radifah Hibatillah |
| **M5** (Produk Akhir) | Klaudia Weda | M. Radifah Hibatillah | Anastasya Nadhia Amelia | Klaudia Weda |

### Kebijakan Integritas & Transparansi AI
- **Kontribusi Repositori:** Setiap anggota memiliki riwayat *commit* bermakna yang tercatat pada setiap milestone sebagai bukti kontribusi teknis maupun dokumentasi.
- **Penggunaan AI Generatif:** Seluruh bantuan AI generatif dalam penyusunan kode, *debugging*, maupun penyuntingan bahasa dicatat secara terbuka beserta proses verifikasinya di dalam `AI_usage_log.md`.
