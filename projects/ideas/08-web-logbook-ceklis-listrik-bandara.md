# Web Laporan, Ceklis, & Logbook Unit Listrik Bandara (ELBAN Ops)

- **Status:** Ide (disimpan 28 November 2026)
- **Domain:** Operasional / Kantor *(asumsi — perlu konfirmasi saat diaktifkan)*
- **Terakhir diverifikasi:** 28 November 2026

## Tujuan & Masalah yang Diselesaikan
Menggantikan pencatatan manual kertas/chat untuk operasional unit listrik bandara (PLN, Genset, PLTS, UPS, Panel LVMDP/ATS, Airfield Lighting/CCR) dengan aplikasi web yang cepat diisi teknisi shift di lapangan dan otomatis menghasilkan laporan resmi untuk pimpinan.

## Empat Modul Inti
1. **Ceklis Inspeksi Harian / Shift (Mobile-First + QR Code)**
   - Scan QR pada unit → buka form ceklis spesifik aset.
   - Input cepat: Normal / Abnormal + parameter terukur (Tegangan, Arus, Frekuensi, Tekanan Oli, Suhu Coolant, BBM %, *Running Hours*, SOC Baterai).
   - Validasi ambang batas otomatis (*auto-flag* Alert) + wajib foto bukti jika Abnormal.
   - Dukungan *offline-first* (PWA + sync saat Wi-Fi kantor tersedia).
2. **Logbook Operasional & Serah Terima Shift (*Handover*)**
   - Kronologi kejadian *real-time* (PLN padam/pulih, genset *auto-start*, manuver ATS, uji beban, temuan lapangan).
   - Serah terima antar shift dengan daftar *open issue* dan paraf digital teknisi keluar & masuk.
   - *Append-only audit trail* (entri yang sudah diserahterimakan terkunci; koreksi dicatat sebagai revisi).
3. **Laporan Gangguan & Pemeliharaan (*Preventive / Corrective*)**
   - Eskalasi otomatis dari item ceklis Abnormal menjadi tiket gangguan.
   - Catatan dampak operasional, tindakan perbaikan, suku cadang, durasi *downtime*, dan pengingat servis berkala berbasis *running hours*.
4. **Laporan Resmi Otomatis (PDF / Excel) & Alert**
   - Ekspor Laporan Harian & Bulanan PDF sesuai format dinas/pimpinan.
   - Integrasi opsional via n8n → WhatsApp/Telegram untuk peringatan instan temuan Kritis/Abnormal atau ceklis terlambat.

## Rencana Stack & Arsitektur (Usulan Awal)
- **Frontend:** React + Tailwind CSS (PWA *mobile-first* + desktop dashboard).
- **Backend & DB:** Node.js (Express) atau PHP + MySQL (dapat di-host di server lokal/Proxmox/Docker kantor).
- **Role Akses:** `Teknisi`, `Kepala Unit / Supervisor`, `Pimpinan (Read-Only)`.
- **Integrasi:** n8n (notifikasi WA/Telegram & rekap terjadwal).

## Rencana Tahapan (Jika Nanti Diaktifkan)
- **Fase 1 (MVP):** Login per role, Master Aset + QR, Ceklis Shift + Foto, Logbook & Handover Shift, Ekspor PDF Harian/Bulanan.
- **Fase 2:** Mode Offline PWA, Alert Abnormal via n8n/WA/Telegram, pengingat servis berbasis *running hours*.
- **Fase 3 (Opsional):** Integrasi data *read-only* dari controller genset (Deep Sea/Modbus) atau inverter PLTS.

## Evaluasi Peluang (Catatan Awal)
- **Manfaat nyata:** Tinggi (langsung mengurangi kerja manual & meningkatkan akurasi audit operasional bandara).
- **Potensi integrasi:** Sangat selaras dengan infrastruktur server lokal, n8n/WAHA, dan pengalaman PLTS/genset yang sudah ada.
- **Prioritas saat ini:** Disimpan di `ideas/` agar tidak mengganggu fokus proyek aktif (`05` Ticketing WA & `06` Dashboard Administrasi).
