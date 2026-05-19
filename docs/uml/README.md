# Dokumentasi UML Sistem E-Commerce TokoKita

Direktori ini berisi sekumpulan diagram UML (Use Case, Activity, Sequence, dan Class Diagram) dalam format PlantUML (`.puml`) untuk sistem e-commerce TokoKita.

## Diagram Kelas (Class Diagram)

1. **[Class Diagram Entitas Sistem](class-diagram.puml)**
   - **File:** `class-diagram.puml`
   - **Penjelasan:** Diagram kelas yang menyintesis seluruh entitas domain (Model) dari use case, aktivitas, dan sequence diagram. Termasuk atribut, method utama, dan relasi antar entitas seperti User, Store, Product, Order, dan Payment.


## Daftar Diagram Aktivitas

### Modul Umum
1. **[Login & Autentikasi](activity-login.puml)**
   - **File:** `activity-login.puml`
   - **Penjelasan:** Menggambarkan proses pengguna (Pembeli, Penjual, Admin) memasukkan kredensial dan divalidasi oleh sistem, serta diarahkan ke dashboard masing-masing sesuai peran.

### Modul Pembeli
2. **[Mencari & Melihat Produk](activity-search-product.puml)**
   - **File:** `activity-search-product.puml`
   - **Penjelasan:** Proses pembeli mencari produk berdasarkan kata kunci atau kategori dan melihat detail produk tersebut.
3. **[Mengelola Keranjang Belanja](activity-manage-cart.puml)**
   - **File:** `activity-manage-cart.puml`
   - **Penjelasan:** Proses pembeli menambahkan produk ke dalam keranjang belanja, serta mengubah kuantitas atau menghapus item dari keranjang.
4. **[Checkout & Pilih Kurir](activity-checkout.puml)**
   - **File:** `activity-checkout.puml`
   - **Penjelasan:** Proses pembeli melakukan checkout pesanan, yang meliputi pengisian alamat pengiriman dan pemilihan layanan kurir. Termasuk pengecekan status login.
5. **[Bayar via Payment Gateway](activity-payment.puml)**
   - **File:** `activity-payment.puml`
   - **Penjelasan:** Proses penyelesaian pembayaran pesanan melalui layanan pihak ketiga (Payment Gateway) dan konfirmasi status pembayaran ke sistem.
6. **[Lacak Status Pesanan](activity-track-order.puml)**
   - **File:** `activity-track-order.puml`
   - **Penjelasan:** Proses pembeli melacak riwayat pengiriman pesanan yang sedang berlangsung melalui resi ekspedisi.
7. **[Konfirmasi Terima Barang](activity-confirm-receipt.puml)**
   - **File:** `activity-confirm-receipt.puml`
   - **Penjelasan:** Proses konfirmasi oleh pembeli bahwa barang telah diterima, yang selanjutnya akan mengubah status pesanan menjadi selesai.

### Modul Penjual
8. **[Mendaftar & Kelola Toko](activity-manage-store.puml)**
   - **File:** `activity-manage-store.puml`
   - **Penjelasan:** Proses registrasi akun pengguna menjadi akun toko (penjual) beserta pengelolaan profil dan pengaturan toko.
9. **[Manajemen Produk](activity-manage-product.puml)**
   - **File:** `activity-manage-product.puml`
   - **Penjelasan:** Alur kerja penjual dalam menambahkan produk baru, memperbarui informasi produk yang ada, atau menghapus produk dari tokonya.
10. **[Proses Pesanan](activity-process-order.puml)**
    - **File:** `activity-process-order.puml`
    - **Penjelasan:** Langkah-langkah penjual untuk merespons pesanan baru yang sudah dibayar, serta mempersiapkan barang untuk dikirim.
11. **[Update Status & Input Resi](activity-update-resi.puml)**
    - **File:** `activity-update-resi.puml`
    - **Penjelasan:** Proses penjual memasukkan nomor resi pengiriman untuk mengubah status pesanan dari 'diproses' menjadi 'dikirim'.
12. **[Pantau Mutasi Stok (Ledger)](activity-monitor-ledger.puml)**
    - **File:** `activity-monitor-ledger.puml`
    - **Penjelasan:** Alur bagi penjual untuk melihat riwayat keluar masuknya stok produk melalui laporan buku besar (ledger) stok.
13. **[Pantau Peringatan Stok Kritis](activity-stock-alert.puml)**
    - **File:** `activity-stock-alert.puml`
    - **Penjelasan:** Alur sistem memberikan peringatan stok menipis (kritis) kepada penjual, dan bagaimana penjual merespons notifikasi tersebut.
14. **[Akses & Unduh 10 Laporan Penjual](activity-seller-report.puml)**
    - **File:** `activity-seller-report.puml`
    - **Penjelasan:** Proses penjual dalam memfilter, menampilkan, dan mengunduh berbagai laporan kinerja toko dan penjualan.

### Modul Admin Platform
15. **[Kelola Master Kategori](activity-manage-category.puml)**
    - **File:** `activity-manage-category.puml`
    - **Penjelasan:** Alur admin platform dalam menambahkan, mengedit, atau menghapus kategori produk master di dalam sistem, beserta validasinya.
16. **[Pantau Transaksi Keseluruhan](activity-monitor-transaction.puml)**
    - **File:** `activity-monitor-transaction.puml`
    - **Penjelasan:** Proses admin platform melakukan pemantauan seluruh data transaksi lintas toko di aplikasi.
17. **[Akses & Unduh 5 Laporan Admin](activity-admin-report.puml)**
    - **File:** `activity-admin-report.puml`
    - **Penjelasan:** Langkah-langkah admin untuk menampilkan dan mengekspor laporan agregat keseluruhan platform.

## Penggunaan
Diagram ini menggunakan **PlantUML**. Anda dapat merendernya secara lokal menggunakan ekstensi editor (seperti PlantUML untuk VS Code) atau mem-paste isinya ke layanan online seperti [PlantText](https://www.planttext.com/) atau [PlantUML Web Server](http://www.plantuml.com/plantuml/).
