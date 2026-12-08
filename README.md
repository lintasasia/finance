# Lintas Asia — Sistem Informasi Keuangan & Operasional (ERP)

Dokumen ini menyajikan gambaran menyeluruh mengenai arsitektur, kapabilitas fungsional, tata kelola data, serta panduan teknis **Lintas Asia ERP**, sistem manajemen keuangan dan operasional bisnis berbasis web untuk ekosistem **Lintas Asia Group**.

---

## 1. Ringkasan Eksekutif (Pendekatan STAR)

| Komponen | Deskripsi |
| :--- | :--- |
| **Situation** | Operasional bisnis yang mencakup pencatatan kas, penjualan ritel (POS), penagihan, penggajian, inventaris, dan kepatuhan pajak memerlukan pencatatan akuntansi yang terintegrasi agar tidak terjadi selisih saldo, duplikasi input, maupun keterlambatan pelaporan. |
| **Task** | Membangun sistem informasi keuangan terpadu berbasis *double-entry bookkeeping* yang menjamin akurasi laporan finansial secara *real-time*, memperkuat kontrol internal melalui lampiran bukti transaksi, serta menyediakan integrasi data penggajian ke portal karyawan eksternal. |
| **Action** | Mengembangkan aplikasi web terpusat menggunakan Python (Flask) dan SQLite3 (WAL mode) yang mengintegrasikan modul Akuntansi, Penjualan/Pembelian, Piutang & Hutang, POS Kasir, Payroll, Inventaris & HPP, Perpajakan, serta REST API berstandar OpenAPI 3.0. |
| **Result** | Seluruh aktivitas operasional otomatis membentuk jurnal akuntansi yang seimbang (`TRX-YYYYMM-XXXX`), posisi kas dan rekening dapat dipantau secara langsung, dokumen pembayaran memiliki jejak bukti terverifikasi, dan laporan keuangan siap diaudit kapan saja. |

---

## 2. Kapabilitas Modul Utama (Kerangka STAR)

### 2.1 Akuntansi, Jurnal Umum & Pelaporan Keuangan
* **Situation:** Pencatatan transaksi manual yang terpisah dari buku besar menyulitkan penyusunan laporan keuangan berkala dan meningkatkan risiko ketidakseimbangan debit-kredit.
* **Task:** Menyediakan mesin pembukuan ganda (*double-entry*) otomatis dengan struktur Bagan Akun (*Chart of Accounts*) yang terstandarisasi.
* **Action:** Setiap transaksi operasional otomatis membukukan jurnal dengan penomoran berurut (`TRX-YYYYMM-XXXX`), dilengkapi fitur Jurnal Manual, Transfer Antar Rekening, Pendanaan, serta penyusunan laporan Neraca, Laba Rugi, Arus Kas, Perubahan Ekuitas, Buku Besar, dan Analisis Rasio Keuangan.
* **Result:** Laporan finansial tersaji secara *real-time* dan konsisten antar periode tanpa proses rekonsiliasi manual yang berulang.

### 2.2 Penjualan, Pembelian, Tagihan & Kontrol Bukti Transaksi
* **Situation:** Aktivitas pengeluaran dana, pembelian vendor, serta pelunasan tagihan membutuhkan kejelasan status pembayaran sekaligus dokumentasi pendukung untuk keperluan audit internal.
* **Task:** Mengelola siklus tagihan (*Invoicing*, *Purchase Order*, Piutang, dan Hutang) sekaligus memastikan setiap pergerakan dana yang relevan disertai bukti transaksi yang aman.
* **Action:**
  * Menyediakan manajemen Invoice dan PO lengkap dengan profil rekening bank, QR, dan stempel/tanda tangan digital.
  * Menyediakan pelacakan jatuh tempo dan pelunasan bertahap untuk Piutang (`/piutang`) maupun Hutang (`/hutang`).
  * Menerapkan fitur **Unggah & Preview Bukti Transaksi** (format JPG, PNG, WEBP, PDF; maksimal 5 MB) yang disimpan pada direktori terproteksi (`/bukti/<filename>`, wajib login): bersifat **wajib** pada modul Pengeluaran (`/pengeluaran`) dan **opsional** pada Pembelian, Pemasukan, Pelunasan, Pembayaran Piutang/Hutang, Pembayaran Invoice, Transfer Rekening, Pendanaan, Setor Pajak, serta Jurnal Manual.
