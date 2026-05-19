# Dokumen Deskripsi Sistem: TokoKita

## 1. Pendahuluan
**TokoKita** adalah sebuah platform e-commerce berbasis web yang dirancang khusus untuk Usaha Mikro, Kecil, dan Menengah (UMKM). Platform ini dibangun menggunakan framework **Laravel 10** dan basis data **MySQL**. Tujuan utama sistem ini adalah memfasilitasi pemilik usaha kecil untuk melakukan digitalisasi bisnis mereka dengan membuka toko online, memasarkan produk secara lebih luas, dan mengelola operasional bisnis secara sistematis.

## 2. Analisis Aktor
Sistem ini melibatkan tiga jenis pengguna (aktor) utama dengan peran dan hak akses yang berbeda:
1. **Admin Platform (Superadmin):** Mengelola keseluruhan sistem, memantau aktivitas transaksi, mengelola kategori utama, dan memverifikasi toko (jika diperlukan).
2. **Penjual (Pemilik UMKM):** Pengguna yang mendaftar untuk membuka toko online, mengelola inventaris produk, memproses pesanan masuk, dan memantau laporan penjualan.
3. **Pembeli (Customer):** Pengguna umum yang dapat menelusuri produk, memasukkan produk ke keranjang belanja, melakukan checkout, dan melacak pesanan.

## 3. Kebutuhan Fungsional (Functional Requirements)

### 3.1. Modul Autentikasi dan Akun
- **Semua Aktor:** Registrasi akun, Login, Logout, Lupa Password, dan Manajemen Profil.
- **Pembeli:** Mengelola alamat pengiriman (bisa lebih dari satu).

### 3.2. Modul Manajemen Toko (Khusus Penjual)
- **Pendaftaran Toko:** Melengkapi profil toko (Nama Toko, Deskripsi, Logo, Alamat Lengkap untuk perhitungan ongkir).
- **Pengaturan Toko:** Mengelola status toko (Buka/Tutup) dan informasi kontak.

### 3.3. Modul Manajemen Produk
- **Admin Platform:** Mengelola master data kategori produk.
- **Penjual:**
  - Menambah, mengubah, dan menghapus (CRUD) produk.
  - Memasukkan detail produk: Nama, Kategori, Deskripsi, Harga, Berat (untuk ongkir), Stok, dan Foto Produk (multiple gambar).
  - Manajemen visibilitas produk (Aktif/Arsip).

### 3.4. Modul Belanja dan Transaksi (Pembeli)
- **Katalog & Pencarian:** Mencari produk berdasarkan nama, kategori, kisaran harga, dan nama toko.
- **Keranjang Belanja:** Menambahkan produk ke keranjang, mengubah kuantitas, dan menghapus item.
- **Checkout:** Memilih alamat pengiriman, memilih kurir pengiriman (integrasi API Ongkir seperti RajaOngkir), dan memilih metode pembayaran.
- **Pembayaran:** Mendukung integrasi *Payment Gateway* (misal: Midtrans) untuk pembayaran otomatis, atau konfirmasi transfer manual.

### 3.5. Modul Manajemen Pesanan
- **Penjual:**
  - Menerima notifikasi pesanan baru.
  - Menerima/Menolak pesanan.
  - Memperbarui status pengiriman dan memasukkan nomor resi (tracking number).
- **Pembeli:**
  - Melacak status pesanan (Menunggu Pembayaran, Diproses, Dikirim, Selesai, Dibatalkan).
  - Mengonfirmasi penerimaan barang.
  - Memberikan ulasan (review) dan rating pada produk.

### 3.6. Modul Laporan dan Analitik (Penjual)
- **Dashboard:** Ringkasan pendapatan, jumlah pesanan, dan total produk.
- **Laporan Penjualan:** Data transaksi yang dapat difilter berdasarkan periode (harian, mingguan, bulanan).
- **Laporan Produk Terlaris:** Menampilkan produk yang paling banyak dibeli.
- **Laporan Stok:** Notifikasi peringatan untuk produk yang stoknya hampir habis.

## 4. Kebutuhan Non-Fungsional (Non-Functional Requirements)

1. **Keamanan (Security):**
   - Perlindungan terhadap serangan CSRF, XSS, dan SQL Injection (menggunakan standar keamanan bawaan Laravel).
   - Password di-hash menggunakan algoritma Bcrypt.
   - Hak akses rute dan menu divalidasi menggunakan sistem *Middleware/Role & Permission*.
2. **Kinerja (Performance):**
   - Halaman harus dimuat dalam waktu kurang dari 3 detik pada kondisi jaringan standar.
   - Sistem harus dapat menangani aktivitas bersamaan (concurrent users) tanpa *lag* yang signifikan.
3. **Antarmuka Pengguna (UI/UX):**
   - Desain antarmuka harus responsif (Mobile-friendly) menggunakan framework CSS modern (misalnya Tailwind CSS atau Bootstrap).
   - Pengalaman pengguna harus intuitif, terutama bagi UMKM yang mungkin belum terbiasa dengan sistem kompleks.
4. **Skalabilitas:**
   - Struktur database harus dirancang untuk menampung pertumbuhan data transaksi, produk, dan pengguna di masa depan.

## 5. Rencana Arsitektur Sistem
- **Backend:** Laravel 10 (PHP >= 8.1)
- **Database:** MySQL 8+ / MariaDB
- **Frontend (Tampilan):** Blade Templating Engine (Laravel), HTML5, CSS3, JavaScript (Vanilla/Alpine.js), Framework CSS (Tailwind CSS direkomendasikan).
- **Integrasi Pihak Ketiga:**
  - API Cek Ongkir (RajaOngkir).
  - Payment Gateway (Midtrans/Xendit).

---
*Dokumen ini merupakan kerangka dasar analisis sistem. Detail lebih lanjut mengenai struktur database (ERD), alur sistem (Flowchart), dan desain antarmuka (Wireframe) akan disusun pada tahap desain berikutnya.*
