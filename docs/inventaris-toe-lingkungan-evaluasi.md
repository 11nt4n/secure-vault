# Inventaris TOE dan Lingkungan Evaluasi Secure Vault

---

## 1. Identitas Dokumen

| Atribut | Keterangan |
| :--- | :--- |
| **Nama Dokumen** | Inventaris TOE (*Target of Evaluation*) dan Lingkungan Evaluasi Secure Vault |
| **Lokasi File** | `docs/inventaris-toe-lingkungan-evaluasi.md` |
| **Acuan Repository** | `https://github.com/11nt4n/secure-vault.git` (branch `main`, commit acuan `57bad43`) |
| **Referensi Desain** | ISO/IEC 15408 dan ISO/IEC 18045 (referensi desain keamanan; **bukan** klaim evaluasi independen, penetapan EAL, atau sertifikasi Common Criteria) |

---

## 2. Tujuan dan Ruang Lingkup

**Tujuan dokumen ini** adalah menyediakan inventaris teknis komponen **Secure Vault**, usulan penetapan batas *Target of Evaluation* (TOE), inventaris mekanisme kriptografi, serta spesifikasi lingkungan pengembangan, pengujian, operasional, dan evaluasi berdasarkan bukti kode dan konfigurasi aktual di repository.

> [!IMPORTANT]
> Penetapan batas TOE dalam dokumen ini merupakan **usulan batas teknis** yang disusun dari arsitektur aktual aplikasi dan **masih memerlukan persetujuan pemilik produk serta evaluator** sebelum dijadikan acuan evaluasi formal.

---

## 3. Identitas TOE

| Atribut TOE | Nilai Aktual pada Repository |
| :--- | :--- |
| **Nama TOE** | Secure Vault (*Zero-Knowledge 3-Layer Envelope Encryption Web Application*) |
| **Identitas Build Frontend Aktif** | `APP_BUILD = 'NATIVE-V3-Folders:06.11.2026'` (`frontend/js/app.js`, commit `f904c43` — stempel build UI internal, bukan *release version* resmi; berbeda dari catatan build historis `NATIVE-V6-2026.11.02` / `NATIVE-V9-2026.11.04` di `README.md`) |
| **Versi Skema Basis Data** | Skema Relasional SQLite v2 (`PRAGMA user_version = 2`, `backend_php/db/schema_sqlite.sql`) |
| **Versi Rantai Audit** | `hash_version = 3` (SHA3-512, dengan kompatibilitas baca/verifikasi V1 & V2) |
| **Release Tag Git** | `[Perlu ditetapkan]` (saat ini belum terdapat Git *release tag* pada repository) |

---

## 4. Deskripsi Umum Sistem

Secure Vault adalah aplikasi web penyimpanan berkas berarsitektur *Zero-Knowledge Client-Side Encryption* yang memisahkan pemrosesan kriptografi *plaintext* (di sisi browser klien) dari penyimpanan *ciphertext*, autentikasi, otorisasi, dan pencatatan audit (di sisi backend PHP 8 + SQLite).

---

## 5. Batas TOE *(Usulan Batas Teknis)*

### 5.1 Ringkasan Batas
- **Di Dalam Batas TOE:** Seluruh kode aplikasi aktif yang berjalan pada runtime **frontend native** (`frontend/index.html`, `frontend/router.php`, `frontend/js/*`, `frontend/styles.css`, `frontend/argon2-bundled.min.js`) dan **backend PHP REST API** (`backend_php/index.php`, `config.php`, `middleware/`, `routes/`, `utils/`, `db/`).
- **Pendukung Operasional TOE (CLI & Launcher):** Skrip CLI pemeliharaan (`backend_php/scripts/*`) dan skrip launcher/konfigurator (`start_all_php.bat`, `configure_gmail_smtp.*`).
- **Di Luar Batas TOE (Lingkungan Operasional):** Sistem operasi host, runtime PHP 8, ekstensi `pdo_sqlite`/`openssl`, SQLite engine, browser klien (Web Crypto API, WebAssembly, Web Worker), direktori penyimpanan runtime privat (`PRIVATE_DIR`), server SMTP eksternal, reverse proxy/TLS, serta aplikasi authenticator pengguna.
- **Di Luar Batas TOE (Pengembangan/Pengujian & Artefak Legacy):** Suite pengujian `backend_php/tests/*`, `frontend/diagnostics/*`, serta sisa kode React/Vite terdahulu (`frontend/src/*`, `frontend/package.json`, `start_production.bat`, `backend_php/.env.example`).

