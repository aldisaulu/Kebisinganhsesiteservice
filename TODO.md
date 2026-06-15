# TODO - Perbaikan PDF Export

## Checklist
- [x] Bungkus listener submit ke `DOMContentLoaded` supaya pasti terpasang
- [x] Tambah validasi bahwa input adalah angka (dB/desibel)
- [x] Pastikan sinkronisasi `cellCounter` dan `dataArray` saat mengisi `cell1..cell10`
- [x] Pastikan tidak ada reload saat klik tombol Simpan (tetap pakai `e.preventDefault()`)
- [x] Uji alur: input -> Simpan -> terisi di tabel berurutan -> rata-rata muncul setelah 10 cell
- [x] Perbaiki fungsi imgToBase64 untuk file lokal (menggunakan fetch + FileReader)
- [x] Tambah fallback placeholder logo jika gambar gagal dimuat
- [x] Perbaiki positioning container sementara untuk html2canvas
- [x] Tambahkan informasi durasi kerja dan NAB ke PDF
- [x] Tambahkan catatan (notes) ke PDF jika ada
- [x] Pastikan semua data form terekam di PDF (lokasi, tanggal, jam, tabel, rata-rata)

## Perubahan yang Dilakukan

### 1. Perbaikan Image Loading (`imgToBase64`)
- Menggunakan `fetch()` + `FileReader` untuk file lokal
- Fallback ke placeholder logo jika gambar gagal dimuat
- Mencegah tainted canvas error

### 2. Perbaikan Container Positioning
- Mengganti `left: '-9999px'` dengan `visibility: hidden` + `position: fixed`
- Elemen tetap dirender oleh browser tetapi tidak terlihat
- Mencegah masalah rendering pada beberapa browser

### 3. Penambahan Informasi di PDF
- Durasi kerja (jam)
- NAB (Nilai Ambang Batas) dalam dBA
- Catatan pengukuran (jika ada)

### 4. Struktur PDF Output
- Logo HSE (kiri) dan GN (kanan) di header
- Judul "Hasil Pengukuran Kebisingan"
- Informasi: Lokasi, Tanggal, Jam, Durasi Kerja, NAB
- Tabel 10 titik pengukuran
- Hasil rata-rata dengan indikator warning jika melebihi NAB
- Catatan (jika diisi)
- Footer otomatis