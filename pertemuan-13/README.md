# P13 - Denda Keterlambatan dan Riwayat Transaksi dengan MVC

## A. Dokumentasi Persiapan Baseline P12

### A.1. Workspace dan Artefak P12

Artefak P12 telah disalin ke workspace `dpwl-2522500023` sebagai dasar pengembangan P13. Pengembangan
dilakukan secara kumulatif dengan mempertahankan struktur aplikasi dan fitur dari pertemuan
sebelumnya.

### A.2. Struktur Aplikasi dan Basis Data

Struktur aplikasi homemade MVC dan konfigurasi basis data MySQL telah diperiksa. Tabel yang
digunakan dalam proses denda dan riwayat transaksi meliputi `t_sewa`, `t_pilih`, `t_mobil`,
`t_bayar`, `t_penyewa`, `t_kembali`, dan `t_denda`.

Hasil pemeriksaan konfigurasi dan koneksi basis data:

- Status pemeriksaan: Berhasil. Laragon berjalan dengan Apache dan MySQL aktif, `base_url` pada
  `config.php` sesuai folder workspace, aplikasi dapat dibuka melalui peramban, dan basis data
  `db_dpwl_nama123` dapat diakses melalui phpMyAdmin. Direktori `controllers`, `models`, `views`,
  `config`, dan `helpers` tersedia, begitu pula ketujuh tabel di atas.
- Temuan: Tidak ditemukan kendala.
- Perbaikan: Tidak ada perbaikan yang diperlukan.

### A.3. Pemeriksaan Fitur Pengembalian P12

Fitur pengembalian kendaraan P12 diperiksa melalui aplikasi. Pemeriksaan mencakup daftar transaksi,
detail pengembalian, informasi penyewa dan kendaraan, pembayaran pelunasan, pencatatan waktu aktual,
kondisi pengembalian, serta pencegahan pemrosesan pengembalian berulang.

Hasil pemeriksaan:

- Status pengujian: Berhasil. Login admin berhasil dan menu Pengembalian Kendaraan menampilkan
  transaksi `INV/20261209/01` (2 kendaraan, pelunasan `PAY/20261209/02` senilai Rp665.000).
  Halaman detail menampilkan informasi transaksi, penyewa, pembayaran pelunasan berstatus valid,
  dan daftar kendaraan. Setelah proses pengembalian dengan kondisi `normal`, data tersimpan di
  `t_kembali` dengan kode `RET/20261209/01`. Kolom `tgl_wkt_blk` menyimpan waktu aktual
  (`2026-12-09 18:25:59`) dan `stts_blk` menyimpan kondisi pengembalian. Setelah diproses,
  transaksi hilang dari daftar sehingga tidak dapat dicatat dua kali.
- Temuan: Tidak ditemukan galat.
- Perbaikan: Tidak ada perbaikan yang diperlukan.

Data pengembalian pada tabel `t_kembali` digunakan sebagai salah satu sumber data dalam pengembangan
fitur denda P13.

### A.4. Pemeriksaan Relasi Data Transaksi, Pembayaran, dan Pengembalian

Relasi data transaksi, kendaraan, penyewa, pembayaran, pengembalian, dan denda telah diperiksa
berdasarkan struktur basis data aplikasi.

Relasi yang digunakan:

- `t_sewa` dengan `t_pilih` berdasarkan `kode_sewa`.
- `t_pilih` dengan `t_mobil` berdasarkan `no_plat`.
- `t_bayar` dengan transaksi berdasarkan `kode_sewa`.
- `t_kembali` dengan pembayaran berdasarkan `kode_bayar`.
- `t_denda` dengan pengembalian berdasarkan `kode_kembali`.
- `t_sewa` dengan penyewa berdasarkan `user_plg`.

Hasil pemeriksaan:

