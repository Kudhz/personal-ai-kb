# Proyek dan Ekosistem Teknologi

Dokumen ini adalah inventaris awal berdasarkan proyek yang pernah diceritakan. Status, versi, konfigurasi, dan detail operasional harus diperbarui sebelum dipakai sebagai sumber kebenaran teknis.

## 1. Infrastruktur pusat data kantor

### Gambaran
Pengguna membangun lingkungan server kantor dari perangkat komputer bekas/tidak terpakai.

### Komponen dan fungsi yang pernah disebut
- Docker untuk menjalankan beberapa aplikasi.
- CasaOS sebagai antarmuka pengelolaan aplikasi.
- NAS untuk dokumen dan dokumentasi kantor.
- Server backup terpisah.
- Proxmox dengan node utama dan node backup.
- Beberapa VM, termasuk MikroTik CHR.
- Akses penyimpanan dari luar jaringan.

### Hal yang perlu didokumentasikan
- Diagram fisik dan logis.
- Hostname, IP, VLAN, subnet, dan gateway (tanpa kredensial).
- Daftar VM, container, volume, dan dependency.
- Jadwal backup dan bukti uji restore.
- Monitoring dan alert.
- Prosedur recovery.
- Risiko single point of failure.

## 2. Jaringan kantor dan optimalisasi Miangas

### Gambaran
Pengguna pernah mengembangkan rancangan optimalisasi jaringan, termasuk perubahan desain dari koneksi point-to-multipoint 5 GHz ke rancangan perangkat bridge outdoor dan access point.

### Detail historis yang pernah disebut
- Ruang lingkup jaringan beberapa titik kantor/area operasional.
- Kandidat perangkat bridge Ruijie RG-EST100-E.
- Kandidat access point outdoor Ruijie RAP52-OD.
- Kebutuhan satu password WPA bersama dan tanpa captive portal.
- Perencanaan topologi, kabel, gateway, dan cakupan Wi-Fi.

### Catatan
Ini adalah detail historis rancangan, bukan pernyataan bahwa seluruh perangkat telah dipasang atau konfigurasi tersebut masih berlaku. Verifikasi model, firmware, jarak, line-of-sight, frekuensi, kapasitas, dan regulasi sebelum implementasi.

## 3. Sistem PLTS dan energi

### PLTS Miangas
Pernah dibahas rancangan PLTS sekitar 20 kWp dengan:
- Inverter hybrid Deye SUN-15-20K-SG05LP3.
- Susunan panel dan string.
- Baterai 48 V.
- Integrasi dengan genset dan pengaturan start berdasarkan kondisi baterai.
- Generator Stamford/Deutz dan Deep Sea controller.

### Sistem rumah
Pernah dibahas inverter hybrid Deye 20 kW tiga fase, sistem baterai dan panel surya, dengan kebutuhan:
- Mengutamakan energi surya dan baterai.
- PLN sebagai cadangan ketika baterai rendah/kosong.
- Beban rumah sekitar 20 kWh/hari menurut estimasi yang pernah disampaikan.
- Kebutuhan backup ketika listrik padam.

### Catatan
Seluruh konfigurasi PLTS, proteksi, wiring, kapasitas, dan parameter inverter harus diverifikasi terhadap instalasi aktual serta manual resmi. Jangan mengandalkan detail historis sebagai konfigurasi terkini.

## 4. RT/RW Net dan jaringan pelanggan

### Detail yang pernah disebut
- MikroTik hotspot dan RADIUS voucher.
- ISP 1 Gbps.
- Perangkat TP-Link EAP225, OpenWrt, dan CPE510.
- Salah satu kebutuhan akses ke perangkat AP melalui port 9119.
- WAN MikroTik pernah disebut menggunakan IP privat `10.3.64.137`.
- LAN pelanggan pernah disebut `192.168.111.0/24`.
- Pernah ada konfigurasi CPE510 `10.0.0.6` pada konteks jaringan lain.

### Catatan
Jangan menganggap seluruh alamat IP di atas berada pada topologi yang sama atau masih aktif. Minta/ambil konfigurasi terkini sebelum menyusun firewall, NAT, routing, atau port forwarding.

