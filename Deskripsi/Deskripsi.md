# Deskripsi Sistem Informasi Service Komputer

**Kelompok 7**

| No  | Nama                 | NIM     |
| --- | -------------------- | ------- |
| 1   | Rezha Achmad Muharam | 2406081 |
| 2   | Faujan Alamsyah      | 2406121 |
| 3   | Ina Amelia Cantika   | 2406122 |
| 4   | Aprilia Fauziah      | 2406090 |


---

## 1. Latar Belakang

Jasa service komputer dan laptop setiap hari menerima banyak perangkat dari pelanggan dengan keluhan yang berbeda-beda. Di banyak tempat service, pencatatan masih dilakukan secara manual menggunakan buku atau nota kertas. Cara ini menimbulkan beberapa masalah, antara lain:

- Data pelanggan dan perangkat mudah hilang, rusak, atau tercecer.
- Pelanggan harus datang atau menelepon untuk menanyakan status perbaikan perangkatnya.
- Pembagian pekerjaan kepada teknisi tidak tercatat dengan jelas.
- Penggunaan dan stok sparepart sulit dipantau.
- Pemilik usaha kesulitan membuat laporan pendapatan dan jumlah service dalam periode tertentu.

Karena itu dibutuhkan **Sistem Informasi Service Komputer** yang dapat mencatat seluruh proses service, mulai dari perangkat diterima sampai perangkat diambil kembali oleh pelanggan.

## 2. Deskripsi Umum Sistem

Sistem Informasi Service Komputer adalah aplikasi berbasis web yang digunakan untuk mengelola layanan perbaikan komputer, laptop, dan perangkat pendukungnya (printer, monitor, dan sejenisnya).

Sistem ini mencatat data pelanggan, data perangkat yang diservice, keluhan kerusakan, hasil diagnosa teknisi, estimasi biaya, penggunaan sparepart, status pengerjaan, pembayaran, dan garansi service. Setiap perangkat yang masuk mendapatkan **nomor service** yang unik. Dengan nomor tersebut pelanggan dapat memantau status perbaikan tanpa harus datang ke tempat service.

**Ringkasan alur:** pelanggan menyerahkan perangkat → admin mencatat dan mencetak tanda terima → admin menugaskan teknisi → teknisi memeriksa dan membuat estimasi biaya → pelanggan menyetujui atau menolak → teknisi memperbaiki → admin memberi tahu pelanggan → pelanggan membayar dan mengambil perangkat → garansi berlaku. Penjelasan lengkapnya ada di bagian 7 dan 8.

## 3. Tujuan Sistem

1. Mempermudah pencatatan data pelanggan, perangkat, dan keluhan kerusakan.
2. Memudahkan admin membagi pekerjaan service kepada teknisi.
3. Memudahkan teknisi mencatat hasil diagnosa, estimasi biaya, dan progres perbaikan.
4. Memungkinkan pelanggan mengecek status service secara mandiri menggunakan nomor service.
5. Membantu pengelolaan stok sparepart yang dipakai dalam perbaikan.
6. Menyediakan laporan service dan pendapatan bagi pemilik usaha.

## 4. Pengguna Sistem (Aktor)

| No | Aktor | Keterangan |
|----|-------|------------|
| 1 | **Pelanggan** | Orang yang membawa perangkat untuk diperbaiki. Tidak perlu login; cukup memasukkan nomor service dan nomor HP untuk melihat status, menyetujui atau menolak estimasi biaya, dan melihat riwayat service. |
| 2 | **Admin** | Petugas front office / kasir. Menerima perangkat, mencatat data service, menugaskan teknisi, menghubungi pelanggan, mengelola sparepart, dan menerima pembayaran. |
| 3 | **Teknisi** | Orang yang memeriksa dan memperbaiki perangkat. Mencatat diagnosa, estimasi biaya, sparepart yang digunakan, dan status pengerjaan. |
| 4 | **Pemilik** | Pemilik usaha service. Mengelola akun pengguna sistem dan melihat laporan. |
   
## 5. Hak Akses

Tanda ✓ berarti aktor dapat menggunakan fitur tersebut.

