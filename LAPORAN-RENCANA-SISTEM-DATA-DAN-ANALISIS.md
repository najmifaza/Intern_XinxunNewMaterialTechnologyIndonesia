# Laporan Rencana Sistem Data dan Analisis Karyawan
## PT Xinxun Teknologi Indonesia — Divisi HRGA & Finance

| | |
|---|---|
| Disusun oleh | Najmi Faza (Peserta Magang) |
| Tanggal | 31 Desember 2026 |
| Status | Usulan / rencana, menunggu persetujuan HR |

---

## 1. Masalah

1. **Rekap manual dan tidak bisa dicek ulang.** Headcount dihitung tangan di file
   `BRANCHMARK DATABASE PROJECT.xlsx` (sheet `HEADCOUNT ACTUAL`). Setiap ada karyawan masuk/keluar,
   tidak ada yang tahu sel mana yang harus diperbaiki. Angka di file rekap dan file karyawan
   sering tidak sama.
2. **Dua kamus istilah berbeda.** Nama departemen/divisi di file rekap beda dengan file karyawan
   (mis. `HR-GA FINANCE` vs `HRGA & FINANCE`, `QC AFTER BUFFING` vs `QC BUFFING`), sehingga
   pencocokan harus dilakukan manual dan rawan salah.
3. **Target 70% karyawan Kabupaten Batang tidak terpantau.** Menghitungnya berarti memfilter
   dan menghitung kolom HOMEBASE satu per satu tiap kali ditanya.
4. **Data mentah susah dibaca.** Satu file Excel berisi 38 kolom (20 kolom kosong), header kolom
   NAMA tidak ada, banyak sel kosong, dan nilai tidak konsisten (`Mts`/`MTS`, `Smp`/`SMP`,
   `SMA`/`SMK`).
5. **Tidak ada jejak audit.** Tidak tercatat siapa mengunggah versi data yang mana dan kapan.

---

## 2. Inovasi

Membuat **sistem web internal** yang menjadikan `DATABASE KARYAWAN.xlsx` sebagai satu-satunya
sumber data:

- **Cukup unggah file Excel yang sudah dipakai HR** — format kerja tidak berubah, tidak perlu
  input ulang data. Sistem yang menyesuaikan diri dengan struktur file (baca berdasarkan posisi
  kolom, normalisasi nilai, baris bermasalah dilaporkan per baris).
- **Rekap dihitung otomatis** oleh sistem — menggantikan sheet `HEADCOUNT ACTUAL` yang diisi
  manual. Satu angka resmi untuk HR, GA, dan Finance.
- **Dashboard statistik** dengan chart, termasuk pengukuran target 70% karyawan ber-HOMEBASE
  Batang secara otomatis setiap kali data diunggah.
- **Riwayat unggahan** tersimpan (file, waktu, jumlah baris) sebagai bukti audit.
- **Tanpa framework dan tanpa build step** (PHP native + MariaDB + ApexCharts) — cukup hosting
  PHP biasa, mudah diserahkan ke tim IT perusahaan.
- **Ekspor JPG per chart** untuk dilampirkan ke laporan rapat.

---

## 3. Tujuan dan Ruang Lingkup

### Tujuan

1. Menyediakan basis data tunggal karyawan yang diisi lewat unggahan Excel.
2. Menyajikan dashboard KPI dan chart yang dihitung langsung dari basis data tersebut.
3. Menyediakan daftar karyawan dengan filter dan pencarian.

### Ruang lingkup

**Termasuk**

1. Fitur unggah Excel format `DATABASE KARYAWAN.xlsx` sheet 1 → validasi → simpan.
2. Dashboard utama: KPI + chart.
3. Halaman daftar karyawan (filter dan pencarian).

**Tidak termasuk**

- Aplikasi absensi, cuti, lembur, dan payroll.
- Kolom yang memang sengaja dikosongkan di file Excel (posisi 18, 20–25, 27–38).
- Perhitungan pajak (PTKP hanya disimpan sebagai kode).
- Perubahan format kerja HR.

### Aturan dasar (keputusan HR)

| Topik | Keputusan |
|---|---|
| Basis hitungan | Karyawan AKTIF, WNI saja; NON-AKTIF dan TKA dikeluarkan dari chart |
| Target Batang 70% | Pembagi = karyawan aktif yang HOMEBASE-nya terisi |
| TKA | Ditampilkan terpisah, tidak masuk statistik |
| Unggah | Mengganti total data lama; file lama disimpan sebagai riwayat |
| Login | Satu akun bersama untuk HR |

---

## 4. Konsep Aplikasi dan Rancangan Sistem

### 4.1 Alur pemakaian

1. HR login.
2. HR mengunggah file Excel karyawan terbaru.
3. Sistem memvalidasi dan menormalisasi isi file, menampilkan laporan error per baris bila ada.
4. Data tersimpan; dashboard dan seluruh chart langsung memakai data baru.

### 4.2 Teknologi

| Bagian | Teknologi |
|---|---|
| Bahasa & server | PHP 8.3 native, nginx + php8.3-fpm |
| Database | MariaDB / MySQL |
| Login | Session PHP + CSRF token |
| Baca Excel | PhpSpreadsheet |
| Frontend | HTML + vanilla JS + ApexCharts (CDN) |

