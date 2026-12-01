# Panduan Configuration Management Secure Vault

---

## 1. Tujuan dan Ruang Lingkup

**Tujuan dokumen ini** adalah menetapkan tata kelola *Configuration Management* (CM) untuk proyek **Secure Vault** berdasarkan kondisi aktual repository Git dan implementasi kode—mencakup identifikasi *Configuration Items* (CI), pengelolaan baseline, pengendalian perubahan, pengelolaan branch/commit, identifikasi versi, perlindungan secret, dependensi, keterlacakan perubahan, serta audit konfigurasi.

**Ruang lingkup** mencakup seluruh artefak dalam repository `secure-vault` (`backend_php/`, `frontend/`, `docs/`, skrip launcher root, `.gitignore`), serta pemisahannya dari konfigurasi dan data runtime privat (`PRIVATE_DIR`) di luar kendali versi Git.

> [!NOTE]
> Dokumen ini membedakan secara tegas antara **praktik aktual** di repository, **prosedur manual** yang dijalankan tim/administrator, dan **rekomendasi** yang belum diterapkan (mis. CI/CD, *pull request approval*, *signed commits*, dan *release tags*).

---

## 2. Peran dan Tanggung Jawab

| Peran | Tanggung Jawab dalam Configuration Management |
| :--- | :--- |
| **Pemilik Repository / Maintainer** | Mengelola branch `main`, meninjau dan menyetujui perubahan sebelum integrasi, serta menjaga agar berkas runtime/secret tidak pernah masuk ke Git. |
| **Pengembang** | Melakukan perubahan pada CI secara terkontrol, menjalankan pengujian lokal (`backend_php/tests/` & `frontend/diagnostics/`), memperbarui penanda versi/perbaikan, dan menulis pesan commit yang jelas. |
| **Penelaah Keamanan (*Reviewer*)** | Memverifikasi bahwa perubahan konfigurasi dan kode tidak melanggar isolasi web root, arsitektur *Zero-Knowledge*, atau kontrol keamanan. |
| **Administrator Sistem** | Mengelola konfigurasi lingkungan runtime (`PRIVATE_DIR`, environment variable, `secrets.php`, `smtp.json`), melakukan backup sebelum pembaruan, serta memverifikasi `production_readiness.php`. |

---

## 3. Identifikasi Configuration Items (CI)

Seluruh aset proyek diklasifikasikan ke dalam kategori *Configuration Items* berikut:

| Kategori CI | Lokasi / Contoh Artefak Aktual | Dikelola di Git? |
| :--- | :--- | :--- |
| **Kode Sumber Backend** | `backend_php/index.php`, `routes/*.php`, `middleware/*.php`, `utils/*.php`, `db/Database.php` | Ya |
| **Skema Database** | `backend_php/db/schema_sqlite.sql` (skema relasional versi `2`) | Ya |
| **Skrip Operasional & Migrasi** | `backend_php/scripts/*.php`, `start_all_php.bat`, `configure_gmail_smtp.bat`, `configure_gmail_smtp.ps1` | Ya |
| **Kode Sumber Frontend Aktif** | `frontend/index.html`, `frontend/router.php`, `frontend/styles.css`, `frontend/js/*.js`, `frontend/fonts/` | Ya |
| **Aset & Pustaka Pihak Ketiga Bundled** | `frontend/argon2-bundled.min.js`, `frontend/public/argon2-bundled.min.js` | Ya |
| **Pengujian & Diagnostik** | `backend_php/tests/*`, `frontend/diagnostics/*` | Ya |
| **Konfigurasi Kontrol Versi & Contoh** | `.gitignore`, `backend_php/config.php`, `backend_php/.htaccess`, `backend_php/.env.example` *(legacy)* | Ya |
| **Dokumentasi Resmi & Perbaikan** | `README.md`, `SECURITY_FIXES.md`, `docs/*.md`, `docs/perbaikan/*.md` | Ya |
| **Artefak Legacy (Tidak Aktif)** | `frontend/src/*`, `frontend/package.json`, `frontend/tsconfig.json`, `frontend/vite.config.ts`, `start_production.bat` | Ya *(perlu penataan/penandaan)* |
| **Secret & Data Runtime Privat** | `PRIVATE_DIR/secrets.php`, `PRIVATE_DIR/smtp.json`, `DATA_DIR/secure-vault.sqlite`, `STORAGE_DIR/`, `.env` | **Tidak** (dikecualikan oleh `.gitignore` & isolasi web root) |

