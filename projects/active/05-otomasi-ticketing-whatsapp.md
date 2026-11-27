# Otomasi Ticketing Penerbangan via WhatsApp

- **Status:** Aktif (dikonfirmasi 28 November 2026)
- **Domain:** Operasional / Kerja *(asumsi — perlu konfirmasi)*
- **Terakhir diverifikasi:** 28 November 2026 (berdasarkan dokumen awal; konfigurasi/kode aktual belum diverifikasi)

## Tujuan
Membantu proses pemesanan tiket melalui WhatsApp dengan otomasi pengumpulan data, pengecekan ketersediaan, dan dashboard administrasi. Persetujuan manusia tetap menjadi bagian penting dari alur operasional.

## Teknologi yang Pernah Disebut
- n8n
- WAHA
- React
- PHP
- MySQL
- API backend
- AI untuk memahami pesan dan mengelola percakapan

## Aturan Bisnis Historis (Perlu Verifikasi ke Backend Aktual)
- Rute Melonguane–Miangas (MNA-IAX) dan Melonguane–Manado (MNA-MDC).
- Jadwal historis: Senin, Rabu, Sabtu.
- Data penumpang: dewasa, anak, dan bayi.
- Batas periode pemesanan: bulan berjalan dan bulan berikutnya.
- Pengecekan kursi melalui API dan pencegahan double booking.
- Status administrasi: menunggu verifikasi, booked, dibayar.
- Manusia/operator tetap dapat mengambil alih percakapan.
- Data identitas sensitif tidak disimpan lebih dari kebutuhan proses.

## Prinsip Desain
- Validasi periode dan rute sebelum API kursi dipanggil.
- Idempotency dan pencegahan duplikasi.
- State percakapan eksplisit.
- Persetujuan manusia untuk keputusan berdampak transaksi.
- Logging memadai tanpa menyimpan data pribadi berlebihan.
- Uji kasus normal, invalid, duplikat, race condition, dan timeout.

## Definition of Done
*(Belum ditetapkan — perlu disepakati bersama untuk milestone aktif berikutnya.)*

## Langkah Berikutnya
- Verifikasi arsitektur, versi, dan aturan bisnis aktual dari codebase & workflow n8n.
- Tetapkan milestone aktif dan Definition of Done.
