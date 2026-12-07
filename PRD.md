# Product Requirements Document (PRD): `internal-doc`

| Metadata | Detail |
| :--- | :--- |
| **Nama Produk** | `internal-doc` |
| **Versi Dokumen** | 1.2 (MVP — Retensi 20 Hari [15+5], Approval Baku, & Stempel QR Per Tahap) |
| **Status** | Draft — Siap Review & Implementasi MVP |
| **Target Lingkungan** | On-Premise Ubuntu Server (Private Repo) |
| **Target Pengguna** | Hingga ~500 pengguna internal aktif |
| **Arsitektur** | Monorepo (`backend/` Go + Echo + GORM, `frontend/` React + Vite TS SPA) |

---

## 1. Ringkasan Eksekutif & Latar Belakang

Organisasi membutuhkan aplikasi web internal untuk membaca dokumen PDF, mengirim permintaan persetujuan (*approval*) antar akun secara berjenjang baku, membubuhkan tanda tangan terverifikasi anti-pemalsuan di setiap tahap persetujuan, serta menerapkan siklus retensi **20 hari** (15 hari aktif di sisi user + 5 hari masa tenggang *pending deletion* di server sebelum dihapus permanen).

Solusi dirancang **sangat ringan terhadap resource server** (CPU & RAM rendah, **tanpa runtime Node.js di production**), memanfaatkan service **MySQL** yang sudah berjalan di server, dan memastikan tidak ada file PDF yang terekspos secara publik.

### 1.1 Tujuan Utama (Goals)
1. **Sentralisasi Approval PDF Berjenjang:** Menggantikan pengiriman PDF manual (chat/email) dengan alur persetujuan baku berurutan (`User -> Operational Manager -> General Manager`).
2. **Tanda Tangan QR Per Tahap & Anti-Pemalsuan:** Setiap tahap persetujuan membubuhkan stempel visual + QR Code ter-flatten yang terikat secara kriptografis (Ed25519 + SHA-256) pada isi dokumen sehingga tidak dapat dipalsukan atau dipindah ke dokumen lain.
3. **Retensi Bertahap 20 Hari (15 Hari User + 5 Hari Pending Server):**
   - **Hari 0–15:** File aktif diakses user dengan **hitung mundur real-time (Hari & Jam)** langsung di bawah dokumen sebagai pengingat backup mandiri.
   - **Hari 15–20:** Dokumen **hilang dari daftar user biasa** dan berstatus **`pending_deletion`** (*grace period* 5 hari; file fisik masih ada di server).
   - **Hari ke-20:** Cron server menghapus file fisik (`os.Remove`) dan mengubah status penyimpanan menjadi **`expired`**.
4. **Footprint Server Minimalis:** Backend dikompilasi menjadi *single binary* Go dan frontend disajikan sebagai aset statis (via Nginx/Caddy atau `//go:embed`).

### 1.2 Batasan Ruang Lingkup (Non-Goals pada MVP)
- **Bukan PDF Editor:** Tidak mendukung pengeditan teks/halaman PDF seperti Nitro Pro atau Adobe Acrobat.
- **Tidak menyimpan file di MySQL:** File PDF tidak boleh disimpan sebagai `BLOB` di database.
- **Tanpa Integrasi Email / SMTP:** Tidak ada pengiriman notifikasi email; informasi batas backup ditampilkan langsung secara real-time (Hari & Jam) di bawah setiap dokumen, dan dokumen masuk ditandai melalui tab & badge Inbox.
- **Bukan publik/eksternal:** Tidak dirancang untuk tanda tangan eksternal (non-karyawan) atau sertifikat CA publik (PSrE/BSSN) pada fase MVP.

---

## 2. Profil Pengguna & Hak Akses (RBAC)

Pembuatan akun dilakukan **sepenuhnya secara terpusat oleh Super Admin** (tidak ada registrasi mandiri/publik).

| Role | Kode Role (`DB`) | Deskripsi | Hak Akses Utama |
| :--- | :--- | :--- | :--- |
| **Super Admin** | `super_admin` | Pengelola akun & sistem internal | Membuat, mengubah role, menonaktifkan akun, dan mereset password/PIN pengguna; memantau kapasitas disk penyimpanan, daftar dokumen masa tenggang 5 hari (`pending_deletion`), dan log cron auto-hapus. **Batasan:** Tidak dapat menandatangani dokumen atas nama user lain dan tidak dapat membaca isi PDF milik user lain kecuali dirinya sendiri terlibat sebagai pengirim/approver. |
| **General Manager** | `general_manager` | Pimpinan penyetuju akhir (Tahap 2) | Seluruh hak akses `User` + menerima & memproses permintaan approval tahap akhir setelah disetujui Operational Manager (atau langsung jika pengirim adalah Operational Manager). |
| **Operational Manager** | `operational_manager` | Manajer penyetuju tahap awal (Tahap 1) | Seluruh hak akses `User` + menerima & memproses permintaan approval tahap 1 dari User sebelum diteruskan ke General Manager, serta dapat mengunggah dokumen ke General Manager. |
| **User** | `user` | Karyawan / pengguna standar | Login/Logout, mengunggah PDF (otomatis mengikuti alur baku ke `Operational Manager` -> `General Manager`), membaca PDF terkait selama masa aktif 15 hari, mengunduh backup, dan mengakses halaman verifikasi QR. |

> **Aturan Akses Dokumen:** Selama masa aktif 15 hari (`storage_status = 'active'`), hanya **Pengirim (`sender_id`)** dan **Approver yang terdaftar pada alur dokumen tersebut (`document_approval_steps`)** yang berhak membaca metadata maupun men-stream file PDF (`GET /api/documents/:id/stream`). Setelah lewat 15 hari (`pending_deletion` / `expired`), dokumen otomatis hilang dari daftar dan akses unduh/stream user.

---

## 3. Alur Bisnis Utama (Core User Flows)

