GOLD CALCULATOR V1.7.7 TEST

ASAS
- Dibina daripada fail sumber V1.7.6 TEST R2 yang dibekalkan.

PEMBAIKAN DALAM V1.7.7 TEST
1. Dashboard kini mempunyai menu halaman yang jelas untuk membuka semua 10 halaman selain Dashboard: Tael, Kilang, Penolakan, Harga Pelanggan, Fizikal, Surat Pajak, Stok Simpanan, Pengurusan Stok, Sejarah dan Tetapan. Navigasi bawah dikekalkan sebagai pilihan tambahan.
2. Dashboard mengekalkan dua ringkasan stok dan ringkasan kategori sedia ada.
3. Ditambah panel Amaran Stok: rugi berbanding modal pada peringkat rekod/item, harga kilang belum diisi, stok melepasi umur, dan jumlah berat mengikut mutu melepasi had.
4. Umur stok dan had berat bagi setiap mutu boleh ditetapkan di Tetapan. Format had berat: 916=100, 999=50.
5. Cache service worker ditukar supaya versi baharu tidak terus menggunakan cache V1.7.6.

PERKARA YANG BELUM SIAP / JANGAN DIANGGAP ADA
- Pangkalan data pelanggan berasingan (profil pelanggan dan pautan banyak transaksi).
- Lampiran berbilang gambar untuk setiap belian Fizikal dan Surat Pajak, termasuk paparan semula dalam Sejarah.
- Penyimpanan gambar menggunakan IndexedDB dan sistem sandaran/restore gambar.
- Ujian end-to-end sebenar pada iPhone/Android belum dapat dijalankan dalam persekitaran binaan ini.

PENTING SEBELUM UJI
- Eksport Sandaran JSON daripada aplikasi lama dahulu.
- Pasang versi TEST ini pada URL/repository ujian berasingan; jangan timpa V1.5.2 FIX atau versi stabil.
- GitHub Pages tidak menyegerakkan data antara telefon/peranti. Data kekal pada storan browser/peranti masing-masing.
- Uji navigasi semua menu, simpan satu transaksi Fizikal, tanda satu Surat Pajak sebagai ditebus, masukkan harga kilang, semak Pengurusan Stok dan semak Amaran Stok.

SEMAKAN PEMBINAAN
- JavaScript diperiksa menggunakan node --check (lulus).
- ZIP diuji integritinya selepas dibina.
- Pemeriksaan sintaks bukan pengganti ujian penggunaan sebenar.