### 5.2 Batas Antarmuka TOE
1. **Antarmuka Pengguna ↔ Frontend:** Melalui UI HTML/CSS/JS di browser (login, MFA QR/OTP, pembukaan brankas, pengelolaan folder/berkas, Konsol Admin, Jejak Audit).
2. **Antarmuka Frontend ↔ Backend:** HTTP/HTTPS REST API (`application/json`, `multipart/form-data` untuk unggah chunk, `application/octet-stream` untuk unduh chunk) dengan autentikasi `Authorization: Bearer <JWT>` dan rotasi token via header `X-Secure-Vault-Token`.
3. **Antarmuka Backend ↔ Lingkungan Penyimpanan:** PDO SQLite ke `DATA_DIR/secure-vault.sqlite` (beserta `DB_LOCK_FILE`) dan operasi filesystem ke `STORAGE_DIR/<file-uuid>/chunk_<n>.bin` serta `PRIVATE_DIR/secrets.php` & `smtp.json`.
4. **Antarmuka Backend ↔ SMTP Eksternal:** Koneksi soket TCP/SSL (`SmtpMailer.php`) ke server SMTP eksternal untuk pengiriman tautan aktivasi dan kode verifikasi email.

---

## 6. Inventaris Komponen TOE dan Non-TOE

| ID | Komponen | Fungsi | Kategori | Status |
| :--- | :--- | :--- | :--- | :--- |
| `TOE-01` | `frontend/index.html`, `styles.css`, `fonts/`, `logo.png` | Dokumen utama UI, gaya visual, dan aset lokal | TOE | Aktif (`router.php`) |
| `TOE-02` | `frontend/js/app.js`, `api.js`, `qr.js` | Logika antarmuka, klien API/JWT, generator QR TOTP lokal | TOE | Aktif |
| `TOE-03` | `frontend/js/crypto.js`, `crypto-worker.js`, `crypto-worker-client.js`, `argon2-bundled.min.js` | Derivasi KEK Argon2id, wrap/unwrap MK & DEK, enkripsi/dekripsi chunk AES-256-GCM | TOE | Aktif |
| `TOE-04` | `frontend/router.php` | Server statis frontend dengan header CSP, `X-Frame-Options`, `Referrer-Policy` | TOE | Aktif (mode PHP built-in) |
| `TOE-05` | `backend_php/index.php`, `config.php` | Entry point REST API, konfigurasi runtime, validasi secret & isolasi web root | TOE | Aktif |
| `TOE-06` | `backend_php/middleware/AuthMiddleware.php` | Validasi JWT HS256, cek `is_active` & `session_version`, rotasi token, otorisasi admin | TOE | Aktif |
| `TOE-07` | `backend_php/routes/AuthRoutes.php`, `AdminRoutes.php`, `FileRoutes.php`, `AuditRoutes.php` | Endpoint autentikasi/MFA/brankas, manajemen user/kuota, folder/file chunk, audit | TOE | Aktif |
| `TOE-08` | `backend_php/utils/Jwt.php`, `Totp.php`, `Audit.php`, `Activation.php`, `Response.php`, `Env.php`, `RateLimiter.php`, `SmtpMailer.php`, `PersistentStorage.php` | Utilitas kriptografi server, audit hash-chain, header keamanan, SMTP, recovery | TOE | Aktif (`RateLimiter.php` tersedia, `AuthRoutes` memakai metode DB langsung) |
| `TOE-09` | `backend_php/db/Database.php`, `schema_sqlite.sql` | Adapter SQLite relasional v2, `flock`, transaksi, seed genesis SHA3-512 | TOE | Aktif |
| `SUP-01` | `backend_php/scripts/bootstrap_data.php`, `init_local_secrets.php`, `init_admin.php`, `promote_admin.php` | Bootstrap penyimpanan persisten, secret lokal, dan penyiapan admin CLI | TOE supporting component | Aktif (CLI-only) |
| `SUP-02` | `backend_php/scripts/production_readiness.php`, `backup_sqlite.php`, `verify_sqlite_backup.php`, `reconcile_storage.php`, `export_audit_anchor.php`, `verify_audit_anchor.php`, `test_smtp.php`, `migrate_*.php` | Pemeriksaan kesiapan, backup/verifikasi SQLite, rekonsiliasi storage, Audit Anchor, uji SMTP, migrasi | TOE supporting component | Aktif (CLI-only) |
| `SUP-03` | `start_all_php.bat`, `configure_gmail_smtp.bat`, `configure_gmail_smtp.ps1`, `frontend/run_frontend.bat`, `backend_php/.htaccess` | Launcher lokal Windows, skrip konfigurasi Gmail SMTP, aturan Apache | TOE supporting component | Aktif |
| `ENV-01` | OS Host, PHP 8+, `pdo_sqlite`, `openssl`, SQLite engine, Browser modern | Platform eksekusi, ekstensi kriptografi/DB, Web Crypto & WASM | Operational environment | Wajib di lingkungan |
| `ENV-02` | `PRIVATE_DIR` (`secrets.php`, `smtp.json`, `data/`, `storage/`, `backups/`), Server SMTP, Authenticator | Penyimpanan runtime privat di luar web root, transport email, TOTP app | Operational environment | Wajib di lingkungan |
| `DEV-01` | `backend_php/tests/*`, `frontend/diagnostics/*`, `generate_*.py`, dokumen referensi PDF/DOCX | Suite pengujian otomatis/manual, diagnostik browser, artefak dokumen | Development/testing only | Tidak untuk runtime produksi |
| `LEG-01` | `frontend/src/*`, `frontend/package.json`, `package-lock.json`, `tsconfig.json`, `vite.config.ts`, `start_production.bat`, `backend_php/.env.example`, `frontend/public/*` | Sisa arsitektur React/Vite dan contoh `.env` lama yang tidak dimuat `config.php` | Legacy/not active | Tidak dipakai runtime aktif |

