# Melonguane Airport Grid Map

- **Status:** Aktif (diperbarui 16 Desember 2026)
- **Domain:** Operasional / Bandara
- **Lokasi:** `/home/kudh/Documents/Code/melonguane-airport-gridmap`
- **Terakhir diverifikasi:** 16 Desember 2026 (direktori codebase dan `HANDOFF.md` tersedia)

## Tujuan
Web mandiri Bandara Melonguane untuk **Grid Map interaktif jaringan listrik** (editor + viewer), dengan background peta vektor DXF/DWG terbaru 2025 dan kabel animasi.

## Fitur & Data Peta
- Dua peta dari `afllines.dwg` 2025 (menggantikan peta lama 2019):
  - `layout-full-side` — **Full Side — Jaringan Listrik Sisi Udara**: 7 layer kabel (R1, R2, APAPI 36, APAPI 18, TWY/Apron, RTIL 36, RTIL 18), 15 edge, 30 anchor node.
  - `layout-sisi-darat` — **Layout Jaringan Listrik — Fasilitas Sisi Darat**: 7 layer (4×50 biru/merah/hijau, 4×20 hijau/kuning, 4×16, JTM), 15 edge, 30 anchor node; peta default.
- Background SVG theme-aware (dark/light) dengan warna CSS variable; hanya polyline kabel sebenarnya yang dianimasikan (closed shape, marka taxiway/apron, dan gambar pesawat dikecualikan).
- Login admin diperlukan saat mengedit peta; storage data mendukung Supabase atau file JSON lokal (`data/grid-maps.json`, `data/users.json`).

## Teknologi
- Frontend: React 19 + Vite + Tailwind CSS v4 + lucide-react
- Backend: Express 5 + TSX (port default `4173`)
- Data: Supabase (bila `SUPABASE_URL` & `SUPABASE_KEY` diset) atau JSON lokal di `data/`
- Siap deploy Vercel (`api/index.ts`, `vercel.json`)

## Progres
- Selesai: dua peta baru dari DWG 2025, perbaikan filter kabel, regenerasi background DXF, penyesuaian ketebalan garis & marker, perbaikan dropdown map.
- Belum: deploy permanen (masih lokal/IP publik); review akhir tampilan oleh Sir.

## Definition of Done
- [ ] Review akhir tampilan kedua peta disetujui
- [ ] Deploy permanen (Vercel/aPanel + domain)
- [ ] Verifikasi login & edit peta di lingkungan produksi

## Langkah Berikutnya
- Review tampilan baru, lalu deploy permanen jika diminta.
