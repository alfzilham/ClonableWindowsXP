# PRD - Windows XP Clone

## Tujuan
Rekreasi desktop bergaya Windows XP yang berjalan sepenuhnya di browser, tanpa backend, untuk nostalgia dan portofolio. Proyek penggemar, tidak berafiliasi dengan Microsoft.

## Pengguna
Pengunjung web di browser desktop modern yang menggunakan mouse dan keyboard. Perangkat sentuh/ponsel di luar cakupan.

## Fitur saat ini
- Alur boot, login, log off, restart, shutdown.
- Window manager, taskbar, Start menu, ikon desktop, menu klik kanan.
- Virtual file system dengan Recycle Bin, disimpan di browser.
- 14 aplikasi (lihat [SPEC.md](SPEC.md)).
- Tiga skema warna, empat wallpaper, suara sintesis.

## Definisi "rilis publik"
1. Situs GitHub Pages terbuka dan berjalan dari hasil build.
2. CI lulus (typecheck, lint, test, build).
3. Semua fitur di README berfungsi di browser desktop modern.
4. Aset Microsoft diganti dengan aset orisinal.
5. Dokumentasi lengkap dan nomor versi konsisten.

Status per 2026-12-26: poin 2 terpenuhi secara lokal; poin 1, 3, dan 4 belum. Sisa pekerjaan dicatat di GitHub Issues berjudul `[Langkah NN]`.

## Di luar cakupan
Ponsel/tablet, backend, akun pengguna, sinkronisasi antar perangkat.