---

## 4. Struktur Repository

Repository resmi (`https://github.com/11nt4n/secure-vault.git`) terorganisasi dengan struktur utama berikut:
- **Root Proyek:** Skrip peluncur Windows (`start_all_php.bat`), skrip konfigurasi SMTP (`configure_gmail_smtp.bat`, `configure_gmail_smtp.ps1`), `.gitignore`, `README.md`, `SECURITY_FIXES.md`, serta dokumen referensi proyek.
- **`backend_php/`:** REST API PHP 8, `config.php`, `.htaccess`, `db/`, `middleware/`, `routes/`, `scripts/`, `tests/`, dan `utils/`.
- **`frontend/`:** Aplikasi web statis HTML/CSS/JS ES Modules (`index.html`, `router.php`, `js/`, `styles.css`, `argon2-bundled.min.js`, `fonts/`, `diagnostics/`), serta direktori `src/` peninggalan arsitektur React/Vite sebelumnya.
- **`docs/`:** Dokumentasi resmi proyek (`panduan-instalasi-konfigurasi-aman.md`, `panduan-operasional.md`, `prosedur-backup-restore.md`, `panduan-audit-log.md`, `sop-penanganan-insiden-keamanan.md`, `sop-flaw-remediation.md`, `configuration-management.md`) dan catatan teknis perbaikan bertahap di `docs/perbaikan/`.

---

## 5. Penetapan Baseline

Dalam praktik aktual saat ini, **baseline** ditentukan secara manual melalui **hash commit pada branch `main`** dan penanda internal kode:
- **Baseline Repository:** Commit tertentu pada branch `main` (mis. `f375b07` untuk fitur *persistent local database*, atau commit dokumentasi terbaru).
- **Baseline Skema Database:** `PRAGMA user_version = 2` pada `backend_php/db/schema_sqlite.sql` dan `Database.php`.
- **Baseline Build Frontend Aktif:** Konstanta `APP_BUILD` pada `frontend/js/app.js` (`'NATIVE-V3-Folders:06.11.2026'`, diperbarui pada commit `f904c43`) sebagai penanda build UI internal, bukan *release version* resmi.
- **Baseline Format Audit:** `hash_version = 3` (SHA3-512) pada `Audit.php` dan `Database::seed()`.

**Belum tersedia:** mekanisme *Git release tag* (`git tag -l` saat ini kosong) maupun *release branch* formal. Penetapan baseline rilis bertanda *tag* direkomendasikan untuk diterapkan sebelum rilis produksi.

---

## 6. Pengendalian Perubahan

Setiap perubahan terhadap CI (kode, skema, skrip operasional, konfigurasi, maupun dokumentasi) mengikuti alur manual berikut:
1. **Identifikasi Kebutuhan Perubahan:** Perubahan dipicu oleh perbaikan kelemahan (lihat [SOP Flaw Remediation](sop-flaw-remediation.md)), peningkatan fitur, perbaikan bug, atau pembaruan dokumentasi.
2. **Evaluasi Dampak:** Periksa apakah perubahan memengaruhi skema SQLite (`PRAGMA user_version`), format *envelope encryption*, kompatibilitas audit V1/V2/V3, atau lokasi `PRIVATE_DIR`.
3. **Implementasi Terkendali:** Lakukan perubahan tanpa memodifikasi data operasional aktif dan tanpa menyisipkan secret ke dalam kode.
4. **Pengujian Sebelum Commit:** Jalankan suite pengujian yang relevan di `backend_php/tests/` serta `php -l` untuk validasi sintaks PHP.

---

## 7. Review dan Persetujuan Perubahan

- **Praktik Aktual:** Repository belum memiliki aturan *branch protection*, *pull request approval* otomatis, maupun *workflow* CI/CD (`.github/` tidak tersedia). Pemeriksaan dan persetujuan perubahan dilakukan **secara manual** oleh maintainer sebelum atau saat commit ke `main`.
- **Persetujuan Organisasi *(Rekomendasi)*:** Untuk deployment produksi, organisasi disarankan menetapkan penelaah wajib (`[Diisi oleh Organisasi]`) serta mengaktifkan aturan *branch protection* dan *pull request review* pada GitHub.

---

## 8. Pengelolaan Branch dan Commit

Berdasarkan pemeriksaan `git branch -a`, `git log`, dan `git log -1 --format="%G? %GS"`:
- **Branch Aktif:** Saat ini repository hanya menggunakan satu branch utama, yaitu **`main`** (`remotes/origin/main`).
- **Konvensi Pesan Commit:** Commit terbaru mulai menggunakan gaya terstruktur seperti `feat(storage): ...`, `feat(audit): ...`, dan `docs: ...`, meskipun commit historis awal memakai pesan bebas.
- **Signed Commits:** **Belum diterapkan** (pemeriksaan signature menunjukkan status `N` / tidak bertanda tangan GPG/SSH).
- **Aturan Kerja Aman:** Jangan melakukan *force push*, *reset* riwayat publik, atau menimpa perubahan lokal yang belum di-commit. Gunakan `git diff --check` sebelum melakukan commit.

---

## 9. Identifikasi Versi dan Rilis

Identifikasi versi saat ini tersebar pada beberapa penanda teknis:
- **Penanda Build Frontend Aktif:** `APP_BUILD` pada `frontend/js/app.js` (`'NATIVE-V3-Folders:06.11.2026'`, commit `f904c43`) beserta parameter *cache-busting* pada `frontend/index.html` (`styles.css?v=35`, `argon2-bundled.min.js?v=9`, `js/app.js?v=43`). Penanda ini merupakan stempel build internal dan **bukan** *release version* resmi. Sementara itu, `NATIVE-V6-2026.11.02` dan `NATIVE-V9-2026.11.04` pada `README.md` merupakan catatan build historis, sedangkan penanda statis pada `frontend/diagnostics/argon2-self-test.*` dan `frontend/js/crypto.js` masih memerlukan tindak lanjut terpisah.
- **Versi Skema Database:** `PRAGMA user_version = 2` (`schema_sqlite.sql` & `Database.php`) — pengenal terpisah dari build frontend.
- **Versi Hash Audit:** `hash_version = 3` (`Audit.php`) — pengenal terpisah dari build frontend dan skema database.
- **Release Tag Git:** **Belum tersedia** (`git tag -l` kosong). Disarankan mengadopsi *Semantic Versioning* melalui *annotated tag* (`vX.Y.Z`) pada setiap rilis resmi.

---

## 10. Pengelolaan Secret dan Konfigurasi Sensitif

Detail konfigurasi secret dan SMTP dijelaskan pada [Panduan Instalasi dan Konfigurasi Aman](panduan-instalasi-konfigurasi-aman.md). Dalam kerangka Configuration Management:
- **Pemisahan dari Kendali Versi:** `.gitignore` mengecualikan `var/`, `/var/secure-vault/`, `.env`, `.env.local`, `.env.*.local`, `backend_php/storage/*`, `backend_php/data/*.json`, `backend_php/data/*.sqlite`, dan `backend_php/data/.jwt_secret`.
- **Isolasi Runtime (`config.php`):** `PRIVATE_DIR` (`secrets.php`, `smtp.json`), `DATA_DIR`, dan `STORAGE_DIR` **wajib berada di luar web root** (`backend_php/`). Aplikasi melempar `RuntimeException` jika isolasi dilanggar.
- **Catatan Berkas Contoh Lama:** `backend_php/.env.example` masih memuat nama variabel lama (`SV_DATA_DIR`, `DEMO_MODE`, `ALLOW_REGISTRATION`, `ADMIN_PASSWORD`) yang tidak dipakai oleh `backend_php/config.php` (`Env::load()` tidak dipanggil otomatis). Perubahan atau pembersihan berkas contoh tersebut perlu dilakukan melalui pengendalian perubahan resmi.

---

## 11. Pengelolaan Dependensi

- **Backend PHP:** **Tidak menggunakan Composer** (`composer.json` tidak ada). Seluruh fungsionalitas bergantung pada PHP 8+ dan ekstensi standar/eksternal (`pdo_sqlite`, `openssl`, `hash`, `json`, `pcre`).
- **Frontend Aktif:** **Tidak menggunakan `npm` saat runtime**; dependensi kriptografi pihak ketiga dibundel langsung di repository pada `frontend/argon2-bundled.min.js` (serta salinan di `frontend/public/argon2-bundled.min.js`).
- **Artefak Dependensi Lama:** `frontend/package.json` dan `frontend/package-lock.json` masih tersimpan di repository untuk struktur React/Vite terdahulu, namun tidak dipakai oleh launcher aktif (`start_all_php.bat` dan `frontend/router.php`).
- **Pemantauan Kerentanan Dependensi:** **Belum otomatis**; pembaruan PHP, SQLite, dan `argon2-bundled.min.js` dipantau secara manual sesuai [SOP Flaw Remediation](sop-flaw-remediation.md).

