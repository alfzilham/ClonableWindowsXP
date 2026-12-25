# Alur Kerja

## Persiapan
Butuh Node >= 20.19 (CI memakai 22).

```
npm ci
npm run dev
```

## Sebelum membuat PR
```
npm run typecheck
npm run lint
npm test
npm run build
```

## Git
Branch baru dari `main`, commit bergaya Conventional Commits, pull request, tunggu CI lulus, lalu merge.

## Knowledge graph (opsional)
`CLAUDE.md` meminta penggunaan graphify. Folder `graphify-out/` tidak di-commit; buat ulang dengan `graphify update .`.

## Rilis
Tag `vX.Y.Z` dari `main`; samakan versi di `package.json`, `package-lock.json`, dan layar About (`src/apps/SystemApps.tsx`).
