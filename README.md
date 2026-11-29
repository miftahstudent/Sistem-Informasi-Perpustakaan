# 📚 Sistem Informasi Perpustakaan SD Negeri Cipadu 1

Aplikasi web untuk mengelola perpustakaan sekolah dasar: pendataan buku dan anggota, transaksi peminjaman dan pengembalian, perhitungan denda otomatis, serta riwayat dan laporan sirkulasi.

## ✨ Fitur Utama

- **Autentikasi pengguna**: login dengan username dan password, dengan dua level akses (Administrator dan Petugas).
- **Dashboard**: ringkasan jumlah buku, anggota, sirkulasi yang sedang berjalan, dan laporan sirkulasi.
- **Manajemen data buku**: tambah, ubah, hapus, cari, dan urutkan data buku (ID, judul, pengarang, penerbit, tahun).
- **Manajemen data anggota**: kelola data siswa (ID, nama, jenis kelamin, kelas, nomor HP) dan cetak data anggota.
- **Sirkulasi buku**: catat peminjaman dan pengembalian dengan tanggal pinjam dan jatuh tempo otomatis.
- **Denda otomatis**: masa peminjaman 7 hari, keterlambatan dikenakan denda Rp 1.000/hari.
- **Log data**: riwayat peminjaman dan riwayat pengembalian lengkap dengan status (*Masih dipinjam* / *Sudah dikembalikan*).
- **Manajemen pengguna sistem**: tambah, ubah, dan hapus akun admin dan petugas.

## 🖼️ Tampilan Aplikasi

### Halaman Login
Pengguna masuk menggunakan username dan password.

![Halaman Login](<img width="1366" height="607" alt="Login-Perpustakaan-11-29-2026_07_41_AM" src="https://github.com/user-attachments/assets/e3a24922-6322-499f-a764-d83f994566c4" />
)

### Dashboard Administrator
Ringkasan data perpustakaan dalam satu halaman.

![Dashboard](<img width="1366" height="607" alt="PERPUSTAKAAN-11-29-2026_07_42_AM" src="https://github.com/user-attachments/assets/9f8a1346-5cf7-4d95-84a9-8cd6a4748d84" />
)

### Data Buku
Pengelolaan koleksi buku dengan fitur pencarian, pengurutan, dan paginasi.

![Data Buku](<img width="1366" height="653" alt="PERPUSTAKAAN-11-29-2026_07_43_AM" src="https://github.com/user-attachments/assets/e263443c-3a8b-4f64-af85-e366bec4900b" />
)

### Data Anggota
Pengelolaan data siswa anggota perpustakaan, termasuk fitur cetak.

![Data Anggota](<img width="1366" height="653" alt="PERPUSTAKAAN-11-29-2026_07_44_AM" src="https://github.com/user-attachments/assets/8d5b46a3-6dee-45cb-a50b-473a7c08df3f" />
)

### Sirkulasi
Pencatatan peminjaman dan pengembalian buku, lengkap dengan tanggal jatuh tempo dan status denda.

![Sirkulasi](<img width="1366" height="691" alt="PERPUSTAKAAN-11-29-2026_07_45_AM" src="https://github.com/user-attachments/assets/0bfcc5f7-3d93-4c1e-9206-0f88d2f85fd3" />
)

### Riwayat Pengembalian Buku
Log seluruh buku yang sudah maupun belum dikembalikan.

![Riwayat Pengembalian](<img width="1366" height="1037" alt="PERPUSTAKAAN-11-29-2026_07_46_AM" src="https://github.com/user-attachments/assets/221e8ae6-3c42-4ba9-baa7-27b206526365" />
)

### Riwayat Peminjaman Buku
Log seluruh transaksi peminjaman berdasarkan tanggal.

![Riwayat Peminjaman](<img width="1366" height="718" alt="PERPUSTAKAAN-11-29-2026_07_47_AM" src="https://github.com/user-attachments/assets/afd8cc84-1454-4251-8093-942e702050f0" />
)

### Pengguna Sistem
Pengelolaan akun yang dapat mengakses aplikasi.

![Pengguna Sistem](<img width="1366" height="652" alt="PERPUSTAKAAN-11-29-2026_07_51_AM" src="https://github.com/user-attachments/assets/738c53f6-c62c-4289-8897-7591d1764783" />
)

## 🔄 Alur Peminjaman

1. Petugas membuka menu **Sirkulasi** lalu klik **Tambah Data**.
2. Pilih anggota dan buku yang dipinjam.
3. Sistem mencatat tanggal pinjam dan menghitung jatuh tempo (+7 hari).
4. Saat buku kembali, petugas menandai pengembalian dari tombol aksi.
5. Jika melewati jatuh tempo, sistem menghitung denda Rp 1.000 per hari keterlambatan.

## 🛠️ Teknologi

> *Sesuaikan dengan teknologi yang kamu gunakan.*

- Bahasa: PHP / (isi sesuai proyek)
- Database: MySQL
- Tampilan: Bootstrap, DataTables, Font Awesome (tema AdminLTE)

## ⚙️ Instalasi

> *Sesuaikan langkah berikut dengan struktur proyekmu.*

```bash
# 1. Clone repository
git clone https://github.com/USERNAME/NAMA-REPO.git

# 2. Pindahkan ke folder web server (htdocs/www)

# 3. Import database
#    Buat database baru lalu import file .sql yang disertakan

# 4. Atur koneksi database
#    Edit file konfigurasi (mis. config/koneksi.php)

# 5. Jalankan melalui browser
#    http://localhost/NAMA-FOLDER
```

## 👤 Pengembang

**Miftah**
Mahasiswa Ilmu Komputer

## 📄 Lisensi

Proyek ini dibuat untuk keperluan pembelajaran dan penggunaan di lingkungan sekolah.![Uploading Login-Perpustakaan-11-29-2026_07_41_AM.png…]()
