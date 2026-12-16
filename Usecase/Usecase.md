# Use Case Diagram – Sistem Informasi Service Komputer

![Use Case Diagram](Usecase_Diagram.png)

File di folder ini:

| File | Keterangan |
|------|------------|
| `Usecase_Diagram.png` | Gambar diagram, siap dimasukkan ke laporan. |
| `Usecase_Diagram.drawio` | File sumber yang bisa diedit di [diagrams.net](https://app.diagrams.net) atau extension VS Code *Draw.io Integration*. Setelah diedit, export ulang ke PNG. |

## 1. Daftar Aktor

| Aktor | Keterangan |
|-------|------------|
| Pelanggan | Pemilik perangkat yang diservice. Tidak perlu login; cukup memasukkan nomor service dan nomor HP. |
| Admin | Petugas front office / kasir yang menerima perangkat, menugaskan teknisi, mengelola sparepart, dan menerima pembayaran. |
| Teknisi | Petugas yang memeriksa dan memperbaiki perangkat. |
| Pemilik | Pemilik usaha yang mengelola akun pengguna dan melihat laporan. |

## 2. Daftar Use Case

Kolom **Rujukan** menunjuk ke bagian alur di [Deskripsi](../Deskripsi/Deskripsi.md) yang menjelaskan use case tersebut secara rinci.

| ID | Use Case | Aktor | Deskripsi Singkat | Rujukan |
|----|----------|-------|-------------------|---------|
| UC-01 | Login | Admin, Teknisi, Pemilik | Masuk ke sistem dengan username dan password. Halaman yang tampil disesuaikan dengan role pengguna. | 8.1 |
| UC-02 | Cek Status Service | Pelanggan | Melihat status perangkat, riwayat perubahan status, diagnosa, dan estimasi biaya dengan memasukkan nomor service dan nomor HP. | 8.9 |
| UC-03 | Lihat Riwayat Service | Pelanggan | Melihat semua service milik pelanggan beserta total biaya dan masa garansinya. | 8.10 |
| UC-04 | Konfirmasi Estimasi Biaya | Pelanggan, Admin | Menyetujui atau menolak estimasi biaya. Pelanggan menjawab lewat halaman cek status, atau admin mencatat jawaban pelanggan yang disampaikan lewat telepon/WhatsApp. | 8.5 |
| UC-05 | Input Penerimaan Service | Admin | Mencatat perangkat yang masuk beserta keluhan dan kelengkapannya. Sistem membuat nomor service dengan status *Diterima*. | 8.2 |
| UC-06 | Cetak Tanda Terima | – (di-*include* UC-05) | Mencetak tanda terima service untuk pelanggan. | 8.2 |
| UC-07 | Kelola Data Pelanggan | Admin | Menambah, mengubah, dan mencari data pelanggan. | 8.12 |
| UC-08 | Tentukan Teknisi | Admin | Memilih atau mengganti teknisi yang menangani sebuah service. | 8.3 |
| UC-09 | Kelola Data Sparepart | Admin | Menambah sparepart, mengubah harga, dan menambah stok. | 8.12 |
| UC-10 | Proses Pembayaran | Admin | Mencatat pembayaran dan pengambilan perangkat. Status menjadi *Diambil* dan garansi dicatat. | 8.8 |
| UC-11 | Cetak Nota | – (di-*include* UC-10) | Mencetak nota pembayaran beserta rincian biaya dan masa garansi. | 8.8 |
| UC-12 | Proses Klaim Garansi | Admin | Memeriksa masa garansi dan membuat service baru berjenis *Klaim Garansi* tanpa biaya. | 8.11 |
| UC-13 | Lihat Daftar Tugas Service | Teknisi | Melihat daftar service yang ditugaskan kepada teknisi tersebut. | 8.4 |
| UC-14 | Input Diagnosa & Estimasi Biaya | Teknisi | Mencatat penyebab kerusakan dan estimasi biaya. Status berubah menjadi *Menunggu Konfirmasi*. | 8.4 |
| UC-15 | Input Penggunaan Sparepart | Teknisi | Mencatat sparepart yang dipakai. Stok berkurang otomatis. | 8.6 |
| UC-16 | Update Status Service | Teknisi | Mengubah status service: *Pengecekan*, *Menunggu Sparepart*, *Dikerjakan*, *Selesai*, atau *Dibatalkan*. | 8.4, 8.6, 8.7 |
| UC-17 | Kelola Data Pengguna | Pemilik | Membuat, mengubah, dan menonaktifkan akun admin dan teknisi. | 8.12 |
| UC-18 | Lihat Laporan | Pemilik | Melihat laporan service, pendapatan, kinerja teknisi, dan penggunaan sparepart per periode. | 8.13 |
| UC-19 | Cetak Laporan | – (meng-*extend* UC-18) | Mencetak laporan yang sedang dilihat. | 8.13 |

## 3. Relasi Antar Use Case

| Jenis Relasi | Dari | Ke | Penjelasan |
|--------------|------|----|------------|
| «include» | Input Penerimaan Service | Cetak Tanda Terima | Setiap penerimaan perangkat **selalu** diakhiri dengan mencetak tanda terima. |
| «include» | Proses Pembayaran | Cetak Nota | Setiap pembayaran **selalu** menghasilkan nota. |
| «extend» | Cetak Laporan | Lihat Laporan | Mencetak laporan bersifat **opsional**: hanya dijalankan jika pemilik ingin mencetak laporan yang sedang dilihat. |

Keterangan notasi:

- **Garis lurus (association):** aktor berinteraksi langsung dengan use case tersebut.
- **Panah putus-putus «include»:** use case asal *selalu* menjalankan use case tujuan. Panah mengarah ke use case yang di-include.
- **Panah putus-putus «extend»:** use case asal adalah tambahan yang *hanya kadang-kadang* dijalankan. Panah mengarah ke use case dasar yang diperluas.

## 4. Catatan

- Pelanggan tidak memiliki akun, sehingga tidak terhubung ke use case Login. Data pelanggan dilindungi dengan pencocokan nomor service dan nomor HP.
- Konfirmasi Estimasi Biaya dihubungkan ke dua aktor karena dapat dilakukan langsung oleh pelanggan maupun dicatat oleh admin.
- Pemberitahuan ke pelanggan (telepon/WhatsApp) dilakukan di luar sistem, sehingga tidak digambarkan sebagai use case.
