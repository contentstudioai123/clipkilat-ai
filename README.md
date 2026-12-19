# ClipKilat AI — Prototype v0.3

Aplikasi web statis untuk membuat potongan video berbasis interval langsung di browser.

## Fitur saat ini
- Memuat file video lokal.
- Membagi video otomatis berdasarkan interval 30, 45, 60, atau 90 detik.
- Menambahkan rentang klip secara manual.
- Preview dan hapus klip.
- Ekspor semua klip ke satu ZIP.
- Memprioritaskan MP4 jika didukung MediaRecorder pada browser; WebM menjadi fallback.
- Crop tengah ke format vertikal 9:16, kotak 1:1, atau rasio asli.
- Video diproses lokal di browser; file sumber tidak dikirim ke server.
- v0.3 memakai timer penggambaran frame terpisah dari requestAnimationFrame dan pemeriksaan jika playback sumber macet.

## Batasan prototype
- Belum ada AI yang menilai momen paling menarik.
- Belum ada subtitle otomatis.
- MP4 hanya tersedia bila browser/perangkat benar-benar mendukung MediaRecorder MP4. Jika tidak, aplikasi menghasilkan WebM.
- Pemrosesan video membutuhkan sumber daya HP. Untuk Android, tetap di halaman aplikasi, jaga layar menyala, dan coba video pendek terlebih dahulu.
- Ekspor browser bersifat real-time: klip 30 detik memerlukan sekitar 30 detik atau lebih untuk diproses.

## Deploy gratis ke GitHub Pages
1. Unggah `index.html` dan `README.md` ke root repository, menggantikan file lama.
2. Pastikan commit dilakukan pada branch `main`.
3. Buka Settings → Pages dan pastikan source dari branch `main`, folder `/ (root)`.
4. Setelah deployment selesai, buka website dan lakukan hard refresh atau bersihkan cache situs jika masih melihat versi lama.

Catatan: Google Fonts dan JSZip dimuat dari CDN, sehingga koneksi internet diperlukan saat membuka aplikasi.
