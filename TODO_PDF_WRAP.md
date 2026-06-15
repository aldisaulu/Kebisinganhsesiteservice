# TODO - Perbaikan PDF (logo hilang & lokasi tertimpa)

## Langkah
1. Edit `script.js` pada fungsi `exportToPdf()`:
   - Perbaiki pemuatan logo agar path selalu benar menggunakan `new URL('gnilogo.png', window.location.href)` dan `new URL('hselogo.png', window.location.href)`.
   - Tambahkan fallback bila base64 gagal.
2. Edit bagian `INFORMASI UMUM` di `exportToPdf()`:
   - Ganti rendering `Lokasi` agar menggunakan `doc.splitTextToSize(lokasi, maxWidth)` dan loop untuk beberapa baris.
   - Sesuaikan `infoY2` dan pergeseran `y` berdasarkan jumlah baris lokasi.
3. Uji cepat (manual):
   - Isi lokasi pendek & panjang, klik “Unduh PDF”, cek tidak ada overlap.
   - Cek logo GNI & HSE terlihat di PDF.

