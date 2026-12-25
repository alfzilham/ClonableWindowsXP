# Konteks

## Riwayat
- Proyek dibangun ulang dengan React + TypeScript (PR #2, digabung 2026-11-15; issue #1 ditutup).
- 2026-12-26: proyek diparkir (shelved). Dokumentasi dirangkum, sisa pekerjaan dicatat sebagai issue, versi diset ke 0.1.0 sebagai titik awal rilis baru.

## Keputusan
- Tanpa library state management; memakai store sendiri.
- Aturan permainan dan shell dipisah dari UI agar bisa diuji di Node.
- Tidak ada aset audio; semua suara disintesis.

## Istilah
- VFS: file system virtual di browser.
- Singleton: aplikasi yang hanya boleh punya satu jendela.

## Catatan repo
- Repo dulu bernama `Clonable-Windows-XP-Style`; URL lama dialihkan oleh GitHub.
- Nama paket di `package.json` masih `clonable-windows-xp-style`.
