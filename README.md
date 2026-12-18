# BESt Estimator — AHSP Pagar Proyek

Aplikasi web untuk menghitung **Analisis Harga Satuan Pekerjaan (AHSP) pagar proyek**, mengacu pada
SE Bidang Cipta Karya dan Perumahan (hlm. 5251–5254) dan Permen PUPR No. 8 Tahun 2023 Lampiran B U.1.1.

## Analisis yang tersedia

| Kode | Pekerjaan | Satuan |
|---|---|---|
| 1.1.1.1 | Pagar sementara dari kayu, tinggi 2 m | m' |
| 1.1.1.2 | Pagar sementara seng gelombang rangka kayu, tinggi 2 m | m' |
| 1.1.1.3 | Pagar sementara kawat duri, tinggi 2 m | m' |
| 1.1.1.4 | Pagar sementara seng gelombang rangka baja L.40.40.4, tinggi 1,8 m | m' |
| 1.1.1.5 | Pagar BRC galvanis | m² |
| 1.1.1.6 | Pemasangan panel beton pracetak 50x50x240 untuk pagar | m² |

## Fitur

- **AHSP**: kalkulator A (tenaga kerja), B (bahan), C (peralatan), D, E (biaya umum & keuntungan 10–15%), F (harga satuan).
- **Ringkasan**: perbandingan semua analisis.
- **Advance**: kebutuhan bahan, OH, susunan regu tukang, durasi, dan kontrol limit budget tenaga kerja.
- **Database**: harga satuan tenaga kerja dan bahan, tersimpan otomatis di browser.
- **Tools**: backup/import data (JSON) dan cetak/PDF.

Koefisien dikunci sesuai tabel acuan. Harga satuan awal bernilai nol dan diisi sesuai lokasi dan waktu pekerjaan.

## Catatan

- Data tersimpan di `localStorage` browser/perangkat yang dipakai. Gunakan Backup/Import untuk pindah perangkat.
- Koefisien kepala tukang pada 1.1.1.6 mengikuti tabel acuan apa adanya (0,0012). Mohon diverifikasi dengan dokumen SE asli.
- Periksa kembali harga dasar, satuan, dan koefisien sebelum dipakai untuk anggaran atau dokumen penawaran.

## Cara publikasi di GitHub Pages

1. Buat repository baru di GitHub (misalnya `ahsp-pagar-proyek`).
2. Upload semua isi folder ini (`index.html`, `README.md`, `LICENSE`, `.nojekyll`) ke branch `main`.
3. Buka **Settings → Pages**, pilih **Deploy from a branch**, branch `main`, folder `/ (root)`, lalu **Save**.
4. Tunggu 1–2 menit. Aplikasi dapat dibuka di `https://<username>.github.io/<nama-repo>/`.

## Lisensi

Hak Cipta (c) 2026 Tri Pancayana. Seluruh hak dilindungi. Lihat berkas [LICENSE](LICENSE).
Koefisien AHSP mengacu pada tabel acuan standar PU dan bukan karya pemegang hak cipta.

BESt — Building Engineering Study.
