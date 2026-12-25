# SPEC - Perilaku

Disusun dari pembacaan kode. Bagian yang diuji di browser ditandai di [CHECKPOINT.md](CHECKPOINT.md).

## Fase sistem
`boot` (3,6 detik, bisa dilewati dengan klik/Esc) -> `login` -> `desktop` -> `shutdown` -> `off`. Restart kembali ke `boot`. Log off, restart, dan turn off menutup semua jendela dan dialog tanpa konfirmasi. "Stand By" hanya menutup dialog.

## Window manager
- Ukuran minimum 180 x 110; tinggi taskbar 30.
- Jendela baru diposisikan bertingkat (cascade). Aplikasi singleton hanya difokuskan jika sudah terbuka.
- Drag pada title bar, resize dari 8 sisi/sudut, double-click title bar untuk maximize.

## Aplikasi
| Aplikasi | Perintah Run | Catatan |
| --- | --- | --- |
| Explorer | `explorer` | Tampilan ikon/detail, riwayat, address bar, drag and drop, F2, Delete, Backspace, Enter |
| Notepad | `notepad` | New/Open/Save/Save As, Word Wrap, Time/Date (F5) |
| Paint | `mspaint`, `paint` | Kanvas 640 x 400, 8 alat, undo 20 langkah, simpan sebagai PNG (data URL) |
| Calculator | `calc` | Mode standar dengan memori |
| Minesweeper | `winmine`, `minesweeper` | 9x9/10, 16x16/40, 16x30/99; klik pertama aman |
| Solitaire | `sol`, `solitaire` | Klondike draw-one |
| Internet Explorer | `iexplore` | iframe; input bukan URL menjadi pencarian Bing |
| Media Player | `wmplayer` | Melodi demo sintesis dan file audio dari komputer pengguna |
| Command Prompt | `cmd` | HELP CD CLS COPY DATE DEL DIR ECHO EXIT MKDIR REN RMDIR START TIME TREE TYPE VER WHOAMI |
| Control Panel | `control` | Display, suara, nama akun, reset virtual disk |
| Display Properties | `desk.cpl` | Skema warna dan wallpaper |
| Task Manager | `taskmgr` | Daftar jendela, End Task, Switch To |
| About | `winver` | |
| Run | - | Program, URL, atau path folder |

## Virtual file system
- Nama tidak boleh kosong atau memuat `\ / : * ? " < > |`; pencocokan nama tidak peka huruf besar/kecil.
- Folder sistem tidak bisa diubah nama, dipindah, atau dihapus.
- Delete memindahkan ke Recycle Bin; item di dalam Recycle Bin dihapus permanen. `DEL` dan `RMDIR` di Command Prompt langsung permanen.

## Penyimpanan
| Data | Tempat |
| --- | --- |
| File system | IndexedDB `xp-clone`, store `kv`, key `vfs` (ditulis 400 ms setelah perubahan) |
| Pengaturan | localStorage `xp.settings` |
