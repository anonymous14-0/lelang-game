# GameBid — Website Lelang Akun Game

<p align="center">
  <strong>Platform lelang akun dan item game berbasis web</strong><br>
  Mempertemukan penjual dan pembeli melalui proses penawaran, pembayaran, verifikasi, dan serah terima akun.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Laravel-12-FF2D20?logo=laravel&logoColor=white" alt="Laravel 12">
  <img src="https://img.shields.io/badge/PHP-8.2%2B-777BB4?logo=php&logoColor=white" alt="PHP 8.2+">
  <img src="https://img.shields.io/badge/Database-MySQL-4479A1?logo=mysql&logoColor=white" alt="MySQL">
  <img src="https://img.shields.io/badge/Tailwind_CSS-UI-06B6D4?logo=tailwindcss&logoColor=white" alt="Tailwind CSS">
  <img src="https://img.shields.io/badge/Vite-Build-646CFF?logo=vite&logoColor=white" alt="Vite">
</p>

## Tentang Proyek

**GameBid** adalah aplikasi web lelang akun game yang dikembangkan menggunakan Laravel. Aplikasi ini menyediakan alur transaksi lelang dari awal hingga selesai: penjual memasang item dan membuat lelang, pembeli mengajukan penawaran, sistem menentukan pemenang setelah waktu lelang berakhir, lalu transaksi dilanjutkan dengan pembayaran dan pengiriman akun.

Proyek ini dibuat sebagai proyek praktikum mata kuliah **Keamanan Web** pada Program Studi D4 Rekayasa Keamanan Siber, Politeknik Negeri Cilacap, Tahun Akademik 2025/2026.

## Fitur Utama

- **Autentikasi dan hak akses berbasis role** — pengguna diarahkan ke dashboard sesuai perannya.
- **Manajemen kategori game** — admin dapat menambahkan dan mengelola kategori.
- **Manajemen item** — penjual dapat menambahkan item beserta deskripsi, kategori, harga awal, dan gambar.
- **Lelang berbatas waktu** — penjual menentukan waktu mulai dan berakhirnya lelang.
- **Penawaran harga (bid)** — pembeli dapat mengajukan penawaran; penawaran yang lebih rendah dari harga berjalan ditolak.
- **Riwayat penawaran dan detail lelang** — pembeli dapat melihat harga saat ini, countdown, dan riwayat bid.
- **Transaksi dan bukti pembayaran** — pembeli dapat mengunggah bukti transfer setelah memenangkan lelang.
- **Verifikasi pembayaran** — admin dapat memeriksa, menyetujui, atau menolak pembayaran.
- **Pengiriman akun game** — penjual mengirim informasi akun kepada pembeli melalui sistem.
- **Konfirmasi penyelesaian** — pembeli dapat mengonfirmasi bahwa akun telah diterima.

## Screenshot Aplikasi

Berikut adalah dokumentasi tampilan asli aplikasi GameBid.

<p align="center">
  <img src="docs/screenshots/01-home.jpg" alt="Halaman beranda GameBid" width="48%">
  <img src="docs/screenshots/02-admin-dashboard.jpg" alt="Dashboard admin GameBid" width="48%">
</p>
<p align="center">
  <sub>Halaman Beranda</sub> &nbsp; | &nbsp; <sub>Dashboard Admin</sub>
</p>

<p align="center">
  <img src="docs/screenshots/03-manage-categories.jpg" alt="Halaman pengelolaan kategori" width="48%">
  <img src="docs/screenshots/03-seller-dashboard.jpg" alt="Dashboard penjual GameBid" width="48%">
</p>
<p align="center">
  <sub>Kelola Kategori</sub> &nbsp; | &nbsp; <sub>Dashboard Penjual</sub>
</p>

<p align="center">
  <img src="docs/screenshots/04-auction-detail.jpg" alt="Halaman detail lelang" width="48%">
  <img src="docs/screenshots/05-add-game-item.jpg" alt="Form tambah item game" width="48%">
</p>
<p align="center">
  <sub>Detail Lelang</sub> &nbsp; | &nbsp; <sub>Tambah Item Game</sub>
</p>

<p align="center">
  <img src="docs/screenshots/06-create-auction.jpg" alt="Form buat lelang" width="48%">
  <img src="docs/screenshots/05-payment-verification.jpg" alt="Halaman verifikasi pembayaran" width="48%">
</p>
<p align="center">
  <sub>Buat Lelang</sub> &nbsp; | &nbsp; <sub>Verifikasi Pembayaran</sub>
</p>

<p align="center">
  <img src="docs/screenshots/07-transaction-detail.jpg" alt="Halaman detail transaksi" width="48%">
  <img src="docs/screenshots/06-account-delivery.jpg" alt="Halaman pengiriman akun game" width="48%">
</p>
<p align="center">
  <sub>Detail Transaksi</sub> &nbsp; | &nbsp; <sub>Pengiriman Akun Game</sub>
</p>

## Hak Akses Pengguna

| Role | Hak akses utama |
| --- | --- |
| **Admin** | Mengelola kategori game, melihat transaksi, serta memverifikasi atau menolak pembayaran. |
| **Penjual** | Mengelola item, membuat lelang, melihat transaksi terkait, dan mengirim akun kepada pembeli. |
| **Pembeli** | Melihat lelang, melakukan bid, mengunggah bukti pembayaran, melihat detail akun, dan mengonfirmasi penerimaan. |

## Alur Lelang dan Transaksi

