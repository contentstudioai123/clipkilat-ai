# ClipKilat AI — Prototype v0.2

Aplikasi web statis untuk membuat potongan video berbasis interval langsung di browser.

## Fitur saat ini
- Memuat file video lokal.
- Membagi video otomatis berdasarkan interval 30, 45, 60, atau 90 detik.
- Menambahkan rentang klip secara manual.
- Preview dan hapus klip.
- Ekspor semua klip ke satu ZIP; aplikasi memprioritaskan MP4 (H.264/AAC) jika didukung browser, lalu menggunakan WebM sebagai fallback.
- Crop tengah ke format vertikal 9:16 atau kotak 1:1.
- Video diproses di browser, tidak diunggah ke server.

## Batasan prototype
- Belum ada AI yang menilai momen paling menarik.
- Belum ada subtitle otomatis atau ekspor MP4.
- Ekspor menggunakan MediaRecorder. MP4 dipilih jika didukung browser/perangkat; WebM menjadi fallback. Tidak semua perangkat Android mendukung MP4 melalui MediaRecorder.
- Uji dengan video pendek terlebih dahulu. Video berdurasi panjang atau berukuran besar dapat membebani memori HP.

## Deploy gratis ke GitHub Pages
1. Buat repository GitHub bernama `clipkilat-ai`.
2. Unggah `index.html` dan `README.md` ke root repository.
3. Buka **Settings → Pages**.
4. Pada **Build and deployment**, pilih **Deploy from a branch**.
5. Pilih branch `main`, folder `/ (root)`, lalu **Save**.
6. Tunggu proses deployment selesai. Situs biasanya tersedia pada `https://USERNAME.github.io/clipkilat-ai/`.

Catatan: Google Fonts dan JSZip dimuat dari CDN, sehingga koneksi internet diperlukan saat membuka aplikasi.


## Catatan format ekspor v0.2
- Aplikasi memeriksa format dengan `MediaRecorder.isTypeSupported()` dan mengutamakan MP4.
- Jika browser tidak mendukung perekaman MP4, hasil ekspor tetap WebM. File WebM bisa diputar dengan pemutar yang mendukung WebM (misalnya VLC), tetapi mungkin tidak terbuka di aplikasi Galeri bawaan.
- Dukungan format perlu diuji pada browser dan perangkat yang digunakan; `isTypeSupported()` menunjukkan kemampuan format, tetapi proses encode tetap dapat gagal bila sumber daya perangkat tidak cukup.
