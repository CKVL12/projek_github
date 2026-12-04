# Kasir Sederhana — Aplikasi Desktop Kasir (Python + Tkinter + MySQL XAMPP)

**Kasir Sederhana** adalah aplikasi kasir (*Point of Sale*) desktop native Windows yang dibangun menggunakan **Python**, **Tkinter / ttk**, dan **MySQL / MariaDB (XAMPP)**. Aplikasi ini berjalan 100% secara lokal tanpa browser, tanpa server web, dan sudah tersedia dalam bentuk **aplikasi siap pakai (`.exe`)** di folder [`release/`](release/) maupun **source code lengkap** jika ingin dijalankan atau dikembangkan langsung.

---

## Fitur Utama

- **Dashboard Ringkasan:** Menampilkan total transaksi hari ini, total pendapatan hari ini, jumlah produk, total stok produk, daftar produk dengan stok menipis (`<= 5`), serta 5 transaksi terbaru langsung dari MySQL.
- **Kasir (POS):** Pencarian produk berdasarkan nama/kode (mendukung `Enter` pada kode produk untuk tambah cepat), filter kategori, keranjang belanja (`+1`, `-1`, ubah qty, hapus item, kosongkan), kalkulasi subtotal/total/kembalian presisi `Decimal`, tombol nominal tunai cepat (`Uang Pas`, `+10rb`, `+20rb`, `+50rb`, `+100rb`), serta checkout atomik ACID (`START TRANSACTION`, `SELECT ... FOR UPDATE`, `COMMIT`, `ROLLBACK`).
- **Struk Pembelian:** Preview struk thermal **58 mm** dan **80 mm**, cetak via printer Windows (dengan fallback aman jika printer tidak tersedia), dan ekspor ke **PDF** menggunakan ReportLab.
- **Manajemen Produk:** Tambah, lihat, cari, filter kategori, edit, dan hapus produk dengan validasi kode produk unik, nama wajib, serta harga & stok non-negatif.
- **Riwayat Transaksi:** Daftar seluruh transaksi, cari nomor invoice, filter rentang tanggal (`YYYY-MM-DD`), total pendapatan sesuai filter, dan modal detail item menggunakan *snapshot* nama & harga produk (transaksi selesai tersimpan permanen).
- **Pengaturan Toko & Database:** Ubah identitas toko dan footer struk langsung ke database, serta dialog pengaturan koneksi MySQL (`db_config.json`).

---

## Struktur Folder Repositori

```text
projek_github/
├── release/
│   └── Kasir_Sederhana.exe    # Aplikasi desktop Windows siap pakai (tanpa perlu install Python)
├── assets/
│   ├── app_icon.ico           # Ikon aplikasi Windows
│   └── logo.png               # Logo aplikasi
├── config/
│   ├── __init__.py
│   └── database.py            # Manajemen koneksi MySQL, transaksi ACID, & loader config
├── database/
│   └── kasir_sederhana.sql    # Skrip SQL pembuatan tabel & 12 data produk awal
├── models/
│   ├── product.py             # Model data Product
│   ├── settings.py            # Model data StoreSettings
│   └── transaction.py         # Model CartItem, Transaction, & TransactionDetail
├── services/
│   ├── dashboard_service.py   # Query agregasi metrik dashboard
│   ├── product_service.py     # Logika CRUD & filter produk
│   ├── receipt_service.py     # Format struk 58mm/80mm & ekspor PDF ReportLab
│   ├── settings_service.py    # Baca/simpan pengaturan toko
│   └── transaction_service.py # CartManager, checkout ACID, & riwayat transaksi
├── ui/
│   ├── main_window.py         # Jendela utama & sidebar navigasi
│   ├── dashboard.py           # Halaman Dashboard
│   ├── cashier.py             # Halaman Kasir (POS)
│   ├── products.py            # Halaman Manajemen Produk
│   ├── transactions.py        # Halaman Riwayat Transaksi & modal detail
│   ├── settings.py            # Halaman Pengaturan Toko & DB
│   ├── components.py          # Komponen reusable (StatCard, Toast, Dialog Struk & DB)
│   └── theme.py               # Tema warna & tipografi ttk
├── utils/
│   ├── exceptions.py          # Hierarki POSError
│   ├── formatters.py          # Konversi Decimal & format Rupiah/tanggal
│   ├── logger.py              # Rotating file logger ke logs/app.log
│   ├── paths.py               # Resolusi path mode source & PyInstaller
│   ├── printer.py             # Deteksi & cetak printer Windows dengan fallback aman
│   └── validators.py          # Validasi input produk, kasir, tanggal, & pengaturan
├── tests/
│   ├── test_unit_logic.py     # Unit test logika bisnis murni
│   ├── test_db_integration.py # Integration test MySQL (CRUD, checkout ACID, rollback)
│   └── test_ui_smoke.py       # Smoke test seluruh halaman UI Tkinter
├── logs/                      # Folder output log runtime (kosong saat di-upload)
├── receipts/                  # Folder output PDF struk (kosong saat di-upload)
├── db_config.example.json     # Contoh template konfigurasi koneksi database
├── Kasir_Sederhana.spec       # Konfigurasi build PyInstaller
├── main.py                    # Entry point aplikasi
├── requirements.txt           # Daftar dependensi Python
├── .gitignore                 # Aturan pengecualian file sensitif & cache untuk GitHub
└── README.md                  # Panduan instalasi & penggunaan ini
```

