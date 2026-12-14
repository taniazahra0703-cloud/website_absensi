# Cara Pasang (di folder project `absensi` yang sudah ada)

1. Extract ZIP ini ke `C:\xampp\htdocs\absensi` (pilih **Replace** jika diminta menimpa file).
2. Buka terminal di folder project, jalankan:

```
composer install
composer require barryvdh/laravel-dompdf
```

3. Buat database kosong `absensi` lewat phpMyAdmin (http://localhost/phpmyadmin), lalu edit `.env`:

```
APP_TIMEZONE=Asia/Jakarta
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=absensi
DB_USERNAME=root
DB_PASSWORD=
```

4. Lanjutkan:

```
php artisan key:generate
php artisan migrate --seed
php artisan storage:link
php artisan serve
```

5. Buka http://127.0.0.1:8000

Akun demo: `admin@absensi.test` / `password` (admin) dan `guru@absensi.test` / `password` (guru).
Catatan: jika memakai Laravel 10, atur zona waktu di `config/app.php` (`'timezone' => 'Asia/Jakarta'`).