```mermaid
flowchart TD
    A["User Upload PDF & Pilih Akun OM + GM (Alur Baku)"] --> B["Validasi File (MIME, Magic Bytes, PDF Valid, Max 20MB)"]
    B --> C["Simpan di backend/storage/pdfs/ + Hitung SHA-256 Awal"]
    C --> D["Set user_expires_at = +15 Hari & purge_at = +20 Hari; Aktifkan Step 1 (OM)"]
    D --> E["UI Menampilkan Sisa Waktu Realtime (Hari & Jam menuju 15 Hari) di Bawah Dokumen"]
    E --> F["Step 1 (OM) Baca PDF via Stream API"]
    F --> G{"Keputusan OM"}
    G -- "Reject (+ Alasan)" --> H["approval_status: rejected"]
    G -- "Approve (+ PIN/Password)" --> I["Sign Ed25519 + Flatten Stempel & QR #1 -> Aktifkan Step 2 (GM)"]
    I --> J["Step 2 (GM) Baca PDF v1 via Stream API"]
    J --> K{"Keputusan GM"}
    K -- "Reject (+ Alasan)" --> H
    K -- "Approve (+ PIN/Password)" --> L["Sign Ed25519 + Flatten Stempel & QR #2 -> approval_status: approved"]
    D --> M["Cron Retensi: Lewat 15 Hari -> storage_status: pending_deletion (Hilang di User, File Masih di Server)"]
    M --> N["Masa Tenggang 5 Hari (Hari 15 s/d 20)"]
    N --> O["Cron Retensi: Lewat 20 Hari -> os.Remove File Fisik & storage_status: expired"]
```

---

## 4. Persyaratan Fungsional (Functional Requirements)

### 4.1 Autentikasi & Manajemen Akun (`FR-AUTH`)
- **FR-AUTH-01 (Login):** Pengguna masuk menggunakan `email` atau `username` dan `password` (`POST /api/auth/login`). Password wajib di-hash dengan `bcrypt` (cost >= 10) atau `argon2id`.
- **FR-AUTH-02 (Session/Token):** Menggunakan **JWT** (disarankan pada cookie `HttpOnly; SameSite=Lax; Secure` atau header `Authorization: Bearer <token>`) dengan masa berlaku sesi terukur (misal 8–12 jam).
- **FR-AUTH-03 (Proteksi Route):** Seluruh endpoint `/api/*` selain `/api/auth/login`, `/api/health`, dan `/api/verify/*` wajib melewati middleware JWT (`internal/middleware/jwt.go`).
- **FR-AUTH-04 (Pembuatan Akun Khusus Super Admin):**
  - **Tidak ada** endpoint registrasi mandiri publik.
  - Hanya role `super_admin` yang dapat mengakses `/api/admin/users` untuk membuat user baru, menetapkan role (`super_admin`, `general_manager`, `operational_manager`, `user`), menonaktifkan akun, atau mereset password/PIN.
  - Setiap user memiliki **Approval PIN** (6 digit, di-hash di DB) atau mengonfirmasi ulang **Password akun** saat melakukan aksi *Approve* dokumen.
- **FR-AUTH-05 (Logout & Ganti Kredensial):** User dapat logout (`POST /api/auth/logout`) dan mengubah password/PIN pribadi (`PUT /api/auth/credentials`).

### 4.2 Unggah & Manajemen Dokumen (`FR-DOC`)
- **FR-DOC-01 (Upload PDF dengan Alur Baku):**
  - User mengunggah file PDF beserta judul dokumen dan deskripsi/catatan opsional.
  - Sistem menentukan daftar tahap approval berdasarkan role pengirim sesuai aturan baku sementara (lihat `FR-APR-01`). Jika terdapat lebih dari satu akun aktif pada role terkait (misal beberapa `Operational Manager`), pengirim memilih akun tujuannya dari dropdown; jika hanya ada 1 akun aktif, sistem dapat otomatis memilihkannya.
- **FR-DOC-02 (Validasi File Ketat):**
  - Hanya menerima file ber-ekstensi `.pdf`, `Content-Type: application/pdf`, dan pemeriksaan *magic bytes* (`%PDF-`).
  - Validasi awal bahwa file merupakan PDF valid dan tidak terkunci password (`pdfcpu validate`) agar proses flatten stempel di setiap tahap approval tidak gagal.
  - Batas ukuran file default: **maksimal 20 MB** (`MAX_UPLOAD_MB=20` di `.env`).
- **FR-DOC-03 (Penyimpanan Privat & Aman):**
  - File disimpan di `backend/storage/pdfs/` (di luar static web root, di-ignore Git).
  - Nama file fisik di disk wajib di-generate menggunakan UUID/ULID (misal `2026/12/<uuid>.pdf`) untuk mencegah *path traversal* dan bentrok nama file; nama asli file disimpan di MySQL.
- **FR-DOC-04 (Streaming PDF Terproteksi):**
  - Endpoint `GET /api/documents/:id/stream` memvalidasi JWT, memverifikasi bahwa `user_id` adalah pengirim atau salah satu approver pada dokumen tersebut, serta memastikan `storage_status == 'active'` (belum melewati batas 15 hari).
  - Menggunakan streaming langsung dari disk (`http.ServeContent` / chunked streaming) yang mendukung HTTP `Range` request untuk `pdf.js` tanpa memuat seluruh file ke RAM.
  - Header keamanan: `Content-Type: application/pdf`, `Content-Disposition: inline; filename="..."`, `Cache-Control: private, no-store`, `X-Content-Type-Options: nosniff`.
- **FR-DOC-05 (Unduh Backup):** Pengirim dan approver terdaftar dapat mengunduh file PDF versi terbaru (yang sudah dibubuhi stempel sesuai tahap berjalan/final) melalui `GET /api/documents/:id/download` selama `storage_status == 'active'` (hari 0–15).
- **FR-DOC-06 (Daftar, Pencarian & Badge Antrean):** Dashboard menampilkan dokumen yang masih aktif (`storage_status = 'active'`) dengan filter:
  - **Masuk (Inbox):** Dokumen yang menunggu giliran approval user saat ini (`pending`) atau pernah diproses oleh user; dilengkapi badge jumlah antrean menunggu tindakan.
  - **Terkirim (Sent):** Dokumen yang diunggah oleh user.
  - **Segera Hilang:** Dokumen aktif dengan sisa waktu user mendekati batas 15 hari (misal <= 3 hari / <= 72 jam).
  - Mendukung pagination, pencarian berdasarkan judul, dan filter `approval_status` (`pending`, `approved`, `rejected`).
  - *Catatan:* Dokumen yang sudah melewati 15 hari (`pending_deletion` maupun `expired`) otomatis tidak tampil lagi pada daftar user biasa.

