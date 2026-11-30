# LAPORAN-SO-V1

Laporan Stock Opname (SO) harian resto - file utama: **TGRGEL.xlsx**

## FITUR BARU (v3): Analisa Kasus Deviasi - Kamus Diagnosis Penyebab

Sheet baru `ANALISA KASUS DEVIASI` (tab paling kanan, warna merah bata): referensi statis untuk menebak penyebab deviasi dari polanya, pendamping sheet `CEK DEVIASI HARIAN` dan `ANALISA ANOMALI`. Tanpa input, tanpa formula - aman dicetak sebagai pedoman di area kerja.

**Update: sekarang memakai VERSI SEDERHANA** - bahasa sehari-hari, kalimat pendek, mudah dibaca crew operasional, tanpa mengurangi isi analisa (tetap 9 peta kesalahan + 34 kasus + 2 contoh angka + 8 pola deviasi). Istilah teknis dipersingkat: POSITIF ditulis PLUS (+), NEGATIF ditulis MINUS (-).

### Isi sheet (mengikuti subbab 8.1 - 8.8)

| Bagian | Isi |
|---|---|
| 8.1 Peta kesalahan input | 9 jenis kesalahan input: dampak ke stok seharusnya + arah deviasi di laporan (POSITIF = surplus palsu, NEGATIF = loss palsu) |
| 8.2 Kasus 1-7 | Kesalahan input barang masuk & keluar |
| 8.3 Kasus 8-13 | Kesalahan input SO fisik harian |
| 8.4 Kasus 14-17 | Kesalahan tanggal & cut-off, termasuk contoh angka simulasi (surplus palsu +500 yang hilang sendiri besoknya) |
| 8.5 Kasus 18-24 | Kesalahan input waste, susut, trial, termasuk contoh tare (waste ditimbang masih termasuk kemasan) |
| 8.6 Kasus 25-30 | Kesalahan input penjualan, POS, dan BOM |
| 8.7 Kasus 31-34 | Kesalahan KONVERSI DATABASE dan stok awal |
| 8.8 Membaca arah deviasi | 8 pola deviasi -> dugaan penyebab -> tempat cek pertama |

### Cara pakai
1. Baca pola deviasi di `CEK DEVIASI HARIAN` / `ANALISA ANOMALI` / `ANOMALI HARIAN`.
2. Cocokkan dengan tabel pola di bagian 8.8.
3. Periksa "Tempat Cek Pertama" pada tanggal kejadian.
4. Telusuri detail gejala & pencegahan di tabel kasus 8.2-8.7.

> Catatan teknis: sheet ditambahkan tanpa menyentuh sheet lain, pivot table, formula, maupun gambar yang sudah ada.


## FITUR BARU: Analisa Stock Anomali (v2)

Ditambahkan langsung di dalam TGRGEL.xlsx, terhitung otomatis dari pivot `CEK DEVIASI HARIAN` + `STOK AKHIR SEHARUSNYA` (tidak ada input manual).

### Sheet baru

| Sheet | Fungsi |
|---|---|
| `ANALISA ANOMALI` | Analisa per barang: statistik deviasi 31 hari, deteksi 11 jenis anomali, SKOR 0-100, PRIORITAS, dan REKOMENDASI tindakan. Threshold bisa diubah di sel kuning `B3:H3`. |
| `ANOMALI HARIAN` | Peta tanggal kejadian anomali per barang - kode `Z` (spike/outlier), `M` (hasil SO minus), `L` (loss besar), `P` (surplus besar). |
| `ANOMALI TOP 20` | Ranking otomatis 20 barang paling kritis bulan berjalan. |
| `PANDUAN ANOMALI` | Dokumentasi lengkap: cara pakai, definisi flag, parameter, catatan penting. |
| `ANOMALI DATA` | Sheet teknis perhitungan (jangan diedit). |

### Cara pakai singkat

1. Isi input seperti biasa, lalu **Data > Refresh All (2x)**.
2. Buka `ANALISA ANOMALI` > filter `PRIORITAS` = KRITIS/TINGGI, atau lihat `ANOMALI TOP 20`.
3. Telusuri tanggal kejadian di `ANOMALI HARIAN`, lalu investigasi sesuai REKOMENDASI.

### Jenis anomali yang dideteksi

`LN` loss tak terjelaskan, `LK` loss kronis, `Z` spike/outlier statistik (z-score), `M` hasil SO minus, `ZZ` zigzag/cut-off, `P` surplus, `PX` surplus ekstrem, `KV` salah konversi (deviasi identik harian), `NU` tidak terpakai, `DM` streak tak terpakai, `TM` tidak di-SO.

Detail aturan & bobot lihat sheet `PANDUAN ANOMALI`.

> Catatan teknis: fitur ini murni formula Excel (tanpa macro), tahan terhadap refresh pivot, dan aman dibuka di Excel 2016+ / Excel 365 / LibreOffice.
