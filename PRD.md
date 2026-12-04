# Product Requirements Document (PRD): `internal-doc`

| Metadata | Detail |
| :--- | :--- |
| **Nama Produk** | `internal-doc` |
| **Versi Dokumen** | 1.0 (MVP) |
| **Status** | Draft — Siap Review |
| **Target Lingkungan** | On-Premise Ubuntu Server (Private Repo) |
| **Target Pengguna** | Hingga ~500 pengguna internal aktif |
| **Arsitektur** | Monorepo (`backend/` Go + Echo, `frontend/` React + Vite TS SPA) |

---

## 1. Ringkasan Eksekutif & Latar Belakang

Organisasi membutuhkan aplikasi web internal untuk membaca dokumen PDF, mengirim permintaan persetujuan (*approval*) antar akun karyawan, membubuhkan tanda tangan terverifikasi anti-pemalsuan, serta mengelola retensi file secara otomatis agar kapasitas penyimpanan server on-premise tetap terjaga.

Solusi harus dirancang **sangat ringan terhadap resource server** (CPU & RAM rendah, **tanpa runtime Node.js di production**), memanfaatkan instance **MySQL** yang sudah tersedia di server, dan memastikan tidak ada file PDF yang terekspos secara publik.

### 1.1 Tujuan Utama (Goals)
1. **Sentralisasi Approval PDF:** Menggantikan proses kirim PDF manual (chat/email) dengan alur permintaan *Approve/Reject* yang terlacak jelas antar akun internal.
2. **Keamanan & Integritas Dokumen:** Melindungi akses baca PDF berbasis hak akses (hanya pengirim & penerima terkait) serta memastikan tanda tangan tidak bisa disalin (*copy-paste*) atau dipalsukan ke dokumen lain.
3. **Efisiensi Storage Otomatis:** Mencegah disk penuh melalui kebijakan retensi otomatis dengan peringatan backup 15 hari sebelum penghapusan fisik file.
4. **Footprint Server Minimalis:** Backend dikompilasi menjadi *single binary* Go dan frontend disajikan sebagai file statis (via Nginx/Caddy atau `//go:embed`).

### 1.2 Batasan Ruang Lingkup (Non-Goals pada MVP)
- **Bukan PDF Editor:** Tidak mendukung pengeditan teks/halaman PDF seperti Nitro Pro atau Adobe Acrobat.
- **Tidak menyimpan file di MySQL:** File PDF tidak boleh disimpan sebagai `BLOB` di database.
- **Bukan publik/eksternal:** Tidak dirancang untuk tanda tangan eksternal (non-karyawan) atau sertifikat CA publik (PSrE/BSSN) pada fase MVP.
- **Tidak ada real-time collaborative editing** atau chat internal.

---

## 2. Profil Pengguna & Hak Akses (RBAC)

| Role | Deskripsi | Hak Akses Utama |
| :--- | :--- | :--- |
| **User (Karyawan)** | Pengguna standar (pengirim & penyetuju dokumen) | Login/Logout, upload PDF, kirim permintaan approval ke user lain, baca PDF yang dikirim/diterima, Approve (dengan verifikasi PIN/Password) atau Reject, unduh dokumen untuk backup sebelum kedaluwarsa, lihat notifikasi & halaman verifikasi QR. |
| **Admin** | Administrator IT / pengelola sistem internal | Seluruh hak akses User + manajemen akun (buat/nonaktifkan akun, reset password/PIN), melihat status penyimpanan disk & log cron retention, konfigurasi default masa aktif dokumen (opsional). *Catatan: Admin tetap tidak bisa memalsukan TTD atas nama user lain.* |

> **Aturan Akses Dokumen:** Hanya **Pengirim (`sender_id`)** dan **Penerima/Approver (`approver_id`)** yang terdaftar pada dokumen tersebut yang berhak membuka metadata maupun men-stream file PDF (`GET /api/documents/:id/stream`).

---

## 3. Alur Bisnis Utama (Core User Flows)

