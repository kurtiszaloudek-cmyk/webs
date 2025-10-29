
# Design Trim LLC — Website (Vercel-ready)

Vite + React + Tailwind. Images live in `/public/images`.

## Local Dev
```bash
npm install
npm run dev
```

## Build
```bash
npm run build
npm run preview
```

## Deploy to Vercel
- This repo contains `vercel.json` so Vercel runs `npm run build`.
- Output directory is `dist`.
- Framework: Vite.
- Node version pinned to >=18.18 via `package.json` engines.

If images don't load on deploy, check the browser console logs from `SafeImg` and verify the exact case/filename under `/public/images`.
