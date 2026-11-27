# Personal AI Agent (Berbasis Knowledge Base)

- **Status:** Aktif — Fase 1 (Fondasi Knowledge Base & Tata Kelola)
- **Domain:** Pribadi
- **Terakhir diverifikasi:** 28 November 2026

## Tujuan
Membangun Personal AI Agent berbasis Knowledge Base yang bertindak sebagai Engineering Partner, Systems Architect, Project Manager, Life Automation Assistant, dan Learning Partner dengan prinsip *Controlled Autonomy*.

## Arsitektur Target (Bertahap)
1. **Layer 1 — Knowledge Base (Git + Markdown):** Repositori private `personal-ai-kb` tanpa kredensial.
2. **Layer 2 — Agent Core & Policy:** Memuat `core/agent-instructions.md`, membedakan *Execution Mode* vs *Understanding Mode*, dan menegakkan *Approval Gate*.
3. **Layer 3 — Tool & Automation (MCP + n8n):** Zona *read-only* otomatis vs zona aksi wajib izin; secrets terpisah dari KB.
4. **Layer 4 — Interface:** Mulai dari 1 kanal utama, tambah kanal lain hanya jika dibutuhkan.

## Roadmap & Definition of Done
- **Fase 1 (Aktif):** Struktur repo Git private, pemisahan proyek (`active/backlog/ideas/completed`), template ADR/proyek, dan alur usulan pembaruan KB.
  - *DoD Fase 1:* Repo private terbentuk, seluruh dokumen awal tersimpan utuh, status proyek terpisah, dan tercatat ADR awal.
- **Fase 2 (Berikutnya):** Koneksi Agent ke KB pada kanal utama + 1–2 integrasi *read-only* via MCP/n8n.
- **Fase 3 (Lanjutan):** *Controlled Autonomy* untuk monitoring/otomasi lintas sistem dengan approval gate & audit log.

## Langkah Berikutnya
- Selesaikan setup repo private `personal-ai-kb`.
- Klarifikasi kanal interaksi utama dan runtime untuk Fase 2.
