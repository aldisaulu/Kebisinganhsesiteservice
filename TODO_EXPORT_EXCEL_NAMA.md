# TODO_EXPORT_EXCEL_NAMA

- [ ] Pahami kebutuhan: nama file hasil export Excel harus berupa `nama lokasi + tanggal input user`, bukan data history
- [ ] Identifikasi sumber tanggal yang “diinput user” (ambil dari field/jam/tanggal/atau default sekarang)
- [ ] Ubah fungsi `exportToExcel()` di `script.js`:
  - [ ] Ganti `XLSX.writeFile(workbook, 'data_history.xlsx');` dengan nama file baru
  - [ ] Sanitasi `lokasi` agar aman untuk nama file
  - [ ] Gunakan tanggal yang sesuai: dari input user (atau fallback ke tanggal saat ini bila tidak ada input tanggal)
- [ ] Jalankan build/test sederhana (buka index.html, isi form, export Excel, cek nama file)

