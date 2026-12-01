# Laporan Pengujian Keamanan Secure Vault

---

## 1. Identitas Dokumen

| Atribut | Keterangan |
| :--- | :--- |
| **Nama Dokumen** | Laporan Pengujian Keamanan Secure Vault |
| **Lokasi File** | `docs/laporan-pengujian-keamanan.md` |
| **Repository & Commit Diuji** | `https://github.com/11nt4n/secure-vault.git` (branch `main`, commit `1ee1196`) |
| **Tanggal Pelaksanaan** | 30 November 2026 |
| **Referensi Desain** | ISO/IEC 15408 dan ISO/IEC 18045 (referensi desain keamanan; bukan klaim sertifikasi) |

---

## 2. Tujuan Pengujian

Menyusun inventaris, memverifikasi, mengeksekusi secara aman (terisolasi tanpa menyentuh data operasional aktif), dan mendokumentasikan hasil pengujian keamanan, integrasi, statis, serta regresi yang benar-benar tersedia pada repository **Secure Vault**.

---

## 3. Ruang Lingkup dan Batas Pengujian

- **Cakupan:** Seluruh skrip pengujian pada `backend_php/tests/`, diagnostik pada `frontend/diagnostics/`, dan pemeriksaan sintaks PHP pada `backend_php/` (`37` file `.php`).
- **Batas Pengujian:**
  - Tidak dilakukan *penetration testing* independen, *fuzzing*, *load testing*, maupun pengujian E2E browser penuh (*headless* Chromium).
  - Pengujian dijalankan pada lingkungan lokal terisolasi (direktori sementara) dan **tidak** menguji deployment server produksi/TLS eksternal.
  - Hasil `PASS` pada skrip yang tersedia **tidak berarti** Secure Vault bebas dari seluruh kerentanan.

---

## 4. Deskripsi Sistem dan Komponen yang Diuji

Secure Vault terdiri atas:
- **Backend (`backend_php/`):** REST API PHP 8, autentikasi & sesi JWT HS256 (`Jwt.php`, `AuthMiddleware.php`), hashing password Argon2id (`Database.php`), TOTP MFA terenkripsi AES-256-GCM (`Totp.php`), manajemen file chunk 5 MiB (`FileRoutes.php`), database relasional SQLite v2 (`schema_sqlite.sql`), `PersistentStorage.php`, *rate limiting*, serta audit log hash-chain V1/V2/V3 SHA3-512 dan Audit Anchor (`Audit.php`, `export_audit_anchor.php`, `verify_audit_anchor.php`).
- **Frontend (`frontend/`):** HTML/CSS/JS ES Modules native (`app.js`, `api.js`, `crypto.js`, `crypto-worker.js`), `argon2-bundled.min.js`, serta header keamanan pada `router.php`.

---

## 5. Lingkungan Pengujian

| Komponen Lingkungan | Versi / Konfigurasi Aktual |
| :--- | :--- |
| **Sistem Operasi** | Windows |
| **PHP CLI** | `PHP 8.5.12 (cli)` (`pdo_sqlite=1`, `openssl=1`) |
| **Python** | `Python 3.14.6` |
| **Node.js** | `v24.22.1` |
| **Isolasi Data** | Direktori sementara terpisah (`TemporaryDirectory`, `mkdtemp`, `sys_get_temp_dir`) dengan `SECURE_VAULT_DATA_DIR` / `SECURE_VAULT_STORAGE_DIR` / `SECURE_VAULT_PERSISTENT_DIR` |

---

## 6. Metodologi dan Pendekatan Pengujian

Pengujian diklasifikasikan secara tegas menurut jenisnya (tidak mencampurkan uji statis dengan uji dinamis atau *penetration testing*):
- **Pengujian Keamanan Statis:** Memeriksa pola kode sumber, CSP, larangan inline style/eval berisiko, dan urutan transaksi/schema tanpa menjalankan server.
- **Pengujian Unit:** Menguji fungsi kriptografi, *worker*, kunci MFA, dan rendering DOM audit secara terisolasi.
- **Pengujian Integrasi:** Menguji interaksi skema SQLite, migrasi PDO, pemulihan `PersistentStorage`, folder API, onboarding email, dan SMTP.
- **Pengujian Keamanan Dinamis & Regresi:** Menjalankan server PHP uji sementara untuk memverifikasi kontrol autentikasi, JWT, otorisasi admin, CORS, upload/download chunk, kuota, dan audit hash-chain (`security_stage1.py`, `security_stage2.py`).
- **Pengujian Manual:** Diagnostik browser dan *smoke test* terhadap server aktif.