---

## 12. Status Accounting dan Keterlacakan Perubahan

Keterlacakan perubahan pada proyek saat ini dilakukan melalui:
1. **Riwayat Commit Git (`git log`):** Mencatat setiap perubahan file, waktu, penulis, dan pesan commit pada branch `main`.
2. **Dokumentasi Perbaikan Terstruktur (`docs/perbaikan/`):** Indeks pada [docs/perbaikan/README.md](perbaikan/README.md) dan dokumen teknis `01`–`04` mencatat ruang lingkup, file yang dimodifikasi, dan hasil pengujian setiap modul perbaikan besar.
3. **Catatan Perbaikan Keamanan:** [SECURITY_FIXES.md](../SECURITY_FIXES.md) mencatat ringkasan perbaikan iterasi awal.

---

## 13. Backup dan Pemulihan Konfigurasi

- **Konfigurasi & Kode di Git:** Terlacak melalui riwayat commit GitHub (`origin/main`).
- **Konfigurasi & Secret Runtime (`PRIVATE_DIR/secrets.php`, `smtp.json`, environment variable, `DATA_DIR`, `STORAGE_DIR`):** Tidak berada di Git dan harus dicadangkan serta dipulihkan secara manual sesuai [SOP Backup dan Restore](prosedur-backup-restore.md).

---

## 14. Audit dan Evaluasi

Administrator dan maintainer melakukan pemeriksaan konfigurasi secara berkala melalui:
- **Pemeriksaan Kesiapan Lingkungan (`production_readiness.php`):** Memverifikasi secret, isolasi web root, izin direktori (`0700`/`0600`), integritas SQLite, mode WAL, dan skema versi `2`.
- **Pemeriksaan Kebersihan Repository:** Memastikan `git status --short` bersih dari file runtime/secret sebelum rilis dan `.gitignore` tetap efektif.
- **Evaluasi Berkala:** Meninjau keselarasan antara `README.md`, `backend_php/.env.example`, artefak legacy (`frontend/src/`, `start_production.bat`), dan kode aktif agar tidak membingungkan operator baru.

---

## 15. Checklist dan Formulir Pencatatan Perubahan

### 15.1 Checklist Configuration Management
- [ ] Perubahan dilakukan pada repository resmi dan didasarkan pada baseline commit yang jelas.
- [ ] Tidak ada secret, password, token, atau file runtime (`.sqlite`, `secrets.php`, `smtp.json`) yang masuk staging Git.
- [ ] Dampak terhadap skema database, enkripsi, dan kompatibilitas audit telah dievaluasi.
- [ ] Pengujian terkait dan `git diff --check` telah dijalankan dengan hasil bersih.
- [ ] Dokumentasi terkait (`docs/` atau `docs/perbaikan/`) diperbarui bila ada perubahan perilaku/konfigurasi.

### 15.2 Formulir Pencatatan Perubahan Konfigurasi (*Change Record*)

| Kolom | Isian |
| :--- | :--- |
| **ID Perubahan** | `CHG-[YYYY]-[NNN]` |
| **Tanggal & Pengusul** | `[YYYY-MM-DD — Nama / Peran]` |
| **Baseline Commit Awal** | `[Hash commit sebelum perubahan]` |
| **Configuration Items Terdampak** | `[Daftar file/komponen]` |
| **Ringkasan & Alasan Perubahan** | `[Deskripsi singkat tanpa secret]` |
| **Dampak Kompatibilitas & Data** | `[Ada / Tidak — jelaskan jika menyentuh skema/kunci]` |
| **Hasil Pengujian & Validasi** | `[Daftar skrip uji PASS & production_readiness.php]` |
| **Persetujuan** | `[Diisi oleh Organisasi]` |
| **Commit Hash / Tag Hasil** | `[Hash commit setelah integrasi]` |
