# Candaria

Aplikasi kasir dan pengelolaan kantin berbasis web. Catat transaksi, stok titipan, dan setoran penjual. Candaria juga menyediakan laporan penjualan dan marketplace siswa yang dapat diaktifkan sesuai kebutuhan.

## Menjalankan di komputer sendiri

Siapkan PHP 8.3 atau lebih baru dengan dukungan PDO SQLite, Composer 2, dan Node.js 20.19 atau 22.12 ke atas. Konfigurasi bawaan memakai SQLite.

```bash
git clone https://github.com/rey-hub1/candaria.git
cd candaria
composer install
npm ci
cp .env.example .env
php artisan key:generate
touch database/database.sqlite
php artisan migrate --seed
```

Jalankan `php artisan serve` dan `npm run dev` di terminal terpisah, lalu buka [http://localhost:8000](http://localhost:8000). Seeder mengisi akun dan data awal untuk pengembangan lokal.

Untuk membangun aset produksi, jalankan `npm run build`. Jalankan `composer test` untuk menguji aplikasi.

## Teknologi

Laravel 13, React, Inertia.js, Tailwind CSS 4, Vite, dan SQLite. Antarmuka web mendukung PWA.

## Lisensi

[MIT](LICENSE).