```mermaid
flowchart TD
    A["Pengirim Upload PDF & Pilih Penerima"] --> B["Validasi File (MIME, Magic Bytes, Max Size)"]
    B --> C["Simpan File Privat di backend/storage/pdfs/ + Hitung SHA-256 Awal"]
    C --> D["Status Dokumen: pending"]
    D --> E["Penerima Membuka Dashboard & Membaca PDF via Stream API"]
    E --> F{"Keputusan Penerima"}
    F -- "Reject (+ Alasan)" --> G["Status: rejected & Catat Audit Log"]
    F -- "Approve (Konfirmasi PIN/Password)" --> H["Generate Signature Kriptografi + Flatten Stempel & QR ke PDF"]
    H --> I["Hitung SHA-256 Final, Simpan File Signed, Status: approved"]
    G --> J["Siklus Retensi Berjalan"]
    I --> J
    J --> K["Cron Harian: Sisa 15 Hari -> Kirim Notice Backup"]
    K --> L["Cron Harian: Sisa 0 Hari -> os.Remove File Fisik & Status: expired"]
```

---

## 4. Persyaratan Fungsional (Functional Requirements)

### 4.1 Autentikasi & Manajemen Akun (`FR-AUTH`)
- **FR-AUTH-01 (Login):** User masuk menggunakan `email` atau `username` dan `password` (`POST /api/auth/login`). Password wajib di-hash dengan `bcrypt` (cost >= 10) atau `argon2id`.
- **FR-AUTH-02 (Session/Token):** Menggunakan **JWT** (disarankan disimpan di `HttpOnly; SameSite=Lax; Secure` cookie atau `Authorization: Bearer <token>` dengan *expiration* jelas, misal 8–24 jam).
- **FR-AUTH-03 (Proteksi Route):** Seluruh endpoint `/api/*` selain `/api/auth/login` dan `/api/verify/:code` wajib melewati middleware JWT (`internal/middleware/jwt.go`).
- **FR-AUTH-04 (Registrasi / Provisioning):**
  - Endpoint `POST /api/auth/register` (dapat dibatasi hanya untuk Admin atau diaktifkan via flag konfigurasi `.env` agar akun internal tetap terkontrol).
  - User memiliki **Approval PIN** (6 digit, di-hash di DB) atau menggunakan ulang **Password akun** saat melakukan aksi *Approve* dokumen.
- **FR-AUTH-05 (Logout & Profil):** User dapat logout (`POST /api/auth/logout`) dan mengganti password/PIN sendiri (`PUT /api/auth/password`).

### 4.2 Unggah & Manajemen Dokumen (`FR-DOC`)
- **FR-DOC-01 (Upload PDF):** User dapat mengunggah file PDF beserta judul dokumen, deskripsi/catatan opsional, dan memilih user penerima (*approver*) dari daftar akun aktif.
- **FR-DOC-02 (Validasi File Ketat):**
  - Hanya menerima file dengan ekstensi `.pdf`, `Content-Type: application/pdf`, dan pemeriksaan *magic bytes* (`%PDF-`).
  - Batas ukuran file default: **maksimal 20 MB** (dapat dikonfigurasi di `.env`, misal `MAX_UPLOAD_MB=20`).
- **FR-DOC-03 (Penyimpanan Privat & Aman):**
  - File disimpan di `backend/storage/pdfs/` (di luar static web root, di-ignore Git).
  - Nama file fisik di disk wajib di-generate menggunakan UUID/ULID (misal `2026/12/<uuid>.pdf`) untuk mencegah *path traversal* dan tabrakan nama file; nama asli file disimpan di MySQL.
- **FR-DOC-04 (Streaming PDF Terproteksi):**
  - Endpoint `GET /api/documents/:id/stream` memvalidasi JWT, mengecek apakah `user_id` adalah pengirim atau penerima dokumen, serta mengecek status belum `expired`.
  - Menggunakan streaming langsung dari disk (`http.ServeContent` / `c.File` / chunked streaming) agar mendukung HTTP `Range` request untuk `pdf.js` tanpa memuat seluruh file ke memori RAM secara bersamaan.
  - Header keamanan: `Content-Type: application/pdf`, `Content-Disposition: inline; filename="..."`, `Cache-Control: private, no-store`, `X-Content-Type-Options: nosniff`.
- **FR-DOC-05 (Unduh Backup):** Pengirim dan penerima dapat mengunduh file PDF (original atau versi sudah ditandatangani) melalui `GET /api/documents/:id/download` selama status belum `expired`, untuk keperluan backup lokal.
- **FR-DOC-06 (Daftar & Pencarian Dokumen):** Dashboard menampilkan daftar dokumen dengan filter:
  - **Masuk (Inbox):** Dokumen yang menunggu approval atau pernah diproses oleh user.
  - **Terkirim (Sent):** Dokumen yang diunggah oleh user.
  - **Segera Kedaluwarsa:** Dokumen dengan sisa masa aktif <= 15 hari.
  - **Riwayat / Expired:** Metadata dokumen yang file fisiknya sudah dihapus.
  - Mendukung pagination, pencarian berdasarkan judul/nomor dokumen, dan filter status (`pending`, `approved`, `rejected`, `expired`).

