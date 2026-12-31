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
dibangun akan menggantikan dua hal itu:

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
| `HEADCOUNT ACTUAL` | Matriks DEPT × DIVISI × jabatan (OPERATOR, STAFF, LEADER, SPV, JR MANAGER, MANAGER, TKA); TOTAL baris 18, TOTAL ALL = 284 |

### 2.3 Catatan struktur file

> **File Excel yang dipelajari adalah data palsu/dummy.** Nama dan sel yang kosong memang
> bagian dari struktur file, bukan masalah data HR. Angka di bagian ini hanya untuk uji coba.

Struktur yang wajib ditangani aplikasi (berlaku untuk file asli nanti):

- **Kolom NAMA tidak punya header** di baris 1 (posisi kolom C) → parser membaca berdasarkan posisi kolom.
- **Sel kosong banyak** (nama, HOMEBASE, PLACE OF BORN, LAST EDUCATION, dll.) → tidak boleh jadi error; kolom kosong yang sengaja dikosongkan diabaikan dan tidak divalidasi wajib.
- **Kolom kosong tetap ada** (18–24, 26–37) → tidak diolah aplikasi.
- **Nama dept/divisi beda antar dua file**, perlu tabel mapping sebelum upload:
  - HEADCOUNT: `HR-GA FINANCE`, `GA FINANCE`, `HSE EXIM`, `BUSSINES UNIT`, `PRESS`, `QC NON SITE`, `QC AFTER BUFFING`, `QC TRIMMING AND PACKING`, `REPAIR MOLD`
  - DATABASE: `HRGA & FINANCE`, `GA TEKNIK`, `CMD`, `PRESS PHYLON`, `TRIMMING`, `QC`, `SALES`, `TEKNIK`
- **Nilai tidak konsisten**: `Mts`/`MTS`, `Smp`/`SMP`, `SMA` vs `SMK/SMA`, spasi liar di `PLACEMENT` → normalisasi saat upload.
- **Baris kosong di ekor file** (setelah baris data terakhir) → dilewati.
- **Merged cell** di sheet HEADCOUNT ACTUAL → ditangani saat baca.
- `AGE` dan `WORKING DURATION` berupa teks `"X Tahun, Y Bulan, Z Hari"` → bisa dihitung ulang dari `DATE OF BORN` / `JOIN DATE`.
- `TKA`: sheet Database TKA (6 baris) dan kolom TKA di HEADCOUNT ACTUAL (5) belum tentu sama → ditampilkan terpisah apa adanya.

---

## 3. Ruang Lingkup

1. Fitur **upload Excel** (format `DATABASE KARYAWAN.xlsx` sheet 1) → validasi → simpan ke database.
2. **Dashboard utama** dengan KPI + chart.
3. **Digitalisasi HEADCOUNT ACTUAL** (matriks dept × divisi × jabatan).
4. Halaman detail / daftar karyawan (filter & pencarian).

Di luar lingkup: aplikasi absensi, payroll, dan kolom kosong yang sengaja tidak diolah.

---

## 4. Tech Stack

Keputusan: **native PHP 8.3 + MariaDB + vanilla JS + ApexCharts**, tanpa framework dan tanpa build step.

| Bagian | Teknologi | Alasan |
|---|---|---|
| Bahasa & server | PHP 8.3 (native), nginx + php8.3-fpm | Sudah tersedia di VPS; bisa juga jalan di shared hosting / server IT perusahaan |
| Database | MariaDB / MySQL | Sudah terpasang, cukup satu DB untuk data karyawan, upload log, user |
| Login HR | Session PHP sendiri | Cukup untuk satu role; tidak perlu framework |
| Baca Excel | PhpSpreadsheet | Baca `.xlsx` berdasarkan posisi kolom (header kolom NAMA kosong) |
| Frontend | HTML + vanilla JS + ApexCharts (CDN) | Tanpa build step; PHP kirim data via `json_encode` |
| Chart | ApexCharts | Gauge 70% Batang, bar, donut, stacked bar, area — sudah dicoba di https://assets.najmifaza.my.id/xinxun/ |

### 4.1 Rencana Login HR

- Tabel `users`: `id`, `username`, `password_hash`, `nama`, `role`, `aktif`, `created_at`.
- Password disimpan dengan `password_hash()` (bcrypt); verifikasi `password_verify()`.
- Login → `session_regenerate_id()`, simpan `user_id` di `$_SESSION`; logout hapus session.
- Cookie session: `httponly`, `samesite=Lax`, `secure` (HTTPS).
- Satu file `auth.php` di-include di semua halaman terproteksi → belum login = redirect ke `index.php`.
- CSRF token di semua form (login, upload, tambah/edit/hapus karyawan).
- Tidak ada halaman publik; semua data hanya bisa diakses HR yang login.

### 4.2 Struktur File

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

### 4.3 Yang Ditolak & Kenapa