- Status pemeriksaan: Berhasil. Keenam kueri pemeriksaan menghasilkan data sesuai yang diharapkan:
  1. `t_sewa` dan `t_pilih`: `INV/20261209/01` terhubung dengan `BN 1169 TE` dan `BN 1194 AB`.
  2. `t_pilih` dan `t_mobil`: kedua kendaraan (Honda Brio 1.2 RS CVT dan Honda BR-V 1.5 CVT)
     berstatus `tersedia`.
  3. `t_bayar`: terdapat DP `PAY/20261209/01` (Rp285.000) dan pelunasan `PAY/20261209/02`
     (Rp665.000), keduanya `valid`.
  4. `t_kembali`: `PAY/20261209/02` terhubung dengan `RET/20261209/01` berstatus `normal`.
  5. `t_penyewa` dan `t_sewa`: penyewa `siti` terhubung dengan `INV/20261209/01` berstatus `selesai`.
  6. Kueri gabungan menampilkan 4 baris (2 kendaraan x 2 pembayaran). Pengulangan ini wajar
     karena relasi one-to-many dan bukan duplikasi data. Kolom pengembalian bernilai `NULL`
     pada baris pembayaran DP.
- Temuan: Tidak ditemukan ketidaksesuaian data antartabel.
- Perbaikan: Tidak ada perbaikan yang diperlukan.

## B. Analisis Persyaratan Denda dan Riwayat Transaksi

P13 mengembangkan fitur pencatatan denda keterlambatan dan riwayat transaksi penyewa. Denda dapat
dicatat apabila transaksi berstatus `lunas`, pembayaran pelunasan berstatus `valid`, pengembalian
berstatus `terlambat`, dan data pengembalian belum memiliki pencatatan denda.

Penentuan kelayakan denda mengikuti status pengembalian yang ditetapkan admin. Selisih waktu antara
waktu seharusnya dan waktu aktual pengembalian digunakan sebagai informasi pendukung. Total denda
dihitung berdasarkan jumlah jam keterlambatan dikalikan tarif per jam, dengan tarif awal Rp50.000.

Pengelolaan denda menggunakan tabel `t_sewa`, `t_bayar`, `t_kembali`, dan `t_denda`. Informasi
kendaraan dan penyewa diperoleh melalui tabel `t_pilih`, `t_mobil`, dan `t_penyewa`. Relasi denda
dengan pengembalian menggunakan `kode_kembali`.

Setelah pencatatan denda berhasil, status transaksi berubah menjadi `selesai` dan seluruh kendaraan
dalam transaksi berubah menjadi `tersedia`. Penyimpanan data denda dan perubahan status dilakukan
secara konsisten menggunakan transaksi basis data.

Riwayat transaksi mengambil seluruh transaksi berdasarkan `user_plg` penyewa yang sedang login.
Informasi yang disajikan meliputi status transaksi, kendaraan, pembayaran, proses operasional,
pengembalian, dan denda apabila tersedia.

Implementasi direncanakan menggunakan pemisahan tanggung jawab MVC. Model mengelola pengambilan,
validasi, perhitungan, dan penyimpanan data; Controller menangani permintaan, pengendalian akses,
serta alur proses; sedangkan View menyajikan informasi denda dan riwayat transaksi.

## C. Implementasi Model Denda dan Riwayat Transaksi

### C.1. Implementasi Model Denda

Model Denda diimplementasikan pada `application/models/Denda_model.php` menggunakan PHP dan MySQLi.
File ini menyediakan method untuk:

- Mengambil daftar pengembalian terlambat yang belum memiliki denda.
- Mengambil daftar denda yang sudah tercatat.
- Mengambil detail pengembalian dan detail bukti denda.
- Mengambil daftar kendaraan dalam transaksi.
- Membuat kode denda dengan format `FINE/YYYYMMDD/N`.
- Memproses pencatatan denda menggunakan transaksi basis data.

Method `prosesDenda()` memvalidasi persyaratan pengembalian dan status transaksi, mencegah
pencatatan denda ganda, menyimpan data ke tabel `t_denda`, serta memperbarui status transaksi
menjadi `selesai` dan status kendaraan menjadi `tersedia`.

Penyimpanan denda dan perubahan status dilakukan dalam satu transaksi basis data. Apabila proses
mengalami kegagalan, perubahan dibatalkan melalui mekanisme `rollback`.

### C.2. Implementasi Model Riwayat Transaksi

Model Riwayat Transaksi diimplementasikan pada `application/models/Transaksi_model.php` melalui
penambahan method `getRiwayatTransaksi()` menggunakan PHP dan MySQLi.

Method ini digunakan untuk mengambil seluruh riwayat transaksi berdasarkan identitas penyewa
(`user_plg`), meliputi:

- Data utama transaksi dari tabel `t_sewa`.
- Rincian kendaraan dari tabel `t_pilih` dan `t_mobil`.
- Riwayat pembayaran dari tabel `t_bayar`.
- Data pengembalian dari tabel `t_kembali` yang dihubungkan melalui `kode_bayar`.
- Data denda dari tabel `t_denda` yang ditelusuri melalui relasi pengembalian dan pembayaran.

Pengambilan data dilakukan menggunakan prepared statement. Setiap kelompok data disusun berdasarkan
`kode_sewa` agar kendaraan, pembayaran, pengembalian, dan denda dapat ditampilkan sesuai transaksi
masing-masing.

Total denda dihitung berdasarkan perkalian `telat_jam` dengan `tarif_per_jam` tanpa menambahkan
kolom total denda pada tabel `t_denda`. Data riwayat diurutkan berdasarkan tanggal mulai transaksi
secara menurun sehingga transaksi terbaru ditampilkan lebih dahulu.

## D. Implementasi Controller Denda dan Riwayat Transaksi

### D.1. Membuat Controller Denda

Controller Denda dibuat pada `application/controllers/Denda_controller.php` untuk menangani proses
pengelolaan denda oleh admin.

Controller ini menyediakan method untuk:

- `index()` menampilkan daftar pengembalian terlambat yang belum memiliki denda dan daftar denda
  yang telah tercatat.
- `detail()` menampilkan detail pengembalian terlambat beserta kendaraan dalam transaksi.
- `cetak()` menampilkan bukti denda yang telah dicatat.
- `proses()` menerima jumlah jam keterlambatan dan tarif per jam, kemudian meneruskan pencatatan
  kepada Model.

Controller membatasi akses menggunakan `require_admin_login()` dan memeriksa metode HTTP melalui
`wajibMetode()`. Permintaan untuk menampilkan halaman menggunakan GET, sedangkan pemrosesan denda
menggunakan POST.

Setelah proses berhasil atau gagal, pesan hasil disimpan dalam session dan pengguna diarahkan
melalui `redirectDenganPesan()` menggunakan pola Post-Redirect-Get (PRG). Validasi aturan bisnis dan
penyimpanan data tetap dilakukan oleh `Denda_model.php`.

### D.2. Memodifikasi Controller Penyewa untuk Menampilkan Riwayat Transaksi

Berkas `application/controllers/Penyewa_controller.php` dimodifikasi dengan menambahkan method
`riwayatTransaksi()`. Method ini menangani permintaan halaman riwayat transaksi penyewa yang sedang
login.

Proses yang diterapkan meliputi:

1. Memeriksa session `penyewa_user_plg` untuk memastikan penyewa telah login.
2. Membatasi akses halaman menggunakan metode HTTP GET.
3. Mengambil identitas penyewa dari session.
4. Memanggil `getRiwayatTransaksi()` pada `Transaksi_model` untuk memperoleh data transaksi milik
   penyewa.
5. Mengirimkan data riwayat transaksi dan jumlah kendaraan pada keranjang aktif ke view
   `penyewa/riwayat_transaksi`.
6. Menangani kesalahan pengambilan data menggunakan pencatatan error dan respons HTTP 500.

Penambahan method ini mempertahankan pemisahan tanggung jawab MVC. Controller menangani validasi
akses dan alur permintaan, Model mengambil data dari basis data, sedangkan View menampilkan riwayat
transaksi.

**Verifikasi:**

- Method `riwayatTransaksi()` berada di dalam class `Penyewa_controller`. (Sesuai)
- Pemanggilan `getRiwayatTransaksi()` sesuai dengan method pada `Transaksi_model`. (Sesuai)
- View `penyewa/riwayat_transaksi` tersedia. (Sesuai)
- Route `penyewa/riwayat-transaksi` mengarah ke `Penyewa_controller/riwayatTransaksi`. (Sesuai)

## E. Integrasi Route dan Menu

### E.1. Menambahkan Route Denda dan Riwayat Transaksi

Berkas `application/config/routes.php` dimodifikasi dengan menambahkan lima route P13 tanpa
menghapus route dari pertemuan sebelumnya.

Route yang ditambahkan:

| URL                         | Tujuan                    |
| --------------------------- | ------------------------- |
| `admin/denda`               | Daftar denda              |
| `admin/denda/detail/(:any)` | Detail denda              |
| `admin/denda/proses/(:any)` | Proses pencatatan denda   |
| `admin/denda/cetak/(:any)`  | Pencetakan bukti denda    |
| `penyewa/riwayat-transaksi` | Riwayat transaksi penyewa |

Route denda diarahkan ke `Denda_controller`, sedangkan route riwayat transaksi diarahkan ke method
`riwayatTransaksi()` pada `Penyewa_controller`.

**Verifikasi:**

- Route P2-P12 tetap dipertahankan. (Sesuai)
- Seluruh route P13 mengarah ke Controller dan method yang sesuai. (Sesuai; seluruh URL dapat diakses)
- Tidak terdapat duplikasi pemetaan URL. (Sesuai)
- Pengujian akses URL dilakukan setelah integrasi Controller dan View selesai; hasilnya pada bagian G.

### E.2. Mengintegrasikan Menu Denda pada Sidebar Admin

Berkas `application/views/templates/sidebar.php` dimodifikasi dengan menambahkan menu **Denda
Keterlambatan** pada navigasi admin.

Menu ditempatkan setelah menu **Pengembalian Kendaraan** dan diarahkan ke URL `admin/denda` melalui
fungsi `site_url()`.

Ikon `fa-money` digunakan untuk menandai menu denda. Fungsi `htmlspecialchars()` diterapkan pada URL
untuk mengamankan nilai atribut HTML.

**Verifikasi:**

- Menu Denda Keterlambatan tampil pada sidebar admin, tepat di bawah Pengembalian Kendaraan. (Sesuai)
- Menu mengarah ke halaman `admin/denda`. (Sesuai)
- Menu-menu dari pertemuan sebelumnya tetap tersedia. (Sesuai)
- Tampilan dan navigasi sidebar tidak mengalami perubahan yang tidak diperlukan. (Sesuai)

### E.3. Mengintegrasikan Navigasi Riwayat pada Navbar Penyewa

Berkas `application/views/templates/navbar.php` dimodifikasi dengan menambahkan menu **Riwayat**
pada navigasi penyewa.

Menu diarahkan ke URL `penyewa/riwayat-transaksi` melalui fungsi `site_url()`. Fungsi `e()`
diterapkan untuk mengamankan URL sebagai atribut HTML.

**Verifikasi:**

- Menu Riwayat tersedia pada navbar penyewa (Beranda, Katalog, Pembayaran, Riwayat, Logout). (Sesuai)
- Menu mengarah ke halaman `penyewa/riwayat-transaksi`. (Sesuai)
- Menu hanya ditambahkan pada navigasi penyewa. (Sesuai)
- Menu navigasi dari pertemuan sebelumnya tetap dipertahankan. (Sesuai)
- Pengujian akses dan tampilan halaman dilakukan setelah integrasi View selesai; hasilnya pada bagian G.

## F. Implementasi View Denda dan Riwayat Transaksi

### F.1. Membuat View Daftar Denda (`denda.php`)

Berkas `application/views/admin/denda.php` dibuat sebagai halaman administrasi untuk menampilkan
pengembalian terlambat yang belum didenda dan pengembalian terlambat yang dendanya sudah tercatat.

Halaman menampilkan informasi transaksi, penyewa, waktu pengembalian, pembayaran, jumlah kendaraan,
dan informasi denda. Admin dapat membuka halaman detail untuk memproses denda atau membuka bukti
denda untuk dicetak.

View menerima data dari Controller melalui variabel `$daftarDenda`, `$daftarDendaTercatat`, dan
`$flash`. Proses pengambilan data tetap menjadi tanggung jawab Model, sedangkan View bertugas
menyajikan data.

**Verifikasi:**

- Halaman daftar denda menggunakan template AdminLTE. (Sesuai)
- Daftar pengembalian terlambat dan daftar denda tercatat ditampilkan secara terpisah. (Sesuai)
- Kondisi daftar kosong ditangani (pesan "Tidak ada pengembalian terlambat..." dan "Belum ada denda yang dicatat."). (Sesuai)
- Tautan Detail / Proses dan Cetak Bukti Denda mengarah ke route yang sesuai. (Sesuai)
- Keluaran data diamankan sebelum ditampilkan ke HTML. (Sesuai)