### 4.3 Alur Approval Antar Akun (`FR-APR`)
- **FR-APR-01 (Kirim Permintaan Approval):** Saat dokumen diunggah dan dikirim ke penerima, status awal adalah `pending` dan sistem membuat notifikasi untuk penerima.
- **FR-APR-02 (Proses Approve):**
  - Hanya penerima yang ditunjuk yang dapat menekan tombol **Approve** saat status masih `pending`.
  - Memunculkan `SignModal` yang meminta input konfirmasi **Password atau PIN** user + catatan approval opsional.
  - Jika verifikasi kredensial cocok, sistem memicu `SignerService` untuk menandatangani PDF, menyimpan file hasil signing, mengubah status menjadi `approved`, dan mencatat log di `approval_logs`.
- **FR-APR-03 (Proses Reject):**
  - Penerima dapat menekan tombol **Reject** dengan **wajib mengisi alasan penolakan**.
  - Status berubah menjadi `rejected`, file fisik tetap tersimpan hingga masa retensi habis (agar pengirim dapat mengecek ulang), dan notifikasi dikirim ke pengirim.
- **FR-APR-04 (Audit Trail):** Setiap aksi (`uploaded`, `viewed`, `approved`, `rejected`, `downloaded`, `notice_15d_sent`, `expired_deleted`) tercatat di tabel log lengkap dengan `actor_id`, `timestamp`, `ip_address`, dan `user_agent`.

### 4.4 Tanda Tangan Terenkripsi & Anti-Pemalsuan (`FR-SIGN`)
- **FR-SIGN-01 (Hashing Dokumen Awal):** Saat dokumen diunggah, backend menghitung `original_sha256` dari konten byte PDF asli.
- **FR-SIGN-02 (Kriptografi Signature):** Saat di-approve, backend membuat payload kanonikal berisi:
  `document_id | original_sha256 | signer_id | signer_name | signed_at_utc | verification_code`
  Payload tersebut ditandatangani menggunakan kunci privat server (**Ed25519** atau **RSA-PSS/ECDSA** yang disimpan aman di server, bukan di repo Git) sehingga menghasilkan `digital_signature`.
- **FR-SIGN-03 (Flattened Visual Stamp + QR Code):**
  - Backend (via library Go PDF seperti `pdfcpu` / `unidoc` / `gofpdf` + `go-qrcode`) membubuhkan stempel visual ter-flatten pada halaman terakhir (atau area footer yang ditentukan) berisi:
    - Nama Penyetuju, Jabatan/Departemen, Tanggal & Waktu (WIB/UTC), dan ID Verifikasi singkat.
    - **QR Code** yang mengarah ke URL verifikasi internal: `https://<domain-internal>/verify/<verification_code>`.
  - Setelah stempel & QR di-flatten ke PDF, backend menghitung `signed_sha256` dari file PDF final dan menyimpannya di MySQL.
- **FR-SIGN-04 (Anti Copy-Paste & Verifikasi Keaslian):**
  - Halaman/endpoint verifikasi (`GET /api/verify/:code` & `POST /api/verify/file`) memungkinkan siapapun di jaringan internal mengecek keaslian dokumen dengan:
    1. **Scan QR Code:** Menampilkan metadata resmi dari DB (Judul Dokumen, Pengirim, Penyetuju, Waktu Approval, Status Validitas kriptografi, dan potongan hash `signed_sha256`).
    2. **Upload Cek Integritas File:** User dapat mengunggah file PDF yang dicurigai; backend menghitung SHA-256 file tersebut dan mencocokkannya dengan `signed_sha256` di database. Jika stempel/QR disalin ke PDF lain atau isi PDF diubah 1 byte saja, hash tidak akan cocok dan sistem menyatakan **"TIDAK VALID / TERINDIKASI DIMODIFIKASI"**.

