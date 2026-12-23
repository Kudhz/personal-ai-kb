# L-Router-Gateway (Dual-Model AI Router + Web Dashboard)

- **Status:** Aktif (deployed; diperbarui 18 Desember 2026)
- **Domain:** Pribadi / Infrastruktur AI
- **Lokasi:** `/home/kudh/Documents/Code/dual-model-router`
- **Terakhir diverifikasi:** 18 Desember 2026 (direktori codebase & `HANDOFF.md` tersedia)

## Tujuan
Router AI custom yang kompatibel OpenAI (`/v1`) dengan mode routing **single** dan **dual** (stateful reader + stateless writer), hot-reload konfigurasi, observability request/biaya, dan web dashboard admin. Brand lama: **JALUR**; sekarang **L-Router-Gateway** (API key berprefix `sk-lrg-`, key lama `sk-jalur-` tetap valid).

## Fitur
- Proxy OpenAI-compatible `/v1/*` dengan API key (`Authorization: Bearer` / `X-API-Key`), adapter provider OpenAI, Anthropic, dan Gemini.
- Routing per **Combo**: Main Model (dulu Model A) + Worker Model (dulu Model B), slug combo bisa diedit, tools, toggle aktif.
- Dashboard admin: Dashboard, Providers, Combo, Request Logs, Usage, API Keys, Settings.
- Autentikasi dashboard: login username/password (scrypt), session 30 hari, role Admin, ubah profil/password, kelola API key (hash tersimpan, plaintext tampil sekali).
- Usage & biaya: token reader/writer/baseline, cache, penghematan, harga per model (OpenRouter-compatible/LiteLLM), konversi USD → Rupiah (kurs default Rp 18.456,35 via `VITE_USD_IDR_RATE`).
- LiveTelemetry (`GET /api/telemetry?window=60`), chart warna-warni, tabel responsif (kartu di <1360px), topbar floating + pencarian global (`⌘K` / `/`).
- Optimasi: route-level lazy loading, CSS ringkas, font JetBrains Mono 400/700, static server brotli/gzip cache.

## Teknologi
- Frontend: React 19 + Vite 7 + Tailwind CSS v4 + lucide-react + `vendor/minimal-ui-kit` (di-vendor sebagai direktori nyata)
- Backend: Node.js + Hono 4 (`@hono/node-server`) + `node:sqlite` (SQLite di `.data/router.db`) + zod
- Bahasa: TypeScript (server & web)

## Deploy
- Frontend: Vercel production `https://router.lupinlabs.lol` (alias lama `https://dual-model-router.vercel.app`), build `npm run build:web`, output `dist/web`, rewrite `/api/:path*` → backend.
- Backend: aaPanel Node project `dual_model_router`, port `8787`, `HOST=0.0.0.0`, `PUBLIC_BASE_URL=http://222.167.203.157:8787`, auto start.
- Data rahasia (`.env.local`, `.data/admin-password.txt`, `.data/router-api-key.txt`, `.data/secret.key`) tidak di-commit.

## Definition of Done
- [x] Fungsi utama (routing single/dual, dashboard, auth, API key, combo, usage) berjalan di produksi
- [x] Login & manajemen API key terverifikasi di produksi
- [x] Smoke test backend lulus & verifikasi UI Playwright tanpa overflow/console error
- [ ] Review akhir tampilan & fitur oleh Sir
- [ ] Backup/recovery database `.data/router.db` & prosedur rotasi secret terdokumentasi

## Langkah Berikutnya
- Review akhir dashboard produksi (login dengan akun admin, generate API key baru prefix `sk-lrg-`).
- Tetapkan backup berkala SQLite & dokumen rotasi secret.
- Sinkronkan dokumentasi ini dengan `HANDOFF.md` bila ada perubahan besar.
