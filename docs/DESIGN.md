# Desain

## Arah visual
Meniru tema Luna Windows XP: title bar gradien biru, taskbar, Start menu dua kolom, kotak dialog krem.

## Token (`src/styles/base.css`)
- Font: Tahoma, Segoe UI, Verdana, Geneva; ukuran dasar 11px.
- `--face #ece9d8`, `--select #316ac5`, tinggi taskbar 30px.
- Skema warna lewat atribut `data-theme`: `blue`, `olive`, `silver`.
- Wallpaper lewat class `wallpaper-*`: `bliss` (gambar), `azul` dan `dusk` (gradien CSS), `solid`.

## Aset
| Aset | Asal |
| --- | --- |
| Ikon aplikasi | SVG orisinal di `components/Icon.tsx` |
| Suara | Disintesis WebAudio (`core/sound.ts`, `core/wav.ts`) |
| `assets/wallpaper-bliss.webp`, `assets/xp-logo.webp`, `public/favicon.ico` | Milik Microsoft (menurut README); harus diganti sebelum rilis publik |

## Batasan
Dirancang untuk mouse dan keyboard. Tidak ada media query; layar kecil tidak didukung. Ikon desktop dan item Explorer belum bisa difokuskan lewat keyboard secara penuh.
