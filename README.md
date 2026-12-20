# Lintas Asia — Sistem Informasi Keuangan & Operasional (ERP)

Dokumen ini menyajikan gambaran menyeluruh mengenai arsitektur, kapabilitas fungsional, tata kelola data, serta panduan teknis **Lintas Asia ERP**, sistem manajemen keuangan dan operasional bisnis berbasis web untuk ekosistem **Lintas Asia Group**.

---

## 1. Ringkasan Eksekutif (Pendekatan STAR)

| Komponen | Deskripsi |
| :--- | :--- |
| **Situation** | Operasional bisnis yang mencakup pencatatan kas, penjualan ritel (POS), penagihan, penggajian, inventaris, aset tetap, proyek, dan kepatuhan pajak memerlukan pencatatan akuntansi yang terintegrasi agar tidak terjadi selisih saldo, duplikasi input, maupun keterlambatan pelaporan. |
| **Task** | Membangun sistem informasi keuangan terpadu berbasis *double-entry bookkeeping* yang menjamin akurasi laporan finansial secara *real-time*, memperkuat kontrol internal melalui lampiran bukti transaksi terproteksi, serta menyediakan integrasi data penggajian ke portal karyawan eksternal. |
| **Action** | Mengembangkan aplikasi web terpusat menggunakan Python (Flask) dan SQLite3 (WAL mode) yang mengintegrasikan modul Akuntansi, Penjualan/Pembelian, Retur & Import Marketplace, Piutang & Hutang, POS Kasir, Payroll, Inventaris & HPP, Aset Tetap, Proyek & Anggaran, Perpajakan, serta REST API berstandar OpenAPI 3.0. |
| **Result** | Seluruh aktivitas operasional otomatis membentuk jurnal akuntansi yang seimbang (`TRX-YYYYMM-XXXX`), posisi kas dan rekening dapat dipantau secara langsung, dokumen pembayaran memiliki jejak multi-bukti terverifikasi, dan laporan keuangan siap diaudit kapan saja. |

---

## 2. Kapabilitas Modul Utama (Kerangka STAR)

### 2.1 Akuntansi, Jurnal Umum & Pelaporan Keuangan
* **Situation:** Pencatatan transaksi manual yang terpisah dari buku besar menyulitkan penyusunan laporan keuangan berkala dan meningkatkan risiko ketidakseimbangan debit-kredit.
* **Task:** Menyediakan mesin pembukuan ganda (*double-entry*) otomatis dengan struktur Bagan Akun (*Chart of Accounts*) yang terstandarisasi dan fleksibel.
* **Action:** Setiap transaksi operasional otomatis membukukan jurnal dengan penomoran berurut (`TRX-YYYYMM-XXXX`), dilengkapi fitur Jurnal Manual (`/transaksi/baru`), Transfer Antar Rekening (`/transfer-rekening`), Pendanaan (`/pendanaan`), Setup Saldo Awal (`/setup/saldo-awal`), Pengelolaan COA (`/akun`), Arsip & Pemulihan Transaksi (`/transaksi/arsip`), serta penyusunan laporan Neraca, Laba Rugi, Arus Kas, Perubahan Ekuitas, Buku Besar, Performa Penjualan, Grafik Interaktif, dan Analisis Rasio Keuangan (termasuk export Excel).
* **Result:** Laporan finansial tersaji secara *real-time* dan konsisten antar periode tanpa proses rekonsiliasi manual yang berulang.

