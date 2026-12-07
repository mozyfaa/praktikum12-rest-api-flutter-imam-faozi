# Praktikum Pertemuan 12 - REST API PHP Native & MySQL serta Integrasi Flutter Web

Repository ini berisi hasil pengerjaan **Praktikum Pertemuan 12** mata kuliah Pemrograman Mobile yang terdiri dari **Praktikum 12A (REST API PHP Native + MySQL)** dan **Praktikum 12B (Integrasi Flutter Web)**.

## Identitas

- **Nama:** Imam Faozi
- **NIM:** 240112019
- **Program Studi:** Sistem Informasi (Semester 5)
- **Fakultas:** Fakultas Sains & Teknologi, Universitas Harapan Bangsa
- **Dosen Pengampu:** Dr. Ir. Purwono, S.Kom., M.Kom

## Struktur Folder

```text
praktikum12-rest-api-flutter-imam-faozi/
├── .gitignore
├── README.md
├── backend/
│   ├── barang.php       # Endpoint REST API (GET, POST, PUT, PATCH, DELETE, OPTIONS CORS)
│   ├── config.php       # Konfigurasi koneksi PDO MySQL via environment variable
│   └── database.sql     # Skema database praktikum_mobile & tabel barang + data awal
└── flutter/
    ├── lib/
    │   └── main.dart    # Aplikasi Flutter Web Inventaris Laboratorium (CRUD + Tantangan 12B Opsi C)
    ├── pubspec.yaml     # Dependensi proyek (termasuk paket http)
    └── ...
```

## Cara Menjalankan

1. **Impor Database MySQL**
   - Jalankan MySQL lokal, lalu impor file `backend/database.sql` agar database `praktikum_mobile` dan tabel `barang` terbentuk (beserta data awal `B001` dan `B002`).
   - Pastikan kredensial koneksi sesuai konfigurasi environment (`DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASS` pada `backend/config.php`).

2. **Jalankan Server Backend PHP**
   - Masuk ke folder `backend/` dan jalankan built-in server pada port tetap `8000` (sesuai konfigurasi CORS):
     ```bash
     cd backend
     php -S 127.0.0.1:8000
     ```
   - Endpoint tersedia di `http://127.0.0.1:8000/barang.php`.

3. **Jalankan Frontend Flutter Web**
   - Masuk ke folder `flutter/`, unduh dependensi, lalu jalankan aplikasi pada Chrome di port tetap `3000`:
     ```bash
     cd flutter
     flutter pub get
     flutter run -d chrome --web-port=3000
     ```
   - Buka aplikasi di `http://localhost:3000`.

## Ringkasan Pengujian & Implementasi

- **Backend 12A (`backend/`):**
  - Lulus seluruh **14 skenario pengujian `curl` (T01–T14)**: `GET` daftar (`200`), `GET` ID valid (`200`), `GET` ID tidak ditemukan (`404`), `POST` valid (`201`), `POST` kode duplikat (`409`), `POST` stok negatif (`422`), `POST` JSON rusak (`400`), `PUT` lengkap (`200`), `PUT` kurang atribut (`422`), `PATCH` stok (`200`), `PATCH` kosong (`422`), `DELETE` valid (`204`), `DELETE` ulang (`404`), dan `GET` ulang (`200`).
  - Lulus uji **CORS preflight `OPTIONS`** untuk origin `http://localhost:3000` (`204 No Content`).
  - **Tantangan 12A Opsi A:** Normalisasi kode barang huruf campuran (misal `"b009"`) menjadi huruf kapital (`"B009"`) saat disimpan dan memicu status `409 Conflict` apabila kode yang sama dikirim ulang.
  - **Perbaikan `bodyJson()` untuk PHP 8.3:** Memeriksa `instanceof stdClass` menggunakan `json_decode($raw, false, ...)` sebelum konversi array asosiatif, sehingga payload `{}` pada `PATCH` tidak keliru tertolak sebagai `array_is_list([])` (`400`) melainkan diteruskan ke `validasi()` dan mengembalikan status `422`.

- **Frontend 12B (`flutter/`):**
  - Terintegrasi penuh dengan API PHP + MySQL untuk seluruh operasi CRUD (`GET`, `POST`, `PUT`, `PATCH`, serta `DELETE` dengan penanganan `204 No Content` tanpa memaksa parsing JSON kosong).
  - **Tantangan 12B Opsi C:** Penanganan khusus status HTTP `409` pada `BarangApi.request()` sebelum pengecekan error umum sehingga menampilkan pesan yang ramah pengguna:
    `"Kode barang sudah terdaftar. Silakan gunakan kode lain."`
  - Lolos pemeriksaan statis `flutter analyze lib/main.dart` tanpa error maupun warning (`No issues found!`).
