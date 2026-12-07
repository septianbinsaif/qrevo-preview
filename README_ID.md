# QREVO — Barcode Generator | GitHub Pages

**Landing page QREVO versi terbaru: 12.4.5**  
Repository: https://github.com/septianbinsaif/qrevo-preview  
Website: https://septianbinsaif.github.io/qrevo-preview/  
Aplikasi QREVO: https://is.gd/QREVO

## Isi paket

- `index.html` — landing page promosi dan informasi fitur QREVO, panduan pendaftaran, FAQ, dan ajakan daftar.
- `QREVO-BARCODE-GENERATOR.apk` — APK Android yang disertakan pada arsip repository terakhir. Berkas APK dipertahankan tanpa perubahan pada pembaruan landing page ini.
- `og-qrevo.jpg` — gambar preview berbagi tautan (Open Graph) ukuran 1200 × 630.
- `favicon.svg` — ikon tab browser.
- `site.webmanifest` — metadata dasar web app.
- `.nojekyll` — file kosong untuk memastikan GitHub Pages menerbitkan aset tanpa pemrosesan Jekyll.
- `CHANGELOG.md` — ringkasan pembaruan halaman.

## Fitur QREVO yang dijelaskan di halaman

1. **Static QR Code** — membuat QR dengan tujuan yang tertanam langsung.
2. **Dynamic QR Code** — menggunakan tautan perantara QREVO agar tujuan dan status QR dapat dikelola melalui akun selama layanan tetap aktif.
3. **QR Design Studio** — pengaturan warna, gradient, pola titik/sudut, logo, frame, teks, live preview, dan ekspor PNG/SVG.
4. **Content Landing Page** — membuat halaman informasi yang berisi pengantar, teks, tautan, gambar, dan PDF.
5. **Short Link multi-provider (versi 12.4.5)** — CleanURI sebagai pilihan utama; is.gd sebagai alternatif dengan dukungan custom alias. Ketersediaan dan pemeriksaan keamanan URL mengikuti kebijakan masing-masing penyedia.
6. **QR Library & File Saya** — daftar QR, pencarian dan filter, status serta arsip, dan pengelolaan file akun seperti gambar, PDF, video, dan audio.
7. **Analytics & Statistik** — kunjungan Dynamic QR dan halaman konten, tren kunjungan, perangkat/browser, QR terpopuler, dan ekspor CSV. Static QR yang langsung membuka URL eksternal tidak tercatat melalui endpoint Analytics QREVO.
8. **Akun dan keamanan** — pendaftaran dengan email OTP 6 digit; login menggunakan username/kata sandi; pemulihan kata sandi melalui OTP email.
9. **QREVO Payment** — pengelolaan profil merchant, penyimpanan gambar Static QRIS secara privat, dan pembuatan Dynamic QRIS melalui integrasi Midtrans Sandbox.
10. **Alat administrator** — fitur keamanan, kesiapan produksi, dan backup yang tersedia sesuai peran akun.

## Alur pendaftaran

1. Buka https://is.gd/QREVO.
2. Pada panel login, pilih **Daftar sekarang**.
3. Isi nama, email aktif, username (4–24 karakter), dan kata sandi (minimal 10 karakter).
4. Masukkan OTP 6 digit yang dikirim ke email.
5. Setelah terverifikasi, akun aktif. Login selanjutnya menggunakan username dan kata sandi QREVO.

Tombol **Daftar Sekarang** pada landing page membuka aplikasi QREVO. Pengguna yang belum memiliki akun dapat memilih menu pendaftaran pada layar login; pengguna yang sudah memiliki akun dapat langsung login.

## Catatan status dan batasan fitur

- Integrasi Dynamic QRIS pada kode aplikasi versi 12.4.5 dibatasi ke **Midtrans Sandbox**. Landing page tidak menyatakan pembayaran Production sudah aktif.
- QREVO bukan penerbit QRIS atau penyedia jasa pembayaran.
- Analytics terutama mencatat kunjungan yang melewati endpoint Dynamic QR dan halaman konten QREVO; Static QR yang langsung berisi URL eksternal tidak tercakup melalui jalur tersebut.
- Halaman Content Landing Page dapat memuat file publik yang dapat diakses oleh siapa pun yang memiliki tautannya. Jangan gunakan untuk membagikan data rahasia.
- Short Link dibuat melalui penyedia eksternal. Penyedia dapat menerapkan pemeriksaan keamanan, pembatasan, atau perubahan kebijakan sewaktu-waktu.
- APK dalam paket ini adalah APK dari arsip repository yang diberikan. Landing page ini tidak membangun ulang APK. Perbarui berkas APK hanya setelah memastikan versi dan tanda tangan release yang benar.

## Cara mengganti isi repository GitHub

1. Unduh ZIP paket landing page yang diberikan.
2. Ekstrak ZIP pada komputer.
3. Buka repository https://github.com/septianbinsaif/qrevo-preview.
4. Masuk ke branch `main` dan tab **Code**.
5. Klik **Add file → Upload files**.
6. Seret seluruh isi folder hasil ekstrak ke root repository. Jangan mengunggah folder pembungkusnya.
7. Pastikan file lama yang diminta diganti, terutama `index.html`, `README_ID.md`, `og-qrevo.jpg`, `favicon.svg`, `site.webmanifest`, dan `QREVO-BARCODE-GENERATOR.apk`.
8. Pastikan file `.nojekyll` ikut terunggah. File ini tidak memiliki ekstensi.
9. Isi pesan commit, misalnya `Update QREVO landing page v12.4.5`, lalu klik **Commit changes**.
10. Pertahankan pengaturan **Settings → Pages** pada branch `main` dan folder `/(root)`.
11. Periksa **Actions** sampai deployment GitHub Pages selesai, lalu buka URL website.

## Keamanan repository publik

Jangan mengunggah `Code.gs`, database, `appsscript.json` yang berisi konfigurasi sensitif, password, token sesi, Script Properties, Midtrans Server Key, Signature Secret Key, atau kredensial lain ke repository publik. Paket landing page hanya berisi aset yang memang ditujukan untuk publik.

---

**Designed & developed by Septian Syahputra, A.Md.Kom**