### 4.3 Alur Approval Baku Berjenjang (`FR-APR`)
- **FR-APR-01 (Rute Approval Baku Sementara):**
  - **Jika pengirim ber-role `user`:**
    - Step 1 (`step_order = 1`): **`operational_manager`** (status awal `pending`).
    - Step 2 (`step_order = 2`): **`general_manager`** (status awal `waiting`).
  - **Jika pengirim ber-role `operational_manager`:**
    - Step 1 (`step_order = 1`): **`general_manager`** (status awal `pending`).
  - **Jika pengirim ber-role `general_manager`:**
    - Opsional ditujukan ke `general_manager` lain (1 step) sesuai kebutuhan konfirmasi.
  - Arsitektur tetap memakai tabel `document_approval_steps` (1..N) sehingga bila nanti ada perubahan kebijakan dari atasan (misal alur dinamis/custom), cukup ubah aturan builder step tanpa merombak tabel database.
- **FR-APR-02 (Proses Approve per Tahap):**
  - Hanya user yang tercantum pada step aktif (`status = 'pending'`) yang dapat menekan tombol **Approve**, dan hanya selama `storage_status = 'active'` (belum melewati batas 15 hari).
  - Memunculkan `SignModal` yang meminta input konfirmasi **PIN/Password** user + catatan approval opsional.
  - Jika kredensial valid:
    1. Sistem memicu `SignerService` untuk menandatangani & mem-flatten **Stempel Visual + QR Code unik untuk tahap tersebut** ke PDF.
    2. Step saat ini berubah menjadi `approved`.
    3. Jika masih ada `step_order` berikutnya, step tersebut berubah dari `waiting` menjadi `pending` dan `current_step` naik.
    4. Jika seluruh step sudah `approved`, `approval_status` dokumen berubah menjadi `approved`.
- **FR-APR-03 (Proses Reject):**
  - Approver yang sedang aktif (`pending`) dapat menekan tombol **Reject** dengan **wajib mengisi alasan penolakan**.
  - Step saat ini dan `approval_status` dokumen langsung berubah menjadi `rejected` (step berikutnya otomatis berstatus `cancelled`). File fisik tetap tersimpan mengikuti siklus retensi hingga hari ke-15 (hilang di user) dan hari ke-20 (hapus dari server).
- **FR-APR-04 (Audit Trail):** Setiap aksi (`uploaded`, `viewed`, `downloaded`, `step_approved`, `approved`, `rejected`, `marked_pending_deletion`, `auto_deleted`) tercatat di `approval_logs` lengkap dengan `actor_id`, `step_order`, `timestamp`, `ip_address`, dan `user_agent`.

### 4.4 Tanda Tangan QR Terenkripsi Per Tahap & Anti-Pemalsuan (`FR-SIGN`)
- **FR-SIGN-01 (Hashing Dokumen Awal):** Saat dokumen diunggah, backend menghitung `original_sha256` dari byte PDF asli.
- **FR-SIGN-02 (Kriptografi Signature Berantai Per Tahap):**
  - Setiap tahap persetujuan (Step 1 OM, Step 2 GM, dst.) membentuk payload kanonikal:
    `document_id | step_order | previous_sha256 | signer_id | signer_name | signer_role | signed_at_utc | verification_code`
  - Payload ditandatangani menggunakan kunci privat server (**Ed25519**, disimpan aman di server dan tidak di-commit ke Git) menghasilkan `digital_signature`.
- **FR-SIGN-03 (Flattened Visual Stamp + QR Code di Setiap Tahap):**
  - Setiap tahap approval membubuhkan kotak stempel visual pada slot khusus per tahap (misal slot kiri untuk **Operational Manager**, slot kanan untuk **General Manager** di area footer halaman terakhir) yang di-**flatten** permanen ke content stream PDF (via `pdfcpu`/`gofpdf` + `go-qrcode`), berisi:
    - Label Tahap & Role (`Operational Manager` / `General Manager`), Nama Penyetuju, Tanggal & Waktu (WIB), dan Kode Verifikasi singkat.
    - **QR Code** unik mengarah ke `https://<domain-internal>/verify/<verification_code>`.
  - Setelah stempel tahap tersebut di-flatten, backend menghitung `signed_sha256` dari PDF hasil flatten terbaru dan memperbarui `documents.latest_signed_sha256`.
  - File intermediate dapat diganti secara atomik (tulis temp file -> validasi -> rename) atau dipertahankan versi finalnya agar storage tetap hemat.
- **FR-SIGN-04 (Mekanisme "Tidak Bisa Di-Copy" & Verifikasi Keaslian):**
  - **Perlindungan Level PDF (Flattening + Permission):** Stempel & QR di-flatten langsung menyatu ke grafik halaman PDF (bukan komentar/gambar overlay yang bisa langsung klik-kanan *Copy/Delete* di PDF viewer) serta diberi flag pembatasan modifikasi/ekstraksi standar pada file PDF.
  - **Perlindungan Level Kriptografi (Anti-Pemalsuan Mutlak):** Karena gambar pada layar tetap dapat di-*screenshot* secara fisik oleh pihak berniat curang, keaslian dokumen dijamin secara matematis melalui `/api/verify/:code` dan `/api/verify/file`:
    1. **Scan QR Code (`GET /api/verify/:code`):** Menampilkan identitas dokumen resmi dari database (Judul Dokumen, Pengirim, seluruh rantai Penyetuju & waktu approval, serta validitas Ed25519). Jika QR ditempel ke dokumen palsu dengan judul/isi berbeda, ketidaksesuaian langsung terlihat.
    2. **Upload Cek Integritas File (`POST /api/verify/file`):** User mengunggah file PDF untuk dihitung nilai SHA-256-nya dan dicocokkan dengan `documents.latest_signed_sha256` (atau `document_signatures.signed_sha256` jika dokumen masih pada tahap intermediate). Jika stempel/QR hasil *screenshot/copy* ditempel ke PDF lain atau isi PDF diubah **1 byte pun**, nilai hash tidak akan pernah cocok dan sistem menampilkan status **"TIDAK VALID / TERINDIKASI DIMODIFIKASI"**.