| Fitur                                         | Pelanggan | Admin | Teknisi | Pemilik |
| --------------------------------------------- | :-------: | :---: | :-----: | :-----: |
| Login                                         |           |  ✓   |   ✓    |   ✓    |
| Cek status service                            |    ✓     |       |         |         |
| Lihat riwayat service dan garansi             |    ✓     |       |         |         |
| Konfirmasi estimasi biaya                     |    ✓     |  ✓   |         |         |
| Kelola data pelanggan                         |           |  ✓   |         |         |
| Input penerimaan service + cetak tanda terima |           |  ✓   |         |         |
| Tentukan teknisi                              |           |  ✓   |         |         |
| Kelola data sparepart                         |           |  ✓   |         |         |
| Proses pembayaran + cetak nota                |           |  ✓   |         |         |
| Proses klaim garansi                          |           |  ✓   |         |         |
| Lihat daftar tugas service                    |           |       |   ✓    |         |
| Input diagnosa dan estimasi biaya             |           |       |   ✓    |         |
| Input penggunaan sparepart                    |           |       |   ✓    |         |
| Update status service                         |           |       |   ✓    |         |
| Kelola data pengguna                          |           |       |         |   ✓    |
| Lihat dan cetak laporan                       |           |       |         |   ✓    |


## 6. Kebutuhan Fungsional

### 6.1 Pelanggan
- Mengecek status service menggunakan nomor service dan nomor HP.
- Melihat rincian diagnosa dan estimasi biaya.
- Menyetujui atau menolak estimasi biaya.
- Melihat riwayat service dan masa garansi.

### 6.2 Admin
- Login dan logout.
- Mengelola data pelanggan (tambah, ubah, cari).
- Mencatat penerimaan perangkat beserta keluhan dan kelengkapan (charger, tas, dll).
- Membuat nomor service dan mencetak tanda terima service.
- Menentukan dan mengganti teknisi yang menangani service.
- Mencatat jawaban pelanggan atas estimasi biaya (jika pelanggan menjawab lewat telepon/WhatsApp).
- Mengelola data sparepart dan stoknya.
- Memproses pembayaran, mencetak nota, dan mencatat pengambilan perangkat.
- Memproses klaim garansi.

### 6.3 Teknisi
- Login dan logout.
- Melihat daftar service yang ditugaskan kepadanya.
- Mencatat hasil diagnosa kerusakan dan estimasi biaya.
- Mencatat sparepart yang digunakan (stok berkurang otomatis).
- Memperbarui status pengerjaan service.

### 6.4 Pemilik
- Login dan logout.
- Mengelola data pengguna sistem (tambah, ubah, nonaktifkan akun admin dan teknisi).
- Melihat dan mencetak laporan: jumlah service, pendapatan, kinerja teknisi, dan penggunaan sparepart.

## 7. Gambaran Alur Service

Diagram berikut menunjukkan alur utama sebuah service dari awal sampai akhir.

```mermaid
flowchart TD
    A([Pelanggan datang membawa perangkat]) --> B[Admin mencatat data pelanggan, perangkat, keluhan, dan kelengkapan]
    B --> C[Sistem membuat nomor service<br/>Admin mencetak tanda terima]
    C --> D[Admin menentukan teknisi]
    D --> E[Teknisi memeriksa perangkat]
    E --> F{Bisa diperbaiki?}
    F -- Tidak --> X[Service dibatalkan]
    F -- Ya --> G[Teknisi mencatat diagnosa dan estimasi biaya]
    G --> H{Pelanggan setuju?}
    H -- Tidak --> X
    H -- Ya --> I[Teknisi memperbaiki perangkat]
    I --> J{Butuh sparepart?}
    J -- Tidak --> M[Teknisi menandai service selesai]
    J -- Ya --> K{Stok tersedia?}
    K -- Tidak --> L[Status Menunggu Sparepart<br/>Admin menambah stok]
    L --> K
    K -- Ya --> S[Teknisi mencatat sparepart yang dipakai<br/>Stok berkurang otomatis]
    S --> M
    M --> N[Admin memberi tahu pelanggan]
    X --> N
    N --> O[Pelanggan datang dan membayar<br/>Admin mencetak nota]
    O --> P([Perangkat diambil])
```

