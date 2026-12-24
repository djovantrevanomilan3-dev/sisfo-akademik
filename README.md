# 🎓 Sistem Informasi Akademik (`sisfo-akademik`)

Aplikasi web **Sistem Informasi Akademik** sederhana berbasis **Laravel** dan **MySQL** untuk membantu pengelolaan data akademik sekolah.

> **Status:** Proyek Mandiri (pembelajaran & portofolio *Web Development*)  
> **Pengembang:** Djovan Trevano Milan — Siswa Kelas XI RPL, SMK Negeri 2 Jakarta

---

## 📌 Tentang Proyek

Proyek ini dibuat secara mandiri sebagai sarana belajar membangun aplikasi web menggunakan framework **Laravel**, mulai dari pengelolaan database relasional, autentikasi pengguna, hingga operasi CRUD (*Create, Read, Update, Delete*).

## ✨ Fitur Utama

- **Autentikasi Admin:** Halaman login untuk membatasi akses ke menu pengelolaan data.
- **Manajemen Data Siswa:** Tambah, lihat, ubah, dan hapus data siswa.
- **Manajemen Data Guru:** Pengelolaan informasi data guru.
- **Manajemen Data Kelas:** Pengaturan daftar kelas yang tersedia.
- **Manajemen Nilai:** Pencatatan dan pembaruan nilai akademik siswa.
- **Tampilan Responsif:** Dirancang agar tetap nyaman diakses melalui layar desktop maupun perangkat seluler.

## 🛠️ Teknologi yang Digunakan

- **Framework & Bahasa:** Laravel & PHP *(versi mengikuti kebutuhan di `composer.json`)*
- **Database:** MySQL / MariaDB
- **Frontend & Asset Bundler:** HTML, CSS, JavaScript, dan Vite (`package.json`)
- **Manajemen Dependensi:** Composer & NPM

## 📂 Struktur Folder Utama

```text
sisfo-akademik/
├── app/          # Logika aplikasi (model, controller, dll.)
├── config/       # File konfigurasi Laravel
├── database/     # Struktur database (migrasi, factory, seeder)
├── public/       # File publik yang diakses langsung oleh browser
├── resources/    # Template tampilan, CSS, dan JavaScript
├── routes/       # Definisi rute / alamat URL aplikasi
├── tests/        # Pengujian aplikasi
├── .env.example  # Contoh konfigurasi environment lokal
├── composer.json # Daftar dependensi PHP / Laravel
└── package.json  # Daftar dependensi frontend / Vite
```

## ⚙️ Cara Menjalankan di Lokal

### Prasyarat
- PHP & Composer (sesuai kebutuhan di `composer.json`)
- Node.js & NPM
- MySQL / MariaDB (misalnya lewat Laragon atau XAMPP)
- Git

### Langkah Instalasi

1. **Clone repository ini**
   ```bash
   git clone [https://github.com/djovantrevanomilan3-dev/sisfo-akademik.git](https://github.com/djovantrevanomilan3-dev/sisfo-akademik.git)
   cd sisfo-akademik
   ```

2. **Install dependensi PHP dan frontend**
   ```bash
   composer install
   npm install
   ```

3. **Salin file konfigurasi environment**
   ```bash
   cp .env.example .env
   ```
   *(Pengguna Windows CMD dapat menggunakan perintah `copy .env.example .env`)*

4. **Generate application key**
   ```bash
   php artisan key:generate
   ```

5. **Atur koneksi database**  
   Buat database baru di MySQL (contoh: `sisfo_akademik`), lalu sesuaikan bagian database di file `.env`:
   ```env
   DB_CONNECTION=mysql
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_DATABASE=sisfo_akademik
   DB_USERNAME=root
   DB_PASSWORD=
   ```

6. **Jalankan migrasi database**
   ```bash
   php artisan migrate
   ```

7. **Build aset frontend**
   ```bash
   npm run build
   ```
   *(Saat proses pengembangan, bisa juga menggunakan `npm run dev` di terminal terpisah.)*

8. **Jalankan server lokal Laravel**
   ```bash
   php artisan serve
   ```
   Buka browser dan akses alamat **`http://127.0.0.1:8000`**.

## 🚦 Catatan Pengembangan

Proyek ini dibuat secara **mandiri** dalam rangka memperdalam pemahaman dasar Laravel, routing, migrasi database, serta alur CRUD. Masukan dan saran sangat terbuka untuk pengembangan lebih lanjut.

## 👨‍💻 Pengembang

**Djovan Trevano Milan**  
Siswa Kelas XI — Jurusan Rekayasa Perangkat Lunak (RPL), SMK Negeri 2 Jakarta  
GitHub: [github.com/djovantrevanomilan3-dev](https://github.com/djovantrevanomilan3-dev)
