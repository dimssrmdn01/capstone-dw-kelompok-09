# Capstone Data Wrangling — Kelompok 09
## Kasus 09: Pendidikan dan Akses Digital

Proyek ini mengolah dan mengintegrasikan data pendidikan serta akses digital di Indonesia. Analisis menggunakan indikator Badan Pusat Statistik (BPS) pada tingkat provinsi dan indikator pembanding dari World Development Indicators (WDI) pada tingkat nasional.

Pengolahan dilakukan melalui tahapan Bronze, Silver, Gold, penyimpanan SQL, hingga rekonsiliasi untuk menghasilkan data yang terstruktur, terdokumentasi, dan dapat direproduksi.

## Pertanyaan Analisis

1. Bagaimana perkembangan Angka Partisipasi Kasar (APK) PAUD di Indonesia dan bagaimana perbedaannya dengan indikator pendidikan prasekolah WDI?
2. Bagaimana perkembangan keterampilan TIK pada kelompok umur yang dianalisis di 38 provinsi?
3. Bagaimana perkembangan kepemilikan telepon genggam antarprovinsi dan bagaimana perbandingannya dengan penggunaan internet menurut WDI?
4. Bagaimana keterkaitan antara akses perangkat digital dan indikator pendidikan antarprovinsi dari waktu ke waktu?

Pertanyaan keempat menjadi arah analisis melalui pembentukan panel provinsi. Hasilnya digunakan untuk melihat pola keterkaitan, bukan untuk menyimpulkan hubungan sebab-akibat.

## Sumber Data

### Badan Pusat Statistik (BPS)

Empat indikator utama yang digunakan:

| Kode seri | Indikator |
|---|---|
| `var1439` | Angka Partisipasi Kasar (APK) PAUD |
| `var1447` | Keterampilan TIK kelompok umur 1 |
| `var1451` | Keterampilan TIK kelompok umur 2 |
| `var1221` | Kepemilikan telepon genggam |

Data BPS mencakup 38 provinsi dan agregat nasional, dengan periode tahunan sesuai ketersediaan masing-masing indikator.

### World Development Indicators (WDI)

Dua indikator pembanding:

| Kode indikator | Indikator |
|---|---|
| `SE.PRE.ENRR` | School enrollment, preprimary (% gross) |
| `IT.NET.USER.ZS` | Individuals using the Internet (% of population) |

Data WDI digunakan sebagai pembanding pada tingkat nasional. Perbedaan definisi, metode, cakupan, dan periode ketersediaan diperhatikan dalam proses rekonsiliasi.

## Alur Pengolahan Data

```text
Data Mentah (Bronze)
        |
        v
Pembersihan dan Standardisasi
        |
        v
Silver Layer
        |
        v
Seleksi dan Transformasi
        |
        v
Gold Layer
        |
        v
Panel Provinsi dan Data Nasional
        |
        v
Penyimpanan SQL
        |
        v
Rekonsiliasi BPS dan WDI
        |
        v
Validasi dan Laporan Analisis
```

### 1. Bronze — Ekstraksi Data

Data mentah diunduh dari sumber BPS dan WDI. Berkas sumber dipertahankan untuk menjaga bentuk asli data. Manifest digunakan untuk mencatat ukuran berkas dan checksum SHA-256 sebagai bagian dari pemeriksaan lineage.

### 2. Silver — Pembersihan dan Standardisasi

Data diseragamkan ke dalam skema Silver yang mencakup informasi sumber, kode seri, kode wilayah, periode, rincian, nilai, satuan, serta identitas berkas sumber.

Tahap ini juga menangani normalisasi nama wilayah, pemeriksaan duplikasi, konsistensi satuan, dan validasi nilai.

### 3. Gold — Transformasi dan Pembentukan Panel

Data Silver diseleksi berdasarkan seri, periode tahunan, dan rincian total. Selanjutnya, indikator BPS digabungkan berdasarkan kunci `wilayah_kode × periode` untuk membentuk panel provinsi.

Keluaran Gold mencakup observasi terpilih, panel provinsi, panel provinsi lebar, grid kelengkapan, data nasional, dan tabel rekonsiliasi nasional.

### 4. Penyimpanan SQL

SQLite digunakan untuk menyimpan data terstruktur dan mendukung pemeriksaan hasil pengolahan. Basis data `gold.sqlite` dibangun ulang oleh pipeline sehingga tidak perlu di-commit ke repositori.

### 5. Rekonsiliasi

Rekonsiliasi membandingkan indikator BPS dan WDI pada tingkat nasional. Perbedaan nilai ditinjau berdasarkan definisi indikator, metode pengumpulan, cakupan, dan ketersediaan periode.

## Ringkasan Hasil

Hasil pipeline terakhir menunjukkan:

| Komponen | Hasil |
|---|---:|
| Berkas mentah yang diekstrak | 17 |
| Baris data Silver | 1.653 |
| Wilayah pada Silver | 39 (38 provinsi dan Indonesia) |
| Observasi Gold terpilih | 1.653 |
| Sel panel provinsi | 1.672 |
| Baris panel provinsi lebar | 418 |
| Baris rekonsiliasi nasional | 89 |
| Pasangan data yang dapat dibandingkan | 14 |