## 8. Alur Proses Secara Rinci

### 8.1 Login (Admin, Teknisi, Pemilik)
1. Pengguna membuka halaman login dan memasukkan username dan password.
2. Sistem memeriksa data akun.
3. Jika benar dan akun aktif, sistem menampilkan halaman utama sesuai role (admin, teknisi, atau pemilik).
4. Jika salah, sistem menampilkan pesan "Username atau password salah" dan pengguna dapat mencoba lagi.

### 8.2 Penerimaan Perangkat (Admin)
1. Pelanggan datang membawa perangkat yang rusak.
2. Admin mencari data pelanggan berdasarkan nomor HP.
   - Jika pelanggan sudah terdaftar, admin memakai data yang ada.
   - Jika belum, admin menambahkan data pelanggan baru (nama, nomor HP, alamat).
3. Admin mengisi data perangkat: jenis (laptop/PC/printer/dll), merk, tipe, dan nomor seri.
4. Admin mengisi keluhan pelanggan dan kelengkapan yang dititipkan (charger, tas, mouse, dll).
5. Admin menyimpan data. Sistem membuat **nomor service** dan mengatur status menjadi **Diterima**.
6. Admin mencetak **tanda terima service** dan memberikannya kepada pelanggan. Tanda terima ini dipakai untuk cek status dan mengambil perangkat.

### 8.3 Penugasan Teknisi (Admin)
1. Admin membuka daftar service berstatus **Diterima** yang belum memiliki teknisi.
2. Admin memilih service dan menentukan teknisi yang menanganinya. Sistem menampilkan jumlah tugas aktif setiap teknisi agar pembagian kerja merata.
3. Service tersebut muncul di daftar tugas teknisi yang dipilih.
4. Selama service belum **Selesai**, admin dapat mengganti teknisi (misalnya teknisi berhalangan).

### 8.4 Pengecekan dan Diagnosa (Teknisi)
1. Teknisi membuka daftar tugas dan memilih service yang akan dikerjakan.
2. Teknisi mengubah status menjadi **Pengecekan** dan mulai memeriksa perangkat.
3. Teknisi mencatat hasil diagnosa (penyebab kerusakan) dan estimasi biaya, yaitu biaya jasa ditambah perkiraan sparepart yang dibutuhkan.
4. Setelah disimpan, status otomatis berubah menjadi **Menunggu Konfirmasi**.
5. Jika perangkat **tidak dapat diperbaiki**, teknisi mencatat alasannya dan mengubah status menjadi **Dibatalkan**.

### 8.5 Konfirmasi Estimasi Biaya (Pelanggan / Admin)
1. Admin menghubungi pelanggan lewat telepon/WhatsApp bahwa estimasi biaya sudah tersedia.
2. Pelanggan dapat menjawab dengan dua cara:
   - membuka halaman cek status lalu menekan tombol **Setuju** atau **Tolak**, atau
   - menjawab langsung ke admin, lalu admin mencatat jawabannya di sistem.
3. Jika pelanggan **setuju**, status berubah menjadi **Dikerjakan**.
4. Jika pelanggan **menolak**, status berubah menjadi **Dibatalkan**. Pelanggan hanya membayar biaya pengecekan saat mengambil perangkat.

### 8.6 Perbaikan Perangkat (Teknisi)
1. Teknisi memperbaiki perangkat yang berstatus **Dikerjakan**.
2. Jika perlu sparepart, teknisi memilih sparepart dan jumlahnya. Sistem memeriksa stok:
   - Jika stok cukup, sparepart tercatat pada service dan stok berkurang otomatis.
   - Jika stok tidak cukup, teknisi mengubah status menjadi **Menunggu Sparepart**. Setelah admin menambah stok, teknisi melanjutkan pekerjaan dan status kembali ke **Dikerjakan**.
3. Jika di tengah perbaikan ditemukan kerusakan lain sehingga biaya melebihi estimasi, teknisi memperbarui estimasi dan status kembali ke **Menunggu Konfirmasi** (kembali ke proses 8.5).

