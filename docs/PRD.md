# Product Requirements Document (PRD)

## 1. Nama Produk
Manajemen Data Siswa

## 2. Latar Belakang
Pengelolaan data siswa membutuhkan pencatatan yang teratur agar informasi siswa lebih mudah dilihat, dicari, ditambah, diperbarui, dan dikelola. Aplikasi web ini dirancang untuk membantu proses tersebut melalui satu sistem.

## 3. Tujuan
- Mempermudah pengelolaan data siswa.
- Menyediakan pencarian dan tampilan data yang teratur.
- Membatasi tindakan berdasarkan hak akses pengguna.
- Menyediakan fitur pendukung seperti galeri, komentar, dan daftar tugas.

## 4. Pengguna dan Hak Akses
### Admin
- Login ke aplikasi.
- Melihat daftar data siswa.
- Menambah, mengubah, dan menghapus data siswa.
- Menggunakan fitur administrasi lain yang tersedia, seperti pengelolaan galeri dan tugas.

### Siswa
- Login menggunakan akun siswa.
- Melihat daftar data siswa sesuai aturan aplikasi.
- Menggunakan fitur siswa yang diizinkan, termasuk menandai tugas sebagai selesai apabila fitur daftar tugas tersedia.
- Tidak dapat menggunakan tindakan khusus admin.

## 5. Kebutuhan Fungsional
1. Sistem menyediakan halaman login untuk memeriksa identitas pengguna.
2. Sistem mengenali role admin dan siswa.
3. Sistem menampilkan data siswa dari database.
4. Admin dapat menambah, mengubah, dan menghapus data siswa.
5. Sistem menyediakan pencarian berdasarkan informasi siswa.
6. Sistem menyediakan pagination agar daftar data terbagi menjadi beberapa halaman.
7. Sistem dapat menyediakan unggah foto siswa dengan validasi tipe dan ukuran file.
8. Sistem dapat menampilkan galeri gambar.
9. Sistem dapat menyediakan komentar berisi nama, pesan, dan waktu pengiriman.
10. Sistem dapat menyediakan daftar tugas dengan tambah, tandai selesai, dan hapus sesuai hak akses.
11. Gambar tugas dapat dibuatkan thumbnail dan disimpan terpisah dari gambar asli.
12. Sistem dapat menyediakan ekspor data sesuai fitur yang diaktifkan.

## 6. Kebutuhan Nonfungsional
- Tampilan mudah dipahami dan responsif pada layar komputer maupun perangkat yang lebih kecil.
- Data disimpan dalam database MySQL.
- Password disimpan dalam bentuk hash.
- Input dan file unggahan divalidasi.
- Halaman dan tindakan dibatasi sesuai role pengguna.
- Kode mudah dipahami dan dipelihara.

## 7. Data Utama
Data siswa dapat mencakup NIS, nama, kelas, jurusan, alamat, dan foto. Data akun pengguna mencakup nama, username, password hash, dan role. Data tambahan dapat mencakup komentar serta tugas.

## 8. Kriteria Penerimaan
- Pengguna dapat login dengan akun yang valid.
- Pengguna dengan role siswa tidak dapat menjalankan tindakan khusus admin.
- Admin dapat melakukan operasi pengelolaan data siswa.
- Pencarian menampilkan data yang sesuai kata kunci.
- Pagination berpindah halaman dengan benar.
- File yang tidak memenuhi validasi unggahan ditolak.
- Fitur tambahan hanya dinyatakan selesai setelah diuji sesuai hak aksesnya.

## 9. Di Luar Cakupan
Dokumen ini belum menetapkan integrasi dengan sistem sekolah eksternal, aplikasi mobile, atau layanan cloud. Hal tersebut dapat dipertimbangkan pada pengembangan berikutnya.
