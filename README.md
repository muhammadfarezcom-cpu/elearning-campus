# E-Learning Campus LMS

Aplikasi **E-Learning Campus LMS** merupakan sistem pembelajaran berbasis web yang dikembangkan menggunakan **Laravel**. Aplikasi ini menyediakan ruang kerja terpisah bagi administrator, dosen, dan mahasiswa untuk mendukung pengelolaan data akademik, kelas perkuliahan, materi pembelajaran, tugas, pengumpulan tugas, penilaian, dan pemantauan progres belajar.

> Repository ini berisi source code project UAS. Sesuaikan konfigurasi lingkungan sebelum menjalankan aplikasi. Data dan akun contoh dari seeder hanya ditujukan untuk pengembangan atau demonstrasi lokal.

## Daftar Isi

- [Fitur Aplikasi](#fitur-aplikasi)
- [Teknologi yang Digunakan](#teknologi-yang-digunakan)
- [Persyaratan Sistem](#persyaratan-sistem)
- [Instalasi dan Menjalankan Aplikasi](#instalasi-dan-menjalankan-aplikasi)
- [Akun Demo](#akun-demo)
- [Alur Penggunaan](#alur-penggunaan)
- [Struktur Direktori](#struktur-direktori)
- [Catatan Fitur dan Pengembangan](#catatan-fitur-dan-pengembangan)
- [Keamanan](#keamanan)
- [Kontributor](#kontributor)

## Fitur Aplikasi

### 1. Halaman Publik dan Autentikasi
- Menampilkan halaman beranda dan informasi mata kuliah.
- Menyediakan fitur login dan logout.
- Menyediakan pendaftaran akun mahasiswa.
- Mengarahkan pengguna ke dashboard sesuai peran setelah login.
- Membatasi halaman berdasarkan autentikasi dan role pengguna.

### 2. Administrator
Administrator memiliki akses untuk:
- Melihat ringkasan data akademik pada dashboard.
- Mengelola data fakultas.
- Mengelola program studi.
- Mengelola semester akademik.
- Mengelola mata kuliah.
- Mengelola data dosen dan mahasiswa.
- Mengelola kelas perkuliahan.
- Mengelola peserta pada kelas.
- Mengelola pengumuman.

Pengelolaan data utama mendukung operasi tambah, lihat, ubah, dan hapus sesuai jenis data dan aturan aplikasi.

### 3. Dosen
Dosen dapat:
- Melihat dashboard dan daftar kelas yang diampu.
- Melihat informasi kelas dan kode kelas.
- Menambahkan atau mengeluarkan mahasiswa dari kelas.
- Menambahkan materi pembelajaran untuk kelas.
- Mengisi judul, deskripsi, capaian pembelajaran, durasi, tautan video, dan berkas pendukung materi.
- Menghapus materi.
- Membuat dan menghapus tugas.
- Melihat pengumpulan tugas mahasiswa.
- Memberikan nilai dan komentar terhadap tugas mahasiswa.

### 4. Mahasiswa
Mahasiswa dapat:
- Mendaftar dan login ke aplikasi.
- Melihat dashboard pembelajaran.
- Melihat daftar mata kuliah dan status pembelajaran.
- Bergabung ke kelas menggunakan kode kelas.
- Mengakses materi pembelajaran.
- Membuka tautan video dan mengunduh berkas materi.
- Menandai materi sebagai selesai dan melihat progres belajar.
- Melihat daftar tugas dan tenggat pengumpulan.
- Mengunggah berkas tugas.
- Melihat status dan nilai tugas.
- Melihat serta memperbarui informasi profil.

### 5. Materi, Tugas, dan Berkas
- Materi dapat memuat tautan video dan berkas pendukung.
- Berkas materi divalidasi berdasarkan jenis dan ukuran file pada aplikasi.
- Mahasiswa mengumpulkan tugas melalui halaman tugas.
- Sistem mencatat status pengumpulan berdasarkan waktu pengumpulan dan tenggat.
- Dosen dapat memberikan nilai pada rentang 0–100 beserta komentar.
- Pengambilan berkas dilakukan melalui route aplikasi yang memeriksa autentikasi dan otorisasi.

## Teknologi yang Digunakan

| Teknologi | Keterangan |
|---|---|
| PHP | Bahasa pemrograman sisi server, versi minimal sesuai `composer.json` yaitu PHP 8.3 |
| Laravel | Framework aplikasi web, versi dependency `^13.17` |
| Blade | Template engine untuk halaman aplikasi |
| Bootstrap 5.3.3 | Komponen dan tata letak antarmuka yang dimuat melalui CDN |
| Bootstrap Icons 1.11.3 | Ikon antarmuka |
| CSS | Pengaturan tampilan khusus pada `public/css/educlass.css` |
| JavaScript | Interaksi antarmuka pada `public/js/educlass.js` |
| SQLite / MySQL | Pilihan sistem basis data melalui konfigurasi environment |
| Composer | Pengelola dependency PHP |
| Node.js dan NPM | Pengelola dependency dan proses build aset frontend |
| Vite | Build tool frontend |

## Persyaratan Sistem

Pastikan perangkat telah memiliki:
- PHP **8.3 atau lebih baru**.
- Composer.
- Node.js dan NPM.
- Database SQLite atau MySQL.
- Browser web modern.

Untuk menjalankan secara lokal di Windows, aplikasi dapat dijalankan menggunakan Laragon atau lingkungan server lokal lain yang mendukung versi PHP tersebut.

## Instalasi dan Menjalankan Aplikasi

### 1. Clone Repository

```bash
git clone https://github.com/USERNAME/REPOSITORY.git
cd REPOSITORY
```

Ganti `USERNAME/REPOSITORY` dengan alamat repository GitHub yang digunakan.

### 2. Instal Dependency PHP

```bash
composer install
```

### 3. Siapkan File Environment

Linux/macOS:

```bash
cp .env.example .env
```

Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

Buat application key:

```bash
php artisan key:generate
```

### 4. Konfigurasi Database

Secara bawaan, `.env.example` menggunakan SQLite:

```env
DB_CONNECTION=sqlite
```

Pastikan file `database/database.sqlite` tersedia. Jika belum ada, buat file kosong dengan nama tersebut di dalam folder `database`.

Jika ingin menggunakan MySQL, ubah konfigurasi `.env` sesuai database lokal:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=nama_database
DB_USERNAME=root
DB_PASSWORD=
```

Buat database dengan nama yang sama melalui MySQL/phpMyAdmin sebelum menjalankan migration.

### 5. Jalankan Migration dan Seeder

Untuk instalasi baru dan mengisi data demo:

```bash
php artisan migrate:fresh --seed
```

**Perhatian:** `migrate:fresh` menghapus tabel beserta data yang ada sebelum membuat ulang tabel. Gunakan hanya pada database pengembangan atau database kosong, bukan database yang berisi data penting.

Seeder menyediakan data awal berupa role, akun pengguna demo, fakultas, program studi, semester, mata kuliah, kelas, tugas, contoh pengumpulan, dan pengumuman.

### 6. Instal dan Build Aset Frontend

```bash
npm install
npm run build
```

Selama pengembangan, aset dapat dijalankan dengan:

```bash
npm run dev
```

### 7. Jalankan Server Laravel

```bash
php artisan serve
```

Buka alamat berikut pada browser:

```text
http://127.0.0.1:8000
```

Jika menggunakan Laragon, pastikan versi PHP yang aktif memenuhi persyaratan project dan konfigurasi database sudah sesuai.

## Akun Demo

Akun berikut dibuat oleh `DatabaseSeeder.php` untuk pengujian lokal. Seluruh akun demo menggunakan kata sandi awal **`password`**.

| Peran | Email | Kata Sandi |
|---|---|---|
| Administrator | `admin@campus.test` | `password` |
| Dosen | `dosen5@gmail.com` | `password` |
| Dosen | `dosen4@gmail.com` | `password` |
| Dosen | `dosen3@gmail.com` | `password` |
| Dosen | `dosen2@gmail.com` | `password` |
| Dosen | `Dosen1@gmail.com` | `password` |
| Mahasiswa | `farel@gmail.com` | `password` |
| Mahasiswa | `rijal@gmail.com` | `password` |
| Mahasiswa | `rafif@gmail.com` | `password` |

**Penting:** Akun tersebut hanya untuk demonstrasi lokal. Jangan menggunakan kata sandi bawaan ini pada server produksi. Ganti seluruh kata sandi sebelum aplikasi dipublikasikan.

## Alur Penggunaan

### Administrator
1. Login menggunakan akun administrator.
2. Buka menu fakultas, program studi, semester, mata kuliah, dosen, mahasiswa, kelas, atau pengumuman.
3. Tambah, ubah, lihat, atau hapus data sesuai kebutuhan.
4. Atur kelas dan data peserta kelas.

### Dosen
1. Login menggunakan akun dosen.
2. Lihat kelas yang diampu pada dashboard.
3. Buka salah satu kelas.
4. Tambahkan materi pembelajaran atau tugas.
5. Pantau mahasiswa dan pengumpulan tugas.
6. Periksa hasil pengumpulan, lalu berikan nilai dan komentar.

### Mahasiswa
1. Daftar melalui halaman pendaftaran atau login menggunakan akun demo.
2. Lihat mata kuliah pada dashboard atau menu Mata Kuliah.
3. Masukkan kode kelas untuk bergabung apabila belum terdaftar.
4. Buka materi dan pelajari konten yang tersedia.
5. Tandai materi selesai untuk memperbarui progres.
6. Buka menu Tugas untuk mengumpulkan berkas dan melihat hasil penilaian.

## Struktur Direktori

```text
elearning/
├── app/
│   ├── Http/
│   │   ├── Controllers/
│   │   │   ├── Admin/
│   │   │   ├── Dosen/
│   │   │   └── Mahasiswa/
│   │   └── Middleware/
│   ├── Models/
│   └── Support/
├── bootstrap/
├── config/
├── database/
│   ├── migrations/
│   └── seeders/
├── public/
│   ├── css/
│   └── js/
├── resources/
│   └── views/
│       ├── admin/
│       ├── auth/
│       ├── dosen/
│       └── mahasiswa/
├── routes/
│   └── web.php
├── storage/
├── composer.json
└── package.json
```
