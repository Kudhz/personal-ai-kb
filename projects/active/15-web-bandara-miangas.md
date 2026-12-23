# Web Bandar Udara Miangas (IAX / WAMS)

- **Status:** Aktif (ditambahkan 21 Desember 2026)
- **Domain:** Operasional / Informasi Publik (Bandara)
- **Lokasi:** `/home/kudh/Documents/Code/web-bandara-miangas` (dipindah dari Antigravity Scratch, 21 Desember 2026)
- **Terakhir diverifikasi:** 23 Desember 2026 (versi baru dengan admin CMS + server, sudah di-push ke GitHub)

## Tujuan
Landing page informasional resmi **Bandar Udara Miangas** (IAX / WAMS), Kabupaten Kepulauan Talaud, Sulawesi Utara — menampilkan jadwal penerbangan, pengumuman/peringatan operasional, profil & jam operasional bandara, fasilitas, panduan penumpang, spesifikasi teknis, dan kontak resmi.

## Fitur
- Banner peringatan & pengumuman resmi (`alert.active`, severity `info`/`warning`/`critical`).
- Jadwal penerbangan keberangkatan/kedatangan dengan status (`Terjadwal`, `Berangkat`, `Mendarat`, `Tertunda`, `Dibatalkan`) dan `lastUpdated`.
- Hero dengan penerbangan keberangkatan berikutnya, jam WITA, dan mode terang/gelap.
- Navigasi bawah ala Android, tema Material 3 (MUI), aksesibilitas skip-to-content.
- Data dinamis terpisah di `src/data/` (`flights.json`, `announcements.json`, `airportInfo.ts`, `facilities.ts`).
- Layer data terpusat di `src/services/dataProvider.ts` untuk integrasi Phase 2 (Google Sheets, Headless CMS, webhook n8n).

## Teknologi
- React 19 + TypeScript + Vite + Tailwind CSS v4
- `@kudhz/minimal-ui-kit` (submodule `vendor/minimal-ui-kit`)
- Admin CMS + server (`admin/`, `server/`, data di `server/data/`)
- Build statis ke `dist/`
- Repo: `Kudhz/web-bandara-miangas` (private)

## Catatan
- Beberapa data (telepon, WhatsApp, email, jam layanan) masih placeholder di `src/data/airportInfo.ts` — perlu diganti data resmi sebelum deploy produksi.
- Proyek sudah dipindah ke `/home/kudh/Documents/Code/web-bandara-miangas`.

## Definition of Done
- [ ] Data kontak & profil resmi bandara terisi (bukan placeholder)
- [ ] Build produksi `dist/` terverifikasi
- [ ] Deploy ke hosting/domain (bila diperlukan)
- [ ] Review konten & tampilan akhir oleh Sir

## Langkah Berikutnya
- Lengkapi data resmi `airportInfo.ts`, `flights.json`, `announcements.json`, `facilities.ts`.
- Integrasi Phase 2 via `dataProvider.ts` bila dibutuhkan.