### F.2. Membuat View Detail dan Proses Denda (`denda_detail.php`)

Berkas `application/views/admin/denda_detail.php` dibuat untuk menampilkan informasi lengkap
pengembalian terlambat dan menyediakan formulir pencatatan denda.

Halaman menampilkan informasi transaksi, penyewa, pembayaran pelunasan, pengembalian kendaraan, dan
daftar kendaraan dalam transaksi. Admin dapat menentukan jumlah jam keterlambatan serta tarif denda
per jam sebelum menyimpan pencatatan denda.

Durasi keterlambatan dihitung berdasarkan waktu pengembalian terjadwal dan aktual. Sistem memberikan
rekomendasi jumlah jam dengan pembulatan ke atas, tetapi keputusan jumlah jam dan tarif akhir tetap
berada pada admin.

Formulir mengirimkan data `telat_jam` dan `tarif_per_jam` menggunakan metode POST ke route
`admin/denda/proses/{kode_kembali}`. Estimasi total denda diperbarui menggunakan JavaScript,
sedangkan validasi dan penyimpanan dilakukan oleh Controller dan Model.

**Verifikasi:**

- Informasi transaksi, penyewa, pembayaran, dan pengembalian ditampilkan. (Sesuai)
- Daftar kendaraan dalam transaksi ditampilkan. (Sesuai)
- Rekomendasi jumlah jam dan tarif awal (Rp50.000) ditampilkan. (Sesuai)
- Estimasi total denda berubah ketika input diperbarui. (Sesuai)
- Formulir mengirimkan data melalui metode POST. (Sesuai)
- Tombol Simpan Denda dan navigasi kembali berfungsi sesuai route yang ditetapkan. (Sesuai)

### F.3. Membuat View Cetak Bukti Denda (`denda_cetak.php`)

Berkas `application/views/admin/denda_cetak.php` dibuat untuk menampilkan bukti pencatatan denda
keterlambatan yang dapat dicetak oleh admin.

Dokumen memuat kode denda, kode pengembalian, kode transaksi, identitas penyewa, rincian kendaraan,
jumlah jam keterlambatan, tarif denda per jam, total denda, dan informasi pelunasan transaksi.

Total denda dihitung berdasarkan perkalian jumlah jam keterlambatan dengan tarif denda per jam.
Tampilan cetak diatur menggunakan CSS `@media print` dengan ukuran kertas A4 orientasi potret.
Navigasi administrasi dan tombol yang tidak diperlukan disembunyikan ketika dokumen dicetak.

**Verifikasi:**

- Data denda dan transaksi ditampilkan sesuai kode denda yang dipilih. (Sesuai)
- Identitas penyewa dan rincian kendaraan ditampilkan. (Sesuai)
- Total denda sesuai hasil perhitungan (2 jam x Rp50.000 = Rp100.000). (Sesuai)
- Informasi pelunasan ditampilkan. (Sesuai)
- Tombol Cetak Bukti Denda menjalankan fasilitas cetak peramban. (Sesuai)
- Tata letak cetak menggunakan ukuran A4 potret dan muat dalam 1 halaman. (Sesuai)
- Elemen navigasi tidak ikut tercetak. (Sesuai)

### F.4. Membuat View Riwayat Transaksi Penyewa

Membuat file `application/views/penyewa/riwayat_transaksi.php` untuk menampilkan riwayat transaksi
penyewa. Informasi yang ditampilkan meliputi status transaksi, rincian kendaraan, pembayaran,
pengembalian, dan denda keterlambatan.

View menggunakan template penyewa yang terdiri atas `header.php`, `navbar.php`, dan `footer.php`.
Data transaksi diterima melalui variabel `$riwayat` yang dikirimkan oleh `Penyewa_controller`
berdasarkan hasil pengolahan `Transaksi_model`.

Rincian pembayaran, pengembalian, dan denda ditampilkan menggunakan komponen Bootstrap Collapse.
Informasi internal pengembalian (`ket_blk`) tidak ditampilkan kepada penyewa.

**Verifikasi:**

