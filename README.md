# WEB_CODELGNITER_008_PUTRI-NOER-HAFIAH_FindIt

# FindIt
**Sistem Informasi Barang Hilang dan Ditemukan**

## Deskripsi
FindIt merupakan aplikasi berbasis web yang digunakan untuk mencatat, menampilkan, dan mengelola informasi barang hilang dan ditemukan di lingkungan kampus.

Aplikasi ini dilengkapi dengan halaman login khusus Admin sebagai sistem autentikasi sebelum mengakses dashboard. Admin dapat mengelola seluruh data barang melalui aplikasi FindIt.

## Teknologi
- PHP
- CodeIgniter 4
- MySQL
- Bootstrap 5
- HTML
- CSS
- JavaScript

## Fitur
- Halaman login khusus Admin
- Autentikasi username dan password
- Logout akun Admin
- Dashboard Admin
- Menampilkan data barang
- Menambahkan data barang
- Mengedit data barang
- Menghapus data barang
- Pencarian barang
- Statistik jumlah barang
- Validasi formulir
- Notifikasi berhasil dan gagal
- Tampilan responsif untuk berbagai perangkat

## Hak Akses
Aplikasi FindIt hanya memiliki satu jenis akun, yaitu Admin.

Admin harus login terlebih dahulu untuk mengakses dashboard dan seluruh fitur pengelolaan data barang. Tidak tersedia fitur registrasi akun secara mandiri.

## Cara Instalasi
1. Instal XAMPP dan Composer.
2. Letakkan folder proyek di dalam direktori `htdocs`.
3. Jalankan Apache dan MySQL melalui XAMPP.
4. Buat database dengan nama `db_findit` melalui phpMyAdmin.
5. Import file `db_findit.sql`.
6. Atur konfigurasi database pada file `.env`.
7. Buka terminal pada folder proyek.
8. Jalankan aplikasi menggunakan perintah:

   `php spark serve`

9. Buka browser dan akses:

   `http://localhost:8080`

10. Login menggunakan akun Admin yang telah tersedia di database.

## Struktur Database

### 1. Tabel barang
Digunakan untuk menyimpan informasi barang hilang dan ditemukan.

Kolom:
- id
- nama_barang
- lokasi
- tanggal
- deskripsi
- status

### 2. Tabel users
Digunakan untuk menyimpan data akun Admin.

Kolom:
- id
- nama
- username
- password
- role
- created_at

## Alur Penggunaan Aplikasi
1. Admin membuka halaman FindIt.
2. Sistem menampilkan halaman login.
3. Admin memasukkan username dan password.
4. Jika data login benar, sistem mengarahkan Admin ke dashboard.
5. Admin dapat melihat statistik dan daftar barang.
6. Admin dapat menambahkan, mengedit, menghapus, serta mencari data barang.
7. Admin melakukan logout setelah selesai menggunakan aplikasi.

## Pengembang
Nama: PUTRI NOER HAFIZAH  
NIM: 240631100008  
Program Studi: Pendidikan Informatika  
Universitas Trunojoyo Madura