1. Penjual menambahkan item game.
2. Penjual membuat lelang dengan menentukan waktu mulai dan waktu berakhir.
3. Pembeli mengikuti lelang dengan mengajukan penawaran harga.
4. Saat waktu lelang berakhir, sistem menentukan pemenang berdasarkan penawaran tertinggi.
5. Sistem membuat transaksi untuk pemenang lelang.
6. Pembeli melakukan pembayaran dan mengunggah bukti transfer.
7. Admin memeriksa bukti pembayaran dan memberikan keputusan verifikasi.
8. Setelah pembayaran disetujui, penjual mengirimkan informasi akun game.
9. Pembeli memeriksa akun dan mengonfirmasi penerimaan.
10. Transaksi ditandai selesai.

> **Catatan pembayaran:** Pada versi proyek ini, bukti transfer diunggah oleh pembeli dan diperiksa oleh admin. Integrasi payment gateway otomatis termasuk rencana pengembangan berikutnya.

## Teknologi

| Bagian | Teknologi |
| --- | --- |
| Backend | PHP 8.2+ dan Laravel 12 |
| Database | MySQL |
| Frontend | Blade dan Tailwind CSS |
| Asset bundler | Vite |
| Lingkungan pengembangan | Laragon atau XAMPP |
| Version control | Git dan GitHub |

## Struktur Database

Database utama yang digunakan dalam aplikasi mencakup tabel berikut:

- `users` — data pengguna dan role.
- `categories` — kategori game.
- `items` — item game yang ditawarkan penjual.
- `auctions` — informasi dan periode lelang.
- `bids` — riwayat penawaran harga.
- `transactions` — data transaksi, status pembayaran, dan bukti pembayaran.

## Menjalankan Proyek Secara Lokal

### Persyaratan

Pastikan perangkat sudah memiliki:

- PHP 8.2 atau lebih baru.
- Composer.
- MySQL.
- Node.js dan npm.
- Git.

### 1. Clone repositori

```bash
git clone https://github.com/anonymous14-0/lelang-game.git
cd lelang-game
```

### 2. Pasang dependensi

```bash
composer install
npm install
```

### 3. Siapkan file environment

Di PowerShell Windows:

```powershell
Copy-Item .env.example .env
```

Kemudian buat database MySQL, misalnya `gamebid`, lalu sesuaikan konfigurasi database di file `.env`:

```dotenv
APP_NAME=GameBid
APP_URL=http://127.0.0.1:8000

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=gamebid
DB_USERNAME=root
DB_PASSWORD=
```

**Penting:** file `.env.example` bawaan repositori menggunakan SQLite sebagai konfigurasi awal. Ubah `DB_CONNECTION` menjadi `mysql` dan isi kredensial MySQL sesuai konfigurasi lokal sebelum menjalankan migrasi.

### 4. Generate application key dan siapkan database

```bash
php artisan key:generate
php artisan migrate --seed
```

Seeder membuat akun demo untuk mencoba setiap role. Buat symbolic link untuk file gambar item dan bukti pembayaran:

```bash
php artisan storage:link
```

### 5. Jalankan aplikasi

Untuk menjalankan server Laravel:

```bash
php artisan serve
```

Untuk kompilasi asset frontend dalam mode development, jalankan perintah berikut di terminal terpisah:

```bash
npm run dev
```

Buka aplikasi melalui **http://127.0.0.1:8000**.

## Akun Demo

Akun berikut dibuat oleh `DatabaseSeeder` dan ditujukan untuk pengujian lokal.

| Role | Email | Password |
| --- | --- | --- |
| Admin | `admin@gmail.com` | `admin123` |
| Penjual | `penjual@gmail.com` | `password` |
| Pembeli | `pembeli@gmail.com` | `password` |

> Gunakan akun tersebut hanya pada lingkungan lokal. Ganti atau hapus akun demo dan gunakan kredensial yang aman sebelum aplikasi dipublikasikan ke lingkungan lain.

## Implementasi Keamanan

Beberapa mekanisme keamanan yang diterapkan pada proyek:

- **Pembatasan akses berdasarkan role:** route admin, penjual, dan pembeli dilindungi middleware autentikasi serta middleware role masing-masing.
- **Validasi input dan file:** data item dan gambar yang diunggah divalidasi sebelum disimpan.
- **Enkripsi password akun game:** password akun yang dikirim penjual dienkripsi menggunakan Laravel Crypt sebelum disimpan ke database.

Catatan ini menjelaskan mekanisme yang terdapat pada implementasi proyek; bukan klaim bahwa aplikasi telah melalui audit keamanan atau siap digunakan untuk transaksi produksi.

## Pengujian

Skenario pengujian yang dicatat dalam laporan proyek:

| Skenario | Hasil |
| --- | --- |
| Login menggunakan data yang benar | Berhasil |
| Login menggunakan data yang salah | Ditolak |
| Mengirim bid lebih tinggi | Berhasil |
| Mengirim bid lebih rendah | Ditolak |
| Mengunggah file bukti pembayaran yang valid | Berhasil |
| Mengunggah file kosong | Ditolak |
| Verifikasi pembayaran | Berhasil |
| Penolakan pembayaran | Berhasil |

## Rencana Pengembangan

Beberapa pengembangan yang dapat dilakukan selanjutnya:

- Notifikasi aktivitas lelang secara real-time.
- Fitur chat antara penjual dan pembeli.
- Integrasi payment gateway otomatis.
- Laporan transaksi dalam format PDF.
- Grafik statistik penjualan.

## Video Presentasi

Lihat demonstrasi dan penjelasan proyek melalui [Video Presentasi GameBid di YouTube](https://youtu.be/dIXRC8iraXk).

## Tentang Pengembang

**Dimas Jemi Pratama**  
Mahasiswa D4 Rekayasa Keamanan Siber  
Politeknik Negeri Cilacap

---

<p align="center">
  Dibuat sebagai proyek pembelajaran pengembangan aplikasi web dan implementasi keamanan web.
</p>
