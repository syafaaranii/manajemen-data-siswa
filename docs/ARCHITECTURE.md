# Architecture — Manajemen Data Siswa

## 1. Gambaran Arsitektur
Aplikasi menggunakan pola web client-server sederhana. Browser mengirim permintaan ke halaman PHP. PHP memproses autentikasi, validasi, dan operasi data melalui MySQL, kemudian mengirimkan halaman atau respons kepada browser.

## 2. Teknologi
- **Frontend:** HTML, CSS, JavaScript.
- **Backend:** PHP.
- **Database:** MySQL.
- **Server lokal:** Apache melalui XAMPP.
- **Interaksi asinkron:** Fetch API untuk fitur yang memerlukan pembaruan tanpa reload.

## 3. Komponen Utama
- **Halaman autentikasi:** login dan proses pemeriksaan akun.
- **Manajemen sesi dan role:** menjaga status login dan membatasi akses admin/siswa.
- **Koneksi database:** konfigurasi koneksi PHP ke database MySQL.
- **Modul siswa:** menampilkan, menambah, mengubah, menghapus, mencari, dan membagi data siswa ke halaman.
- **Modul unggah gambar:** memvalidasi gambar dan menyimpan file pada folder unggahan.
- **Modul galeri:** menampilkan kumpulan gambar.
- **Modul komentar:** menyimpan dan menampilkan komentar.
- **Modul daftar tugas:** mengelola tugas dan status penyelesaian sesuai role.
- **Modul ekspor:** menghasilkan berkas ekspor data jika diaktifkan.

## 4. Alur Permintaan
1. Pengguna membuka aplikasi melalui browser.
2. PHP memeriksa sesi login pada halaman yang dilindungi.
3. Sistem memeriksa role ketika pengguna mengakses tindakan tertentu.
4. PHP memvalidasi input dan menjalankan query ke MySQL.
5. Hasil pemrosesan ditampilkan kembali ke browser.
6. Untuk fitur asinkron, JavaScript mengirim permintaan melalui Fetch API dan memperbarui bagian halaman berdasarkan respons.

## 5. Rancangan Data
Tabel inti yang digunakan atau direncanakan:
- `users`: informasi akun dan role pengguna.
- `siswa`: NIS, nama, kelas, jurusan, alamat, dan foto.
- `komentar`: nama, isi pesan, dan waktu pengiriman.
- Tabel tugas: data tugas, status selesai, dan informasi gambar jika fitur daftar tugas digunakan.

Nama kolom dan relasi tabel tugas perlu disesuaikan dengan skema database aktual sebelum implementasi atau migrasi.

## 6. Penyimpanan Berkas
File gambar disimpan pada direktori unggahan, bukan sebagai isi teks di database. Thumbnail, apabila digunakan, disimpan pada direktori terpisah. Database menyimpan nama atau lokasi relatif file sesuai implementasi.

## 7. Keamanan
- Gunakan prepared statement untuk input query.
- Gunakan `password_hash()` dan `password_verify()`.
- Periksa sesi dan role pada sisi server, bukan hanya menyembunyikan tombol di tampilan.
- Validasi tipe, ukuran, dan nama file unggahan.
- Hindari mengunggah file konfigurasi rahasia ke GitHub.
- Lakukan escaping saat menampilkan input pengguna ke HTML.

## 8. Catatan
Dokumen ini merupakan rancangan tingkat tinggi. Detail endpoint, nama file PHP, relasi database, dan format respons perlu dicocokkan dengan kode sumber aplikasi yang digunakan.
