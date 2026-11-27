# ADR-0001: Arsitektur Knowledge Base dan Tata Kelola Personal AI Agent

- **Tanggal:** 28 November 2026
- **Status:** Disetujui (Fase 1)

## Konteks
Pengguna membutuhkan Personal AI Agent lintas peran (*Engineering Partner, Systems Architect, Project Manager, Life Automation Assistant, Learning Partner*) yang memahami konteks pribadi, proyek, tujuan, dan pola belajar tanpa mengorbankan kesederhanaan, keamanan, dan kendali keputusan.

## Keputusan
1. Menyimpan Knowledge Base dalam **repositori Git private terpisah (`personal-ai-kb`)** menggunakan file Markdown murni.
2. Menjaga dokumen awal di `core/` dan `projects/archive/projects-v1-source.md` tetap utuh; setiap perubahan ke depan dilakukan melalui usulan terstruktur dan persetujuan pengguna.
3. Memisahkan proyek ke folder `active/`, `backlog/`, `ideas/`, dan `completed/`.
4. Membangun Personal AI Agent secara bertahap (Fase 1: KB & tata kelola → Fase 2: kanal interaksi + integrasi *read-only* → Fase 3: *Controlled Autonomy* dengan *approval gate*).
5. Melarang penyimpanan kredensial, token, atau data pribadi sensitif di dalam repositori KB.

## Alasan
- Git + Markdown mudah dibaca manusia dan mesin, bebas *vendor lock-in*, dan menyimpan riwayat keputusan secara alami.
- Pemisahan folder proyek mendukung peran *Project Guardian* untuk mencegah *scope creep*.
- Implementasi bertahap mencegah *overengineering* dan menjaga fokus pada proyek aktif (Ticketing WA & Dashboard Administrasi).

## Alternatif yang Ditolak
- **Menyimpan KB di dalam repo proyek `flight-ticketing-system`:** Ditolak karena mencampur konteks pribadi dengan codebase operasional/kantor.
- **Langsung membangun sistem multi-agent kompleks + vector DB sejak awal:** Ditolak karena tidak sebanding dengan ukuran dokumen saat ini dan berisiko memperpanjang waktu setup tanpa manfaat langsung.

## Risiko & Mitigasi
- **Risiko:** Data kantor dan pribadi tercampur jika nanti dihubungkan ke otomasi.
  - **Mitigasi:** Beri label domain (`work` vs `personal`) di setiap proyek dan pisahkan secret store/akses per domain pada Fase 2–3.
- **Risiko:** File proyek usang tidak diperbarui.
  - **Mitigasi:** Cantumkan tanggal verifikasi terakhir dan bedakan fakta terverifikasi dari catatan historis.