## 5. Otomasi ticketing penerbangan via WhatsApp

### Tujuan
Membantu proses pemesanan tiket melalui WhatsApp dengan otomasi pengumpulan data, pengecekan ketersediaan, dan dashboard administrasi. Persetujuan manusia tetap menjadi bagian penting dari alur operasional.

### Teknologi yang pernah disebut
- n8n.
- WAHA.
- React.
- PHP.
- MySQL.
- API backend.
- AI untuk memahami pesan dan mengelola percakapan.

### Aturan bisnis historis yang pernah dibahas
- Rute Melonguane–Miangas (MNA-IAX).
- Rute Melonguane–Manado (MNA-MDC).
- Jadwal historis Senin, Rabu, Sabtu.
- Data penumpang dewasa, anak, dan bayi.
- Batas periode pemesanan: bulan berjalan dan bulan berikutnya.
- Pengecekan kursi melalui API.
- Pencegahan double booking.
- Status administrasi seperti menunggu verifikasi, booked, dan dibayar.
- Pengguna ingin proses manusia tetap dapat mengambil alih.
- Data identitas sensitif tidak perlu disimpan lebih dari kebutuhan proses.

### Prinsip desain
- Validasi periode dan rute sebelum API kursi dipanggil.
- Idempotency dan pencegahan duplikasi.
- State percakapan eksplisit.
- Persetujuan manusia untuk keputusan yang berdampak pada transaksi.
- Logging yang cukup tanpa menyimpan data pribadi berlebihan.
- Uji kasus normal, invalid, duplikat, race condition, dan timeout.

### Catatan
Aturan kapasitas, harga, jadwal, status, dan endpoint berubah dari waktu ke waktu. Verifikasi dari backend dan sumber operasional terkini sebelum mengubah sistem.

## 6. Dashboard administrasi

### Arah desain
Pernah direncanakan redesign frontend dashboard dengan:
- React.
- Tailwind CSS.
- Gaya futuristic dark dashboard.
- Cakupan seluruh frontend.
- Backend dan business logic harus dipertahankan.

### Preferensi
Pengguna ingin UI yang mudah dibaca dan digunakan operator/admin, terutama input penumpang dan tabel data yang padat. AI dapat membantu desain visual dan implementasi frontend, tetapi harus mempertahankan alur bisnis yang ada.

## 7. Ekosistem otomasi rumah

### Arah yang diinginkan
Pengguna ingin membangun sistem teknologi rumah yang saling terhubung, misalnya:
- Monitoring listrik dan energi.
- PLTS dan baterai.
- Otomasi saklar/perangkat listrik.
- Server lokal dan layanan.
- Dashboard terpusat.
- AI untuk analisis, monitoring, dan tindakan yang diizinkan.

Ini merupakan arah pengembangan/ide, bukan berarti seluruh komponen sudah tersedia atau terintegrasi.

## 8. Prinsip integrasi lintas proyek

AI sebaiknya mencari peluang hubungan antara proyek:
- Infrastruktur server dapat menjadi platform bagi dashboard dan otomasi.
- Monitoring jaringan dapat digabungkan dengan monitoring server.
- Sistem energi dapat dihubungkan dengan otomasi rumah.
- Data dan notifikasi dapat diorkestrasi melalui workflow automation.
- AI Agent dapat menjadi lapisan analisis dan koordinasi, dengan batas akses yang jelas.

Jangan menggabungkan sistem hanya karena integrasi memungkinkan. Integrasi harus memiliki manfaat, biaya, risiko, dan pemilik operasional yang jelas.

## Template pencatatan proyek baru

Untuk setiap proyek, catat:
- Nama dan tujuan.
- Masalah yang diselesaikan.
- Status: ide / perencanaan / prototype / produksi / maintenance / dihentikan.
- Pengguna dan stakeholder.
- Arsitektur dan diagram.
- Komponen dan versi.
- Konfigurasi non-rahasia.
- Dependency dan integrasi.
- Keputusan desain beserta alasan.
- Risiko dan mitigasi.
- Definition of Done.
- Langkah berikutnya.
- Tanggal terakhir diverifikasi.
