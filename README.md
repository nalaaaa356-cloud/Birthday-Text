# Happy Birthday My Love

Website ulang tahun interaktif yang romantis.

## Cara Menjalankan

### Di Desktop
1. Buka terminal/command prompt
2. Navigasi ke folder project: `cd path/to/Happy-Birthday-My-Love-main`
3. Jalankan server: `python -m http.server 8000`
4. Buka browser dan akses: `http://localhost:8000`

### Di HP/Android
Untuk melihat gambar dengan benar di HP, jangan buka file HTML langsung. Gunakan server web lokal:

1. Install app "Simple HTTP Server" atau "Servers Ultimate" dari Play Store
2. Buka app dan pilih folder project
3. Start server
4. Buka browser HP dan akses alamat yang diberikan app (biasanya http://localhost:8080 atau http://192.168.x.x:8080)

### Alternatif
- Upload semua file ke hosting web (GitHub Pages, Netlify, dll.)
- Gunakan USB debugging untuk serve dari PC

## Masalah yang Diketahui
- Gambar tidak muncul jika file dibuka langsung (file:///) karena kebijakan keamanan browser
- Pastikan menggunakan protokol HTTP (http://) untuk loading gambar

## File yang Dibutuhkan
- index.html
- willieee.jpeg (atau wiliee.jpeg)