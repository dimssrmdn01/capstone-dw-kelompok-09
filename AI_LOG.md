# AI_LOG — Kelompok 9

Satu baris per pemakaian AI yang bermakna (ChatGPT, Claude, Copilot, Bravais, dan sejenisnya).
Ringkas dan jujur; transkrip penuh tidak diminta. Yang dinilai bukan "pakai AI atau tidak",
melainkan "mengerti atau tidak" — isi kolom terakhir dengan apa yang Anda ubah dari keluarannya.

| Tanggal | Siapa (NIM) | Alat | Untuk apa | Apa yang diubah dari keluarannya |
|---|---|---|---|---|
| 2026-11-07 | 124450118 | Gemini | Draf awal baris K-001 log-keputusan.csv (aturan pemetaan wilayah ke 38 provinsi) | Draf awal menyebut data lama Papua dan Papua Barat dialokasikan ulang ke 6 provinsi; diganti menjadi provinsi induk dibiarkan apa adanya dan provinsi baru hanya berisi tahun sejak berdiri, karena alokasi ulang berarti membuat angka. "Nama provinsi distandarkan" diganti menjadi pemetaan lewat kode wilayah. |
| 2026-11-08 | 124450118 | Claude | Menjelaskan aturan Sprint 0 dan pedoman capstone, menyusun draf isian Kontrak Tim dan perbaikan teks K-001 | Isian Kontrak Tim (nama tim, jam standup, kanal) disesuaikan dengan kesepakatan tim; teks K-001 diperiksa ulang terhadap aturan wilayah di pedoman 5.1 sebelum di-commit. |
| 2026-11-22 | 124450118 | Gemini | Draf fungsi pembakuan satuan `var1439` (APK PAUD) dan adaptor pembangun tabel Silver (`src/silver/bangun.py`) | Nama kolom pada fungsi adaptor `_siapkan_mentah()` diubah menyesuaikan struktur keluaran modul ekstraksi tim agar `pipeline.py` tidak error; definisi satuan `persen` dicek ulang langsung ke metadata mentah `sdg4_apk_paud.json` sebelum dicatat di K-002. |
| 2026-11-27 | 124450118 | Gemini | Draf fungsi pembentukan panel Gold `provinsi × periode × indikator` (`src/gold/__init__.py`) dan skrip cek jejak sumber | Menambahkan kolom jejak berkas (`rincian`, `_berkas_raw`, `_sha256_raw`), pengecekan kunci unik (`validate="one_to_one"`), serta cek keseragaman satuan per seri agar tidak tercampur; hasilnya diuji ulang lewat `python pipeline.py` dan dicocokkan langsung ke isi `panel_provinsi.parquet`. |
| 2026-11-28 | 124450118 | Gemini | Draf penjelasan alasan kunci `provinsi × tahun` di `reports/tim.md` dan ringkasan Log Sprint 2 | Kalimat diperingkas agar sesuai gaya laporan tim dan seluruh angka (`1.672` sel panjang, `418` baris lebar, `0` duplikat) dicocokkan ulang dengan output `pipeline.py` di cabang `main` sebelum di-commit. |
| 2026-11-27 | 124450029 | Claude (Claude Code) | Tugas #22 dan #23: draf DDL SQLite berkunci primer (src/gold/skema.sql), pemuat src/gold/penyimpanan.py, tabel rekonsiliasi berkategori, perbaikan id log Gold agar stabil, dan draf teks laporan | Kategori selisih diperiksa terhadap var.note BPS dan sourceNote WDI di data/raw; P-01 2015 dibiarkan *belum terjelaskan* karena bukti belum cukup; angka laporan dicocokkan dengan keluaran python pipeline.py. |
