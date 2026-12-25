# Checkpoint (2026-12-26)

## Status
Proyek diparkir. Aplikasi bisa dibangun dan dijalankan lokal. Situs GitHub Pages **rusak** karena yang dipublikasikan sumber branch, bukan hasil build.

## Cara melanjutkan
1. `git clone https://github.com/alfzilham/ClonableWindowsXP.git`
2. Salin isi backup lokal ke folder clone (path relatif sama). `all-branches.bundle` berisi seluruh branch lokal lama, termasuk `backup-orphan`.
3. `npm ci` lalu `npm run dev`.
4. Opsional: `uv sync` lalu `graphify update .`.
5. Kerjakan issue `[Langkah NN]` berurutan.

## File di backup lokal (tidak ada di GitHub)
- `.claude/` (CLAUDE.md, settings.json, skill graphify dan referensinya)
- `.python-version`, `main.py`, `pyproject.toml`, `uv.lock`, `desktop.ini`
- `all-branches.bundle`, `SHA256SUMS.txt`

Tidak di-backup karena bisa dibuat ulang: `node_modules/` (`npm ci`), `.venv/` (`uv sync`), `dist/` (`npm run build`), `graphify-out/` (`graphify update .`).

## Selesai
Fitur yang tercantum di [PRD.md](PRD.md) sudah diimplementasikan.

## Diverifikasi 2026-12-26
- `npm ci`, typecheck, lint, 63 tes, build: lulus (Linux).
- Chromium headless: boot, login, 13 aplikasi terbuka lewat Run tanpa error konsol.

## Bug yang terbukti
- Paint: menjawab "Yes" pada konfirmasi simpan (gambar belum bernama, menu Exit) menutup jendela tanpa menyimpan.
- Tombol X menutup Notepad berisi perubahan tanpa konfirmasi.
- Restore file yang folder asalnya ada di Recycle Bin mengembalikannya ke dalam Recycle Bin (uji unit sementara).
- Jendela tidak digeser masuk saat viewport mengecil.

## Belum diverifikasi
- Interaksi mendalam tiap aplikasi, drag and drop, dan persistensi setelah reload.
- Firefox, Edge, Safari.
- Situs favorit di Internet Explorer apakah mau tampil dalam iframe.
- Suara dan visualizer Media Player.
- Perilaku multi-tab dan penyimpanan penuh (dugaan dari kode).
- `npm audit` melaporkan 11 kerentanan (8 moderate, 3 critical) pada dependensi; dampaknya belum dianalisis.