**Klasifikasi Status:** `PASS`, `FAIL`, `NOT RUN`, `BLOCKED`, `NOT APPLICABLE`.

---

## 7. Inventaris Test Case dan Skrip Pengujian

Seluruh item pengujian yang diinventarisasi berjumlah **22 item pengujian**, terdiri atas:
- **18 skrip pengujian otomatis CLI** (`T01`–`T18`).
- **1 pemeriksaan sintaks PHP lint** (`L01` `php -l` pada 37 berkas `.php` di `backend_php/`).
- **3 pengujian manual** (`T19` `smoke_test.php`, `T20` `argon2-self-test.html`, `T21` `crypto-worker-self-test.html`).

Selain 22 item pengujian di atas, terdapat **1 modul adaptor pendukung** (`backend_php/tests/crypto_worker_node_adapter.mjs`) yang digunakan oleh `T14` (`crypto_worker_node_test.mjs`). Modul ini berstatus **NOT APPLICABLE** dan dicatat terpisah (tidak dihitung sebagai *test case*).

---

## 8. Prosedur atau Skenario Pengujian

Sebelum eksekusi, setiap skrip diperiksa untuk memastikan:
1. Menggunakan direktori sementara terisolasi (tidak menyentuh `%LOCALAPPDATA%\SecureVault` maupun data pengguna).
2. Tidak memodifikasi kode aplikasi, secret, maupun database operasional.
3. Seluruh skrip dijalankan dari root `C:\Users\AXIOO\Documents\PKL\secure-vault-repo` pada tanggal 30 November 2026.

---

## 9. Hasil Pengujian

### 9.1 Ringkasan Status Pengujian

| Status | Jumlah | Keterangan |
| :--- | :---: | :--- |
| **PASS** | `18` | `17` skrip uji otomatis (`T01`–`T14`, `T16`–`T18`) + `1` pemeriksaan sintaks PHP lint `php -l` (`L01`). *(Catatan: `T18` lulus tanpa flag usang Node 24)*. |
| **FAIL** | `1` | `T15` (`folder_api_integration.mjs`) gagal karena skrip memakai token role `user` untuk endpoint `/api/audit/verify` yang mensyaratkan role `admin` (HTTP 403). |
| **NOT RUN** | `3` | `T19` (`smoke_test.php`), `T20` (`argon2-self-test.html`), `T21` (`crypto-worker-self-test.html`) — pengujian manual. |
| **BLOCKED** | `0` | Seluruh prasyarat (`pdo_sqlite`, `openssl`, Python, Node.js) tersedia. |

> [!NOTE]
> **Komponen Pendukung (Dicatat Terpisah):** `backend_php/tests/crypto_worker_node_adapter.mjs` berstatus **NOT APPLICABLE** karena merupakan modul adaptor pendukung bagi `T14` (`crypto_worker_node_test.mjs`) dan tidak dihitung dalam 22 item pengujian di atas.

### 9.2 Tabel Rinci Hasil Pengujian