Validasi Silver dan Gold sama-sama berstatus **LOLOS**.

### Temuan dan Catatan Kualitas Data

- Terdapat 188 penanda anomali yang tetap dipertahankan sebagai informasi kualitas data, terdiri atas 100 `perbedaan_struktural`, 80 `outlier`, dan 8 `patahan_wilayah`.
- Sel kosong dipertahankan sesuai kategorinya, yaitu 36 `batas_lama`, 84 `belum_ada`, dan 32 `missing`. Nilai tersebut tidak diisi dengan nol atau hasil imputasi.
- Perbandingan APK PAUD BPS dengan `SE.PRE.ENRR` menghasilkan empat pasangan data pada 2015–2018. Perbedaan definisi indikator menjadi pertimbangan utama dalam interpretasi.
- Perbandingan kepemilikan telepon genggam BPS dengan `IT.NET.USER.ZS` menghasilkan sepuluh pasangan data pada 2015–2024. Selisihnya menyempit dan berbalik sejak 2023, tetapi kedua indikator mengukur konsep yang berbeda.
- Snapshot BPS `var1221` tanggal 17 dan 20 Oktober 2026 memiliki 393 observasi yang identik. Snapshot terbaru digunakan dalam Silver, sedangkan snapshot sebelumnya dipertahankan sebagai pembanding audit.

Hasil perbandingan tidak dimaknai sebagai bukti bahwa salah satu sumber keliru. Interpretasi tetap mempertimbangkan perbedaan definisi dan cakupan indikator.

## Struktur Repository

```text
capstone-dw-kelompok-09/
├── data/
│   ├── raw/                 # Data mentah hasil unduhan
│   ├── silver/              # Hasil pengolahan Silver
│   └── gold/                # Hasil transformasi Gold
├── docs/
│   ├── data-dictionary.md   # Kamus data
│   └── seri.csv             # Daftar seri indikator
├── reports/
│   ├── tim.md               # Laporan utama tim
│   ├── validasi.md          # Hasil validasi
│   ├── anomali.csv          # Penanda anomali
│   ├── reproduksi-sprint-1.md
│   └── individu/            # Laporan individu
├── results/                 # Hasil dan metrik eksekusi
├── sprint/                  # Dokumentasi setiap sprint
├── src/
│   ├── common/
│   ├── ekstraksi/
│   ├── silver/
│   ├── gold/
│   └── validasi/
├── AI_LOG.md                # Catatan penggunaan AI
├── log-keputusan.csv        # Log keputusan pengolahan
├── pipeline.py              # Pipeline pengolahan
├── unduh_data.py            # Pengunduh data mentah
├── requirements.txt         # Dependensi proyek
└── README.md
```

## Anggota Kelompok

| Nama | NIM | Komponen |
|---|---|---|
| Michrom Muhammad Kallam | 124450030 | Ekstraksi dan lineage |
| Euodia Meiliana Friedita | 124450029 | Integrasi, penyimpanan, dan skala |
| Muhammad Rizaldi | 124450093 | Profil dan pembersihan |
| Dimas Arya Ramadhan | 124450118 | Transformasi dan panel |
| Shafa Delaila Azzahra | 124450124 | Validasi dan dokumentasi |

## Dokumentasi

- [Laporan utama tim](reports/tim.md)
- [Laporan validasi](reports/validasi.md)
- [Kamus data](docs/data-dictionary.md)
- [Log keputusan](log-keputusan.csv)
- [Catatan penggunaan AI](AI_LOG.md)

## Panduan Reproduksi

Pastikan Git dan Python telah terpasang. Jalankan perintah berikut dari terminal.

```bash
git clone [https://github.com/dimssrmdn01/capstone-dw-kelompok-09.git](https://github.com/dimssrmdn01/capstone-dw-kelompok-09.git) && cd capstone-dw-kelompok-09
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scriptsctivate
pip install -r requirements.txt
python unduh_data.py --kasus 9
python pipeline.py
python -m src.common.skema data/silver/silver.parquet
```

### 1. Clone repository

```bash
git clone https://github.com/dimssrmdn01/capstone-dw-kelompok-09.git
cd capstone-dw-kelompok-09
```

### 2. Buat dan aktifkan virtual environment

```bash
python -m venv .venv
```

Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

macOS/Linux:

```bash
source .venv/bin/activate
```

### 3. Instal dependensi

```bash
pip install -r requirements.txt
```

### 4. Unduh data mentah

```bash
python unduh_data.py --kasus 9
```

### 5. Jalankan pipeline

```bash
python pipeline.py
```

### 6. Periksa skema Silver

```bash
python -m src.common.skema data/silver/silver.parquet
```

Pipeline akan membangun hasil pengolahan Silver dan Gold, menjalankan validasi, serta menghasilkan keluaran analisis dan rekonsiliasi.

## Lisensi

Silakan merujuk berkas `LICENSE` pada repository untuk informasi lisensi proyek dan penggunaan hasil pengolahan data.