* **Result:** Kepatuhan dokumentasi keuangan meningkat, meminimalisir transaksi tanpa dasar bukti, dan mempercepat proses verifikasi audit.

### 2.3 Manajemen Penggajian (Payroll) & Integrasi HRMS
* **Situation:** Proses perhitungan gaji, potongan BPJS, PPh 21, dan distribusi informasi slip gaji ke portal karyawan sering kali terpisah dari pencatatan arus kas perusahaan.
* **Task:** Mengotomatiskan kalkulasi komponen penggajian, mencatat akrual serta pelunasan *Take-Home Pay* (THP), dan menyinkronkan status pembayaran ke portal karyawan.
* **Action:**
  * Memisahkan tahap **Proses Gaji** (`/gaji/proses`) untuk perhitungan bruto, BPJS, PPh 21, dan akrual Hutang Gaji dari tahap **Bayar Gaji / THP** (`/gaji/<id>/bayar`) yang memotong saldo kas/bank serta mendukung unggah bukti transfer THP.
  * Menyediakan cetak slip gaji format A4 maupun thermal serta integrasi otomatis status `SUDAH_DIBAYAR` / `BELUM_DIBAYAR` ke portal **karir.faishalnafi.com** (siCare HRMS).
* **Result:** Pencatatan beban gaji dan realisasi keluar kas tercatat akurat sesuai periode akuntansi, sementara karyawan memperoleh transparansi slip gaji secara langsung.

### 2.4 Point of Sale (POS) Kasir
* **Situation:** Transaksi penjualan harian di kasir memerlukan antarmuka yang cepat dengan kontrol kas laci per shift.
* **Task:** Menyediakan sistem kasir yang responsif, terhubung langsung dengan stok dan jurnal penjualan, tanpa membebani alur transaksi cepat.
* **Action:** Mengimplementasikan layar kasir POS (`/pos/kasir`), manajemen buka/tutup shift kasir, pengelolaan diskon/voucher, serta cetak struk thermal ukuran 58mm dan 80mm.
* **Result:** Kecepatan layanan kasir terjaga dan seluruh omzet shift langsung terefleksi pada laporan penjualan dan kas.

### 2.5 Inventaris, Stok & Biaya Produksi (HPP)
* **Situation:** Perubahan harga beli bahan baku dan proses konversi bahan menjadi barang jadi memengaruhi nilai persediaan dan margin laba kotor.
* **Task:** Melacak mutasi persediaan dan menghitung Harga Pokok Penjualan (HPP) secara dinamis.
* **Action:** Menerapkan pencatatan stok masuk, keluar, dan *stock opname*, perhitungan HPP metode rata-rata bergerak (*moving average*), serta pengelolaan *Bill of Materials* (BOM) pada modul Produksi dan Master HPP.
* **Result:** Valuasi persediaan dan perhitungan margin keuntungan tersaji secara akurat pada Neraca dan Laba Rugi.

### 2.6 Kepatuhan Pajak (Tax Hub)
* **Situation:** Pemotongan, pemungutan, dan penyetoran berbagai jenis pajak (PPN, PPh 21, PPh 22, PPh 23, PPh Final UMKM) rentan terhadap kesalahan rekapitulasi.
* **Task:** Memusatkan pencatatan kewajiban pajak, bukti potong/pungut, serta realisasi penyetoran pajak.
* **Action:** Menyediakan modul Tax Hub (`/pajak`), pencatatan rincian bukti potong PPh, rekapitulasi SPT Masa, serta form Setor Pajak (`/pajak/setor`) dengan dukungan unggah Bukti Penerimaan Negara (BPN/NTPN).
* **Result:** Kesiapan data pelaporan pajak bulanan lebih terstruktur dan terdokumentasi dengan baik.

