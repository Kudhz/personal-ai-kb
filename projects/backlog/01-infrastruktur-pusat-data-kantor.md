# Infrastruktur Pusat Data Kantor

- **Status:** Backlog *(sementara — perlu konfirmasi apakah Maintenance / Backlog / Selesai)*
- **Domain:** Kantor *(asumsi)*
- **Terakhir diverifikasi:** Belum diverifikasi langsung (sumber: wawancara 28 November 2026)

## Gambaran
Lingkungan server kantor yang dibangun dari perangkat komputer bekas/tidak terpakai.

## Komponen yang Pernah Disebut (Historis)
- Docker + CasaOS
- NAS untuk dokumen dan dokumentasi kantor *(catatan: angka kapasitas pernah berbeda antar konteks — perlu verifikasi)*
- Server backup terpisah
- Proxmox (node utama + node backup)
- Beberapa VM, termasuk MikroTik CHR
- Akses penyimpanan dari luar jaringan *(perlu audit mekanisme keamanan: VPN/tunnel vs port forwarding)*

## Hal yang Perlu Didokumentasikan Saat Diaktifkan
- Diagram fisik dan logis.
- Hostname, IP, VLAN, subnet, dan gateway (tanpa kredensial).
- Daftar VM, container, volume, dan dependency.
- Jadwal backup dan bukti uji restore.
- Monitoring, alert, prosedur recovery, dan titik *single point of failure*.
