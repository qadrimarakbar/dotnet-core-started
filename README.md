# MyWebAppMvc

Ini adalah aplikasi web berbasis ASP.NET Core MVC. Project ini menggunakan Entity Framework Core dan terhubung ke database MySQL.

## Fitur
- CRUD Kategori
- CRUD Produk
- Relasi antara Produk dan Kategori
- Validasi data
- Tampilan modern menggunakan Bootstrap

## Struktur Project
- `Controllers/` — Controller untuk mengelola request aplikasi
- `Models/` — Model data aplikasi
- `Data/` — Konteks database (AppDbContext)
- `Migrations/` — File migrasi Entity Framework
- `Views/` — File tampilan (Razor Views)
- `wwwroot/` — File statis (CSS, JS, gambar)

## Prasyarat
- .NET 9 SDK
- MySQL Server

## Cara Menjalankan
1. **Clone repository**
   ```bash
   git clone
   cd MyWebAppMvc
   ```
2. **Konfigurasi Database**
   - cp .env.example .env
3. **Jalankan Migrasi Database**
   ```powershell
   dotnet ef database update
   ```
4. **Jalankan Aplikasi**
   ```powershell
   dotnet run
   ```
5. Buka browser ke `https://localhost:5001` atau sesuai output terminal.

## Perintah Penting
- Membuat migrasi baru:
  ```powershell
  dotnet ef migrations add NamaMigrasi
  ```
- Update database:
  ```powershell
  dotnet ef database update
  ```

## Lisensi
Project ini bebas digunakan untuk pembelajaran.