---

## 7. Komponen di Luar TOE

Komponen pada kategori `Operational environment`, `Development/testing only`, dan `Legacy/not active` pada tabel Bagian 6 berada **di luar batas TOE**. Evaluasi keamanan terhadap TOE tetap bergantung pada asumsi bahwa komponen `Operational environment` (`ENV-01`, `ENV-02`) dikonfigurasi dan diamankan sesuai [Panduan Instalasi dan Konfigurasi Aman](panduan-instalasi-konfigurasi-aman.md).

---

## 8. Arsitektur Sistem

```mermaid
flowchart LR
    U["Pengguna / Admin"] --> B["Browser Klien (Web Crypto + Argon2id WASM + Crypto Worker)"]
    B -->|"HTTP Statis + CSP (Port 5173)"| FE["Frontend Native (frontend/router.php, js/*)"]
    B -->|"REST API JSON / Multipart / Binary + JWT (Port 5000)"| API["Backend PHP API (index.php, AuthMiddleware, Routes)"]
    API -->|"PDO SQLite + flock (WAL)"| DB[("SQLite: secure-vault.sqlite")]
    API -->|"Stream Ciphertext Chunks"| ST[("Storage Privat: storage/")]
    API -->|"Baca Secret & Config"| SEC["secrets.php / Env Vars & smtp.json"]
    API -->|"TCP / SSL / TLS"| SMTP["Server SMTP Eksternal"]
    CLI["Operator CLI (scripts/*.php)"] --> DB
    CLI --> ST
    CLI --> ANC["Audit Anchor JSON (Manual Off-Host)"]
```

---

## 9. Antarmuka dan Aliran Data

1. **Alur Login & MFA:** Pengguna mengirim `username` dan `password` ke `POST /api/auth/login` → backend memverifikasi hash Argon2id (`Database::verifyPassword()`) dan *rate limit* → menerbitkan `mfaToken` (TTL 20 menit) → pengguna mengirim kode TOTP 6 digit ke `POST /api/auth/mfa/verify` → `Totp::matchingCounter()` memverifikasi terhadap `mfa_secret_encrypted` (didekripsi memakai `MFA_ENCRYPTION_KEY`) → backend menerbitkan JWT HS256 (`Jwt::sign()`) dan mencatat `AUTH_MFA_SUCCESS`.
2. **Alur Upload Berkas:** Di browser, pengguna membuka brankas (`deriveKek()` Argon2id → `unwrapMasterKey()`) → membuat DEK acak (`generateFileDek()`) → membungkus DEK (`wrapDek()`) → mengenkripsi nama & tag (`encryptText()`) → memanggil `POST /api/files/init` (reservasi kuota + `FILE_INIT`) → tiap chunk 5 MiB dienkripsi di Web Worker (`crypto-worker.js`, AES-256-GCM + AAD `{fileId}-{chunkIndex}`) → dikirim ke `POST /api/files/{id}/chunk/{idx}` (`FILE_CHUNK_UPLOAD`) → difinalisasi via `POST /api/files/{id}/complete` (`FILE_UPLOAD_COMPLETE`).
3. **Alur Penyimpanan:** `Database.php` menyimpan metadata terenkripsi, `wrapped_dek`, serta `file_chunks` di `DATA_DIR/secure-vault.sqlite`, sedangkan *ciphertext* biner per chunk disimpan di `STORAGE_DIR/<file-uuid>/chunk_<n>.bin`.
4. **Alur Download & Dekripsi:** Browser memanggil `GET /api/files/{id}/chunk/{idx}/meta` dan `GET /api/files/{id}/chunk/{idx}/data` (`FILE_DOWNLOAD` dicatat saat `$chunkIndex === 0`) → backend memverifikasi `sha256_ciphertext` di disk → browser mendekripsi tiap chunk di Web Worker dengan verifikasi tag AES-GCM + AAD lalu menulis langsung ke file (`showSaveFilePicker`) atau *Blob*.
5. **Alur Pencatatan Audit:** Operasi penting memanggil `Audit::logEvent()` yang menghitung hash SHA3-512 (`hash_version = 3`) terikat ke `previous_hash` dan menyimpannya ke `audit_logs` dalam transaksi SQLite.

---

## 10. Inventaris Kriptografi

| Mekanisme / Algoritma | Fungsi Keamanan | Batas Komponen & Lokasi | Dependensi |
| :--- | :--- | :--- | :--- |
| **Argon2id (WASM)** | Derivasi *passphrase* → KEK 256-bit (64 MiB, 3 iterasi, paralelisme 1) | **TOE Sisi Klien:** `frontend/js/crypto.js`, `argon2-bundled.min.js` | WebAssembly di browser |
| **Argon2id (`PASSWORD_ARGON2ID`)** | Hashing kata sandi akun pengguna di server | **TOE Sisi Server:** `Database::hashPassword()` (`Database.php`) | PHP `password_hash()` (fallback `PASSWORD_DEFAULT`) |
| **AES-256-KW** | Pembungkusan/pembukaan *Master Key* (oleh KEK) dan *File DEK* (oleh MK) | **TOE Sisi Klien:** `crypto.js` (`wrapMasterKey`, `unwrapMasterKey`, `wrapDek`, `unwrapDek`) | Web Crypto API (`crypto.subtle`) |
| **AES-256-GCM (Klien)** | Enkripsi/dekripsi chunk berkas 5 MiB (IV 12-byte, tag 128-bit, AAD `{fileId}-{chunkIndex}`) serta nama/tag/folder | **TOE Sisi Klien:** `crypto.js`, `crypto-worker.js` | Web Crypto API + Web Worker |
| **AES-256-GCM (Server)** | Enkripsi/dekripsi `mfa_secret_encrypted` dan `mfa_secret_pending_encrypted` (AAD `$userId`) | **TOE Sisi Server:** `Totp.php` (`encryptSecret`, `decryptSecret`) | Ekstensi PHP `openssl` + `MFA_ENCRYPTION_KEY` (32 byte) |
| **SHA3-512** | *Hash-chain* audit log V3 (`128` hex) termasuk entri genesis | **TOE Sisi Server:** `Audit::computeEntryHashV3()`, `Database::seed()` | PHP `hash('sha3-512', ...)` |
| **SHA-256** | Integritas *ciphertext* chunk di server (`FileRoutes`), hash audit V1/V2 historis (`Audit`), *throttle key* & hash token onboarding (`AuthRoutes`), utilitas `crypto.js` | **TOE Sisi Klien & Server:** `FileRoutes.php`, `Audit.php`, `AuthRoutes.php`, `crypto.js` | PHP `hash()` & Web Crypto `digest()` |
| **JWT HS256 (`HMAC-SHA256`)** | Penandatanganan dan verifikasi token sesi (TTL default 8 jam, *sliding*) | **TOE Sisi Server:** `Jwt.php`, `AuthMiddleware.php` | PHP `hash_hmac('sha256', ...)` + `JWT_SECRET` (min. 32 byte) |
| **HMAC-SHA256** | Hash token aktivasi (`Activation.php`), kode verifikasi email (`AuthRoutes.php`), tanda tangan *Audit Anchor* (`export_audit_anchor.php`, `verify_audit_anchor.php`) | **TOE Sisi Server & Pendukung CLI** | `JWT_SECRET` (aktivasi/email) & `AUDIT_ANCHOR_HMAC_KEY` (Audit Anchor) |
| **TOTP (HMAC-SHA1)** | Autentikasi dua faktor 6 digit, periode 30 detik, proteksi *anti-replay* counter | **TOE Sisi Server:** `Totp.php` | PHP `hash_hmac('sha1', ...)` + `random_bytes()` |

---

## 11. Inventaris Perangkat Lunak dan Dependensi

- **Backend PHP:** PHP 8.0+ tanpa Composer (`composer.json` tidak ada). Ekstensi wajib: `pdo_sqlite` dan `openssl` (ditambah fungsi standar `hash`, `json`, `pdo`, `pcre`, `filter`).
- **Frontend Aktif:** HTML/CSS/JS ES Modules native tanpa `npm` saat runtime; menyertakan bundel lokal `frontend/argon2-bundled.min.js`.
- **Alat Pengujian (`Development/testing only`):** Python 3 (stdlib) dan Node.js (`v24.22.1` pada lingkungan uji) untuk skrip di `backend_php/tests/` dan `frontend/diagnostics/`.
- **Artefak Legacy:** `frontend/package.json` (React 18, Vite 4, TypeScript 5, `argon2-browser`, `lucide-react`) tidak digunakan oleh runtime aplikasi aktif.

---

## 12. Lingkungan Perangkat Keras dan Perangkat Lunak

| Aspek | Lingkungan Pengembangan / Pengujian Teramati | Lingkungan Operasional / Evaluasi yang Diusulkan |
| :--- | :--- | :--- |
| **Sistem Operasi** | Windows (mendukung resolusi path `%LOCALAPPDATA%\SecureVault`; `PersistentStorage.php` juga mendukung macOS & Linux) | `[Perlu ditetapkan]` — pilih OS host produksi/evaluasi resmi (mis. Linux server atau Windows Server) |
| **Prosesor & Arsitektur** | x64 (lingkungan uji: PHP ZTS x64) | `[Perlu ditetapkan]` — spesifikasi CPU minimum belum didefinisikan di kode/dokumentasi |
| **RAM & Disk** | Memori cukup untuk Argon2id 64 MiB + dekripsi/pratinjau; batas upload 500 MiB/berkas | `[Perlu ditetapkan]` — kapasitas minimum RAM & disk perlu ditetapkan berdasarkan jumlah pengguna & kuota |
| **PHP Runtime** | `PHP 8.5.12 (cli)` dengan `pdo_sqlite=1` dan `openssl=1` | PHP 8.0+ (disarankan PHP 8.2/8.3/8.5 terdukung) dengan `pdo_sqlite` & `openssl` aktif |
| **Basis Data** | SQLite (via `pdo_sqlite`, mode WAL) | SQLite (via `pdo_sqlite`, mode WAL, `synchronous=FULL`, `foreign_keys=ON`) |
| **Browser Klien** | Browser desktop modern (Chrome/Edge disarankan untuk `webkitdirectory` & `showSaveFilePicker`) | `[Perlu ditetapkan]` — daftar versi browser minimum yang didukung |
| **Server Web & Jaringan** | PHP built-in server (`127.0.0.1:5000` & `127.0.0.1:5173`) | `[Perlu ditetapkan]` — reverse proxy HTTPS (Nginx/Apache + PHP-FPM) untuk non-localhost |

---

## 13. Konfigurasi Lingkungan Evaluasi

Untuk menjalankan evaluasi teknis yang dapat direproduksi tanpa mencemari data operasional:
1. **Isolasi Direktori Runtime:** Tetapkan `SECURE_VAULT_PERSISTENT_DIR` (atau pasangan `SECURE_VAULT_DATA_DIR` dan `SECURE_VAULT_STORAGE_DIR`) ke direktori uji terisolasi di luar web root dan di luar `%LOCALAPPDATA%\SecureVault`.
2. **Secret & Konfigurasi Uji:** Setel `JWT_SECRET` (min. 32 byte acak), `MFA_ENCRYPTION_KEY` (Base64 dari 32 byte acak), `SECURE_VAULT_CORS_ORIGINS`, dan `SECURE_VAULT_APP_URL` khusus lingkungan evaluasi.
3. **Transport Email Uji:** Gunakan server SMTP uji lokal (seperti pola pada `smtp_config_integration.mjs`) atau akun uji terpisah tanpa menyentuh kredensial produksi.
4. **Verifikasi Kesiapan:** Jalankan `php backend_php/scripts/production_readiness.php` (target `PASS`), lalu jalankan suite pengujian di `backend_php/tests/` sesuai [Laporan Pengujian Keamanan](laporan-pengujian-keamanan.md).

---

## 14. Asumsi dan Dependensi Keamanan

Sesuai [Panduan Instalasi](panduan-instalasi-konfigurasi-aman.md), [SOP Backup dan Restore](prosedur-backup-restore.md), dan [Laporan Pengujian Keamanan](laporan-pengujian-keamanan.md), keamanan TOE bergantung pada asumsi berikut:
1. **Keamanan Host & OS:** Sistem operasi, hak akses direktori (`0700`/`0600` pada `PRIVATE_DIR`), dan proses PHP dijaga oleh administrator tepercaya.
2. **Keamanan Browser & Transport:** Klien mengakses aplikasi melalui `localhost` (pengembangan) atau **HTTPS/TLS yang tervalidasi** (produksi) agar Web Crypto API aktif dan lalu lintas terlindungi dari penyadapan.
3. **Pengelolaan Secret:** `JWT_SECRET`, `MFA_ENCRYPTION_KEY`, kredensial SMTP, dan `AUDIT_ANCHOR_HMAC_KEY` dijaga kerahasiaannya dan tidak disimpan di repository atau web root.
4. **Kepatuhan Administrator & Pengguna:** Administrator hanya membuat akun sah dan rutin mengekspor *Audit Anchor* ke media terpisah; pengguna menjaga kerahasiaan kata sandi, perangkat MFA, dan *passphrase* brankas (*Zero-Knowledge*).

---

## 15. Batasan Evaluasi

1. **Belum Ada Evaluasi Independen / Sertifikasi:** Dokumen dan proyek ini merujuk pada ISO/IEC 15408 dan ISO/IEC 18045 sebagai acuan desain, **bukan** bukti evaluasi laboratorium terakreditasi, penetapan EAL, atau sertifikasi Common Criteria.
2. **Keterbatasan Skala & Konkurensi:** Database SQLite memakai *process-wide file lock* (`DB_LOCK_FILE`) dengan pembacaan koleksi ke memori (`Database::load()`); belum dirancang untuk konkurensi *multi-worker* skala besar.
3. **Audit Log Lokal:** Hash-chain lokal tidak mencegah modifikasi oleh pihak yang menguasai penuh host/storage tanpa pembanding *Audit Anchor* eksternal yang disimpan terpisah secara manual.
4. **Keterbatasan Pengujian Saat Ini:** Belum dilakukan *penetration testing* independen, uji beban konkuren, dan uji browser E2E otomatis; satu skrip integrasi (`folder_api_integration.mjs`) masih berstatus `FAIL` karena memakai token `user` pada endpoint `/api/audit/verify`.
5. **Komponen di Luar Ruang Lingkup Evaluasi:** Artefak legacy (`LEG-01`), alat pengujian (`DEV-01`), dan sistem eksternal penyedia email tidak termasuk komponen fungsional TOE.

---

## 16. Matriks Keterlacakan Komponen

| Kebutuhan / Domain Keamanan | Komponen TOE Terkait | Dokumentasi & Pengujian Terkait |
| :--- | :--- | :--- |
| **Autentikasi, Sesi JWT, & MFA** | `AuthRoutes.php`, `AuthMiddleware.php`, `Jwt.php`, `Totp.php` | [Panduan Operasional](panduan-operasional.md), `security_stage1.py`, `mfa_challenge_lock_test.php`, `onboarding_integration.mjs` |
| **Kontrol Akses & Administrasi** | `AdminRoutes.php`, `AuthMiddleware::requireAdmin()`, `init_admin.php`, `promote_admin.php` | [Panduan Operasional](panduan-operasional.md), `security_stage1.py`, `folder_api_integration.mjs` *(catatan temuan T15)* |
| **Enkripsi Sisi Klien & Pengelolaan Kunci** | `crypto.js`, `crypto-worker.js`, `argon2-bundled.min.js`, `AuthRoutes::setupVault()`, `rewrapMasterKey()` | [Panduan Operasional](panduan-operasional.md), `crypto_worker_node_test.mjs`, `crypto-rewrap-test.mjs` |
| **Penyimpanan Berkas & Database** | `FileRoutes.php`, `Database.php`, `schema_sqlite.sql`, `PersistentStorage.php` | [SOP Backup dan Restore](prosedur-backup-restore.md), `security_stage2.py`, `iteration5_sqlite_integration_test.py`, `persistent_storage_recovery_test.php` |
| **Audit Log & Integritas Rantai** | `Audit.php`, `AuditRoutes.php`, `export_audit_anchor.php`, `verify_audit_anchor.php` | [Panduan Audit Log](panduan-audit-log.md), `audit_sha3_compat_test.php`, `audit_ip_column_test.mjs`, `audit_table_columns_test.mjs` |
| **Konfigurasi Aman, Insiden, & Remediation** | `config.php`, `Response.php`, `router.php`, `SmtpMailer.php` | [Panduan Instalasi](panduan-instalasi-konfigurasi-aman.md), [SOP Insiden](sop-penanganan-insiden-keamanan.md), [SOP Flaw Remediation](sop-flaw-remediation.md), [Configuration Management](configuration-management.md) |

---

## 17. Hal-Hal yang Masih Membutuhkan Konfirmasi Organisasi atau Evaluator

1. **Persetujuan Batas TOE:** Pengesahan resmi dari pemilik produk/evaluator atas daftar komponen `TOE-01`–`TOE-09` dan pemisahan `SUP-*` / `ENV-*` / `LEG-01`.
2. **Spesifikasi Lingkungan Operasional/Evaluasi (`[Perlu ditetapkan]`):** OS produksi resmi, spesifikasi minimum CPU/RAM/disk, versi browser minimum, serta arsitektur reverse proxy/HTTPS produksi.
3. **Penetapan Versi Rilis Resmi:** Pembuatan *Git release tag* resmi (mengingat `APP_BUILD` pada `frontend/js/app.js` hanya penanda build UI internal), serta tindak lanjut terpisah untuk menyelaraskan penanda build statis pada `frontend/diagnostics/argon2-self-test.*` dan pesan error `frontend/js/crypto.js`.
4. **Pembersihan Artefak Legacy:** Keputusan apakah artefak `LEG-01` (`frontend/src/`, `start_production.bat`, `backend_php/.env.example`) akan diarsipkan atau dihapus sebelum evaluasi formal.

---

## 18. Referensi Dokumentasi dan Kode Sumber

- **Delapan Dokumentasi Resmi Sebelumnya:**
  - [Panduan Instalasi dan Konfigurasi Aman](panduan-instalasi-konfigurasi-aman.md)
  - [Panduan Operasional](panduan-operasional.md)
  - [SOP Backup dan Restore](prosedur-backup-restore.md)
  - [Panduan Audit Log](panduan-audit-log.md)
  - [SOP Penanganan Insiden Keamanan](sop-penanganan-insiden-keamanan.md)
  - [SOP Flaw Remediation](sop-flaw-remediation.md)
  - [Configuration Management](configuration-management.md)
  - [Laporan Pengujian Keamanan](laporan-pengujian-keamanan.md)
- **Dokumentasi Perbaikan & Repository:**
  - [Indeks Dokumentasi Perbaikan](perbaikan/README.md) (`01`–`04`)
  - [README.md](../README.md) dan [SECURITY_FIXES.md](../SECURITY_FIXES.md)
- **Kode Sumber Utama:** `backend_php/` (`config.php`, `index.php`, `db/`, `middleware/`, `routes/`, `scripts/`, `utils/`) dan `frontend/` (`index.html`, `router.php`, `js/*`, `argon2-bundled.min.js`).