### 4.5 Kebijakan Retensi, Notice 15 Hari & Auto-Hapus (`FR-RET`)
- **FR-RET-01 (Masa Aktif Dokumen):** Setiap dokumen memiliki tanggal kedaluwarsa `expires_at` (dihitung dari `created_at + RETENTION_DAYS`, misal default 90 hari atau 180 hari, dikonfigurasi melalui `.env`).
- **FR-RET-02 (Scheduler Harian):** Menggunakan `robfig/cron` di dalam binary Go (`internal/services/scheduler.go`), berjalan otomatis setiap hari (misal pukul `01:00` WIB).
- **FR-RET-03 (Notice Backup Sisa 15 Hari):**
  - Cron mencari dokumen aktif (`status != 'expired'`, `file_deleted_at IS NULL`, `notice_15d_sent_at IS NULL`) dengan `expires_at <= NOW() + INTERVAL 15 DAY` dan `expires_at > NOW()`.
  - Sistem membuat notifikasi in-app (`notifications`) untuk **pengirim dan penerima** berisi peringatan bahwa file akan terhapus otomatis dalam <= 15 hari beserta tautan cepat untuk backup/download.
  - Opsional (jika SMTP internal dikonfigurasi di `.env`): kirim email pengingat backup.
  - Mengisi `notice_15d_sent_at = NOW()` agar notifikasi tidak terkirim berulang kali.
- **FR-RET-04 (Auto-Delete Masa Aktif Habis / 0 Hari):**
  - Cron mencari dokumen dengan `expires_at <= NOW()` dan `file_deleted_at IS NULL`.
  - Menghapus file fisik (versi original maupun signed jika disimpan terpisah) dari `backend/storage/pdfs/` menggunakan `os.Remove`.
  - Jika file sudah tidak ada (`os.IsNotExist`), tetap lanjutkan update status dengan aman (*idempotent*).
  - Memperbarui record di MySQL: `status = 'expired'`, `file_deleted_at = NOW()`. Metadata dokumen, tanda tangan kriptografi, dan `approval_logs` **tetap dipertahankan** di MySQL untuk keperluan audit & verifikasi historis.
- **FR-RET-05 (Banner Peringatan di UI):** Pada Dashboard dan Document Detail, dokumen dengan sisa masa aktif <= 15 hari menampilkan badge/banner peringatan warna kuning/merah dengan hitungan mundur hari dan tombol **Download Backup**.

---

## 5. Arsitektur Teknis & Desain Sistem

### 5.1 Arsitektur Deployment (Ringan Tanpa Node.js di Production)
- **Build Time (CI / Mesin Dev):** Frontend React + Vite di-build (`npm run build`) menghasilkan folder statis `dist/`.
- **Runtime (Ubuntu Server):**
  - **Opsi A (Disarankan):** Nginx/Caddy melayani file statis `frontend/dist/` (dengan gzip/brotli + cache header untuk aset hashed) dan reverse-proxy `/api/*` ke binary Go (`127.0.0.1:8080`).
  - **Opsi B (Single Binary):** File `frontend/dist/` di-embed langsung ke dalam binary Go via `//go:embed`, cukup menjalankan 1 service `systemd`.
- **Database:** Menggunakan service MySQL (Engine **InnoDB**, charset `utf8mb4`) yang sudah berjalan di server dengan database/schema terpisah (misal `internal_doc`).

### 5.2 Konfigurasi MySQL Connection Pool (Wajib di Go)
Di `backend/internal/config/`, koneksi `*sql.DB` (baik via `database/sql` + `go-sql-driver/mysql` maupun GORM) wajib mengatur connection pool agar tidak membebani server MySQL bersama:
```go
db.SetMaxOpenConns(25)                 // Sesuaikan dengan kuota koneksi DB shared
db.SetMaxIdleConns(10)                 // Menjaga koneksi hangat tetap efisien
db.SetConnMaxLifetime(5 * time.Minute) // Mencegah stale connection
db.SetConnMaxIdleTime(2 * time.Minute)
```

---

## 6. Desain Database (MySQL — InnoDB)

```mermaid
erDiagram
    users ||--o{ documents : "uploads (sender_id)"
    users ||--o{ documents : "approves (approver_id)"
    documents ||--o{ approval_logs : "has"
    users ||--o{ approval_logs : "performs"
    documents ||--o| document_signatures : "has"
    users ||--o{ notifications : "receives"
    documents ||--o{ notifications : "relates to"
```