- **Node/Next.js + Prisma**: butuh Node runtime + build step, deploy lebih ribet, parsing xlsx kurang nyaman untuk data kotor.
- **Python FastAPI + pandas**: parsing paling enak, tapi hosting Python di lingkungan perusahaan biasanya tidak tersedia → sulit diserahkan.
- **Laravel**: bisa, tapi framework untuk CRUD + 1 parser + login 1 role di proyek 2 minggu = overhead tanpa manfaat.

---

## 5. Rencana Fitur Upload

Alur:

1. HR upload file `.xlsx` dengan struktur sama seperti `DATABASE KARYAWAN.xlsx` sheet 1.
2. Sistem membaca **berdasarkan posisi kolom** (karena ada header kosong), bukan hanya nama header.
3. Kolom kosong yang sengaja dikosongkan diabaikan; baris kosong di ekor file dilewati.
4. Normalisasi nilai: huruf besar, trim spasi, `Mts→MTS`, `Smp→SMP`, `SMA→SMK/SMA` (sesuai kesepakatan HR).
5. Validasi baris: STATUS harus AKTIF/NON-AKTIF, tanggal harus tanggal valid, dsb. Baris gagal → laporan error per baris, baris valid tetap masuk.
6. Simpan riwayat upload (file, waktu, jumlah baris, jumlah gagal) untuk audit.

---

## 6. Rencana Dashboard & Chart

### 5.1 KPI Cards (atas)

- Total karyawan (basis resmi yang disepakati)
- AKTIF vs NON-AKTIF — data saat ini 273 / 65
- PERMANENT vs PROBATION vs GMP — 222 / 110 / 6
- Total TKA — 6 (sheet TKA)

### 5.2 Chart wajib

| # | Chart | Sumber / alasan |
|---|---|---|
| 1 | **Gauge / progress bar target 70% Batang** | KPI utama permintaan HR. Angka besar `% HOMEBASE = BATANG` + garis target 70%, warna hijau/merah. Saat ini **222/338 = 65,7%** (basis 284 nama: 193/284 = 68,0%) → masih kurang **15 orang** (basis 338) atau **6 orang** (basis 284). HOMEBASE kosong dihitung "bukan Batang". |
| 2 | **Horizontal bar Top asal daerah** | 10 kabupaten teratas + bar "lainnya". Batang dipisah warna. Saat ini: BATANG 222, BREBES 22, KENDAL 11, TEGAL 9, PEKALONGAN 9, TANGERANG 4, KUDUS/CILACAP 3, dst. |
| 3 | **Donut komposisi asal** | Batang / Luar Batang / Kosong (31 baris) — pelengkap gauge, memperlihatkan data bolong. |
| 4 | **Stacked bar HEADCOUNT ACTUAL per DEPT × POSITION** | Digitalisasi matriks: sumbu X divisi/dept, stack = OPERATOR/STAFF/LEADER/SPV/JR MANAGER/MANAGER; TKA baris terpisah. Pengganti rekap manual. |
| 5 | **Bar per divisi** | BUFFING 149, PRESS PHYLON 54, TRIMMING 34, QC 23, PPIC 12, … (horizontal, urut, Top 10 + lainnya). |

### 5.3 Chart pelengkap

| # | Chart | Catatan |
|---|---|---|
| 6 | Donut gender | L 199 / P 134 / kosong 5 |
| 7 | Pyramid / bar umur per bucket + gender | Bucket 18–25, 26–35, 36–45, 46+ (dari `AGE` / `DATE OF BORN`) |
| 8 | Bar stacked pendidikan | SMK 86, SMA 35, S1 17, D3 3, …; 186 kosong ditampilkan |
| 9 | Line tren join per bulan | Semua `JOIN DATE` tahun 2026, 34 tanggal unik |
| 10 | Tabel matrix HEADCOUNT ACTUAL | Persis Excel + TOTAL & TOTAL ALL 284, bisa export |

**Urutan prioritas**: 5.2 (wajib) dulu, lalu 5.3 sesuai waktu.

---

## 7. Timeline

| Tahap | Tanggal | Output |
|---|---|---|
| Kerangka Tertulis | 29/12/2026 – 08/01/2027 | Dokumen rencana ini + keputusan HR (basis angka, mapping dept/divisi, aturan HOMEBASE kosong) |
| Start Project | 11/01/2027 – 22/01/2027 | Fitur upload + database + dashboard chart wajib |
| Revision Time | 25/01/2027 – 29/01/2027 | Perbaikan sesuai masukan HR |

---

## 8. Yang Diminta dari HR

1. Contoh file Excel **terbaru** untuk uji coba upload, dan konfirmasi formatnya tetap sama dengan `DATABASE KARYAWAN.xlsx` sheet 1.
2. Tabel **mapping nama dept/divisi** kalau HEADCOUNT ACTUAL dan file karyawan memang memakai penamaan berbeda.
3. Aturan untuk **HOMEBASE kosong** pada target 70% (usul: dihitung "bukan Batang").
4. Konfirmasi nilai standar **LAST EDUCATION** (SMK/SMA, MTS, SMP, D3, S1, …).
5. Konfirmasi kolom **NAMA** boleh diberi header resmi `NAMA` di file upload.