### 8.7 Penyelesaian Service (Teknisi / Admin)
1. Setelah perangkat selesai diperbaiki dan dites, teknisi mengubah status menjadi **Selesai**.
2. Sistem menghitung total biaya: biaya jasa + total sparepart yang dipakai.
3. Admin melihat daftar service berstatus **Selesai** atau **Dibatalkan**, lalu memberi tahu pelanggan bahwa perangkat sudah bisa diambil.

### 8.8 Pembayaran dan Pengambilan Perangkat (Admin)
1. Pelanggan datang membawa tanda terima (atau menyebutkan nomor service dan nomor HP).
2. Admin mencari service tersebut. Sistem menampilkan rincian biaya:
   - service **Selesai**: biaya jasa + sparepart;
   - service **Dibatalkan**: biaya pengecekan saja.
3. Pelanggan membayar (tunai atau transfer). Admin mencatat pembayaran.
4. Admin mencetak **nota pembayaran** dan menyerahkan perangkat beserta kelengkapannya.
5. Status berubah menjadi **Diambil**. Untuk service yang selesai diperbaiki, sistem mencatat **garansi 30 hari** sejak tanggal pengambilan.

### 8.9 Cek Status Service (Pelanggan)
1. Pelanggan membuka halaman cek status di website.
2. Pelanggan memasukkan nomor service dan nomor HP yang terdaftar.
3. Jika data cocok, sistem menampilkan data perangkat, status terbaru, riwayat perubahan status, serta diagnosa dan estimasi biaya (jika sudah ada).
4. Jika status **Menunggu Konfirmasi**, pelanggan dapat langsung menyetujui atau menolak estimasi (proses 8.5).
5. Jika data tidak cocok, sistem menampilkan pesan "Data service tidak ditemukan".

### 8.10 Lihat Riwayat Service (Pelanggan)
1. Pelanggan memasukkan nomor HP dan salah satu nomor service miliknya.
2. Sistem menampilkan semua service milik pelanggan tersebut beserta tanggal, status, total biaya, dan masa garansinya (aktif/habis).

### 8.11 Klaim Garansi (Admin)
1. Pelanggan datang dengan keluhan yang sama dengan service sebelumnya.
2. Admin mencari service lama berdasarkan nomor service.
3. Sistem memeriksa apakah garansi masih berlaku.
   - Jika **masih berlaku** dan kerusakannya sama, admin membuat service baru dengan jenis **Klaim Garansi** yang terhubung ke service lama. Service ini mengikuti alur yang sama (8.3 s.d. 8.8) tetapi **tanpa biaya**.
   - Jika **sudah habis** atau kerusakan bukan karena perbaikan sebelumnya (jatuh, terkena air, dll), klaim ditolak. Pelanggan dapat mengajukan service biasa (proses 8.2).

### 8.12 Pengelolaan Data Master
- **Data pelanggan (Admin):** tambah, ubah, dan cari data pelanggan.
- **Data sparepart (Admin):** tambah sparepart baru, ubah harga, dan menambah stok saat barang datang. Sistem menandai sparepart yang stoknya menipis (di bawah 5).
- **Data pengguna (Pemilik):** membuat akun admin dan teknisi, mengubah data, dan menonaktifkan akun karyawan yang sudah tidak bekerja. Akun yang nonaktif tidak bisa login.

### 8.13 Laporan (Pemilik)
1. Pemilik memilih jenis laporan dan periode (tanggal awal sampai tanggal akhir).
2. Sistem menampilkan laporan sesuai pilihan:
   - **Laporan service:** jumlah service masuk, selesai, dibatalkan, dan masih dikerjakan.
   - **Laporan pendapatan:** total pendapatan dari jasa, sparepart, dan biaya pengecekan.
   - **Laporan kinerja teknisi:** jumlah service yang ditangani dan diselesaikan tiap teknisi, serta rata-rata lama pengerjaan.
   - **Laporan penggunaan sparepart:** sparepart yang terpakai dan sisa stoknya.
3. Pemilik dapat mencetak laporan tersebut.

## 9. Status Service

