# Build RESTful API — Integrasi Aplikasi Enterprise (IS-06-02)

**Pengembang:**
- **Nama:** Muhammad Hendri Adi Fardana
- **NIM:** `1204220127`
- **Mata Kuliah:** Integrasi Aplikasi Enterprise (IS-06-02) — S1 Sistem Informasi, Telkom University Surabaya

---

## Ringkasan & Highlight Proyek

RESTful API berbasis **Laravel** (`restful-api-playground`) yang menyediakan endpoint CRUD data mahasiswa (`students`) dengan format respons JSON terstandar (`StudentResource`) serta autentikasi berbasis **JWT (`tymon/jwt-auth`)** untuk pendaftaran dan *login* pengguna[cite: 1, 2, 3, 4, 5, 8, 9].

- **CRUD & Validasi:** Mendukung operasi `GET`, `POST`, `PUT`, dan `DELETE` pada `/api/students` beserta penanganan respons sukses dan gagal[cite: 4, 5, 6, 7].
- **Autentikasi Token:** Mengintegrasikan `tymon/jwt-auth` melalui `AuthController` dan *guard* `api` (`driver: jwt`) pada `/api/register` serta `/api/login`[cite: 7, 8, 9].
- **Dokumentasi & Pengujian:** Dilengkapi dokumentasi Postman interaktif dan skenario uji *status code* (`200 OK`, `400 Bad Request`, `401 Unauthorized`)[cite: 1, 7, 8, 9].

## Tautan Proyek

- **GitHub:** `https://github.com/hendrii1/IAE_2_RestfulAPI`[cite: 1]
- **Dokumentasi Postman:** `https://documenter.getpostman.com/view/35042464/2sB2cYbzbW#cd29fb36-10ba-4a7f-b3b2-7ccec47a40a1`[cite: 1]

## Komponen Utama

- `app/Models/Student.php` — Model Eloquent (`nim`, `name`, `email`, `address`, `phone`)
- `database/migrations/*_create_table_student.php` — Migrasi skema tabel `students`
- `database/factories/StudentFactory.php` — Generator data *dummy* mahasiswa
- `app/Http/Resources/StudentResource.php` — Formatter respons JSON (`status`, `message`, `resource`/`data`)
- `app/Http/Controllers/StudentController.php` — *API resource controller* untuk `/api/students`
- `app/Http/Controllers/AuthController.php` — *Controller* autentikasi (`/api/register` & `/api/login`) dengan JWT[cite: 2, 3, 4, 5, 7, 8, 9]

## Cara Menjalankan

1. Masuk ke folder proyek (`restful-api-playground`) dan atur konfigurasi basis data[cite: 2, 3].
2. Jalankan migrasi basis data:
   ```bash
   php artisan migrate
   ```
3. Pasang `tymon/jwt-auth` dan pastikan *guard* `api` memakai *driver* `jwt` di `config/auth.php`[cite: 8]:
   ```bash
   composer require tymon/jwt-auth
   ```
4. Jalankan server lokal Laravel (`http://127.0.0.1:8000`)[cite: 1]:
   ```bash
   php artisan serve
   ```

## Daftar Endpoint

- `GET {{base_url}}/api/students` — Mengambil seluruh data mahasiswa
- `POST {{base_url}}/api/students` — Menambah data mahasiswa baru
- `GET {{base_url}}/api/students/{id}` — Mengambil detail mahasiswa berdasarkan `id`
- `PUT {{base_url}}/api/students/{id}` — Memperbarui data mahasiswa berdasarkan `id`
- `DELETE {{base_url}}/api/students/{id}` — Menghapus data mahasiswa berdasarkan `id`
- `POST {{base_url}}/api/register` — Mendaftarkan akun pengguna baru
- `POST {{base_url}}/api/login` — *Login* dan mengambil `access_token` JWT[cite: 4, 5, 6, 7, 8, 9]