| ID | Komponen | Skenario | Metode | Hasil | Bukti |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `T01` | Keamanan Frontend | CSP, worker crypto, pembersihan buffer, larangan `file.arrayBuffer()` | Statis | **PASS** | `python backend_php/tests/frontend_security_static.py` (`EXIT=0`) |
| `T02` | Adapter Database v1/v2 | Transaksi migrasi, urutan FK, UPSERT terindeks | Statis | **PASS** | `python backend_php/tests/iteration4_static_test.py` (`EXIT=0`) |
| `T03` | Skema Relasional v2 | Validasi struktur tabel & stripping `plaintext_sha256` | Statis | **PASS** | `python backend_php/tests/iteration5_relational_static_test.py` (`EXIT=0`) |
| `T04` | SQLite Engine & FK | Pembuatan skema v2, FK, *cascade*, rollback, `VACUUM INTO` | Integrasi | **PASS** | `python backend_php/tests/iteration5_sqlite_integration_test.py` (`EXIT=0`) |
| `T05` | Auth, JWT, CORS, Admin | Penolakan non-admin, penolakan JWT rusak, CORS ketat, promosi CLI | Dinamis / Regresi | **PASS** | `python backend_php/tests/security_stage1.py` (`EXIT=0`) |
| `T06` | Upload, Kuota, Audit | Chunk 5 MiB, rilis kuota, DB korup *fail-closed*, migrasi audit | Dinamis / Regresi | **PASS** | `python backend_php/tests/security_stage2.py` (`EXIT=0`) |
| `T07` | Audit SHA3-512 & Anchor | Genesis V3, kompatibilitas V1/V2/V3, deteksi tamper, Audit Anchor | Unit / Integrasi | **PASS** | `php backend_php/tests/audit_sha3_compat_test.php` (`EXIT=0`, `29 PASSED, 0 FAILED`) |
| `T08` | MFA Challenge Lock | Serialisasi lock & konsumsi tunggal tantangan MFA konkuren | Unit / Regresi | **PASS** | `php backend_php/tests/mfa_challenge_lock_test.php` (`EXIT=0`) |
| `T09` | Persistent Storage | 14 skenario recovery WAL-aware, isolasi web root, `init_admin.php` | Integrasi / Regresi | **PASS** | `php backend_php/tests/persistent_storage_recovery_test.php` (`EXIT=0`, `33/33 assertions`) |
| `T10` | Struktur Historis `bd43a46` | Simulasi pemulihan lintas folder & proteksi tanpa fallback kosong | Integrasi / Regresi | **PASS** | `php backend_php/tests/legacy_structure_simulation_test.php` (`EXIT=0`, `40/40 checks`) |
| `T11` | Migrasi Relasional PDO | Migrasi aktual PDO SQLite dari tabel `vault_records` ke 6 tabel | Integrasi | **PASS** | `php backend_php/tests/relational_migration_integration.php` (`EXIT=0`) |
| `T12` | UI Kolom IP Audit | Rendering IPv4/IPv6, hapus `user_id`, fallback `'Tidak tersedia'`, XSS | Unit / UI | **PASS** | `node backend_php/tests/audit_ip_column_test.mjs` (`EXIT=0`, `16 PASSED, 0 FAILED`) |
| `T13` | UI Kolom Tabel Audit | 5 kolom tabel Jejak Audit, ketiadaan kolom hash di UI | Unit / UI | **PASS** | `node backend_php/tests/audit_table_columns_test.mjs` (`EXIT=0`, `15 PASSED, 0 FAILED`) |
| `T14` | Crypto Worker | Transfer `CryptoKey` & deteksi manipulasi ciphertext AES-GCM | Unit | **PASS** | `node backend_php/tests/crypto_worker_node_test.mjs` (`EXIT=0`) |
| `T15` | API Folder & Audit | CRUD folder terenkripsi, isolasi pemilik, lalu `/api/audit/verify` | Integrasi | **FAIL** | `node backend_php/tests/folder_api_integration.mjs` (`EXIT=1`, baris 112: *lihat Bagian 10*) |
| `T16` | Onboarding & Admin | Tautan aktivasi email, login OTP, penonaktifan, & hapus akun | Integrasi | **PASS** | `node backend_php/tests/onboarding_integration.mjs` (`EXIT=0`) |
| `T17` | Konfigurasi SMTP | Pengiriman kode verifikasi via server SMTP uji lokal & `smtp.json` | Integrasi | **PASS** | `node backend_php/tests/smtp_config_integration.mjs` (`EXIT=0`) |
| `T18` | Re-Wrap Master Key | Re-wrap MK non-extractable, tolak KEK lama, AES-GCM & SHA-256 | Unit | **PASS** | `node frontend/diagnostics/crypto-rewrap-test.mjs` (`EXIT=0`; gagal `EXIT=9` jika memakai flag `--experimental-default-type=module` di Node 24) |
| `L01` | Sintaks PHP Backend | Pemeriksaan `php -l` pada seluruh 37 berkas `.php` di `backend_php/` | Statis | **PASS** | `php -l` (`37 files, errors: 0`) |
| `T19` | API Smoke Test | Uji cepat endpoint terhadap server aktif | Manual | **NOT RUN** | `backend_php/tests/smoke_test.php` (butuh server aktif & kredensial admin) |
| `T20` | Argon2id WASM Browser | Uji derivasi kunci Argon2id pada browser aktual | Manual | **NOT RUN** | `frontend/diagnostics/argon2-self-test.html` |
| `T21` | Crypto Worker Browser | Uji Web Worker AES-GCM pada browser aktual | Manual | **NOT RUN** | `frontend/diagnostics/crypto-worker-self-test.html` |

---

## 10. Analisis Hasil dan Temuan

1. **Temuan `FAIL` pada `T15` (`folder_api_integration.mjs`):**
   - Seluruh skenario fungsional & isolasi kepemilikan folder (baris 58–110) berjalan baik.
   - Status tetap **FAIL** pada baris 111–112 karena skrip uji memanggil `GET /api/audit/verify` menggunakan `ownerToken` yang dibuat dengan `role: 'user'` (baris 35) dan mengharapkan HTTP `200`, sedangkan `AuditRoutes::verify()` mensyaratkan `role: 'admin'` dan mengembalikan **HTTP 403**. Kegagalan ini disebabkan oleh ketidaksesuaian skrip uji terhadap kontrol otorisasi admin dan **tidak** menunjukkan bahwa *hash-chain* audit benar-benar rusak.
2. **Catatan Kompatibilitas Perintah `T18` pada Node.js v24.22.1:**
   - Flag `--experimental-default-type=module` yang tercantum di `README.md` ditolak oleh Node.js v24.22.1 (`EXIT=9`). Menjalankan `node frontend/diagnostics/crypto-rewrap-test.mjs` secara langsung lulus (`EXIT=0`).
3. **Catatan `PHP Deprecated` pada `T08` (`mfa_challenge_lock_test.php`):**
   - Pada PHP 8.5.12 muncul peringatan `ReflectionMethod::setAccessible() is deprecated since 8.5` di baris 29 skrip uji, namun seluruh assertion tetap `PASS` (`EXIT=0`).

---

## 11. Pengujian yang Belum Dilaksanakan

- Pengujian manual browser (`T20` Argon2id WASM dan `T21` Crypto Worker serta `showSaveFilePicker()` / `webkitdirectory`).
- `T19` (`smoke_test.php`) terhadap server aktif.
- *Penetration testing* independen, uji beban multi-pengguna konkuren, dan review konfigurasi TLS/reverse proxy produksi.

---

## 12. Keterbatasan Pengujian

1. **Tidak Ada *Penetration Testing* & DAST Eksternal:** Suite yang ada adalah pengujian unit, statis, integrasi, dan regresi internal—bukan pengganti *penetration test* independen.
2. **Aspek Tanpa Test Case Otomatis:** Belum ada uji otomatis khusus untuk *load/stress testing* konkurensi `DB_LOCK_FILE`, skenario *backup/restore* penuh lintas SQLite + `STORAGE_DIR` + `secrets.php`, maupun E2E browser otomatis.
3. **Lingkungan Lokal:** Pengujian dijalankan pada host pengembangan Windows dengan server PHP bawaan, bukan di balik Nginx/Apache + HTTPS.

---

## 13. Rekomendasi Perbaikan

1. **Perbaiki `folder_api_integration.mjs`:** Gunakan token `admin` untuk assertion `GET /api/audit/verify` (dan tambahkan assertion bahwa token `user` ditolak dengan HTTP 403), melalui siklus [SOP Flaw Remediation](sop-flaw-remediation.md).
2. **Perbarui Perintah `crypto-rewrap-test.mjs` di `README.md`:** Hilangkan flag `--experimental-default-type=module` agar kompatibel dengan Node.js 24+, serta perbarui pemanggilan `ReflectionMethod` pada `mfa_challenge_lock_test.php` untuk PHP 8.5.
3. **Jadwalkan Uji Manual Browser & *Penetration Test*:** Jalankan `T20`/`T21` pada Chrome/Edge aktual dan lakukan *penetration test* independen sebelum deployment produksi.

---

## 14. Kesimpulan

Berdasarkan eksekusi aktual pada tanggal 30 November 2026 terhadap commit `1ee1196`, **17 dari 18 skrip pengujian otomatis CLI** serta **pemeriksaan sintaks 37 berkas PHP** berstatus **PASS** dalam lingkungan terisolasi, membuktikan berjalannya kontrol autentikasi, JWT, otorisasi admin, CORS, *rate limiting*, upload/download chunk, *re-wrap* kunci, `PersistentStorage`, dan audit hash-chain SHA3-512. Satu skrip (`folder_api_integration.mjs`) berstatus **FAIL** karena memakai token `user` pada endpoint khusus `admin`. Mengingat belum adanya uji browser E2E otomatis dan *penetration testing* independen, pengujian ini **tidak** menyatakan sistem bebas kerentanan secara mutlak.

