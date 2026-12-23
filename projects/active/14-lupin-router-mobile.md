# Lupin Router Mobile — Gemini-Inspired Android UI

- **Status:** Aktif (APK release signed v9 terverifikasi; diperbarui 21 Desember 2026)
- **Domain:** Pribadi / Mobile (Android)
- **Lokasi:** `/home/kudh/Documents/Code/lupin-router-mobile` (branch `gemini-ui`, fork dari `anomalyco/opencode-mobile`, lisensi MIT)
- **Repo GitHub:** `https://github.com/Kudhz/lupin-router-mobile` (private, branch default `gemini-ui`; remote `upstream` tetap ke repo asal untuk sinkronisasi)
- **Terakhir diverifikasi:** 21 Desember 2026 (codebase + `HANDOFF.md` + APK v9)

## Tujuan
Modifikasi APK OpenCode Android (source MIT `anomalyco/opencode-mobile`) menjadi UI/UX Gemini-inspired untuk pemakaian pribadi. Branding aplikasi **Lupin Router** (`applicationId` `lol.lupinlabs.router`); output berupa APK release signed yang bisa diunduh lewat IP publik.

## Fitur / Progres Utama
- Tema Gemini Mobile AMOLED: canvas `#000000`, composer/bubble `#1E1F20`/`#16171A`, border halus, aksen Gemini Blue `#4C8DF6`, light mode `#F0F4F9`.
- Komponen khas Gemini: composer pill borderless, tombol bulat, drawer dengan highlight kapsul, header judul polos + `⌄`, starter prompt chips, bubble user asimetris/simetris, code block flat borderless, bullet lingkaran kosong.
- Animasi neural expressive: top thinking aurora (emerald ↔ royal blue), sapphire bottom glow, bintang 4-warna Google, 3 titik menari, shimmer teks, waveform, sapaan gradasi.
- Gemini Live voice: 30 voice Google (Zephyr…Sulafat), picker di Voice Settings, persistensi & fallback legacy.
- Optimasi ukuran & performa: `localeFilters` `en`/`in`, `abiFilters` `arm64-v8a`, kompresi `.so`; APK turun dari ~68.9 MB ke **22.8 MB** (`23.870.469` bytes); target refresh rate 120 Hz; shader berat diganti native gradient draw-phase.
- Perbaikan v9: inline code transparan, transcript pendek menempel atas-ke-bawah, glow aurora hanya saat chat pertama, fade bawah composer.

## Teknologi
- Android: Kotlin, Jetpack Compose, Gradle; modul `android/core`, `android/feature/*`, `android/app`
- Struktur repo: `ios/` (SwiftUI), `android/`, `relay/` (Cloudflare Worker + Bun), `packages/voice-logs/`
- Build & signing: Android SDK platform 37.1, build-tools 37.0.0, `:app:assembleRelease`, zipalign + apksigner v3, keystore di luar repo (`/home/kudh/.android/opencode-gemini-release.jks`)

## Distribusi
- APK terbaru: `v9.apk` di `/home/kudh/Downloads/opencode-gemini/v9.apk` (juga `opencode-gemini-release.apk`)
- SHA-256 v9: `952d6fa170a38f356da28124b4d005235c359e612b427805ec9894c2096a85df`
- Download publik sementara: `http://222.167.203.157:8088/v9.apk` (Python HTTP server port 8088)

## Definition of Done
- [x] APK release signed sukses dibangun dan terverifikasi publik (HTTP 200)
- [x] Unit test terkait (`:core`, `:feature:voice`, `:feature:settings`, `:feature:transcript`) lulus
- [x] Ukuran APK slim (22.8 MB) dan target 120 Hz aktif
- [ ] Instalasi & review UX akhir di perangkat oleh Sir
- [ ] Poles komponen tersisa bila diperlukan

## Langkah Berikutnya
- Instal APK v9 di HP (uninstall OpenCode lama bila signature berbeda) dan review UX.
- Lanjutkan poles komponen lain sesuai temuan review.
- Sinkronkan dokumen ini dengan `HANDOFF.md` bila ada perubahan besar.