### 2.2 Penjualan, Pembelian, Tagihan & Kontrol Multi-Bukti Transaksi
* **Situation:** Aktivitas pengeluaran dana, pembelian vendor, retur, serta pelunasan tagihan membutuhkan kejelasan status pembayaran sekaligus dokumentasi pendukung berlapis untuk keperluan audit internal.
* **Task:** Mengelola siklus tagihan (*Invoicing*, *Purchase Order*, Piutang, Hutang, Retur, serta database Customer & Vendor) sekaligus memastikan setiap pergerakan dana disertai bukti transaksi yang aman dan tervalidasi.
* **Action:**
  * Menyediakan manajemen Invoice (`/invoice`) dan Purchase Order (`/po`) lengkap dengan profil rekening bank, tanda tangan & stempel digital (`/pengaturan/ttd-stempel`), serta manajemen Database Customer (`/database/customer`) dan Vendor (`/database/vendor`).
  * Menyediakan pelacakan jatuh tempo, penghapusan/write-off, dan pelunasan bertahap untuk Piutang (`/piutang`) maupun Hutang (`/hutang`), termasuk modul Retur Penjualan (`/retur-penjualan`), Retur Pembelian (`/retur-pembelian`), dan Import Marketplace (`/import-marketplace`).
  * Menerapkan fitur **Unggah Multi-File & Preview Bukti Transaksi** (format `JPG`, `PNG`, `WEBP`, `PDF` dengan validasi *magic bytes*; maksimal **5 MB/file** dan hingga **10 file** per transaksi) melalui antarmuka *drag-and-drop* serta **modal preview multi-tab** yang disimpan pada rute terproteksi (`/bukti/<filename>`, wajib login): bersifat **wajib** pada modul Pengeluaran (`/pengeluaran`) dan **opsional** pada Pembelian, Pemasukan, Pelunasan, Pembayaran Piutang/Hutang, Pembayaran Invoice, Transfer Rekening, Pendanaan, Setor Pajak, Pembayaran Gaji/THP, serta Jurnal Manual.
* **Result:** Kepatuhan dokumentasi keuangan meningkat, meminimalisir transaksi tanpa dasar bukti, dan mempercepat proses verifikasi audit.

### 2.3 Manajemen Penggajian (Payroll) & Integrasi siCare HRMS
* **Situation:** Proses perhitungan gaji, potongan BPJS, PPh 21, pembayaran *Take-Home Pay* (THP), serta distribusi slip gaji ke portal karyawan sering kali terpisah dari pencatatan arus kas perusahaan.
* **Task:** Mengotomatiskan kalkulasi komponen penggajian, mencatat akrual serta pelunasan THP, dan menyinkronkan status pembayaran secara *real-time* ke portal karyawan.
* **Action:**
  * Memisahkan tahap **Proses Gaji** (`/gaji/proses`) untuk kalkulasi bruto, BPJS, PPh 21, dan akrual Hutang Gaji dari tahap **Bayar Gaji / THP** (`/gaji/<id>/bayar`) yang memotong saldo kas/bank serta mendukung unggah multi-bukti transfer THP, fitur **Batal Bayar** (`/gaji/<id>/batal-bayar`), dan hapus draft gaji belum dibayar (`/gaji/<id>/hapus`).
  * Menyediakan cetak slip gaji format A4 maupun thermal (`/gaji/<id>/slip/cetak`) serta **webhook sinkronisasi otomatis** ke portal **siCare HRMS** (`karir.faishalnafi.com`): mengirim event `payroll.payment_pushed` ketika status `SUDAH_DIBAYAR` dan event `payroll.payment_cancelled` saat pembatalan bayar.
* **Result:** Pencatatan beban gaji dan realisasi keluar kas tercatat akurat sesuai periode akuntansi, sementara karyawan memperoleh transparansi slip gaji secara langsung.

### 2.4 Point of Sale (POS) Kasir
* **Situation:** Transaksi penjualan harian di kasir memerlukan antarmuka yang cepat dengan kontrol kas laci per shift dan dukungan printer struk.
* **Task:** Menyediakan sistem kasir yang responsif, terpasang sebagai aplikasi terpisah (*Progressive Web App*), dan terhubung langsung dengan stok serta jurnal penjualan.
* **Action:** Mengimplementasikan layar kasir POS (`/pos/kasir`), Master POS (`/pos/master`), manajemen buka/tutup shift kasir (`/pos/master/shift`), pengelolaan diskon/voucher (`/pos/voucher`), serta cetak struk thermal dan dukungan ESC/POS (`/pos/struk/<id>`, `/pos/struk/<id>/escpos`).
* **Result:** Kecepatan layanan kasir terjaga dan seluruh omzet shift langsung terefleksi pada laporan penjualan dan kas.