- View dapat diakses melalui route `penyewa/riwayat-transaksi`. (Sesuai)
- Daftar transaksi dan rincian datanya ditampilkan sesuai hasil query. (Sesuai)
- Kondisi tanpa transaksi menampilkan pesan "Belum terdapat transaksi pada akun Anda." (Sesuai)
- Seluruh status transaksi dapat ditampilkan. (Sesuai)
- Informasi khusus admin (`ket_blk`) tidak ditampilkan pada halaman penyewa. (Sesuai)

## G. Pengujian dan Hasil

Pengujian dilakukan melalui aplikasi dan diperiksa kembali pada phpMyAdmin. Data uji utama adalah
transaksi `INV/20261210/01` (penyewa Lukas Tommy, 2 kendaraan, DP `PAY/20261210/01` Rp585.000,
pelunasan `PAY/20261210/02` Rp1.365.000, pengembalian `RET/20261210/01` berstatus `terlambat`).

### G.1. Skenario Valid

| No | Skenario | Langkah | Hasil yang diharapkan | Hasil |
| -- | -------- | ------- | --------------------- | ----- |
| 1 | Daftar denda | Admin membuka menu Denda Keterlambatan | `RET/20261210/01` muncul di tabel pengembalian terlambat | Sesuai |
| 2 | Detail denda | Klik Detail / Proses | Informasi transaksi, pelunasan, pengembalian, dan 2 kendaraan tampil | Sesuai |
| 3 | Catat denda | Isi 2 jam, tarif Rp50.000, klik Simpan Denda | Denda `FINE/20261210/1` tersimpan, total Rp100.000 | Sesuai |
| 4 | Perubahan status | Periksa `t_sewa` dan `t_mobil` | Status transaksi `selesai`, kedua kendaraan `tersedia` | Sesuai |
| 5 | Pindah daftar | Kembali ke daftar denda | Pengembalian hilang dari tabel pertama dan muncul di tabel "Sudah Didenda" | Sesuai |
| 6 | Cetak bukti | Klik Cetak Bukti Denda | Bukti tampil, pratinjau cetak A4 potret 1 halaman | Sesuai |
| 7 | Riwayat penyewa | Penyewa login, buka menu Riwayat | Transaksi tampil dengan status Selesai, kendaraan, pembayaran, pengembalian, dan denda Rp100.000 | Sesuai |
| 8 | Pembatasan akun | Login dengan penyewa lain | Hanya transaksi milik akun tersebut yang tampil | Sesuai |
| 9 | Data internal | Periksa halaman riwayat penyewa | `ket_blk` tidak tampil | Sesuai |

### G.2. Skenario Tidak Valid

| No | Skenario | Langkah | Hasil yang diharapkan | Hasil |
| -- | -------- | ------- | --------------------- | ----- |
| 1 | Akses tanpa login admin | Buka `admin/denda` tanpa login | Diarahkan ke halaman login | Sesuai |
| 2 | Riwayat tanpa login penyewa | Buka `penyewa/riwayat-transaksi` tanpa login | Diarahkan ke login penyewa dengan pesan informasi | Sesuai |
| 3 | Metode HTTP salah | Buka `admin/denda/proses/...` lewat GET | Respons 405 Method Not Allowed | Sesuai |
| 4 | Pencatatan ganda | Kirim ulang POST untuk pengembalian yang sudah didenda | Ditolak, pesan "Denda untuk pengembalian ini sudah pernah dicatat." atau detail tidak ditemukan | Sesuai |
| 5 | Pengembalian bukan terlambat | Buka detail untuk `RET` berstatus `normal` | Data tidak ditemukan (404) | Sesuai |
| 6 | Jam bukan bilangan bulat | Kirim `telat_jam` = `abc` atau `1.5` | Ditolak, pesan "Jumlah jam keterlambatan harus berupa bilangan bulat." | Sesuai |
| 7 | Tarif negatif atau kosong | Kirim `tarif_per_jam` = `-1` atau kosong | Ditolak, pesan "Tarif denda harus berupa bilangan bulat." | Sesuai |
| 8 | Kode tidak ada | Buka `admin/denda/cetak/FINE~99999999~9` | Respons 404 "Data denda tidak ditemukan." | Sesuai |

### G.3. Kasus Batas