| Status | Keterangan | Diubah oleh |
|--------|------------|-------------|
| Diterima | Perangkat sudah diterima dan dicatat. | Sistem (saat admin menyimpan penerimaan) |
| Pengecekan | Perangkat sedang diperiksa teknisi. | Teknisi |
| Menunggu Konfirmasi | Estimasi biaya menunggu persetujuan pelanggan. | Sistem (saat teknisi menyimpan estimasi) |
| Dikerjakan | Perangkat sedang diperbaiki. | Sistem (saat pelanggan setuju) / Teknisi (setelah sparepart tersedia) |
| Menunggu Sparepart | Perbaikan tertunda karena stok sparepart kosong. | Teknisi |
| Selesai | Perbaikan selesai, perangkat siap diambil. | Teknisi |
| Dibatalkan | Pelanggan menolak estimasi atau perangkat tidak dapat diperbaiki. | Sistem / Teknisi |
| Diambil | Perangkat sudah dibayar dan diambil pelanggan. | Sistem (saat admin memproses pembayaran) |

Perpindahan status:

```mermaid
stateDiagram-v2
    state "Menunggu Konfirmasi" as MenungguKonfirmasi
    state "Menunggu Sparepart" as MenungguSparepart
    [*] --> Diterima
    Diterima --> Pengecekan : teknisi mulai memeriksa
    Pengecekan --> MenungguKonfirmasi : diagnosa dan estimasi disimpan
    Pengecekan --> Dibatalkan : tidak dapat diperbaiki
    MenungguKonfirmasi --> Dikerjakan : pelanggan setuju
    MenungguKonfirmasi --> Dibatalkan : pelanggan menolak
    Dikerjakan --> MenungguSparepart : stok kosong
    MenungguSparepart --> Dikerjakan : stok tersedia
    Dikerjakan --> MenungguKonfirmasi : ada tambahan biaya
    Dikerjakan --> Selesai : perbaikan selesai
    Selesai --> Diambil : dibayar dan diambil
    Dibatalkan --> Diambil : biaya pengecekan dibayar
    Diambil --> [*]
```

## 10. Aturan Bisnis

1. Setiap perangkat yang masuk mendapat satu **nomor service** unik dengan format `SRV-TTBBHH-NNN` (tahun, bulan, tanggal, nomor urut). Contoh: `SRV-261216-001`.
2. Satu nomor service hanya untuk satu perangkat. Jika pelanggan membawa dua perangkat, dibuat dua nomor service.
3. Satu service ditangani oleh satu teknisi.
4. Perbaikan hanya boleh dimulai setelah pelanggan menyetujui estimasi biaya.
5. Jika biaya akhir akan melebihi estimasi, pelanggan harus menyetujui estimasi yang baru.
6. Biaya pengecekan dikenakan jika service dibatalkan. Jika service dilanjutkan, biaya pengecekan sudah termasuk dalam biaya jasa.
7. Stok sparepart berkurang otomatis saat dicatat oleh teknisi dan tidak boleh bernilai minus.
8. Perangkat hanya boleh diambil setelah pembayaran lunas.
9. Garansi berlaku **30 hari** sejak tanggal pengambilan, hanya untuk kerusakan yang sama, dan tidak berlaku untuk service yang dibatalkan.
10. Garansi tidak berlaku untuk kerusakan akibat perangkat jatuh, terkena air, atau dibongkar pihak lain.
11. Pelanggan hanya dapat melihat data service miliknya sendiri (harus memasukkan nomor service dan nomor HP yang cocok).
12. Setiap perubahan status dicatat beserta waktu dan pengguna yang mengubahnya.

## 11. Data yang Dikelola

| Data | Isi Utama |
|------|-----------|
| Pengguna | id, nama, username, password, role (admin / teknisi / pemilik), status aktif |
| Pelanggan | id, nama, no. HP, alamat |
| Perangkat | id, pelanggan, jenis, merk, tipe, nomor seri |
| Service | nomor service, tanggal masuk, pelanggan, perangkat, keluhan, kelengkapan, jenis service (reguler / klaim garansi), nomor service asal (untuk klaim garansi), teknisi, diagnosa, biaya jasa, estimasi biaya, status, tanggal selesai, tanggal diambil |
| Riwayat Status | nomor service, status, waktu perubahan, diubah oleh |
| Sparepart | id, nama, harga, stok |
| Detail Sparepart Service | nomor service, sparepart, jumlah, harga, subtotal |
| Pembayaran | id, nomor service, biaya jasa / pengecekan, total sparepart, total bayar, metode bayar, tanggal bayar, admin |
| Garansi | nomor service, tanggal mulai, tanggal berakhir, status (aktif / habis / diklaim) |