### 6.1 Tabel `users`
| Kolom | Tipe | Keterangan |
| :--- | :--- | :--- |
| `id` | `BIGINT UNSIGNED PK AUTO_INCREMENT` | ID internal user |
| `employee_code` | `VARCHAR(50) UNIQUE` | NIP / kode karyawan (opsional) |
| `full_name` | `VARCHAR(120) NOT NULL` | Nama lengkap (tampil di stempel TTD) |
| `email` | `VARCHAR(150) UNIQUE NOT NULL` | Email login |
| `department` | `VARCHAR(100)` | Divisi/jabatan (tampil di stempel TTD) |
| `password_hash` | `VARCHAR(255) NOT NULL` | Hash bcrypt/argon2 |
| `pin_hash` | `VARCHAR(255) NULL` | Hash PIN approval (opsional jika pakai PIN terpisah) |
| `role` | `ENUM('user','admin') DEFAULT 'user'` | Role pengguna |
| `is_active` | `BOOLEAN DEFAULT TRUE` | Status aktif akun |
| `created_at`, `updated_at` | `DATETIME NOT NULL` | Timestamp |

### 6.2 Tabel `documents`
| Kolom | Tipe | Keterangan |
| :--- | :--- | :--- |
| `id` | `CHAR(36) PK` | UUID dokumen (aman untuk URL API) |
| `title` | `VARCHAR(200) NOT NULL` | Judul dokumen |
| `description` | `TEXT NULL` | Catatan dari pengirim |
| `original_filename` | `VARCHAR(255) NOT NULL` | Nama file asli |
| `storage_path` | `VARCHAR(255) NOT NULL` | Path relatif di `backend/storage/pdfs/` |
| `signed_storage_path` | `VARCHAR(255) NULL` | Path relatif PDF yang sudah di-flatten TTD + QR |
| `file_size_bytes` | `BIGINT UNSIGNED NOT NULL` | Ukuran file |
| `original_sha256` | `CHAR(64) NOT NULL` | Hash SHA-256 PDF saat upload |
| `sender_id` | `BIGINT UNSIGNED NOT NULL FK` | Referensi `users.id` |
| `approver_id` | `BIGINT UNSIGNED NOT NULL FK` | Referensi `users.id` |
| `status` | `ENUM('pending','approved','rejected','expired') NOT NULL DEFAULT 'pending'` | Status dokumen |
| `rejection_reason` | `TEXT NULL` | Alasan jika ditolak |
| `expires_at` | `DATETIME NOT NULL` | Jadwal auto-hapus |
| `notice_15d_sent_at` | `DATETIME NULL` | Waktu peringatan 15 hari dikirim |
| `file_deleted_at` | `DATETIME NULL` | Waktu file fisik dihapus dari disk |
| `created_at`, `updated_at` | `DATETIME NOT NULL` | Timestamp |

*Index penting:* `idx_docs_sender_status (sender_id, status)`, `idx_docs_approver_status (approver_id, status)`, `idx_docs_retention (status, expires_at, file_deleted_at)`.

### 6.3 Tabel `document_signatures`
| Kolom | Tipe | Keterangan |
| :--- | :--- | :--- |
| `id` | `BIGINT UNSIGNED PK AUTO_INCREMENT` | ID signature |
| `document_id` | `CHAR(36) UNIQUE NOT NULL FK` | Referensi `documents.id` |
| `signer_id` | `BIGINT UNSIGNED NOT NULL FK` | Referensi `users.id` |
| `verification_code` | `VARCHAR(64) UNIQUE NOT NULL` | Kode unik yang ditanam di QR Code |
| `signed_sha256` | `CHAR(64) NOT NULL` | Hash SHA-256 file PDF final (setelah flatten stempel) |
| `signature_algorithm` | `VARCHAR(30) NOT NULL` | Misal `Ed25519` |
| `digital_signature` | `TEXT NOT NULL` | Signature base64/hex dari payload kanonikal |
| `key_version` | `VARCHAR(20) NOT NULL` | Versi kunci kriptografi (memudahkan rotasi key) |
| `signed_at` | `DATETIME NOT NULL` | Waktu persetujuan |

### 6.4 Tabel `approval_logs`
| Kolom | Tipe | Keterangan |
| :--- | :--- | :--- |
| `id` | `BIGINT UNSIGNED PK AUTO_INCREMENT` | ID log |
| `document_id` | `CHAR(36) NOT NULL FK` | Referensi `documents.id` |
| `actor_id` | `BIGINT UNSIGNED NULL FK` | Null jika aksi dilakukan sistem (cron) |
| `action` | `VARCHAR(40) NOT NULL` | `uploaded`, `viewed`, `downloaded`, `approved`, `rejected`, `notice_15d`, `auto_deleted` |
| `note` | `TEXT NULL` | Keterangan tambahan |
| `ip_address` | `VARCHAR(45) NULL` | IPv4/IPv6 |
| `user_agent` | `VARCHAR(255) NULL` | Browser/client info |
| `created_at` | `DATETIME NOT NULL` | Timestamp |

