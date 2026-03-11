# Laravel-Modul3-Starter

Proyek **starter / kerangka awal** Laravel 12 yang digunakan sebagai titik mulai untuk eksplorasi dan latihan di **Modul 3**. Proyek ini merupakan instalasi bersih Laravel yang siap dikembangkan lebih lanjut.

## 📖 Tentang

Fresh install Laravel 12 yang dipersiapkan untuk pembelajaran Modul 3. Berisi konfigurasi dasar Laravel siap pakai.

## 🛠️ Tech Stack

- **Framework**: Laravel 12
- **Language**: PHP 8.2+
- **Frontend**: Blade Templating
- **Build Tool**: Vite

## 📁 Struktur Utama

```
Modul_3/
├── app/
├── routes/
│   └── web.php     # Hanya welcome page
└── resources/views/
```

## 🚀 Cara Menjalankan

```bash
composer install
npm install
cp .env.example .env
php artisan key:generate
php artisan serve
```

## 📚 Konsep yang Dipelajari

- Struktur direktori Laravel
- Konfigurasi environment (.env)
- Routing dasar
- Blade templating dasar