### 4.5 Kebijakan Retensi Bertahap 20 Hari (15 Hari User + 5 Hari Pending Server) (`FR-RET`)
- **FR-RET-01 (Dua Batas Waktu Retensi):**
  - **`USER_RETENTION_DAYS=15`** -> `user_expires_at = created_at + 15 hari` (batas aktif dokumen tampil & dapat diakses oleh user).
  - **`GRACE_RETENTION_DAYS=5`** -> `purge_at = user_expires_at + 5 hari` (total **20 hari** sejak upload; masa tunggu sebelum file fisik dihapus dari disk server).
  - Kedua parameter dikonfigurasi melalui `.env`.
- **FR-RET-02 (Keterangan Sisa Waktu Realtime di Bawah Dokumen — Tanpa Email):**
  - Aplikasi **tidak** mengirim email maupun notifikasi H-15 terpisah.
  - Selama `storage_status = 'active'` (hari 0–15), di bawah setiap item dokumen pada Dashboard dan Detail Dokumen ditampilkan **keterangan sisa waktu akses/backup secara real-time dalam format Hari & Jam** menuju `user_expires_at` (batas 15 hari), contoh:
    - Normal (> 3 hari): `Sisa waktu akses & backup: 12 hari 8 jam`
    - Mendekati batas 15 hari (<= 3 hari): `Segera backup! Hilang dalam: 2 hari 14 jam` (warna kuning/oranye)
    - Kritis (< 24 jam): `Akan hilang dari akun Anda dalam: 0 hari 11 jam` (warna merah)
  - Hitung mundur disinkronkan dengan `server_time` dari respons API.
- **FR-RET-03 (Transisi Hari ke-15 — `pending_deletion`):**
  - Cron (`robfig/cron`, misal berjalan setiap jam `5 * * * *` atau harian sesuai kebutuhan presisi) memeriksa dokumen dengan `storage_status = 'active'` dan `user_expires_at <= NOW()`.
  - Memperbarui record di MySQL: `storage_status = 'pending_deletion'`, `hidden_from_users_at = NOW()`, dan mencatat log `marked_pending_deletion`.
  - **Efeknya:** Dokumen otomatis **hilang dari daftar dan akses user biasa** (`user`, `operational_manager`, `general_manager`), namun **file fisik belum dihapus dari disk** selama 5 hari masa tenggang.
  - **Super Admin** tetap dapat melihat daftar dokumen `pending_deletion` di panel administrasi (misal untuk audit/pemantauan antrean hapus sebelum hari ke-20).
- **FR-RET-04 (Transisi Hari ke-20 — Auto-Hapus Permanen `expired`):**
  - Cron memeriksa dokumen dengan `storage_status IN ('active', 'pending_deletion')` dan `purge_at <= NOW()` dan `file_deleted_at IS NULL`.
  - Menghapus seluruh file fisik terkait dokumen tersebut di `backend/storage/pdfs/` menggunakan `os.Remove`.
  - Jika file sudah tidak ada (`os.IsNotExist`), proses tetap berjalan aman (*idempotent*).
  - Memperbarui record di MySQL: `storage_status = 'expired'`, `file_deleted_at = NOW()`, dan mencatat log `auto_deleted` di `approval_logs`.
  - **Metadata dokumen, data tanda tangan kriptografi (`document_signatures`), dan `approval_logs` tetap disimpan di MySQL** agar audit historis dan verifikasi QR tetap berfungsi.

---

## 5. Arsitektur Teknis & Desain Sistem

### 5.1 Arsitektur Deployment (Ringan Tanpa Node.js di Production)
- **Build Time (CI / Mesin Dev):** Frontend React + Vite di-build (`npm run build`) menjadi file statis `dist/`.
- **Runtime (Ubuntu Server):**
  - **Opsi A (Disarankan):** Nginx/Caddy menyajikan aset statis `frontend/dist/` (gzip/brotli + cache header) dan reverse-proxy `/api/*` ke binary Go (`127.0.0.1:8080`).
  - **Opsi B (Single Binary):** Folder `frontend/dist/` di-embed ke binary Go menggunakan `//go:embed`, cukup menjalankan 1 service `systemd`.
- **Database & ORM:** Menggunakan service **MySQL** (Engine **InnoDB**, charset `utf8mb4`) yang sudah tersedia di server dengan schema terpisah (`internal_doc`), diakses melalui **GORM** (`gorm.io/gorm` + `gorm.io/driver/mysql`).

### 5.2 Konfigurasi GORM & MySQL Connection Pool (Wajib di Go)
Di `backend/internal/config/`, inisialisasi GORM menggunakan driver `gorm.io/driver/mysql` dengan `PrepareStmt: true` dan `SkipDefaultTransaction: true` (agar query tetap ringan), lalu ambil instance `*sql.DB` via `db.DB()` untuk mengatur connection pool supaya tidak membebani server MySQL bersama:
```go
db, err := gorm.Open(mysql.Open(dsn), &gorm.Config{
	PrepareStmt:            true,
	SkipDefaultTransaction: true, // Transaksi eksplisit via db.Transaction(...) pada alur upload/approve
})
sqlDB, err := db.DB()
sqlDB.SetMaxOpenConns(25)                 // Sesuaikan dengan kuota koneksi MySQL shared
sqlDB.SetMaxIdleConns(10)                 // Menjaga koneksi hangat tetap efisien
sqlDB.SetConnMaxLifetime(5 * time.Minute) // Mencegah stale connection
sqlDB.SetConnMaxIdleTime(2 * time.Minute)
```
- **Transaksi Atomik:** Alur upload (insert `documents` + `document_approval_steps` + `approval_logs`) dan alur approve/reject (update step + insert `document_signatures` + update dokumen + log) wajib dibungkus `db.Transaction(...)`.
- **Migrasi Skema:** Model di `backend/internal/models/` didefinisikan dengan struct tag GORM (`InnoDB`, `utf8mb4`) dan dapat disinkronkan melalui `db.AutoMigrate(...)` atau file migrasi SQL terstruktur.

---

## 6. Desain Database (MySQL — InnoDB)

```mermaid
erDiagram
    users ||--o{ documents : "uploads (sender_id)"
    documents ||--|{ document_approval_steps : "has steps (1..N)"
    users ||--o{ document_approval_steps : "assigned as approver"
    documents ||--o{ document_signatures : "has signatures"
    document_approval_steps ||--o| document_signatures : "produces"
    documents ||--o{ approval_logs : "has logs"
    users ||--o{ approval_logs : "performs"
```

### 6.1 Tabel `users`
| Kolom | Tipe | Keterangan |
| :--- | :--- | :--- |
| `id` | `BIGINT UNSIGNED PK AUTO_INCREMENT` | ID internal user |
| `employee_code` | `VARCHAR(50) UNIQUE NULL` | NIP / kode karyawan (opsional) |
| `full_name` | `VARCHAR(120) NOT NULL` | Nama lengkap (tampil di stempel TTD) |
| `email` | `VARCHAR(150) UNIQUE NOT NULL` | Email / username login |
| `department` | `VARCHAR(100) NULL` | Divisi/jabatan (tampil di stempel TTD) |
| `password_hash` | `VARCHAR(255) NOT NULL` | Hash bcrypt/argon2 |
| `pin_hash` | `VARCHAR(255) NULL` | Hash PIN approval (6 digit) |
| `role` | `ENUM('super_admin','general_manager','operational_manager','user') NOT NULL DEFAULT 'user'` | Role pengguna |
| `is_active` | `BOOLEAN NOT NULL DEFAULT TRUE` | Status aktif akun (dikelola Super Admin) |
| `created_by` | `BIGINT UNSIGNED NULL` | Referensi `users.id` (Super Admin pembuat akun) |
| `created_at`, `updated_at` | `DATETIME NOT NULL` | Timestamp |

### 6.2 Tabel `documents`
| Kolom | Tipe | Keterangan |
| :--- | :--- | :--- |
| `id` | `CHAR(36) PK` | UUID dokumen (aman untuk URL API) |
| `title` | `VARCHAR(200) NOT NULL` | Judul dokumen |
| `description` | `TEXT NULL` | Catatan dari pengirim |
| `original_filename` | `VARCHAR(255) NOT NULL` | Nama file asli |
| `storage_path` | `VARCHAR(255) NOT NULL` | Path relatif PDF di `backend/storage/pdfs/` |
| `signed_storage_path` | `VARCHAR(255) NULL` | Path relatif PDF terbaru yang sudah di-flatten TTD + QR |
| `file_size_bytes` | `BIGINT UNSIGNED NOT NULL` | Ukuran file |
| `original_sha256` | `CHAR(64) NOT NULL` | Hash SHA-256 PDF saat upload |
| `latest_signed_sha256` | `CHAR(64) NULL` | Hash SHA-256 PDF versi signed terbaru |
| `sender_id` | `BIGINT UNSIGNED NOT NULL FK` | Referensi `users.id` |
| `current_step` | `INT UNSIGNED NOT NULL DEFAULT 1` | Urutan step approval yang sedang aktif |
| `total_steps` | `INT UNSIGNED NOT NULL DEFAULT 1` | Total tahap approval pada dokumen ini |
| `approval_status` | `ENUM('pending','approved','rejected') NOT NULL DEFAULT 'pending'` | Status keputusan approval dokumen |
| `storage_status` | `ENUM('active','pending_deletion','expired') NOT NULL DEFAULT 'active'` | Siklus penyimpanan: `active` (0–15h), `pending_deletion` (15–20h, hilang di user), `expired` (>=20h, file terhapus) |
| `rejection_reason` | `TEXT NULL` | Alasan jika ditolak |
| `user_expires_at` | `DATETIME NOT NULL` | Batas tampil & akses di user (`created_at + 15 hari`) |
| `purge_at` | `DATETIME NOT NULL` | Jadwal hapus permanen file dari server (`created_at + 20 hari`) |
| `hidden_from_users_at` | `DATETIME NULL` | Waktu status masuk `pending_deletion` (hari ke-15) |
| `file_deleted_at` | `DATETIME NULL` | Waktu file fisik dihapus dari disk (hari ke-20) |
| `created_at`, `updated_at` | `DATETIME NOT NULL` | Timestamp |

*Index penting:* `idx_docs_sender_storage (sender_id, storage_status, approval_status)`, `idx_docs_user_expiry (storage_status, user_expires_at)`, `idx_docs_purge (storage_status, purge_at, file_deleted_at)`.

### 6.3 Tabel `document_approval_steps`
| Kolom | Tipe | Keterangan |
| :--- | :--- | :--- |
| `id` | `BIGINT UNSIGNED PK AUTO_INCREMENT` | ID step approval |
| `document_id` | `CHAR(36) NOT NULL FK` | Referensi `documents.id` |
| `step_order` | `INT UNSIGNED NOT NULL` | Urutan tahap (`1` = OM, `2` = GM) |
| `approver_id` | `BIGINT UNSIGNED NOT NULL FK` | Referensi `users.id` |
| `approver_role_snapshot` | `VARCHAR(40) NOT NULL` | Role approver saat dokumen dibuat |
| `status` | `ENUM('waiting','pending','approved','rejected','cancelled') NOT NULL` | `pending` = giliran saat ini; `waiting` = antre tahap sebelumnya |
| `note` | `TEXT NULL` | Catatan persetujuan atau alasan penolakan |
| `acted_at` | `DATETIME NULL` | Waktu step diproses |
| `created_at` | `DATETIME NOT NULL` | Timestamp |

*Constraint & Index:* `UNIQUE uq_doc_step (document_id, step_order)`, `idx_steps_approver_status (approver_id, status)`.

### 6.4 Tabel `document_signatures`
| Kolom | Tipe | Keterangan |
| :--- | :--- | :--- |
| `id` | `BIGINT UNSIGNED PK AUTO_INCREMENT` | ID signature |
| `document_id` | `CHAR(36) NOT NULL FK` | Referensi `documents.id` |
| `step_id` | `BIGINT UNSIGNED UNIQUE NOT NULL FK` | Referensi `document_approval_steps.id` |
| `signer_id` | `BIGINT UNSIGNED NOT NULL FK` | Referensi `users.id` |
| `verification_code` | `VARCHAR(64) UNIQUE NOT NULL` | Kode unik pada QR Code tahap ini |
| `signed_sha256` | `CHAR(64) NOT NULL` | Hash SHA-256 PDF setelah stempel tahap ini di-flatten |
| `signature_algorithm` | `VARCHAR(30) NOT NULL` | Misal `Ed25519` |
| `digital_signature` | `TEXT NOT NULL` | Signature base64/hex dari payload kanonikal |
| `key_version` | `VARCHAR(20) NOT NULL` | Versi kunci kriptografi (memudahkan rotasi key) |
| `signed_at` | `DATETIME NOT NULL` | Waktu persetujuan tahap ini |

### 6.5 Tabel `approval_logs`
| Kolom | Tipe | Keterangan |
| :--- | :--- | :--- |
| `id` | `BIGINT UNSIGNED PK AUTO_INCREMENT` | ID log |
| `document_id` | `CHAR(36) NOT NULL FK` | Referensi `documents.id` |
| `actor_id` | `BIGINT UNSIGNED NULL FK` | Null jika aksi dilakukan cron sistem |
| `step_order` | `INT UNSIGNED NULL` | Tahap approval terkait (jika relevan) |
| `action` | `VARCHAR(40) NOT NULL` | `uploaded`, `viewed`, `downloaded`, `step_approved`, `approved`, `rejected`, `marked_pending_deletion`, `auto_deleted` |
| `note` | `TEXT NULL` | Keterangan tambahan |
| `ip_address` | `VARCHAR(45) NULL` | IPv4/IPv6 |
| `user_agent` | `VARCHAR(255) NULL` | Browser/client info |
| `created_at` | `DATETIME NOT NULL` | Timestamp |

---

## 7. Spesifikasi API (Ringkasan Endpoint)

Semua response JSON menyertakan format standar `{ "data": ..., "message": "...", "meta": { "server_time": "..." } }` agar frontend dapat menyinkronkan hitung mundur hari & jam secara akurat.

### 7.1 Auth & Manajemen User / Retensi (Super Admin)
| Method | Endpoint | Auth | Deskripsi |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/auth/login` | Publik | Login & mendapatkan JWT |
| `POST` | `/api/auth/logout` | JWT | Logout (hapus cookie / invalidate sesi) |
| `GET` | `/api/auth/me` | JWT | Info profil & role user saat ini |
| `PUT` | `/api/auth/credentials` | JWT | Ubah password atau set/ubah PIN approval pribadi |
| `GET` | `/api/users/approvers` | JWT | Daftar user aktif (`operational_manager` / `general_manager`) untuk dropdown pengirim saat upload |
| `GET` | `/api/admin/users` | `super_admin` | List seluruh akun karyawan |
| `POST` | `/api/admin/users` | `super_admin` | Buat akun baru + tetapkan role (`super_admin`, `general_manager`, `operational_manager`, `user`) |
| `PATCH` | `/api/admin/users/:id` | `super_admin` | Ubah role, aktif/nonaktifkan akun, atau reset password/PIN |
| `GET` | `/api/admin/retention-monitor` | `super_admin` | Pantau pemakaian disk `storage/pdfs/`, dokumen `pending_deletion` (hari 15–20), & dokumen `expired` (>=20 hari) |

### 7.2 Documents & Streaming
| Method | Endpoint | Auth | Deskripsi |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/documents` | JWT | Upload PDF (`multipart/form-data`: `file`, `title`, `description`, `om_approver_id`, `gm_approver_id` sesuai role pengirim) |
| `GET` | `/api/documents` | JWT | List dokumen aktif (`storage_status=active`, `?box=inbox\|sent\|expiring&status=&q=&page=1&limit=20`) + `user_expires_at` & `server_time` |
| `GET` | `/api/documents/:id` | JWT (Sender/Approver & `active`) | Detail metadata, daftar step approval, status signature, `user_expires_at`, & `approval_logs` |
| `GET` | `/api/documents/:id/stream` | JWT (Sender/Approver & `active`) | Stream PDF terproteksi untuk `PdfViewer` (menyajikan versi signed terbaru jika sudah ada tahap yang menyetujui) |
| `GET` | `/api/documents/:id/download` | JWT (Sender/Approver & `active`) | Download PDF sebagai attachment untuk backup lokal |

### 7.3 Approval & Verifikasi
| Method | Endpoint | Auth | Deskripsi |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/documents/:id/approve` | JWT (Approver Step Aktif & `active`) | Verifikasi PIN/Password, sign & flatten stempel QR tahap ini, update step & aktifkan tahap berikutnya/final |
| `POST` | `/api/documents/:id/reject` | JWT (Approver Step Aktif & `active`) | Tolak dokumen dengan `reason` wajib, ubah status step & `approval_status` ke `rejected` |
| `GET` | `/api/verify/:code` | Internal/Publik | Verifikasi QR Code: kembalikan metadata dokumen, rantai signature tiap tahap, & validitas kriptografi |
| `POST` | `/api/verify/file` | Internal/Publik | Upload file PDF untuk cek kecocokan SHA-256 terhadap `latest_signed_sha256` / `document_signatures.signed_sha256` di DB |

---

## 8. Persyaratan Frontend & UX (`frontend/`)

1. **Code-Splitting Wajib:** Halaman utama (`Login.tsx`, `Dashboard.tsx`, `DocumentDetail.tsx`, `Verify.tsx`, dan `AdminPanel.tsx` khusus Super Admin) dimuat dengan `React.lazy` + `Suspense`, dan `PdfViewer.tsx` (`pdf.js`/`react-pdf`) di-load terpisah agar bundle awal tetap sangat ringan.
2. **Komponen `RetentionCountdown.tsx` (Realtime Hari & Jam):**
   - Tampil tepat di bawah informasi judul/pengirim pada setiap item dokumen di Dashboard dan di bagian header/panel Detail Dokumen.
   - Menghitung selisih `user_expires_at - (Date.now() + serverTimeOffset)` menjadi format ringkas **Hari & Jam** menuju batas 15 hari (contoh: `14 hari 21 jam lagi` -> diperbarui otomatis tiap 1 menit tanpa request tambahan ke server).
   - Warna indikator adaptif: netral/abu (> 3 hari), kuning/oranye (<= 3 hari), merah (< 24 jam). Begitu menyentuh 0 hari 0 jam, item otomatis hilang setelah refresh/sinkronisasi karena `storage_status` berpindah menjadi `pending_deletion`.
3. **Halaman Dashboard (`Dashboard.tsx`):**
   - Kartu ringkasan: Menunggu Approval Saya (dengan badge angka), Terkirim (Proses Berjalan), Segera Hilang (<= 3 Hari), Selesai Disetujui.
   - Tab daftar dokumen aktif (`Masuk`, `Terkirim`, `Segera Hilang`) — menampilkan progres tahap approval baku (misal `Tahap 1/2: Menunggu Operational Manager`, `Tahap 2/2: Menunggu General Manager`) dan countdown hari & jam di bawahnya.
   - Tombol **Upload Dokumen Baru** dan tombol cepat **Download Backup**.
4. **Halaman Detail Dokumen (`DocumentDetail.tsx`):**
   - Panel kiri/utama: `PdfViewer.tsx` yang memuat PDF dari `/api/documents/:id/stream`.
   - Panel kanan: Metadata dokumen, komponen `RetentionCountdown` + tombol **Download Backup**, daftar tahap approval (`Step 1: Operational Manager`, `Step 2: General Manager`) beserta status & kode verifikasi masing-masing, timeline `approval_logs`, serta tombol **Approve** / **Reject** (hanya muncul bagi approver pada giliran aktif).
   - `SignModal.tsx`: Modal konfirmasi saat klik Approve (input PIN/Password, catatan opsional).
5. **Halaman Administrasi (`AdminPanel.tsx` — Khusus Super Admin):**
   - Menu ini hanya terlihat dan dapat diakses oleh role `super_admin`.
   - Tab **Manajemen User:** tabel akun, form tambah akun + pilihan role (`Super Admin`, `General Manager`, `Operational Manager`, `User`), toggle aktif/nonaktif, dan reset password/PIN.
   - Tab **Monitor Retensi (20 Hari):** menampilkan pemakaian disk storage, daftar dokumen yang berada di masa tenggang 5 hari (`pending_deletion`, hari 15–20), serta riwayat dokumen yang telah dihapus permanen (`expired`, >= 20 hari).
6. **Halaman Verifikasi QR (`Verify.tsx`):** Menampilkan status validasi tanda tangan per tahap secara jelas (Hijau: Valid & Terverifikasi, Merah: Tidak Ditemukan / Tidak Valid) beserta dropzone upload file PDF untuk pengecekan kecocokan hash SHA-256.

---

## 9. Persyaratan Non-Fungsional (NFR)

### 9.1 Performa & Resource Footprint (Target ~500 User)
- **Memori Backend Go:** Idle < 30 MB RAM; beban puncak (~50 concurrent user streaming/signing) < 256 MB RAM.
- **Waktu Respons API:** Endpoint metadata < 150 ms (p95); proses signing & flatten PDF (< 10 MB) < 2 detik.
- **Frontend Asset Size:** Initial bundle JS (gzipped, di luar `pdf.js` worker) < 150 KB.
- **Zero Node.js di Production:** Node.js hanya digunakan saat proses build CI/CD atau lokal.

### 9.2 Keamanan (Security)
- **Proteksi Direktori Storage:** `backend/storage/pdfs/` tidak pernah didaftarkan pada `e.Static(...)` Echo maupun `location` Nginx/Caddy.
- **Anti Path Traversal:** Path file dibangun dari UUID yang di-generate backend dan divalidasi berada di dalam base storage directory (`filepath.Clean` + prefix check).
- **Otorisasi Ketat:** Role `super_admin` diblokir oleh middleware/service agar tidak dapat memalsukan signature atau membuka stream PDF milik user lain.
- **Rate Limiting:** Diterapkan pada `/api/auth/login`, `/api/documents/:id/approve` (anti brute-force PIN/password), dan `/api/verify/*`.
- **Manajemen Secret:** JWT secret, DSN MySQL, dan Private Key Ed25519 disimpan di `.env` / file key permission `0600` di server dan **tidak pernah di-commit ke Git**.
- **HTTPS:** Di production on-premise, seluruh trafik melalui TLS/HTTPS (terminasi di Nginx/Caddy).

### 9.3 Reliabilitas & Operasional
- **Graceful Shutdown:** Server Go menangani sinyal `SIGINT`/`SIGTERM`, menghentikan scheduler cron dengan aman, menyelesaikan request aktif, lalu menutup koneksi MySQL.
- **Logging Terstruktur:** Log JSON ke `stdout` (dikelola `systemd`/journald) untuk audit eksekusi API dan cron retensi 15+5 hari.
- **Healthcheck:** Endpoint `GET /api/health` memeriksa koneksi MySQL dan keterbacaan folder storage.

---

## 10. Risiko & Mitigasi

| Risiko | Dampak | Mitigasi |
| :--- | :--- | :--- |
| PDF rusak atau terkunci password gagal di-flatten stempel | Proses Approve gagal di Step 1 atau Step 2 | Validasi PDF sejak upload (`pdfcpu validate`); tolak PDF terenkripsi password sejak awal. |
| Stempel visual & QR di-screenshot/copy lalu ditempel ke PDF palsu | Upaya pemalsuan dokumen | Keaslian dicek dengan hash `signed_sha256` & signature Ed25519 di `/verify`; modifikasi 1 byte langsung memicu status **Tidak Valid**. |
| User lupa backup sebelum hari ke-15 lalu dokumen hilang dari dashboard | Panik kehilangan file padahal belum lewat 20 hari | Countdown **hari & jam** tampil real-time di bawah dokumen sejak hari ke-0, dan file masih tersimpan selama 5 hari masa tenggang (`pending_deletion`) di server sebelum hapus permanen di hari ke-20. |
| Cron gagal jalan tepat di hari ke-15/20 karena server sempat mati | Dokumen telat pindah status atau telat dihapus | Query cron memakai kondisi `<= NOW()` (idempotent), dan endpoint API user juga wajib memfilter `user_expires_at > NOW()` agar dokumen > 15 hari langsung tidak tampil di user meski cron belum sempat jalan pada menit tersebut. |
| Jam perangkat user tidak sinkron sehingga countdown meleset | Tampilan sisa hari/jam salah | Backend menyertakan `server_time` di respons API sehingga frontend menghitung selisih berdasarkan waktu server. |

---

## 11. Rencana Fase Pengembangan (Roadmap)

### Fase 1 — MVP (Target Rilis Awal)
1. **Fondasi Monorepo & DB:** Inisialisasi Go Echo + **GORM** (`gorm.io/driver/mysql`), konfigurasi connection pool via `db.DB()`, definisi model & migrasi 5 tabel (`users`, `documents`, `document_approval_steps`, `document_signatures`, `approval_logs`), setup React + Vite + proxy `/api`.
2. **Auth & Panel Super Admin:** Login JWT, middleware proteksi route & RBAC (`super_admin`, `general_manager`, `operational_manager`, `user`), seeding akun `super_admin` awal, dan `AdminPanel.tsx`.
3. **Upload, Protected Streaming & Realtime Countdown:** Upload PDF dengan validasi ketat, simpan ke `backend/storage/pdfs/`, `PdfViewer.tsx` + streaming terproteksi, download backup, dan komponen `RetentionCountdown.tsx` (Hari & Jam menuju 15 hari).
4. **Approval Baku & Cryptographic Signing Per Tahap:** Rute baku (`User -> Operational Manager -> General Manager`), `SignModal.tsx` (verifikasi PIN/Password), hashing SHA-256 berantai, tanda tangan Ed25519, flatten stempel visual + QR Code di setiap tahap approval, dan halaman `/verify`.
5. **Retention Scheduler 15+5 Hari:** Cron `robfig/cron` untuk transisi hari ke-15 (`storage_status = 'pending_deletion'`, hilang dari user) dan penghapusan fisik di hari ke-20 (`os.Remove` + `storage_status = 'expired'`).
6. **Build & Deployment On-Premise:** Konfigurasi `systemd`, Nginx/Caddy (atau `//go:embed`), HTTPS, dan uji fungsional.

### Fase 2 — Peningkatan Pasca-MVP (Opsional)
- **Aturan Routing Fleksibel (Setelah Arahan Atasan):** Opsi rute custom per departemen/jenis dokumen di luar rute baku sementara.
- **Pemulihan Darurat Masa Tenggang (Grace Restore):** Opsional tombol di panel Super Admin untuk memulihkan/memperpanjang dokumen yang masih berada di masa tenggang 5 hari (`pending_deletion`).
- **Integrasi LDAP / Active Directory:** Single Sign-On dengan akun domain perusahaan jika diperlukan.

---

## 12. Kriteria Penerimaan (Acceptance Criteria / Definition of Done)

- [ ] Hanya `super_admin` yang dapat membuat akun baru dan menetapkan role (`super_admin`, `general_manager`, `operational_manager`, `user`); tidak ada endpoint registrasi publik.
- [ ] User tidak dapat mengakses file PDF melalui URL statis maupun `/api/documents/:id/stream` tanpa JWT sah, status sebagai pengirim/approver terdaftar, dan `storage_status == 'active'` (<= 15 hari).
- [ ] Upload file non-PDF (termasuk file lain yang di-rename menjadi `.pdf`) atau PDF ber-password ditolak oleh backend.
- [ ] Alur baku berjalan berurutan (`User` -> `Operational Manager` -> `General Manager`): GM tidak dapat melakukan approve sebelum OM menyelesaikan tahap 1.
- [ ] Setiap tahap approval (`Operational Manager` dan `General Manager`) membubuhkan stempel visual + QR Code ter-flatten yang unik pada PDF serta memerlukan konfirmasi PIN/Password yang benar.
- [ ] Scan QR Code menampilkan data verifikasi rantai approval yang valid; jika file PDF hasil signing diubah isinya (atau stempel di-screenshot/disalin ke file lain), pengecekan integritas file (`/api/verify/file`) melaporkan **Tidak Valid**.
- [ ] Setiap dokumen aktif menampilkan hitung mundur real-time menuju batas 15 hari dalam format **Hari & Jam** berdasarkan waktu server.
- [ ] Pada hari ke-15, dokumen otomatis hilang dari daftar & akses user (`storage_status = 'pending_deletion'`), file fisik masih aman di server hingga hari ke-20, dan pada hari ke-20 cron menghapus file fisik dari `backend/storage/pdfs/` (`os.Remove`) lalu memperbarui `storage_status = 'expired'` tanpa menghapus metadata maupun audit log.
- [ ] Aplikasi berjalan di Ubuntu tanpa runtime Node.js, menggunakan **GORM** dengan connection pool MySQL (`db.DB()`) yang terkonfigurasi, dan lolos uji seluruh skenario utama.