### 6.5 Tabel `notifications`
| Kolom | Tipe | Keterangan |
| :--- | :--- | :--- |
| `id` | `BIGINT UNSIGNED PK AUTO_INCREMENT` | ID notifikasi |
| `user_id` | `BIGINT UNSIGNED NOT NULL FK` | Penerima notifikasi |
| `document_id` | `CHAR(36) NULL FK` | Referensi dokumen terkait |
| `type` | `ENUM('approval_request','approved','rejected','expiry_notice_15d','expired') NOT NULL` | Jenis notifikasi |
| `title` | `VARCHAR(160) NOT NULL` | Judul singkat |
| `message` | `TEXT NOT NULL` | Isi pesan notifikasi |
| `is_read` | `BOOLEAN DEFAULT FALSE` | Status dibaca |
| `created_at` | `DATETIME NOT NULL` | Timestamp |

---

## 7. Spesifikasi API (Ringkasan Endpoint)

Semua response menggunakan format JSON standar: `{ "data": ..., "message": "...", "meta": ... }` (kecuali endpoint stream/download PDF).

### 7.1 Auth & Users
| Method | Endpoint | Auth | Deskripsi |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/auth/login` | Publik | Login & mendapatkan JWT |
| `POST` | `/api/auth/logout` | JWT | Logout (hapus cookie / revoke) |
| `GET` | `/api/auth/me` | JWT | Info profil user saat ini |
| `POST` | `/api/auth/register` | Admin | Buat akun user internal baru |
| `PUT` | `/api/auth/credentials` | JWT | Ubah password atau set/ubah PIN approval |
| `GET` | `/api/users` | JWT | Daftar user aktif (`id`, `full_name`, `department`, `email`) untuk dropdown penerima |

### 7.2 Documents & Streaming
| Method | Endpoint | Auth | Deskripsi |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/documents` | JWT | Upload PDF (`multipart/form-data`: `file`, `title`, `description`, `approver_id`) |
| `GET` | `/api/documents` | JWT | List dokumen dengan query `?box=inbox\|sent\|expiring\|expired&status=&q=&page=1&limit=20` |
| `GET` | `/api/documents/:id` | JWT (Owner/Approver) | Detail metadata dokumen, status signature, sisa hari aktif, & `approval_logs` |
| `GET` | `/api/documents/:id/stream` | JWT (Owner/Approver) | Stream PDF terproteksi untuk `PdfViewer` (menyajikan versi signed jika sudah `approved`) |
| `GET` | `/api/documents/:id/download` | JWT (Owner/Approver) | Download PDF sebagai attachment untuk backup lokal |