---

## 15. Lampiran dan Referensi Bukti

- **Skrip Pengujian:** `backend_php/tests/*`, `frontend/diagnostics/*`
- **Dokumentasi Terkait:**
  - [Panduan Instalasi dan Konfigurasi Aman](panduan-instalasi-konfigurasi-aman.md)
  - [Panduan Operasional](panduan-operasional.md)
  - [SOP Backup dan Restore](prosedur-backup-restore.md)
  - [Panduan Audit Log](panduan-audit-log.md)
  - [SOP Penanganan Insiden Keamanan](sop-penanganan-insiden-keamanan.md)
  - [SOP Flaw Remediation](sop-flaw-remediation.md)
  - [Configuration Management](configuration-management.md)
  - [Dokumentasi Perbaikan Sistem](perbaikan/README.md)

---

## 16. Tindak Lanjut Pengujian Ulang Temuan F-05 (1 Desember 2026)

Catatan hasil historis tanggal 30 November 2026 pada commit `1ee1196` (termasuk status `FAIL` pada `T15` sebelum perbaikan skrip uji) **dipertahankan utuh** pada Bagian 9–14. Berikut hasil pengujian ulang setelah perbaikan skrip `T15` dan pembaruan perintah Node.js pada tanggal **1 Desember 2026** (berbasis commit `1a58b46` + perubahan lokal `F-05` di lingkungan terisolasi):

- **Perbaikan yang Diuji:**
  - `backend_php/tests/folder_api_integration.mjs`: Menambahkan pembuatan akun uji ber-role `admin` pada seed terisolasi, memverifikasi bahwa `GET /api/audit/verify` dengan `ownerToken` (`role: 'user'`) ditolak dengan **HTTP 403**, dan memverifikasi `GET /api/audit/verify` dengan `adminToken` (`role: 'admin'`) mengembalikan **HTTP 200** (`isValid === true`). Kontrol otorisasi backend (`AuditRoutes::verify()`) tidak diubah.
  - `README.md`, `docs/panduan-instalasi-konfigurasi-aman.md`, `docs/sop-flaw-remediation.md`: Menghapus flag usang `--experimental-default-type=module` untuk perintah `node frontend/diagnostics/crypto-rewrap-test.mjs` pada Node.js `v24.22.1`.

| ID | Perintah yang Dijalankan | Hasil | Output Aktual |
| :--- | :--- | :--- | :--- |
| `T15` (Ulang) | `node backend_php/tests/folder_api_integration.mjs` | **PASS** | `PASS: create/list/nest/upload/delete folder, isolasi pemilik, dan audit.` (`EXIT=0`) |
| `T18` (Ulang) | `node frontend/diagnostics/crypto-rewrap-test.mjs` | **PASS** | `PASS: re-wrap works; long-lived Master Key remains non-extractable; old KEK is rejected; AES-GCM round-trip and incremental SHA-256 vectors pass.` (`EXIT=0`) |
| `T05` (Regresi) | `python backend_php/tests/security_stage1.py` | **PASS** | `non-admin blocked; administrator promotion works only through CLI \| malformed JWT rejected \| arbitrary CORS origin is not reflected` (`EXIT=0`) |
| `T06` (Regresi) | `python backend_php/tests/security_stage2.py` | **PASS** | `deleting completed and incomplete uploads releases quota \| 5 MiB ciphertext chunk uploads with matched PHP upload limits \| corrupt database fails closed without reset; audit v1->v2 migration verifies` (`EXIT=0`) |
| `T07` (Regresi) | `php backend_php/tests/audit_sha3_compat_test.php` | **PASS** | `RINGKASAN HASIL TEST: 29 PASSED, 0 FAILED` (`EXIT=0`) |
| `T01` (Regresi) | `python backend_php/tests/frontend_security_static.py` | **PASS** | `Upload/download memakai helper worker dan jalur unduh streaming. \| Buffer plaintext/ciphertext sementara dibersihkan di worker. \| Tidak ada pemuatan seluruh file melalui file.arrayBuffer().` (`EXIT=0`) |

*(Catatan: Pengujian manual `T19`–`T21` tetap berstatus `NOT RUN`, dan hasil pengujian ulang ini tetap tidak menggantikan kebutuhan uji browser E2E otomatis maupun penetration testing independen).*
