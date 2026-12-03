
# P12 - Penyelesaian atau Pengembalian Objek Transaksi dengan MVC

##  Struktur Aplikasi dan Basis Data
Struktur homemade MVC (`controllers`, `models`, `views`, `config`, `helpers`) dan konfigurasi basis data `db_dpwl_fadia123` diperiksa sebelum implementasi dimulai. Tabel yang dipakai dalam proses pengembalian adalah `t_sewa`, `t_pilih`, `t_mobil`, `t_bayar`, `t_penyewa`, dan `t_kembali`.

Kolom `stts_blk` pada `t_kembali` diubah agar bisa menyimpan tiga kondisi pengembalian:

```sql
ALTER TABLE t_kembali
MODIFY COLUMN stts_blk
ENUM('normal', 'terlambat', 'rusak')
COLLATE utf8mb4_unicode_520_ci
NOT NULL DEFAULT 'normal';
```

Perintah ini hanya mengubah definisi kolom, tidak menambah kolom baru dan tidak mengubah nama kolom. Hasilnya dicek lewat tab Structure di phpMyAdmin: tipe `enum('normal','terlambat','rusak')`, NOT NULL, default `normal`.

## Pemeriksaan Fitur Serah Terima P11
Fitur serah terima P11 dicek lewat aplikasi: daftar transaksi, detail transaksi, informasi penyewa dan kendaraan, konfirmasi serah terima, pencatatan `wkt_ambil`, perubahan status, serta pencegahan serah terima ulang.

## Pemeriksaan Fitur Pembayaran dan Pelunasan
Fitur pembayaran DP, verifikasi pembayaran, dan pelunasan dicek lewat aplikasi, mencakup nominal, jenis pembayaran, status verifikasi, keterkaitan pembayaran dengan transaksi, perubahan status transaksi, dan tampilan informasi pembayaran.

##  Analisis Persyaratan Pengembalian Kendaraan

P12 mengembangkan proses pengembalian kendaraan setelah transaksi memenuhi persyaratan pembayaran, yaitu pembayaran DP dan pelunasan sudah diverifikasi valid. Transaksi yang bisa diproses harus berstatus `lunas` dan belum pernah dicatat pada tahap pengembalian.
Proses pengembalian memakai tabel `t_sewa`, `t_bayar`, `t_penyewa`, `t_pilih`, `t_mobil`, dan `t_kembali`. Data pengembalian dicatat di tingkat transaksi lewat satu record pada `t_kembali`, berisi waktu aktual, kondisi pengembalian, keterangan, dan referensi pembayaran pelunasan.

Syarat transaksi yang dapat dikembalikan:
1. Status transaksi `lunas`.
2. Ada pembayaran DP berstatus valid.
3. Ada pembayaran pelunasan berstatus valid.
4. Data penyewa tersedia.
5. Ada minimal satu kendaraan pada transaksi.
6. Pembayaran pelunasan belum pernah tercatat di `t_kembali`.
7. Transaksi belum pernah diproses pada tahap pengembalian.

Kondisi pengembalian dan dampaknya:

| Kondisi | `t_kembali.stts_blk` | `t_sewa.status_sewa` | `t_mobil.status_unit` |
|---|---|---|---|
| Normal | `normal` | `lunas` menjadi `selesai` | `tersedia` |
| Terlambat | `terlambat` | tetap `lunas` (menunggu denda P13) | `tersedia` |
| Rusak | `rusak` | `lunas` menjadi `selesai` | `tidaktersedia` |

Waktu aktual pengembalian disimpan di `t_kembali.tgl_wkt_blk`, sehingga tidak ada kolom baru di `t_sewa`. Keterangan (`ket_blk`) wajib diisi, maksimal 255 karakter.

Rencana implementasi: Model mengelola pengambilan, validasi, dan penyimpanan data; Controller menangani permintaan, pengendalian akses, dan alur proses; View menyajikan informasi dan formulir. Pencatatan denda dan riwayat transaksi tidak termasuk ruang lingkup P12.

##  Implementasi Model Pengembalian

## File yang Diimplementasikan

`application/models/Pengembalian_model.php`

Model Pengembalian mengambil data transaksi yang memenuhi syarat pengembalian, mengambil detail transaksi, membuat kode pengembalian, memvalidasi persyaratan, menyimpan data pengembalian, dan memperbarui status transaksi serta kendaraan.

## Method Model

| Method | Tanggung Jawab |
|---|---|
| `__construct()` | Mengambil koneksi MySQLi dari variabel global `$db` dan memastikan objeknya valid. |
| `getDaftarPengembalian()` | Mengambil daftar transaksi lunas dengan DP dan pelunasan valid yang belum tercatat di `t_kembali`. |
| `getDetailPengembalian()` | Mengambil detail transaksi, penyewa, pembayaran pelunasan, dan kendaraan. |
| `getDaftarKendaraan()` | Method privat untuk mengambil kendaraan pada satu transaksi (`t_pilih` join `t_mobil`). |
| `buatKodePengembalian()` | Membuat kode berformat `RET/YYYYMMDD/NN`, nomor urut harian maksimal 99. |
| `prosesPengembalian()` | Memvalidasi, menyimpan pengembalian, dan memperbarui status transaksi serta kendaraan. |

## Implementasi Basis Data

- Semua kueri memakai prepared statement MySQLi (`bind_param`), jadi input tidak digabung langsung ke teks SQL.
- Data lintas tabel diambil dengan `INNER JOIN`, subkueri, `EXISTS`, dan `NOT EXISTS`.
- `prosesPengembalian()` memakai `FOR UPDATE` untuk mengunci baris transaksi, pembayaran, dan kendaraan selama proses.
- Waktu pengembalian diambil dari `NOW()` server basis data, bukan dari input pengguna.
- Named lock (`GET_LOCK` / `RELEASE_LOCK`) dipakai supaya dua proses tidak menghasilkan nomor urut kode harian yang sama.
- Penyimpanan memakai transaksi basis data (`begin_transaction()`, `commit()`, `rollback()`) supaya perubahan pada `t_kembali`, `t_sewa`, dan `t_mobil` tidak tersimpan sebagian.

### Status Implementasi dan Pemeriksaan

- [x] Model Pengembalian telah diimplementasikan.
- [x] Pemeriksaan sintaks PHP telah dilakukan.
- [ ] Pengujian fungsional seluruh skenario pengembalian.
- [ ] Pemeriksaan konsistensi data pada tabel `t_kembali`, `t_sewa`, dan `t_mobil`.

##  Implementasi Controller Pengembalian

## File yang Diimplementasikan
`application/controllers/Pengembalian_controller.php`

Controller menangani permintaan untuk menampilkan daftar transaksi, menampilkan detail transaksi, dan memproses pengembalian. Pengelolaan data dan aturan bisnis diserahkan ke `Pengembalian_model`.

## Method Controller
| Method | Tanggung Jawab |
|---|---|
| `__construct()` | Memuat helper autentikasi dan membuat objek `Pengembalian_model`. |
| `index()` | Menampilkan daftar transaksi yang memenuhi syarat pengembalian. |
| `detail()` | Menampilkan detail transaksi berdasarkan kode sewa (`~` dikembalikan menjadi `/`). |
| `proses()` | Menerima data formulir (`kode_bayar`, `stts_blk`, `ket_blk`) dan memanggil Model. |
| `wajibMetode()` | Membatasi metode HTTP, selain yang diizinkan dijawab 405. |
| `redirectDenganPesan()` | Menyimpan flash message di session `flash_pengembalian` dan melakukan redirect (PRG). |

## Pengendalian Akses dan Permintaan
- Akses dibatasi dengan `require_admin_login()`.
- Halaman daftar dan detail memakai GET, proses pengembalian memakai POST.
- Setelah POST, pengguna di-redirect (pola Post-Redirect-Get) sehingga refresh halaman tidak mengirim ulang form.
- Kesalahan dicatat ke error log. Pesan dari `DomainException` dan `InvalidArgumentException` ditampilkan apa adanya, kesalahan lain memakai pesan umum.
- Validasi bisnis dan pencegahan pengembalian ulang tetap di Model, tidak diduplikasi di Controller.

## Status Implementasi dan Pemeriksaan
- [x] Controller Pengembalian telah diimplementasikan.
- [x] Kesesuaian pemanggilan method Controller dan Model telah diperiksa.
- [x] Pemeriksaan sintaks PHP telah dilakukan.
- [ ] Pengujian fungsional melalui aplikasi setelah integrasi Route dan View.

##  Integrasi Route dan Menu Pengembalian Kendaraan

## File yang Diubah
1. `application/config/routes.php`
2. `application/views/templates/sidebar.php`

### Implementasi Route
| URL | Controller dan Method |
|---|---|
| `admin/pengembalian` | `Pengembalian_controller/index` |
| `admin/pengembalian/detail/(:any)` | `Pengembalian_controller/detail/$1` |
| `admin/pengembalian/proses/(:any)` | `Pengembalian_controller/proses/$1` |

Karakter `/` pada kode transaksi diganti `~` di URL agar bisa diteruskan sebagai satu parameter `(:any)`. Route tidak menggantikan pemeriksaan akses dan metode HTTP, karena itu tetap dilakukan di Controller.

## Implementasi Menu
Menu **Pengembalian Kendaraan** (ikon `fa fa-undo`) ditambahkan di sidebar admin setelah menu Pelunasan Transaksi, dengan tautan ke `admin/pengembalian`.

## Pemeriksaan
- [x] Pemetaan ketiga route telah diperiksa.
- [x] Kesesuaian nama Controller dan method telah diperiksa.
- [x] Tautan menu Pengembalian Kendaraan telah diperiksa.
- [x] Route dan menu dari pertemuan sebelumnya masih ada.
- [ ] Pengujian navigasi melalui browser setelah View selesai.


##  Implementasi View Pengembalian Kendaraan

## `application/views/admin/pengembalian.php`
Halaman daftar transaksi yang siap dikembalikan. Kolom yang ditampilkan: kode transaksi, nama penyewa, nomor HP, periode sewa, kode pelunasan, nominal pelunasan, dan jumlah kendaraan. Tiap baris punya tombol **Detail / Proses**. Jika daftar kosong, tampil pesan bahwa tidak ada transaksi yang siap diproses. Semua data dinamis diamankan dengan `htmlspecialchars()` lewat fungsi `$e`.

## `application/views/admin/pengembalian_detail.php`
Halaman detail berisi informasi transaksi dan penyewa, informasi pembayaran pelunasan, daftar seluruh kendaraan, serta formulir pencatatan pengembalian. Formulir hanya muncul jika status transaksi `lunas`, kode pembayaran ada, dan daftar kendaraan tidak kosong.


## Menampilkan Informasi Transaksi dan Seluruh Kendaraan
View detail menampilkan informasi transaksi, identitas penyewa, periode sewa, tanggal dan waktu pengambilan, serta status transaksi. Informasi ini diterima lewat variabel `$detail` dari Controller.
Seluruh kendaraan pada transaksi ditampilkan lewat `$daftarKendaraan` dengan `foreach`: nomor polisi, nama kendaraan, tarif snapshot per hari, lama sewa, dan status kendaraan.
Pengembalian dicatat untuk seluruh kendaraan dalam satu transaksi, jadi admin perlu memeriksa semua kendaraan sebelum menentukan kondisi pengembalian.

## Menampilkan Informasi Pembayaran Pelunasan
View detail menampilkan kode pembayaran, tanggal pembayaran, nominal pelunasan, metode pembayaran, dan status pembayaran. Kode pembayaran dikirim lewat input tersembunyi `kode_bayar` pada formulir. Model tetap memvalidasi bahwa pembayaran berstatus valid, milik transaksi yang diproses, dan belum pernah dipakai untuk pencatatan pengembalian.

## Menampilkan Formulir dan Persyaratan Pengembalian
Formulir menyediakan pilihan kondisi `normal`, `terlambat`, `rusak`, dan kolom keterangan yang wajib diisi dengan batas 255 karakter. Data dikirim dengan POST ke route proses pengembalian berdasarkan kode transaksi. Atribut `required` dan `maxlength` hanya membantu validasi di sisi browser, validasi akhir tetap di Model. Tombol **Proses Pengembalian** meminta konfirmasi sebelum form dikirim.

## Menampilkan Kondisi Kendaraan dan Keterangan Pengembalian
- Kondisi `normal`: status transaksi menjadi `selesai`, seluruh kendaraan menjadi `tersedia`.
- Kondisi `terlambat`: status transaksi tetap `lunas` sampai denda diterbitkan dan dibayar pada P13, seluruh kendaraan menjadi `tersedia`.
- Kondisi `rusak`: status transaksi menjadi `selesai`, seluruh kendaraan dalam transaksi menjadi `tidaktersedia`.
Jika salah satu kendaraan rusak, seluruh kendaraan pada transaksi sementara menjadi tidak tersedia. Admin bisa mengubah status kendaraan yang tidak bermasalah lewat Manajemen Kendaraan.

## Pengujian Integrasi View, Controller, dan Model
Pengujian dilakukan lewat aplikasi menggunakan akun admin. Pemeriksaan basis data dilakukan lewat phpMyAdmin dengan mencocokkan data pada tabel `t_kembali`, `t_sewa`, dan `t_mobil`.

