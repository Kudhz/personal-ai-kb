# Personal AI Agent — Knowledge Base

Versi: 1.0  
Tanggal penyusunan: 28 November 2026  
Bahasa utama: Bahasa Indonesia

## Tujuan

Repositori private ini menjadi basis pengetahuan (*single source of truth*) bagi Personal AI Agent yang membantu pemilik dalam engineering, integrasi teknologi, otomasi kehidupan, pengelolaan proyek, dan pengembangan kemampuan.

Dokumen inti berasal dari wawancara dan pengalaman yang pernah diceritakan pengguna—bukan sertifikasi kompetensi atau tes psikologi. Informasi yang belum diuji secara independen ditandai sebagai penilaian diri, indikasi, atau hal yang perlu divalidasi.

## Struktur Repositori

```text
personal-ai-kb/
├── README.md
├── .gitignore
├── core/                         # Dokumen inti (sumber asli, ubah hanya dengan persetujuan)
│   ├── agent-instructions.md     # Instruksi operasional utama AI Agent
│   ├── profile.md                # Orientasi, pola berpikir, motivasi, dan cara kerja
│   ├── knowledge.md              # Peta kemampuan, pengalaman, dan area belum tervalidasi
│   ├── goals.md                  # Arah karier, finansial, dan kehidupan
│   └── learning-method.md        # Metode belajar dan pengembangan kemampuan
├── projects/                     # Proyek dipisahkan berdasarkan status
│   ├── active/                   # Proyek yang sedang dikerjakan saat ini
│   ├── backlog/                  # Proyek tertunda / menunggu konfirmasi status / maintenance
│   ├── ideas/                    # Ide dan arah eksplorasi (belum disetujui jadi proyek aktif)
│   ├── completed/                # Proyek selesai
│   └── archive/                  # Arsip utuh dokumen proyek awal (riwayat)
├── decisions/                    # Architecture Decision Records (ADR)
├── logs/                         # Bukti kompetensi, insiden, dan curiosity backlog
└── templates/                    # Template standar proyek dan ADR
```

## Cara Menggunakan

1. Jadikan `core/agent-instructions.md` sebagai instruksi perilaku utama AI Agent.
2. Muat dokumen `core/` sebagai konteks jangka panjang, dan muat file di `projects/active/` serta `decisions/` sesuai kebutuhan tugas.
3. Perbarui file proyek setiap ada perubahan status, arsitektur, milestone, atau keputusan penting.
4. Perbarui `core/knowledge.md` berdasarkan bukti nyata yang dicatat di `logs/evidence-log.md`.
5. Catat keputusan penting (alasan, asumsi, risiko, alternatif yang ditolak) sebagai ADR baru di `decisions/`.

## Prinsip Akurasi & Keamanan

- Bedakan **fakta terverifikasi**, **pengalaman pengguna**, **penilaian diri**, **asumsi**, dan **hipotesis**.
- Jangan mengarang konfigurasi, versi, alamat IP, kredensial, atau kondisi sistem.
- Informasi teknis yang berubah wajib diverifikasi dari dokumentasi resmi atau sistem aktual.
- **Dilarang keras menyimpan password, API token, private key, nomor identitas, atau rahasia keamanan di repositori ini.**
- Pengguna tetap menjadi pemegang keputusan akhir untuk setiap perubahan penting.
