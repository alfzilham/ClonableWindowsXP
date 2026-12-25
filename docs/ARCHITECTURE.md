# Arsitektur

React 19 + TypeScript + Vite. Tanpa backend; seluruh state ada di browser.

```
src/
  main.tsx, App.tsx   entry dan pemilihan layar per fase
  core/               store, window manager (os.ts), power, VFS, tipe file, suara, WAV
  components/         Desktop, Window, Taskbar, StartMenu, ContextMenu, Dialogs, Screens, Icon
  apps/               satu komponen per aplikasi; aturan murni di *Logic.ts
  apps/shared/        FileDialog, MenuBar, RenameInput
  styles/             base.css, shell.css, apps.css
  assets/             wallpaper dan logo
  test/               tes unit logika murni
```

## Aliran state
- `core/store.ts`: store kecil di atas `useSyncExternalStore`.
- `core/os.ts`: fase, jendela, dialog, pengaturan. Semua aksi jendela lewat fungsi di sini.
- `core/vfsCore.ts`: VFS murni di memori. `core/vfs.ts`: singleton, persistensi IndexedDB, hook `useVfsVersion`.
- `core/appMeta.ts` menyimpan metadata aplikasi; `apps/registry.tsx` memetakan `AppId` ke komponen.

## Menambah aplikasi
1. Tambahkan `AppId`, metadata, dan alias Run di `core/appMeta.ts`.
2. Buat komponen di `apps/` dengan props `AppProps`.
3. Daftarkan di `apps/registry.tsx` dan, bila perlu, di `components/StartMenu.tsx`.

## Build dan CI
`vite.config.ts` memakai `base: './'`; hasil build di `dist/`. CI (`.github/workflows/ci.yml`, Node 22) menjalankan `npm ci`, typecheck, lint, test, build. Belum ada workflow deploy.
