# AGENTS.md — Manajemen Data Siswa

## Tujuan Proyek
Dokumen ini menjadi petunjuk utama bagi siapa pun yang membaca, mengembangkan, atau memelihara proyek Manajemen Data Siswa.

## Gambaran Umum
Manajemen Data Siswa adalah aplikasi web untuk membantu pengelolaan data siswa sekolah. Aplikasi dirancang menggunakan PHP dan MySQL serta dijalankan pada lingkungan pengembangan lokal seperti XAMPP.

## Teknologi
- PHP untuk logika aplikasi sisi server.
- MySQL untuk penyimpanan data.
- HTML dan CSS untuk struktur serta tampilan halaman.
- JavaScript dan Fetch API untuk interaksi tertentu tanpa memuat ulang halaman.
- XAMPP sebagai lingkungan pengembangan lokal.

## Peran Pengguna
- **Admin:** mengelola data siswa dan fitur administrasi yang diizinkan.
- **Siswa:** melihat data yang tersedia dan menggunakan fitur siswa, seperti menandai tugas selesai jika fitur tersebut diaktifkan.

## Pedoman Pengembangan
1. Pertahankan pemisahan proses koneksi database, autentikasi, tampilan, dan pemrosesan fitur.
2. Periksa sesi dan role sebelum menampilkan atau menjalankan tindakan khusus admin.
3. Gunakan prepared statement untuk query yang menerima input pengguna.
4. Validasi dan bersihkan input sebelum disimpan ke database.
5. Validasi berkas unggahan berdasarkan tipe dan ukuran; jangan percaya nama berkas dari pengguna.
6. Simpan password menggunakan `password_hash()` dan verifikasi dengan `password_verify()`.
7. Jangan menyimpan password, kredensial, atau konfigurasi rahasia ke repository.
8. Gunakan nama file, fungsi, dan variabel yang jelas serta konsisten.
9. Uji fitur setelah perubahan, termasuk kondisi input kosong dan akses berdasarkan role.
10. Catat fitur yang sudah selesai, belum selesai, atau masih perlu diuji pada `docs/PROGRESS.md`.

## Struktur Dokumentasi
- `docs/PRD.md`: kebutuhan dan tujuan produk.
- `docs/ARCHITECTURE.md`: gambaran arsitektur aplikasi.
- `docs/PLAN.md`: tahapan pengerjaan.
- `docs/PROGRESS.md`: status perkembangan proyek.

## Batasan
Repository ini berisi dokumentasi rancangan proyek. Isi dokumen tidak berarti seluruh fitur telah selesai diimplementasikan atau diuji. Status aktual harus diperbarui berdasarkan kondisi kode aplikasi.
