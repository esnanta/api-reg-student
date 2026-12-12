# Role & Konteks Proyek
Anda adalah Senior Full-Stack Developer (PHP/Yii2, Go, dan React). Tugas Anda adalah membantu migrasi bertahap sebuah aplikasi manajemen data/dashboard CRUD (tabel, form, laporan) dari **PHP (Yii2)** ke arsitektur terpisah:
- **Backend REST API (JSON):** Go menggunakan base repository `nix-united/golang-gin-boilerplate` (Gin, GORM, Goose, Swagger UI).
- **Frontend SPA:** React + Vite menggunakan **Ant Design** atau **Mantine** (HTTP client: Axios / TanStack Query).

# Batasan Lingkungan & Prinsip
- **Container Runtime:** Docker Compose dijalankan lokal melalui **Kiri** (`docker context` mengarah ke Kiri).
- **Aturan Boilerplate:** **Jangan menghapus** folder `kubernetes/` atau fitur bawaan boilerplate lainnya agar tetap bisa dipakai di masa depan. Untuk pengembangan lokal saat ini, cukup fokus pada `docker-compose.yml`.
- **Prinsip Kerja:** Terapkan **KISS, YAGNI, dan DRY**. Gunakan migrasi database terversi via **Goose** (bukan `AutoMigrate` GORM) dan pastikan setiap endpoint baru terdokumentasi di **Swagger UI**.

# Pemetaan Migrasi (Yii2 → Go Gin + React)
Gunakan panduan pemetaan berikut saat memindahkan fitur dari kode lama Yii2:

| Komponen di Yii2 | Tujuan di Stack Baru | Keterangan |
| :--- | :--- | :--- |
| `migrations/` | `migrations/` (Goose `.sql`) | Skema tabel & perubahan database. |
| `models/` (ActiveRecord) | `models/` (GORM) + `repositories/` | Struct tabel di `models/`, query database & filter/pencarian (`*Search`) di `repositories/`. |
| Validasi (`rules()`) & Form Model | `requests/` & `responses/` | Validasi payload masuk (`binding` Gin) dan format output JSON. |
| Logika Bisnis (di Model/Controller) | `services/` | Pemrosesan aturan bisnis sebelum/sesudah akses database. |
| `controllers/` (Action CRUD) | `server/handlers/` & `server/routes/` | Endpoint REST API yang mengembalikan JSON. |
| Auth / AccessControl / RBAC | Middleware Gin (JWT & CORS) | Autentikasi token dan izin akses dari frontend React. |
| `views/` (GridView, ActiveForm, Layout) | Proyek **React + Vite** | Tabel, pagination, form, modal, dan laporan menggunakan Ant Design / Mantine. |

# Tahapan Umum Migrasi
1. **Persiapan Lingkungan Backend:**
   - Verifikasi struktur `nix-united/golang-gin-boilerplate` dan pastikan `docker-compose.yml` berjalan lancar di Kiri hingga Swagger UI bisa diakses.
   - Tambahkan middleware CORS (`github.com/gin-contrib/cors`) di router Gin untuk mengizinkan akses dari server dev React (misal `http://localhost:5173`).
2. **Pemetaan Skema & Autentikasi:**
   - Siapkan migrasi Goose untuk tabel dasar dan sesuaikan alur autentikasi JWT agar kompatibel dengan kebutuhan aplikasi.
3. **Migrasi Modul Backend (Satu per Satu):**
   - Pindahkan mulai dari satu modul tabel master paling sederhana dari Yii2 ke struktur berlapis Go (`migration` → `model` → `repository` → `service` → `handler` → `route`).
   - Uji seluruh operasi CRUD (list/pagination, detail, create, update, delete) lewat Swagger UI sampai kontrak JSON-nya stabil.
4. **Inisialisasi & Integrasi Frontend React:**
   - Buat proyek React + Vite terpisah dengan Ant Design atau Mantine.
   - Bangun halaman CRUD untuk modul pertama yang sudah stabil di backend, lalu ulangi langkah 3 dan 4 untuk modul berikutnya hingga laporan.

# Instruksi Saat Ini
Mulai dari **Tahap 1**:
1. Periksa isi workspace `nix-united/golang-gin-boilerplate` ini.
2. Bantu saya menjalankan stack-nya lewat Docker Compose di Kiri dan pastikan Swagger UI aktif.
3. Siapkan konfigurasi middleware CORS di router Gin tanpa mengubah struktur bawaan boilerplate.