---

## Persyaratan Sistem

- **Sistem Operasi:** Windows 10 / Windows 11 (64-bit)
- **Database:** XAMPP (MySQL / MariaDB) — **wajib** untuk Opsi A (`.exe`) maupun Opsi B (source code)
- **Python:** Python 3.11 atau lebih baru *(hanya diperlukan jika menjalankan dari source code atau build ulang `.exe`)*

---

## Langkah 1 — Persiapan Database MySQL (Wajib)

Baik menggunakan file `.exe` siap pakai maupun menjalankan dari source code, database MySQL harus aktif dan diimpor terlebih dahulu.

1. **Instal XAMPP:** Unduh dan instal XAMPP untuk Windows dari [apachefriends.org](https://www.apachefriends.org/) (pastikan komponen **MySQL** dan **phpMyAdmin** terpilih).
2. **Jalankan MySQL:** Buka **XAMPP Control Panel**, lalu klik tombol **Start** pada baris **MySQL** (dan **Apache** jika ingin memakai phpMyAdmin). Pastikan status berubah hijau dan port (default `3306`) muncul.
3. **Impor Skrip SQL (`database/kasir_sederhana.sql`):**
   - **Cara 1 — Melalui phpMyAdmin (GUI):**
     1. Buka `http://localhost/phpmyadmin` di browser.
     2. Klik tab **Import**.
     3. Pilih file [`database/kasir_sederhana.sql`](database/kasir_sederhana.sql).
     4. Klik **Import / Go** (skrip otomatis membuat database `kasir_sederhana`, 4 tabel, pengaturan toko default, dan 12 produk contoh).
   - **Cara 2 — Melalui PowerShell (MySQL CLI XAMPP):**
     ```powershell
     Get-Content .\database\kasir_sederhana.sql -Raw | C:\xampp\mysql\bin\mysql.exe -u root
     ```

---

## Langkah 2 — Cara Instalasi & Menjalankan Aplikasi

Pilih salah satu cara berikut sesuai kebutuhan Anda:

### Opsi A — Langsung Pakai File Executable (Direkomendasikan untuk Pengguna Umum)

Tidak perlu menginstal Python atau library apa pun:

1. Unduh ZIP atau clone repositori dari [github.com/CKVL12/projek_github](https://github.com/CKVL12/projek_github).
2. Pastikan **MySQL di XAMPP** sudah berjalan dan `database/kasir_sederhana.sql` sudah diimpor (lihat **Langkah 1**).
3. Buka folder [`release/`](release/) dan jalankan **`Kasir_Sederhana.exe`**.
4. *(Opsional)* Jika MySQL Anda tidak memakai port `3306` atau memakai password, klik tombol **Konfigurasi DB** di pojok kiri bawah sidebar aplikasi, uji koneksi, lalu simpan.

> **Catatan:** File `db_config.json`, `logs/`, dan `receipts/` akan otomatis dibuat di sebelah `Kasir_Sederhana.exe` (atau di `%LOCALAPPDATA%\Kasir_Sederhana` jika folder tersebut bersifat *read-only*).

---

### Opsi B — Menjalankan dari Source Code (Untuk Developer)

1. **Clone repositori dan masuk ke folder proyek:**
   ```powershell
   git clone https://github.com/CKVL12/projek_github.git
   cd projek_github
   ```
2. **Buat dan aktifkan virtual environment:**
   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```
   *(Pastikan Python 3.11+ sudah terpasang beserta modul `tkinter`.)*
3. **Instal seluruh dependensi:**
   ```powershell
   pip install -r requirements.txt
   ```
4. **Pastikan MySQL XAMPP aktif**, lalu jalankan aplikasi:
   ```powershell
   .\.venv\Scripts\python.exe main.py
   ```

---

## Konfigurasi Koneksi Database

Secara default, aplikasi menggunakan konfigurasi standar XAMPP:
- **Host:** `localhost`
- **Port:** `3306`
- **Database:** `kasir_sederhana`
- **Username:** `root`
- **Password:** *(kosong)*

Anda dapat menyesuaikan konfigurasi tanpa mengubah source code melalui urutan prioritas berikut (`ENV > db_config.json > default XAMPP`):

1. **Melalui UI Aplikasi:** Klik tombol **Konfigurasi DB** di sidebar kiri bawah atau pada halaman **Pengaturan**, klik **Uji Koneksi**, lalu **Simpan**.
2. **Melalui File `db_config.json`:** Salin [`db_config.example.json`](db_config.example.json) menjadi `db_config.json` lalu sesuaikan nilainya.
3. **Melalui Environment Variables:**
   - `KASIR_DB_HOST`
   - `KASIR_DB_PORT`
   - `KASIR_DB_NAME`
   - `KASIR_DB_USER`
   - `KASIR_DB_PASSWORD`

---

## Pintasan Keyboard (Shortcuts)

| Tombol | Fungsi |
| :--- | :--- |
| `F1` | Buka halaman **Dashboard** |
| `F2` | Buka halaman **Kasir (POS)** |
| `F3` | Buka halaman **Manajemen Produk** |
| `F4` | Buka halaman **Riwayat Transaksi** |
| `F5` | Refresh halaman yang sedang aktif |
| `F9` | Proses Checkout & Cetak Struk (saat berada di halaman Kasir) |
| `Enter` | Tambah cepat produk berdasarkan kode (pada kolom pencarian Kasir) |

---

## Testing & Build Ulang Executable

### Menjalankan Pengujian (`pytest`)

- **Unit test murni** (tidak memerlukan server MySQL):
  ```powershell
  .\.venv\Scripts\pytest.exe -v tests\test_unit_logic.py
  ```
- **Seluruh test (termasuk integrasi MySQL & UI smoke test)** — pastikan MySQL XAMPP aktif dan atur `KASIR_DB_PORT` sesuai port MySQL Anda:
  ```powershell
  $env:KASIR_DB_PORT="3306"
  .\.venv\Scripts\pytest.exe -v tests
  ```

### Build Ulang `Kasir_Sederhana.exe` (PyInstaller)

```powershell
.\.venv\Scripts\pyinstaller.exe --noconfirm --clean Kasir_Sederhana.spec
```

Hasil build baru akan dibuat di `dist\Kasir_Sederhana.exe` (dapat disalin ke `release\Kasir_Sederhana.exe`).

---

## Keamanan & Catatan Upload ke GitHub

Folder ini sudah disiapkan agar aman diunggah ke GitHub publik maupun privat:
- Tidak berisi file konfigurasi kredensial aktif (`db_config.json`, `.env`), log runtime (`app.log`), struk transaksi (`*.pdf`), virtual environment (`.venv/`), maupun cache Python (`__pycache__/`, `.pytest_cache/`).
- File [`.gitignore`](.gitignore) secara otomatis memblokir file sensitif dan artefak build tersebut agar tidak ikut ter-commit di masa mendatang, termasuk jika `Kasir_Sederhana.exe` dijalankan langsung dari folder `release/`.
- Selalu simpan kredensial database asli hanya di `db_config.json` lokal atau environment variable, **jangan pernah** menaruh password produksi ke dalam [`db_config.example.json`](db_config.example.json) atau source code.

---

## Troubleshooting

| Masalah | Penyebab | Solusi |
| :--- | :--- | :--- |
| *"Tidak dapat terhubung ke server MySQL"* | MySQL di XAMPP belum aktif atau port berbeda | Buka XAMPP Control Panel dan klik **Start** pada MySQL. Jika memakai port selain `3306` (mis. `3307`), ubah lewat tombol **Konfigurasi DB**. |
| Port `3306` bentrok saat Start MySQL di XAMPP | Service MySQL lain sudah memakai port `3306` | Hentikan service MySQL lain melalui `services.msc`, atau ubah port MySQL XAMPP di `C:\xampp\mysql\bin\my.ini` (mis. `3307`) dan sesuaikan di **Konfigurasi DB**. |
| *"Database 'kasir_sederhana' belum tersedia"* | Skrip SQL belum diimpor | Impor [`database/kasir_sederhana.sql`](database/kasir_sederhana.sql) melalui phpMyAdmin atau MySQL CLI. |
| *"Akses database ditolak"* | Username / password berbeda dari default XAMPP | Klik **Konfigurasi DB** dan masukkan username & password yang sesuai. |
| Struk tidak tercetak otomatis | Tidak ada printer terpasang / PDF viewer belum mendukung print verb | Struk otomatis tersimpan sebagai file PDF di folder `receipts/`. Klik **Buka PDF** pada modal preview struk untuk mencetak manual. |
| Perlu memeriksa detail error teknis | Error teknis dicatat terpisah agar UI tetap bersih | Periksa file `logs\app.log` (atau `%LOCALAPPDATA%\Kasir_Sederhana\logs\app.log`). |
