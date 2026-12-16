# FEAR — Field Activity Engineering

Aplikasi pengelolaan **work order** dan **kunjungan lapangan engineer**: dari kantor membuat dan
menugaskan pekerjaan, sampai engineer check-in GPS, foto dokumentasi dan mencatat material di lokasi.

- **Tampilan:** SvelteKit 3 (Svelte 5 + Tailwind CSS 4), di-build jadi file statis (SPA).
- **Backend:** PHP 8.1+ murni di folder [`api/`](api/), tanpa Composer dan tanpa Node.js di server.
- **Database:** MySQL 5.7+ / MariaDB 10.3+ ([`api/schema.sql`](api/schema.sql)).

Jadi FEAR bisa dipasang di **shared hosting cPanel biasa** (PHP + MySQL).

Gambaran arsitektur lengkap (diagram sistem, alur request, model data): [`docs/arsitektur.html`](docs/arsitektur.html).

## Fitur

- **Dashboard:** ringkasan work order terbuka, sedang dikerjakan, selesai dan kunjungan hari ini.
- **Work order:** buat, ubah, tugaskan ke tim (ketua + anggota), prioritas dan status
  (`draft → assigned → in_progress → on_hold → completed / cancelled`).
- **Aktivitas lapangan:** check-in dengan lokasi GPS, foto dokumentasi, material terpakai, hasil kunjungan.
- **Master data:** pelanggan, lokasi (site), jenis aktivitas, material.
- **Pengguna:** kelola akun dan peran.
- **Login & lupa password:** sesi via cookie, link reset password lewat email.
- **Nyaman di HP:** tampilan responsif, menu ringkas di layar kecil.

### Peran pengguna

| Peran        | Akses                                                                 |
| ------------ | --------------------------------------------------------------------- |
| `admin`      | Semua, termasuk kelola pengguna.                                      |
| `supervisor` | Dashboard, work order, aktivitas, master data.                        |
| `engineer`   | Dashboard, work order dan aktivitas lapangan yang ditugaskan padanya. |

## Pasang di shared hosting

1. **Buat file zip** (di laptop, butuh Node.js):

   ```bash
   npm run package
   ```

   Hasilnya `dist/fear-hosting.zip`. Zip ini **tidak** berisi `api/config.php`, foto lokal maupun
   `api/storage/mail.log`.

2. **Siapkan hosting** di cPanel:
   - _Select PHP Version_ → pilih **PHP 8.1 atau lebih baru**, pastikan ekstensi `pdo_mysql` aktif.
   - _MySQL Databases_ → buat database + user, lalu beri user itu **ALL PRIVILEGES** ke database tersebut.
   - Pastikan domain/subdomain sudah **SSL (https)**, karena GPS di HP hanya jalan lewat https.
     Biasanya cukup jalankan _SSL/TLS Status_ → _Run AutoSSL_.

3. **Upload & ekstrak**: _File Manager_ → buka folder domain/subdomain (mis. `public_html` atau
   `public_html/fear` untuk subdomain `fear.domainanda.com`) → _Upload_ `fear-hosting.zip` → klik kanan → _Extract_.
   Aktifkan _Show Hidden Files_ untuk memastikan file `.htaccess` ikut terekstrak.

   > FEAR harus dipasang di **root** domain atau subdomain, bukan di sub-folder seperti `domain.com/fear`.

4. **Jalankan penginstal**: buka `https://domain-anda/api/install`, isi data database dan akun admin pertama.
   Penginstal membuat tabel, data master awal, akun admin, dan file `api/config.php`, lalu terkunci otomatis.

5. Buka `https://domain-anda` dan login dengan akun admin tadi. Hapus file zip dari server.

### Update ke versi baru

1. Buat zip baru (`npm run package`), upload dan ekstrak menimpa file lama. `api/config.php` dan foto di
   `api/storage/uploads/` tidak ada di dalam zip, jadi aman tidak tertimpa.
2. Jalankan isi `api/schema.sql` lewat phpMyAdmin → tab _SQL_. Aman diulang; tabel baru ikut dibuat.
3. Cek `api/config.php` di server punya semua kunci di tabel [Konfigurasi](#konfigurasi) (instalasi lama
   mungkin belum punya `app_url`).

### Backup

Database (phpMyAdmin → _Export_) + folder `api/storage/uploads/` (foto kunjungan).

## Konfigurasi

File `api/config.php` (dibuat penginstal, contoh di [`api/config.sample.php`](api/config.sample.php)):

| Kunci        | Isi                                                                                     |
| ------------ | --------------------------------------------------------------------------------------- |
| `db`         | `host`, `port`, `name`, `user`, `pass` koneksi MySQL.                                   |
| `app_url`    | Alamat aplikasi, mis. `https://fear.domainanda.com`. Dipakai untuk link di email.       |
| `mail_from`  | Alamat pengirim email. Kosong = `noreply@<domain app_url>`.                             |
| `upload_dir` | Folder foto kunjungan. Default `api/storage/uploads`.                                   |
| `debug`      | `true` hanya di laptop: tampilkan error asli dan tulis email ke `api/storage/mail.log`. |