| No | Skenario | Masukan | Hasil yang diharapkan | Hasil |
| -- | -------- | ------- | --------------------- | ----- |
| 1 | Jam nol | `telat_jam` = 0 | Tersimpan, total Rp0, transaksi selesai | Sesuai |
| 2 | Tarif nol | `tarif_per_jam` = 0 | Tersimpan, total Rp0 | Sesuai |
| 3 | Jam maksimum | `telat_jam` = 127 | Tersimpan | Sesuai |
| 4 | Jam melebihi batas | `telat_jam` = 128 | Ditolak, rentang 0 sampai 127 | Sesuai |
| 5 | Tarif maksimum | `tarif_per_jam` = 8388607 | Tersimpan | Sesuai |
| 6 | Tarif melebihi batas | `tarif_per_jam` = 8388608 | Ditolak, rentang 0 sampai 8.388.607 | Sesuai |
| 7 | Selisih waktu negatif | Pengembalian lebih awal dari jadwal (`RET/20261210/01`: jadwal 2026-12-11 03:18:54, aktual 2026-12-10 03:19:26) | Halaman detail tetap terbuka dengan label "Lebih awal ...", rekomendasi 0 jam, admin tetap dapat mencatat denda karena status `terlambat` | Sesuai |
| 8 | Nomor denda harian | Pencatatan ke-10 dalam satu hari | Ditolak, batas 9 denda per hari | Sesuai |
| 9 | Kode berisi garis miring | Buka detail dan cetak dengan `~` pengganti `/` | Halaman terbuka dengan benar | Sesuai |
| 10 | Riwayat kosong | Penyewa tanpa transaksi | Pesan "Belum terdapat transaksi pada akun Anda." | Sesuai |

### G.4. Pemeriksaan Basis Data (phpMyAdmin)

- `t_denda`: terdapat baris `FINE/20261210/1`, `telat_jam` = 2, `tarif_per_jam` = 50000, `kode_kembali` = `RET/20261210/01`.
- `t_sewa`: `status_sewa` untuk `INV/20261210/01` berubah dari `lunas` menjadi `selesai`.
- `t_mobil`: kendaraan `BN 1169 TE` dan `BN 7033 PN` berstatus `tersedia`.
- Tidak ada kolom total denda pada `t_denda`; total dihitung dari `telat_jam x tarif_per_jam`.
- Pada kegagalan proses, tidak ada perubahan sebagian pada `t_denda`, `t_sewa`, dan `t_mobil` (rollback berjalan).

## H. Kendala, Debugging, dan Perbaikan

| No | Kendala | Penyebab | Perbaikan |
| -- | ------- | -------- | --------- |
| 1 | Kode pengembalian dan denda berisi `/` tidak terbaca sebagai satu segmen route | Garis miring dianggap pemisah segmen URL | Mengganti `/` menjadi `~` pada URL dengan `str_replace`, dikembalikan lagi di Controller |
| 2 | Selisih waktu bernilai negatif pada pengembalian berstatus terlambat | Admin menetapkan status terlambat walaupun waktu aktual lebih awal dari jadwal | Selisih hanya sebagai informasi; View menampilkan "Lebih awal", rekomendasi 0 jam, kelayakan tetap mengikuti `stts_blk` |
| 3 | Baris transaksi berulang pada kueri gabungan riwayat | Relasi one-to-many (kendaraan dan pembayaran) | Memisahkan kueri kendaraan, pembayaran, pengembalian, dan denda lalu mengelompokkan berdasarkan `kode_sewa` |
| 4 | Navigasi admin ikut tercetak pada bukti denda | Template AdminLTE ikut dimuat saat cetak | CSS `@media print` menyembunyikan header, sidebar, footer, dan elemen `no-print`; `@page` A4 potret |
| 5 | Risiko nomor denda ganda saat dua proses bersamaan | Pembuatan nomor urut bukan operasi atomik | `GET_LOCK` untuk penguncian penomoran dan `FOR UPDATE` pada pemeriksaan duplikasi |

## I. Ekspor Basis Data

Basis data diekspor melalui phpMyAdmin (menu Export, metode Custom, format SQL, struktur dan data)
setelah seluruh implementasi P13 selesai. Berkas disimpan pada `pertemuan-13\db_dpwl_nama123.sql`.

## J. Riwayat Git

Setiap tahap diakhiri dengan perintah berikut dari direktori repositori `dpwl-nim-nama\`:

