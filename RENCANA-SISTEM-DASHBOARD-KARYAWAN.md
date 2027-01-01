# Rencana Pembuatan Sistem Database & Dashboard Karyawan
**PT Xinxun Teknologi Indonesia** — divisi HRGA & Finance

| | |
|---|---|
| Disusun oleh | Najmi Faza (Magang) |
| Tanggal | 31 Desember 2026 |
| Status | Rencana / Kerangka Tertulis |

---

## 1. Latar Belakang

Data karyawan saat ini dikelola lewat file Excel (`DATABASE KARYAWAN.xlsx`) dan rekap
kepala divisi masih dihitung manual di `BRANCHMARK DATABASE PROJECT.xlsx`. Sistem yang
dibangun memakai **sumber data tunggal `DATABASE KARYAWAN.xlsx`** (sheet 1 + sheet
`Database TKA`); rekap `HEADCOUNT ACTUAL` tidak dipakai lagi karena angkanya dihitung
ulang dari data karyawan. Sistem akan:

1. **Upload data karyawan** dari file Excel berstruktur yang sudah ada (tanpa ubah format kerja HR).
2. **Dashboard statistik** dengan chart, termasuk pemenuhan target 70% karyawan berasal dari Kabupaten Batang.

---

## 2. Sumber Data & Struktur yang Sudah Dipelajari

### 2.1 `DATABASE KARYAWAN.xlsx` — sheet 1: `Database Karyawan Aktif Indones`

- 38 kolom, header di baris 1, **data 338 baris** (baris 2–339), sisanya baris kosong.
- Kolom terisi yang dipakai: `No`, `STATUS`, *(kolom C tanpa header = NAMA)*, `PLACEMENT`,
  `DEPARTEMENT`, `DIVISION`, `POSITION`, `JOIN DATE`, `EMPLOYEE TYPE`, `END OF PROB PERIOD`,
  `WORKING DURATION`, `EFFECTIVE DATE`, `PTKP`, `PLACE OF BORN`, `DATE OF BORN`, `AGE`,
  `GENDER`, `HOMEBASE`, `LAST EDUCATION`.
- Kolom kosong (18–24, 26–37) sengaja dikosongkan dan tidak akan diolah aplikasi.
- Sel kosong (nama di sebagian baris, HOMEBASE, pendidikan, dll.) adalah bagian data dummy yang dikirim — di file asli bisa saja kosong juga.
- Sheet 2 `Database TKA`: 7 kolom, 6 karyawan TKA (ID `XC2607xxx`), banyak sel kosong.

### 2.2 `BRANCHMARK DATABASE PROJECT.xlsx` — acuan

| Sheet | Isi |
|---|---|
| `TIMELINE` | Kerangka Tertulis 29/12/2026–08/01/2027 · Start Project 11–22/01/2027 · Revision Time 25–29/01/2027 |
| `COLOUMN` | 10 kolom target: EMPLOYEE STATUS, DEPARTEMENT, DIVISION, POSITION, EMPLOYEE TYPE, TAX STATUS, AGE, GENDER, HOMEBASE, LAST EDUCATION |
| `SAMPLE DATABASE` | 30 baris contoh dengan 10 kolom tersebut |
| `HEADCOUNT ACTUAL` | Matriks DEPT × DIVISI × jabatan — **tidak dipakai lagi** sebagai sumber data (penamaan dept/divisi beda dengan file karyawan, dan isinya bisa dihitung ulang dari data upload) |

### 2.3 Catatan struktur file

> **File Excel yang dipelajari adalah data palsu/dummy.** Nama dan sel yang kosong memang
> bagian dari struktur file, bukan masalah data HR. Angka di bagian ini hanya untuk uji coba.

Struktur yang wajib ditangani aplikasi (berlaku untuk file asli nanti):

- **Kolom NAMA tidak punya header** di baris 1 (posisi kolom C) → parser membaca berdasarkan posisi kolom.
- **Sel kosong banyak** (nama, HOMEBASE, PLACE OF BORN, LAST EDUCATION, dll.) → tidak boleh jadi error; kolom kosong yang sengaja dikosongkan diabaikan dan tidak divalidasi wajib.
- **Kolom kosong tetap ada** (18–24, 26–37) → tidak diolah aplikasi.
- **Nilai tidak konsisten**: `Mts`/`MTS`, `Smp`/`SMP`, `SMA` vs `SMK/SMA`, spasi liar di `PLACEMENT` → normalisasi saat upload.
- **Baris kosong di ekor file** (setelah baris data terakhir) → dilewati.
- `AGE` dan `WORKING DURATION` berupa teks `"X Tahun, Y Bulan, Z Hari"` → bisa dihitung ulang dari `DATE OF BORN` / `JOIN DATE`.
- `TKA`: diambil dari sheet `Database TKA` (6 baris) — satu-satunya sumber data TKA.

---

## 3. Ruang Lingkup

1. Fitur **upload Excel** (format `DATABASE KARYAWAN.xlsx` sheet 1) → validasi → simpan ke database.
2. **Dashboard utama** dengan KPI + chart.
3. **Matriks headcount per dept × divisi × jabatan** — dihitung dari data upload, bukan dari sheet HEADCOUNT ACTUAL.
4. Halaman detail / daftar karyawan (filter & pencarian).

Di luar lingkup: aplikasi absensi, payroll, dan kolom kosong yang sengaja tidak diolah.

---

## 4. Keputusan HR

| Topik | Keputusan |
|---|---|
| Basis perhitungan | **Karyawan AKTIF, WNI saja** — NON-AKTIF (65 baris) dan TKA dikeluarkan dari hitungan chart. Di data contoh: 273 aktif dari 338 baris. |
| Target Batang 70% | Dihitung dari karyawan aktif yang HOMEBASE-nya terisi (HOMEBASE kosong dikeluarkan dari pembagi — di data prod tidak akan kosong). **Hasil di data contoh: 196/273 = 71,8% → sudah tercapai, surplus 4 orang.** |
| TKA | Ditampilkan terpisah (sheet `Database TKA`), tidak masuk statistik karyawan. |
| Upload | **Mengganti total** data lama (replace), bukan append — HR upload file terbaru yang lengkap; file lama disimpan sebagai riwayat. |
| Validasi kolom | **Semua kolom wajib diisi** (kecuali kolom yang memang tidak diolah). |
| Header kolom nama | Kolom C diberi header **`NAMA`** di file upload. |
| Login | **Satu akun bersama** dulu untuk HR. |
| Export | **Export JPG per chart** (tombol di tiap chart; ApexCharts `dataURI` → PNG lalu konversi JPEG). |
| Nama aplikasi & domain | Menyusul. |

### 4.1 Nilai Baku

**PTKP / TAX STATUS** (12 kode, disimpan sebagai kode; keterangan & nominal ikut ditampilkan):

| Kode | Keterangan | PTKP / Tahun |
|---|---|---|
| TK/0 | Tidak kawin, tanpa tanggungan | Rp54.000.000 |
| TK/1 | Tidak kawin, 1 tanggungan | Rp58.500.000 |
| TK/2 | Tidak kawin, 2 tanggungan | Rp63.000.000 |
| TK/3 | Tidak kawin, 3 tanggungan | Rp67.500.000 |
| K/0 | Kawin, tanpa tanggungan | Rp58.500.000 |
| K/1 | Kawin, 1 tanggungan | Rp63.000.000 |
| K/2 | Kawin, 2 tanggungan | Rp67.500.000 |
| K/3 | Kawin, 3 tanggungan | Rp72.000.000 |
| K/I/0 | Kawin, penghasilan istri digabung, tanpa tanggungan | Rp112.500.000 |
| K/I/1 | Kawin, penghasilan istri digabung, 1 tanggungan | Rp117.000.000 |
| K/I/2 | Kawin, penghasilan istri digabung, 2 tanggungan | Rp121.500.000 |
| K/I/3 | Kawin, penghasilan istri digabung, 3 tanggungan | Rp126.000.000 |

**GENDER**: `L` (laki-laki) dan `P` (perempuan).

**LAST EDUCATION** — masih menunggu (lihat seksi 9).

### 4.2 Daftar Departemen & Divisi (acuan dari DATABASE KARYAWAN.xlsx)

Dipakai untuk validasi upload (semua kolom wajib) — nilai di luar daftar ditolak.

| Departemen | Divisi |
|---|---|
| CMD | BUFFING, PRESS PHYLON, TRIMMING |
| GA TEKNIK | MEKANIK, WAREHOUSE |
| HRGA & FINANCE | GA, HR, FINANCE, HSE |
| PPIC | PPIC |
| QUALITY CONTROL | QC, QC BUFFING, QC FINISHING, QC INCOMING, QC PRESS, QC LAB, QC PGA, QC PGS, QC TAEKWANG |
| SALES | BUSINESS UNIT |
| TEKNIK | REPAIR MOLD |

Normalisasi: `QUALITY CONTROL` di kolom DIVISION (dept QUALITY CONTROL) **adalah divisi `QC` yang sama** → saat upload digabung ke `QC`. Di data contoh: QC 13 + QUALITY CONTROL 2 = 15 karyawan aktif.

---

## 5. Tech Stack

Keputusan: **native PHP 8.3 + MariaDB + vanilla JS + ApexCharts**, tanpa framework dan tanpa build step.

| Bagian | Teknologi | Alasan |
|---|---|---|
| Bahasa & server | PHP 8.3 (native), nginx + php8.3-fpm | Sudah tersedia di VPS; bisa juga jalan di shared hosting / server IT perusahaan |
| Database | MariaDB / MySQL | Sudah terpasang, cukup satu DB untuk data karyawan, upload log, user |
| Login HR | Session PHP sendiri | Cukup untuk satu role; tidak perlu framework |
| Baca Excel | PhpSpreadsheet | Baca `.xlsx` berdasarkan posisi kolom (header kolom NAMA kosong) |
| Frontend | HTML + vanilla JS + ApexCharts (CDN) | Tanpa build step; PHP kirim data via `json_encode` |
| Chart | ApexCharts | Gauge 70% Batang, bar, donut, stacked bar, area — sudah dicoba di https://assets.najmifaza.my.id/xinxun/ |

### 5.1 Rencana Login HR

- Tabel `users`: `id`, `username`, `password_hash`, `nama`, `role`, `aktif`, `created_at`.
- Password disimpan dengan `password_hash()` (bcrypt); verifikasi `password_verify()`.
- Login → `session_regenerate_id()`, simpan `user_id` di `$_SESSION`; logout hapus session.
- Cookie session: `httponly`, `samesite=Lax`, `secure` (HTTPS).
- Satu file `auth.php` di-include di semua halaman terproteksi → belum login = redirect ke `index.php`.
- CSRF token di semua form (login, upload, tambah/edit/hapus karyawan).
- Tidak ada halaman publik; semua data hanya bisa diakses HR yang login.

### 5.2 Struktur File

```
app/
  index.php        login
  dashboard.php    KPI + chart
  upload.php       upload Excel + laporan error per baris
  karyawan.php     daftar / filter / detail karyawan
  logout.php
  auth.php         cek session + CSRF
  db.php           koneksi PDO
  inc/header.php   layout + ApexCharts
  uploads/         simpan file asli (tidak bisa diakses langsung)
```

### 5.3 Yang Ditolak & Kenapa

- **Node/Next.js + Prisma**: butuh Node runtime + build step, deploy lebih ribet, parsing xlsx kurang nyaman untuk data kotor.
- **Python FastAPI + pandas**: parsing paling enak, tapi hosting Python di lingkungan perusahaan biasanya tidak tersedia → sulit diserahkan.
- **Laravel**: bisa, tapi framework untuk CRUD + 1 parser + login 1 role di proyek 2 minggu = overhead tanpa manfaat.

---

## 6. Rencana Fitur Upload

Alur:

1. HR upload file `.xlsx` dengan struktur sama seperti `DATABASE KARYAWAN.xlsx` sheet 1.
2. Sistem membaca **berdasarkan posisi kolom** (karena ada header kosong), bukan hanya nama header.
3. Kolom kosong yang sengaja dikosongkan diabaikan; baris kosong di ekor file dilewati.
4. Normalisasi nilai: huruf besar, trim spasi, `Mts→MTS`, `Smp→SMP`, `SMA→SMK/SMA` (sesuai kesepakatan HR).
5. Validasi baris: STATUS harus AKTIF/NON-AKTIF, tanggal harus tanggal valid, dsb. Baris gagal → laporan error per baris, baris valid tetap masuk.
6. Simpan riwayat upload (file, waktu, jumlah baris, jumlah gagal) untuk audit.

---

## 7. Rencana Dashboard & Chart

### 7.1 KPI Cards (atas)

- Karyawan aktif (WNI) — basis semua chart: 273 (data contoh; total baris 338, NON-AKTIF 65 dikeluarkan)
- Karyawan Batang — 196/273 = 71,8% (target 70% tercapai, surplus 4)
- PERMANENT vs PROBATION — 218 / 55 (data aktif)
- Total TKA — 6 (sheet TKA, di luar statistik)

### 7.2 Chart wajib

| # | Chart | Sumber / alasan |
|---|---|---|
| 1 | **Gauge / progress bar target 70% Batang** | KPI utama permintaan HR. Angka besar `% HOMEBASE = BATANG` + garis target 70%, warna hijau/merah. Basis: karyawan aktif yang HOMEBASE-nya terisi. **Data contoh: 196/273 = 71,8% → tercapai, surplus 4 orang.** |
| 2 | **Horizontal bar Top asal daerah** | 10 kabupaten teratas + bar "lainnya". Batang dipisah warna. Data aktif: BATANG 196, BREBES 20, PEKALONGAN 9, KENDAL 8, TEGAL 8, TANGERANG 4, KUDUS/CILACAP 3, JAKARTA/KARAWANG 2, lainnya 18. |
| 3 | **Donut komposisi asal** | Batang 196 / Luar Batang 77 (data aktif). |
| 4 | **Stacked bar per DEPARTEMENT × POSITION** | Dihitung dari data upload (kolom DEPARTEMENT, DIVISION, POSITION): sumbu X dept, stack = OPERATOR/STAFF/LEADER/SPV/JR MANAGER/MANAGER. Data aktif: CMD 196, QUALITY CONTROL 46, HRGA & FINANCE 12, PPIC 9, GA TEKNIK 6, TEKNIK 2, SALES 1. TKA ditampilkan dari sheet `Database TKA`. |
| 5 | **Bar per divisi** | BUFFING 125, PRESS PHYLON 42, TRIMMING 30, QC 13, PPIC 9, QC BUFFING 9, … (horizontal, urut, Top 13 + lainnya). |

### 7.3 Chart pelengkap

| # | Chart | Catatan |
|---|---|---|
| 6 | Donut gender | L 167 / P 106 |
| 7 | Pyramid / bar umur per bucket + gender | Bucket 18–25, 26–35, 36–45, 46+ (dari `AGE` / `DATE OF BORN`) |
| 8 | Bar stacked pendidikan | SMK 74, SMA 25, S1 12, SMP 6, D3 3, …; 148 kosong ditampilkan |
| 9 | Line tren join per bulan | Jul 25, Agu 113, Sep 80, Okt 7, Nov 8, Des 40 (data aktif) |
| 10 | Tabel matrix dept × divisi × jabatan | Dihitung dari data upload + total per baris/kolom, bisa export Excel |

**Urutan prioritas**: 7.2 (wajib) dulu, lalu 7.3 sesuai waktu.

---

## 8. Timeline

| Tahap | Tanggal | Output |
|---|---|---|
| Kerangka Tertulis | 29/12/2026 – 08/01/2027 | Dokumen rencana ini + keputusan HR (sumber data tunggal, aturan HOMEBASE kosong, format file upload) |
| Start Project | 11/01/2027 – 22/01/2027 | Fitur upload + database + dashboard chart wajib |
| Revision Time | 25/01/2027 – 29/01/2027 | Perbaikan sesuai masukan HR |

---

## 9. Hal yang Belum Diputuskan

1. **Nama aplikasi + domain** — usul XinData, domain menyusul.
2. **Nilai standar LAST EDUCATION** — `SMK` dan `SMA` tetap terpisah atau digabung `SMK/SMA` (file contoh memakai SMK/SMA); `MTS`, `SMP`, `D3`, `S1`, `MA`, `SD`.
3. **Daftar resmi DEPARTEMENT dan DIVISION** untuk validasi upload (semua kolom wajib, jadi nilai di luar daftar harus ditolak atau dinormalisasi), termasuk divisi `QC` vs `QC BUFFING`/`QC INCOMING` dan divisi bernama sama dengan dept (`QUALITY CONTROL`).
4. **Username akun HR bersama** dan siapa yang menyimpan password.
5. **Export JPG per chart** — konfirmasi resolusi/ukuran (mis. 1200 px lebar) dan apakah perlu judul + filter ikut di gambar.
6. Contoh file Excel **terbaru** untuk uji coba upload, dan konfirmasi formatnya tetap sama dengan `DATABASE KARYAWAN.xlsx` sheet 1.
7. Apakah daftar karyawan cukup **read-only + filter/pencarian** (tanpa form tambah/edit manual) — usul: ya, data hanya dari upload.