**Email lupa password** dikirim lewat `mail()` bawaan PHP; di cPanel biasanya langsung jalan tanpa
setting SMTP. Setelah pasang, coba fitur _Lupa password?_ dengan email asli untuk memastikannya.

## Development di laptop

Butuh Node.js 22+, PHP 8.1+ (mis. dari XAMPP) dan MySQL/MariaDB.

1. Salin `api/config.sample.php` jadi `api/config.php`, isi koneksi database lokal dan set `'debug' => true`.
2. Buat tabel: impor `api/schema.sql` ke database (atau buka `/api/install` tanpa `config.php`).
3. Jalankan:

   ```bash
   npm install
   ```

   ```bash
   npm run dev
   ```

   `npm run dev` otomatis ikut menjalankan server PHP untuk `api/` di port 8787 (php.exe dicari di
   env `PHP_BIN`, PATH, atau `C:\xampp\php\php.exe`). Buka http://localhost:5173.

| Perintah          | Fungsi                                                                 |
| ----------------- | ---------------------------------------------------------------------- |
| `npm run dev`     | Frontend + API PHP di http://localhost:5173                            |
| `npm run dev:lan` | Sama, tapi lewat https agar bisa dites dari HP di WiFi yang sama (GPS) |
| `npm run check`   | Cek tipe TypeScript / Svelte                                           |
| `npm run lint`    | Prettier + ESLint                                                      |
| `npm run format`  | Rapikan format kode                                                    |
| `npm run package` | Build + bungkus jadi `dist/fear-hosting.zip`                           |

Email di laptop tidak benar-benar terkirim; dengan `debug` aktif isinya (termasuk link reset password)
ada di `api/storage/mail.log`.

## Struktur

| Folder / file          | Isi                                                                       |
| ---------------------- | ------------------------------------------------------------------------- |
| `src/routes/`          | Halaman. Tiap halaman memuat datanya dari `GET /api/<path halaman>`.      |
| `src/routes/(app)/`    | Halaman yang butuh login (dashboard, work order, aktivitas, master, ...). |
| `src/lib/api.ts`       | Pemanggil `GET` ke API; 401 → ke halaman login.                           |
| `src/lib/enhance.ts`   | Pengirim form ke API PHP (`POST /api/<path>?/<aksi>`).                    |
| `api/index.php`        | Pintu masuk API (semua `/api/*` dan `/files/*` diarahkan ke sini).        |
| `api/routes/`          | Endpoint per modul: auth, password_reset, dashboard, work_orders, dll.    |
| `api/lib/`             | Koneksi DB, login/sesi, validasi form, router, email.                     |
| `api/schema.sql`       | Skema database (aman dijalankan ulang).                                   |
| `api/install.php`      | Penginstal web, terkunci setelah `config.php` ada.                        |
| `api/storage/uploads/` | Foto kunjungan (tidak bisa diakses langsung; lewat `/files/...` + login). |
| `static/.htaccess`     | Aturan rewrite Apache/LiteSpeed (ikut ke hasil build).                    |
| `scripts/package.ts`   | Pembuat zip hosting.                                                      |
| `docs/`                | Dokumentasi arsitektur.                                                   |

## Keamanan

- Sesi login via cookie `fear_session` (httponly, SameSite=Lax, secure di https); database hanya menyimpan
  hash SHA-256 token. Sesi berlaku 30 hari dan diperpanjang otomatis.
- Login dibatasi 5 kali gagal per 15 menit. Password minimal 8 karakter.
- Semua form wajib header `X-Fear-Request` dan `Origin` yang sama (proteksi CSRF).
- Link reset password berlaku 60 menit, sekali pakai, dan mengeluarkan semua sesi lama setelah dipakai.
- Folder `api/lib`, `api/routes` dan `api/storage` tidak bisa dibuka langsung dari web.
- `.htaccess` memaksa https dan mematikan directory listing.

## Troubleshooting

| Gejala                                      | Penyebab / solusi                                                                                |
| ------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| Halaman selain beranda 404                  | `.htaccess` tidak ikut terekstrak. Aktifkan _Show Hidden Files_ lalu ekstrak ulang.              |
| Terbuka halaman penginstal terus            | `api/config.php` belum ada atau tidak terbaca.                                                   |
| GPS tidak jalan di HP                       | Situs belum https. Jalankan AutoSSL di cPanel.                                                   |
| Upload foto gagal                           | Folder `api/storage/uploads` harus bisa ditulisi (permission 755).                               |
| Email lupa password tidak masuk             | Cek folder spam, isi `mail_from` dengan alamat di domain sendiri, cek `mail()` aktif di hosting. |
| Link di email mengarah ke domain yang salah | Isi `app_url` di `api/config.php`.                                                               |
| `npm run dev` jalan tapi API error          | PHP tidak ditemukan. Set env `PHP_BIN` ke lokasi `php.exe`.                                      |