### 7.3 Approval, Verifikasi & Notifikasi
| Method | Endpoint | Auth | Deskripsi |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/documents/:id/approve` | JWT (Approver) | Verifikasi PIN/Password, sign PDF, ubah status ke `approved` |
| `POST` | `/api/documents/:id/reject` | JWT (Approver) | Tolak dokumen dengan `reason` wajib, ubah status ke `rejected` |
| `GET` | `/api/verify/:code` | Internal/Publik | Verifikasi QR Code: kembalikan metadata tanda tangan & status integritas kriptografi |
| `POST` | `/api/verify/file` | Internal/Publik | Upload file PDF untuk cek kecocokan `signed_sha256` dengan database |
| `GET` | `/api/notifications` | JWT | Ambil daftar notifikasi & jumlah belum dibaca |
| `PATCH` | `/api/notifications/:id/read` | JWT | Tandai notifikasi sudah dibaca |

---

## 8. Persyaratan Frontend & UX (`frontend/`)

1. **Code-Splitting Wajib:** Halaman utama (`Login.tsx`, `Dashboard.tsx`, `DocumentDetail.tsx`, `Verify.tsx`) dimuat dengan `React.lazy` + `Suspense`, dan `PdfViewer.tsx` (berisi `pdf.js`/`react-pdf`) di-load secara terpisah agar bundle awal login & dashboard tetap sangat kecil.
2. **Halaman Login (`Login.tsx`):** Form email & password sederhana, pesan error jelas, auto-redirect ke dashboard jika sesi valid.
3. **Halaman Dashboard (`Dashboard.tsx`):**
   - Ringkasan kartu statistik: Menunggu Approval Saya, Terkirim (Pending), Segera Kedaluwarsa (<= 15 Hari), Total Disetujui.
   - Tabel/daftar dokumen dengan tab (`Masuk`, `Terkirim`, `Segera Kedaluwarsa`, `Expired`), status badge berwarna, indikator sisa hari aktif, serta tombol **Upload Dokumen Baru**.
   - Ikon lonceng notifikasi di header (menampilkan notice permintaan approval & peringatan backup 15 hari).
4. **Halaman Detail Dokumen (`DocumentDetail.tsx`):**
   - Panel kiri/utama: `PdfViewer.tsx` (zoom in/out, navigasi halaman, indikator loading) yang mengambil PDF dari `/api/documents/:id/stream`. Jika status `expired`, tampilkan pesan bahwa file fisik telah dihapus otomatis sesuai kebijakan retensi beserta riwayat approval yang tetap tersimpan.
   - Panel kanan: Metadata dokumen, info pengirim & penerima, banner peringatan jika sisa <= 15 hari + tombol **Download Backup**, timeline `approval_logs`, dan tombol **Approve** / **Reject** (hanya muncul bagi approver saat status `pending`).
   - `SignModal.tsx`: Modal konfirmasi saat klik Approve (input PIN/Password, catatan opsional, peringatan bahwa tindakan bersifat final dan terenkripsi).
5. **Halaman Verifikasi QR (`Verify.tsx`):** Menampilkan status validasi tanda tangan secara jelas (Hijau: Valid & Terverifikasi, Merah: Tidak Ditemukan / Tidak Valid) serta dropzone opsional untuk mengunggah file PDF guna mencocokkan hash SHA-256.

---

## 9. Persyaratan Non-Fungsional (NFR)

### 9.1 Performa & Resource Footprint (Target ~500 User)
- **Memori Backend Go:** Idle < 30 MB RAM; saat beban puncak (~50 concurrent user streaming/signing) < 256 MB RAM.
- **Waktu Respons API:** Endpoint metadata < 150 ms (p95); proses signing & flatten PDF (< 10 MB) < 2 detik.
- **Frontend Asset Size:** Initial bundle JS (gzipped, di luar `pdf.js` worker) < 150 KB.
- **Zero Node.js di Production:** Node.js hanya digunakan saat proses build CI/CD atau lokal.

### 9.2 Keamanan (Security)
- **Proteksi Direktori Storage:** `backend/storage/pdfs/` tidak pernah didaftarkan pada `e.Static(...)` Echo maupun `location` Nginx/Caddy.
- **Anti Path Traversal:** Semua path file dibangun dari UUID yang di-generate backend dan divalidasi berada di dalam base storage directory (`filepath.Clean` + prefix check).
- **Rate Limiting:** Terapkan rate limit pada `/api/auth/login`, `/api/documents/:id/approve` (anti brute-force PIN/password), dan `/api/verify/*`.
- **Manajemen Secret:** JWT secret, DSN MySQL, dan Private Key Ed25519 untuk signing disimpan di `.env` / file key permission `0600` di server dan **tidak pernah di-commit ke Git**.
- **HTTPS:** Di production on-premise, seluruh trafik wajib melalui TLS/HTTPS (terminasi di Nginx/Caddy).

### 9.3 Reliabilitas & Operasional
- **Graceful Shutdown:** Server Go menangani sinyal `SIGINT`/`SIGTERM`, menghentikan scheduler cron dengan aman, menyelesaikan request aktif, lalu menutup koneksi MySQL.
- **Logging Terstruktur:** Log JSON ke `stdout` (dikelola `systemd`/journald) untuk memudahkan pemantauan error API dan hasil eksekusi cron harian.
- **Monitoring Disk:** Tersedia endpoint healthcheck (`GET /api/health`) yang memeriksa koneksi MySQL dan keterbacaan folder storage.

---

## 10. Risiko & Mitigasi

| Risiko | Dampak | Mitigasi |
| :--- | :--- | :--- |
| PDF rusak, terenkripsi password, atau versi PDF tidak standar gagal di-flatten stempel | Proses Approve gagal | Validasi struktur PDF sejak tahap upload (`pdfcpu validate`); berikan pesan error informatif agar pengirim mengunggah PDF standar tanpa proteksi password. |
| Stempel visual & QR di-screenshot lalu ditempel ke PDF palsu | Pemalsuan dokumen | Verifikasi tidak hanya mengandalkan visual; sistem menyediakan cek hash `signed_sha256` dan verifikasi signature kriptografi di halaman `/verify`. |
| Cron gagal berjalan karena server sempat mati di jam eksekusi | File expired tidak terhapus atau notice terlambat | Query cron menggunakan kondisi `<=` (bukan `=`), sehingga ketika cron berjalan pada hari berikutnya atau saat startup opsional, dokumen yang terlewat tetap diproses secara idempotent. |
| Pengirim/penerima lupa backup sebelum file terhapus | Kehilangan dokumen | Banner mencolok di UI sejak H-15, notifikasi in-app (dan email opsional), serta tombol Download Backup satu klik. |
| Disk server penuh akibat upload besar berulang | Gangguan layanan | Batas ukuran file per upload (20 MB), validasi ruang disk minimum sebelum menerima upload, dan kebijakan auto-delete harian. |

---

## 11. Rencana Fase Pengembangan (Roadmap)

### Fase 1 — MVP (Target Rilis Awal)
1. **Fondasi Monorepo & DB:** Inisialisasi Go Echo, koneksi MySQL + connection pool, migrasi skema tabel, setup React + Vite + proxy `/api`.
2. **Auth & User Management:** Login JWT, middleware proteksi route, seeding Admin & endpoint manajemen user dasar.
3. **Upload & Protected Streaming:** Upload PDF dengan validasi ketat, simpan ke `backend/storage/pdfs/`, `PdfViewer.tsx` + streaming terproteksi + download backup.
4. **Approval & Cryptographic Signing:** Alur Approve/Reject, `SignModal.tsx` (verifikasi PIN/Password), hashing SHA-256, tanda tangan Ed25519, flatten stempel visual + QR Code, dan halaman `/verify`.
5. **Retention Scheduler & Notifikasi:** Cron harian `robfig/cron` untuk notice H-15 & auto-delete H-0, serta panel notifikasi in-app.
6. **Build & Deployment On-Premise:** Konfigurasi `systemd`, Nginx/Caddy (atau `//go:embed`), HTTPS, dan uji beban ringan.

### Fase 2 — Peningkatan Pasca-MVP (Opsional)
- **Multi-Stage / Sequential Approval:** Dokumen melewati lebih dari 1 approver secara berurutan (misal Staff -> Manager -> Direktur).
- **Integrasi SMTP / Notifikasi Eksternal:** Kirim email otomatis atau webhook (Mattermost/Teams/WhatsApp internal) untuk permintaan approval dan peringatan backup H-15.
- **Integrasi LDAP / Active Directory:** Single Sign-On dengan akun karyawan yang sudah ada.
- **Konfigurasi Posisi Stempel:** Memilih halaman/koordinat penempatan stempel QR secara sederhana saat upload atau approve.

---

## 12. Kriteria Penerimaan (Acceptance Criteria / Definition of Done)

- [ ] User tidak dapat mengakses file PDF melalui URL statis langsung maupun melalui `/api/documents/:id/stream` tanpa token JWT yang sah dan hak akses sebagai pengirim/penerima.
- [ ] Upload file non-PDF (termasuk file lain yang di-rename menjadi `.pdf`) ditolak oleh backend.
- [ ] Proses Approve memerlukan konfirmasi PIN/Password yang benar, menghasilkan file PDF dengan stempel visual & QR Code yang ter-flatten, dan mengubah status menjadi `approved`.
- [ ] Scan QR Code menampilkan data verifikasi yang valid; jika file PDF hasil signing diubah isinya (atau stempel disalin ke file lain), pengecekan integritas file melaporkan **Tidak Valid**.
- [ ] Cron harian berhasil membuat notifikasi peringatan backup tepat sekali ketika sisa masa aktif dokumen <= 15 hari.
- [ ] Ketika masa aktif dokumen mencapai 0 hari, cron berhasil menghapus file fisik dari `backend/storage/pdfs/` dan memperbarui status MySQL menjadi `expired` tanpa menghapus metadata maupun audit log.
- [ ] Aplikasi berjalan di Ubuntu tanpa runtime Node.js, menggunakan connection pool MySQL yang terkonfigurasi, dan melewati uji fungsional seluruh alur utama.