### 2.5 Inventaris, Produksi (HPP), Proyek, Anggaran & Aset Tetap
* **Situation:** Perubahan harga beli bahan baku, proses produksi barang jadi, penyusutan aset tetap, serta realisasi anggaran dan proyek memengaruhi valuasi aset serta margin laba bersih.
* **Task:** Melacak mutasi persediaan, menghitung HPP secara dinamis, mencatat penyusutan aset tetap, serta memantau kinerja proyek dan anggaran.
* **Action:**
  * Menerapkan pencatatan stok masuk, keluar, dan *stock opname* (`/stok`), import/export template Excel, perhitungan HPP metode rata-rata bergerak (*moving average*), Kalkulator HPP (`/kalkulator-hpp`), serta pengelolaan *Bill of Materials* (BOM) pada modul Produksi (`/produksi`).
  * Menyediakan modul **Aset Tetap** (`/aset-tetap`) dengan perbaikan & penghitungan penyusutan, manajemen **Proyek** (`/proyek`), serta perencanaan & realisasi **Anggaran** (`/anggaran`).
* **Result:** Valuasi persediaan, penyusutan aset, profitabilitas proyek, dan margin keuntungan tersaji akurat pada Neraca dan Laba Rugi.

### 2.6 Kepatuhan Pajak (Tax Hub)
* **Situation:** Pemotongan, pemungutan, dan penyetoran berbagai jenis pajak (PPN, PPh 21, PPh 22, PPh 23, PPh Final UMKM) rentan terhadap kesalahan rekapitulasi.
* **Task:** Memusatkan pencatatan kewajiban pajak, bukti potong/pungut, serta realisasi penyetoran pajak.
* **Action:** Menyediakan modul **Tax Hub** (`/pajak`), Pembelian PKP (`/pajak/pembelian-pkp`), PPh 22 (`/pajak/pph22`), pencatatan rincian bukti potong & bukti bayar PPh (`/pajak/pph`, `/pajak/bukti-potong`, `/pajak/bukti-potong-keluar`, `/pajak/bukti-bayar`), PPh Final UMKM (`/pajak/pph-final-umkm`), rekapitulasi SPT Masa (`/pajak/spt-masa`), serta form Setor Pajak (`/pajak/setor`) dengan dukungan unggah multi-bukti penerimaan negara (BPN/NTPN).
* **Result:** Kesiapan data pelaporan pajak bulanan lebih terstruktur dan terdokumentasi dengan baik.

### 2.7 Keamanan, Tata Kelola Akses, Backup & Audit Trail
* **Situation:** Data keuangan perusahaan bersifat sensitif sehingga akses pengguna harus dibatasi sesuai peran dan seluruh perubahan data harus dapat ditelusuri serta dicadangkan.
* **Task:** Menerapkan kontrol akses berbasis peran, autentikasi terpercaya, pencadangan data, serta pencatatan aktivitas sistem.
* **Action:** Mengintegrasikan Google OAuth 2.0 (`/login/oauth`), *Role-Based Access Control* (`ADMIN`, `FINANCE`, `MANAJER`, `OPERATOR`, `KASIR`, `INVESTOR`, serta mode `DEMO`) dengan izin granular per fitur, pencatatan log aktivitas (`/log`), fitur **Backup & Restore Database** (`/backup`, `/restore`), **Mode Sederhana** (*Simple Mode*), dukungan **Multi-Usaha / Demo Multi-Sektor** (`/pilih-usaha`), serta proteksi akses berkas bukti pembayaran.
* **Result:** Risiko penyalahgunaan wewenang dan kehilangan/kebocoran data keuangan dapat ditekan secara efektif.

---

## 3. Panduan Pemantauan Saldo & Rekonsiliasi Kas

Untuk menjaga akurasi dana riil, pemeriksaan saldo dilakukan melalui empat titik kontrol utama:

1. **Dashboard Utama (`/`) — Saldo Instan:** Menampilkan saldo kumulatif kas dan bank beserta rincian masing-masing rekening aktif (kas tunai, bank, dan *e-wallet*), dilengkapi export Excel (`/export/dashboard`).
2. **Buku Besar (`/buku-besar`) — Mutasi Berjalan:** Menyajikan *running balance* serta rincian debit dan kredit per akun, lengkap dengan cetak dan export Excel.
3. **Neraca (`/neraca`) — Posisi Likuiditas:** Menampilkan posisi akhir Kas & Setara Kas, Piutang Usaha, Persediaan, dan Aset Tetap pada tanggal *cut-off* tertentu.
4. **Laporan Arus Kas (`/arus-kas`) — Mutasi Periode:** Merangkum Saldo Awal, Arus Kas Masuk, Arus Kas Keluar, dan Saldo Akhir Kas & Bank (serta export paket laporan keuangan via `/export/laporan-keuangan`).