### 4.3 Halaman aplikasi

| Halaman | Isi |
|---|---|
| Login | username + password (satu akun HR) |
| Dashboard | KPI + semua chart, tombol ekspor JPG per chart |
| Unggah | pilih file, hasil validasi, laporan error per baris, riwayat unggahan |
| Karyawan | daftar karyawan, filter dept/divisi/status/homebase, pencarian nama |

### 4.4 Alur unggah dan validasi

1. HR memilih file `.xlsx`; file asli disimpan (tidak bisa diakses langsung).
2. Sistem membaca data **berdasarkan posisi kolom** (karena header kolom NAMA kosong).
3. Normalisasi: trim spasi, huruf besar, `MTS` → `SMP`, `SMA`/`SMK`/`MA` → `SMA/SMK`,
   divisi `QUALITY CONTROL` → `QC`.
4. Validasi per baris: STATUS harus AKTIF/NON-AKTIF, NAMA wajib, dept/divisi harus ada di daftar
   yang sah, tanggal harus tanggal valid. Baris gagal dilaporkan (nomor baris + alasan);
   baris lain tetap masuk.
5. Baris kosong di ekor file dilewati.
6. Hasil unggahan dicatat di riwayat (file, waktu, jumlah baris, jumlah gagal).

### 4.5 Keamanan

- Password disimpan dengan `password_hash()` (bcrypt).
- Semua halaman wajib login; belum login diarahkan ke halaman login.
- Token CSRF di semua form.
- Query memakai prepared statement; file unggahan disimpan di luar folder publik.
- Tidak ada halaman publik — data hanya bisa diakses HR yang login.

### 4.6 Struktur file

```
app/
  index.php        login
  dashboard.php    KPI + chart
  upload.php       unggah Excel + laporan error per baris
  karyawan.php     daftar / filter / detail karyawan
  logout.php
  auth.php         cek sesi + CSRF
  db.php           koneksi PDO
  inc/header.php   layout + ApexCharts
  uploads/         file asli (tidak bisa diakses langsung)
```

---

## 5. Daftar Chart

### Chart wajib

1. **Gauge target 70% Batang** — persentase karyawan aktif ber-HOMEBASE Batang terhadap target
   70% (196/273 = 71,8%, hijau bila tercapai, merah bila belum).

   ![Gauge target 70% Batang](dashboard/chart-01-gauge-target-70.png)

2. **Horizontal bar asal daerah** — 10 kabupaten teratas + "lainnya".

   ![Top asal daerah karyawan](dashboard/chart-04-bar-asal-daerah.png)

3. **Donut komposisi asal** — Batang vs luar Batang (196 / 77).

   ![Komposisi asal daerah](dashboard/chart-02-donut-komposisi-asal.png)

4. **Stacked bar departemen × jabatan** — jumlah karyawan per departemen, tumpukan per jabatan
   (OPERATOR, STAFF, LEADER, SPV, JR MANAGER, MANAGER).

   ![Karyawan per departemen dan jabatan](dashboard/chart-05-stacked-dept-jabatan.png)

5. **Bar per divisi** — jumlah karyawan per divisi, top 13 divisi + "lainnya".

   ![Jumlah karyawan per divisi](dashboard/chart-06-bar-divisi.png)

### Chart pelengkap

6. **Donut gender** — L 167 vs P 106.

   ![Gender](dashboard/chart-09-gender.png)

7. **Pyramid umur per bucket × gender** — bucket 18–25, 26–35, 36–45, 46+; usia dihitung dari
   DATE OF BORN per 1 Jan 2027 (rata-rata 24,0 tahun).

   ![Piramida umur per bucket dan gender](dashboard/chart-10-piramida-umur.png)

8. **Bar pendidikan** — SD, SMP, SMA/SMK, D3, S1, dan "tidak diisi".

   ![Pendidikan terakhir](dashboard/chart-07-pendidikan.png)

9. **Line tren bergabung per bulan** — jumlah karyawan yang bergabung tiap bulan (Jul–Des 2026).

   ![Tren join karyawan per bulan](dashboard/chart-08-tren-join.png)

10. **Donut status kepegawaian** — PERMANENT 218 vs PROBATION 55.

   ![Status kepegawaian](dashboard/chart-03-donut-status-kepegawaian.png)

---

## 6. Timeline

| Tahap | Tanggal | Output |
|---|---|---|
| Kerangka tertulis | 29/12/2026 – 08/01/2027 | Dokumen rencana ini + keputusan HR |
| Start project | 11/01/2027 – 22/01/2027 | Database + fitur unggah + dashboard chart wajib |
| Revision time | 25/01/2027 – 29/01/2027 | Perbaikan sesuai masukan HR |

---

## 7. Keputusan yang Belum Diambil

1. Nama aplikasi dan domain (usulan: XinData).
2. Username akun HR bersama dan siapa yang menyimpan password.
3. Spesifikasi ekspor JPG per chart (resolusi, apakah judul ikut tergambar).
4. File Excel terbaru untuk uji coba unggah.
5. Konfirmasi apakah halaman karyawan cukup read-only (usulan: ya).