## 12. Dokumen yang Dihasilkan

| Dokumen | Isi | Untuk |
|---------|-----|-------|
| Tanda Terima Service | nomor service, tanggal masuk, data pelanggan, data perangkat, keluhan, kelengkapan | Pelanggan |
| Nota Pembayaran | nomor service, rincian biaya jasa dan sparepart, total bayar, tanggal, masa garansi | Pelanggan |
| Laporan | laporan service, pendapatan, kinerja teknisi, penggunaan sparepart per periode | Pemilik |

## 13. Contoh Kasus

Contoh berikut menggambarkan satu service dari awal sampai akhir.

1. **16 Desember 2026** — Budi membawa laptop Asus yang tidak bisa menyala. Admin mencari nomor HP Budi dan ternyata belum terdaftar, jadi admin menambahkan data Budi. Admin mencatat laptopnya, keluhan "laptop mati total", dan kelengkapan "charger". Sistem membuat nomor service `SRV-261216-001` berstatus **Diterima**, lalu admin mencetak tanda terima untuk Budi.
2. Admin menugaskan service tersebut kepada teknisi Andi.
3. Andi membuka daftar tugasnya, mengubah status menjadi **Pengecekan**, dan menemukan bahwa baterai laptop rusak. Andi mencatat estimasi: jasa Rp100.000 + baterai Rp350.000 = **Rp450.000**. Status berubah menjadi **Menunggu Konfirmasi**.
4. Admin mengirim WhatsApp ke Budi. Budi membuka halaman cek status, memasukkan nomor service dan nomor HP-nya, lalu menekan **Setuju**. Status berubah menjadi **Dikerjakan**.
5. Andi mengganti baterai dan mencatat penggunaan 1 baterai. Stok baterai di sistem berkurang 1. Setelah laptop dites menyala normal, Andi mengubah status menjadi **Selesai**.
6. Admin memberi tahu Budi bahwa laptopnya sudah bisa diambil.
7. **18 Desember 2026** — Budi datang membawa tanda terima dan membayar Rp450.000. Admin mencetak nota dan menyerahkan laptop beserta charger. Status menjadi **Diambil** dan garansi berlaku sampai **17 Januari 2027**.
8. Jika pada 5 Januari 2027 laptop kembali mati karena baterai yang sama, Budi dapat mengajukan **klaim garansi**. Admin membuat service baru berjenis Klaim Garansi yang terhubung ke `SRV-261216-001`, dan perbaikannya tidak dikenakan biaya.

## 14. Kebutuhan Non-Fungsional

- **Keamanan:** admin, teknisi, dan pemilik harus login; password disimpan dalam bentuk terenkripsi; hak akses dibedakan berdasarkan role.
- **Kemudahan penggunaan:** tampilan sederhana dan mudah dipahami oleh pengguna awam.
- **Ketersediaan:** sistem dapat diakses melalui browser, baik di komputer maupun di HP.
- **Kinerja:** pencarian data service berdasarkan nomor service menampilkan hasil dengan cepat.
- **Integritas data:** stok sparepart tidak boleh bernilai minus dan setiap perubahan status tercatat.

## 15. Batasan Sistem

1. Sistem hanya menangani service komputer, laptop, dan perangkat pendukungnya.
2. Pembayaran dicatat oleh admin; sistem tidak terhubung dengan payment gateway.
3. Pemberitahuan ke pelanggan dilakukan oleh admin (telepon/WhatsApp), tidak dikirim otomatis oleh sistem.
4. Sistem tidak menangani penjualan barang di luar sparepart yang dipakai untuk service.
5. Pembelian sparepart ke supplier tidak dicatat di sistem; admin hanya menambah stok saat barang datang.
