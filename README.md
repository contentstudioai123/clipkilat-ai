# ClipKilat AI — Prototype v0.1

Aplikasi web statis untuk membuat potongan video berbasis interval langsung di browser.

## Fitur saat ini
- Memuat file video lokal.
- Membagi video otomatis berdasarkan interval 30, 45, 60, atau 90 detik.
- Menambahkan rentang klip secara manual.
- Preview dan hapus klip.
- Ekspor semua klip ke satu ZIP berisi video WebM.
- Crop tengah ke format vertikal 9:16 atau kotak 1:1.
- Video diproses di browser, tidak diunggah ke server.

## Batasan prototype
- Belum ada AI yang menilai momen paling menarik.
- Belum ada subtitle otomatis atau ekspor MP4.
- Ekspor menggunakan MediaRecorder dan WebM; dukungan tergantung browser/perangkat.
- Uji dengan video pendek terlebih dahulu. Video berdurasi panjang atau berukuran besar dapat membebani memori HP.

## Deploy gratis ke GitHub Pages
1. Buat repository GitHub bernama `clipkilat-ai`.
2. Unggah `index.html` dan `README.md` ke root repository.
3. Buka **Settings → Pages**.
4. Pada **Build and deployment**, pilih **Deploy from a branch**.
5. Pilih branch `main`, folder `/ (root)`, lalu **Save**.
6. Tunggu proses deployment selesai. Situs biasanya tersedia pada `https://USERNAME.github.io/clipkilat-ai/`.

Catatan: Google Fonts dan JSZip dimuat dari CDN, sehingga koneksi internet diperlukan saat membuka aplikasi.