---

## 4. Dokumentasi External REST API & Webhook

Dokumentasi interaktif OpenAPI 3.0 (Swagger UI) tersedia pada `/api/docs` (atau `/docs` dan `/api/v1/docs`; produksi: `https://finance.lintas.asia/api/docs`). Autentikasi *server-to-server* mendukung header `X-API-KEY`, `Authorization: Bearer <token>`, atau parameter query `?api_key=<token>` (fallback) dengan validasi *constant-time* (`hmac.compare_digest`) serta dukungan CORS. Pengelolaan API Key dilakukan melalui menu **Pengaturan** (`/settings`) atau environment variable `EXTERNAL_PAYROLL_API_KEY`.

### Daftar Endpoint External API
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

## 5. Arsitektur Teknologi, Konfigurasi & Panduan Instalasi

### Spesifikasi Teknis
* **Backend:** Python 3.10+, Flask `3.1.3`, SQLAlchemy `2.0.49`, Flask-SQLAlchemy `3.1.1`, OpenPyXL `3.1.5`, WSGI (`Gunicorn 21.2.0` / `uWSGI`)
* **Database:** SQLite3 (`finansial.db`, WAL mode, *foreign keys*, serta migrasi skema otomatis saat startup)
* **Frontend:** HTML5, Jinja2 `3.1.6`, Bootstrap 5, JavaScript (ES6+), FontAwesome
* **PWA & Deployment:** Progressive Web App terpisah untuk Finansial App (`/`) dan Kasir POS (`/pos`), Nginx Reverse Proxy, GitHub Actions CI/CD (`.github/workflows/deploy.yml` pada branch `main` dan `pro`)

### Variabel Lingkungan (Opsional)
| Variabel | Fungsi | Default |
| :--- | :--- | :--- |
| `FINANCE_DB_PATH` | Lokasi file database SQLite untuk modul External Payroll API | `finansial.db` di direktori aplikasi |
| `EXTERNAL_PAYROLL_API_KEY` | Override Private API Key untuk endpoint `/api/v1/*` | Otomatis dibuat & disimpan di tabel `settings` |
| `SICARE_WEBHOOK_URL` | Endpoint tujuan webhook pembayaran & pembatalan payroll | `https://karir.faishalnafi.com/api/v1/webhook/payroll-payment` |
| `DEMO_LOCK` | Mengunci perubahan password akun demo (`1` = aktif) | Nonaktif (`0`) |
| `DEMO_MULTI_SEKTOR` | Mengaktifkan pemilih database contoh multi-sektor (`1` = aktif) | Nonaktif (`0`) |
| `RESET_PASSWORD_LOKAL` | Mengaktifkan pemulihan password lokal untuk pengujian otomatis (`1` = aktif) | Nonaktif (`0`) |

### Instalasi Lokal
Prasyarat: Python 3.10+ dan `venv`.

```bash
# 1. Clone repositori
git clone https://github.com/lintasasia/finance.git
cd finance

# 2. Siapkan virtual environment
python3 -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate

# 3. Instal dependensi
pip install -r requirements.txt

# 4. Jalankan aplikasi pengembangan (auto-init database saat startup)
python app.py
# atau menggunakan Flask CLI:
# flask run --host=0.0.0.0 --port=5000
```

### Menjalankan Unit Test
Pengujian unit terletak pada direktori `tests/` (mencakup manajemen API Key & migrasi DB, autentikasi & CORS, endpoint payroll, Swagger/OpenAPI, Google OAuth login, dan UI pengaturan):

```bash
python -m unittest discover -s tests -v
```

### Menjalankan di Produksi (WSGI)
```bash
# Menggunakan Gunicorn
gunicorn -c gunicorn_conf.py wsgi:application

# Atau menggunakan uWSGI
uwsgi --ini uwsgi.ini
```

---

## 6. Tata Kelola & Hak Cipta

Dikelola dan dikembangkan oleh Tim Pengembang **Lintas Asia Group**.  
Hak Cipta © 2026 **Lintas Asia Group**. Seluruh hak cipta dilindungi undang-undang.