### 2.7 Keamanan, Tata Kelola Akses & Audit Trail
* **Situation:** Data keuangan perusahaan bersifat sensitif sehingga akses pengguna harus dibatasi sesuai peran dan seluruh perubahan data harus dapat ditelusuri.
* **Task:** Menerapkan kontrol akses berbasis peran, autentikasi terpercaya, serta pencatatan aktivitas sistem.
* **Action:** Mengintegrasikan Google OAuth 2.0, *Role-Based Access Control* (Admin, Finance, Manajer, Operator, Kasir, Investor) dengan izin granular per fitur, pencatatan log aktivitas (`log_aktivitas`), serta proteksi akses berkas bukti pembayaran.
* **Result:** Risiko penyalahgunaan wewenang dan kebocoran data keuangan dapat ditekan secara efektif.

---

## 3. Panduan Pemantauan Saldo & Rekonsiliasi Kas

Untuk menjaga akurasi dana riil, pemeriksaan saldo dilakukan melalui empat titik kontrol utama:

1. **Dashboard Utama (`/`) — Saldo Instan:** Menampilkan saldo kumulatif kas dan bank beserta rincian masing-masing rekening aktif (kas tunai, bank, dan *e-wallet*).
2. **Buku Besar (`/buku-besar`) — Mutasi Berjalan:** Menyajikan *running balance* serta rincian debit dan kredit per akun.
3. **Neraca (`/neraca`) — Posisi Likuiditas:** Menampilkan posisi akhir Kas & Setara Kas, Piutang Usaha, dan Persediaan pada tanggal *cut-off* tertentu.
4. **Laporan Arus Kas (`/arus-kas`) — Mutasi Periode:** Merangkum Saldo Awal, Arus Kas Masuk, Arus Kas Keluar, dan Saldo Akhir Kas & Bank.

---

## 4. Dokumentasi External REST API

Dokumentasi interaktif OpenAPI 3.0 (Swagger UI) tersedia pada `/api/docs` (produksi: `https://finance.lintas.asia/api/docs`). Autentikasi *server-to-server* menggunakan header `X-API-KEY` atau `Authorization: Bearer <token>` dengan validasi *constant-time* (`hmac.compare_digest`). Pengelolaan API Key dilakukan melalui menu **Pengaturan** (`/settings`).

### Daftar Endpoint
1. `GET /api/v1/auth/verify` — Verifikasi keabsahan API Key.
2. `GET /api/v1/payroll/{employee_id}` — Mengambil riwayat payroll dan status pembayaran gaji karyawan berdasarkan `no_karyawan` (contoh: `EMP-001`) atau ID internal. Parameter opsional: `bulan` (1–12), `tahun`, `status` (`SUDAH_DIBAYAR` / `BELUM_DIBAYAR`), `limit`.
3. `GET /api/v1/payroll/slip/{payroll_id}` — Mengambil rincian lengkap satu slip gaji spesifik.
4. `GET /api/v1/openapi.json` — Spesifikasi OpenAPI 3.0.3 dalam format JSON.

### Contoh Permintaan (cURL)
```bash
curl -X GET "https://finance.lintas.asia/api/v1/payroll/EMP-002" \
     -H "X-API-KEY: YOUR_PRIVATE_API_KEY" \
     -H "Accept: application/json"
```

---

## 5. Arsitektur Teknologi & Panduan Instalasi

### Spesifikasi Teknis
* **Backend:** Python 3.12, Flask, WSGI (Gunicorn / uWSGI)
* **Database:** SQLite3 (WAL mode & pemeriksaan integritas otomatis)
* **Frontend:** HTML5, Jinja2 Templates, Bootstrap 5, JavaScript (ES6+), FontAwesome
* **Deployment:** Nginx Reverse Proxy, AlmaLinux Enterprise Server, dukungan Progressive Web App (PWA)

### Instalasi Lokal
Prasyarat: Python 3.10+ dan `virtualenv`.

```bash
# 1. Clone repositori
git clone https://github.com/lintasasia/finance.git
cd finance

# 2. Siapkan virtual environment
python3 -m venv venv
source venv/bin/activate

# 3. Instal dependensi
pip install -r requirements.txt

# 4. Inisialisasi basis data
python3 -c "from app import db; db().close()"

# 5. Jalankan server pengembangan
flask run --host=0.0.0.0 --port=5000
```

---

## 6. Tata Kelola & Hak Cipta

Dikelola dan dikembangkan oleh Tim Pengembang **Lintas Asia Group**.  
Hak Cipta © 2026 **Lintas Asia Group**. Seluruh hak cipta dilindungi undang-undang.
