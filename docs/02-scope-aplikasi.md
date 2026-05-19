# Batasan Ruang Lingkup (Scope) Aplikasi TokoKita
**Disusun untuk Kebutuhan Skripsi 1 Semester**

## 1. Fokus Sistem (Scope Boundaries)
Mengingat keterbatasan waktu pengerjaan skripsi selama 1 semester, aplikasi TokoKita difokuskan sebagai MVP (*Minimum Viable Product*) yang memiliki fitur *core e-commerce* yang sangat fungsional, ditambah dengan modul manajerial tingkat lanjut untuk menonjolkan bobot akademis.

**Termasuk dalam Scope (In-Scope):**
- Sistem Multi-Toko (UMKM bisa mendaftar dan membuka toko).
- Proses belanja utuh (Katalog, Keranjang, Checkout).
- Integrasi Payment Gateway (Midtrans Snap API) untuk otomatisasi konfirmasi pembayaran.
- Integrasi API Cek Ongkir (RajaOngkir) untuk perhitungan ongkos kirim.
- Modul Manajemen Inventaris dan Mutasi Stok yang mendetail.
- Modul *Reporting* yang masif (15 jenis laporan).

**Di Luar Scope (Out-of-Scope) untuk menghemat waktu:**
- Sistem *Real-time Chat* antar pembeli dan penjual (bisa diganti tombol direct WhatsApp).
- Sistem Dompet Digital Internal (*E-Wallet* platform).
- Sistem Promo/Voucher yang sangat kompleks (dibatasi hanya pada fitur diskon harga coret sederhana pada produk).
- Retur barang fisik (sistem hanya mencatat pembatalan sebelum dikirim).

---

## 2. Modul Pengelolaan Kompleks
Sebagai nilai jual utama skripsi, modul pengelolaan difokuskan pada **Manajemen Inventaris & Order Fulfillment** yang terintegrasi secara ketat:
1. **Mutasi Stok (Stock Ledger):** Setiap pergerakan barang (penambahan stok manual, pengurangan karena pesanan, penambahan kembali karena pesanan dibatalkan) dicatat sebagai riwayat logistik yang tidak bisa dihapus. 
2. **State Machine Pesanan:** Alur pesanan memiliki validasi status yang ketat: `Menunggu Pembayaran` -> `Menunggu Konfirmasi Penjual` -> `Diproses` -> `Dikirim (Input Resi)` -> `Selesai` atau `Dibatalkan`.
3. **Pencegahan Overselling:** Pengecekan stok ganda saat produk dimasukkan ke keranjang dan saat *checkout* dilakukan, menggunakan *database transaction* (ACID compliance).

---

## 3. Daftar 15 Jenis Laporan (Reporting & Analytics)
Untuk memenuhi requirement pelaporan komprehensif, aplikasi akan menghasilkan 15 jenis laporan dengan format yang bervariasi (Cetak/PDF, Excel, Grafik, dan Dashboard).

### A. Dashboard & Visualisasi Penjual (UMKM)
1. **Laporan Tren Pendapatan** (Format: *Line Chart / Bar Chart* interaktif per bulan/tahun).
2. **Laporan Distribusi Penjualan per Kategori** (Format: *Pie Chart* / *Doughnut Chart*).
3. **Laporan Stok Kritis / Menipis** (Format: *Dashboard Alert / Widget Table*).
4. **Laporan Rata-rata Waktu Pemrosesan Pesanan** (Format: *Metric Widget* dengan indikator naik/turun).

### B. Laporan Operasional Penjual (Cetak & Ekspor)
5. **Laporan Detail Transaksi / Penjualan** (Format: Cetak PDF & Ekspor Excel, dapat difilter berdasarkan rentang tanggal).
6. **Laporan Produk Terlaris / *Top Selling Products*** (Format: Ekspor Excel).
7. **Laporan Sisa Stok Barang Terkini** (Format: Cetak PDF & Excel).
8. **Laporan Riwayat Mutasi Stok Produk** (Format: Cetak PDF - menampilkan barang masuk & keluar beserta alasannya).
9. **Laporan Pesanan Dibatalkan** (Format: Ekspor Excel - beserta alasan pembatalan).
10. **Laporan Pelanggan Setia / *Top Customers*** (Format: Ekspor Excel - pembeli dengan frekuensi transaksi atau total belanja tertinggi di toko tersebut).

### C. Dashboard & Visualisasi Admin Platform
11. **Laporan Pertumbuhan Toko Baru** (Format: *Bar Chart* - jumlah pendaftaran toko baru per bulan).
12. **Laporan GMV (*Gross Merchandise Value*) Platform** (Format: *Line Chart* - total perputaran uang di seluruh platform).
13. **Laporan Peringkat Toko Terbaik / *Leaderboard*** (Format: *Dashboard Table* - berdasarkan total penjualan).

### D. Laporan Operasional Admin Platform (Cetak & Ekspor)
14. **Laporan Rekapitulasi Transaksi Platform** (Format: Ekspor Excel - keseluruhan transaksi lintas toko).
15. **Laporan Daftar Pengguna Aktif & Pendaftaran Baru** (Format: Cetak PDF - untuk keperluan audit sistem).

---
*Dengan scope ini, aplikasi memiliki bobot yang sangat layak untuk skripsi tingkat sarjana (S1). Modul mutasi stok menunjukkan pemahaman tentang integritas data, sedangkan 15 bentuk laporan menunjukkan kemampuan pengolahan data dan visualisasi informasi (MIS/DSS).*
