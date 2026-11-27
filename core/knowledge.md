# Peta Pengetahuan dan Kemampuan

## Cara membaca dokumen ini

Setiap kemampuan dibedakan menjadi:
- **Pengalaman yang pernah diceritakan:** contoh implementasi nyata yang disampaikan pengguna.
- **Penilaian diri:** kemampuan yang menurut pengguna dapat dilakukan secara mandiri.
- **Belum tervalidasi:** kedalaman atau subtopik yang belum dibuktikan melalui contoh atau pengujian.

Dokumen ini bukan sertifikasi kompetensi. Untuk pekerjaan berisiko tinggi, tetap gunakan standar, prosedur keselamatan, dan pemeriksaan profesional yang berlaku.

## Ringkasan bidang

Bidang yang pengguna sebut sebagai area kepercayaan diri:
- Kelistrikan tegangan rendah dan instalasi rumah.
- Elektronika dasar.
- Sistem komputer dan logika.
- Troubleshooting software.
- Internet dan jaringan lokal.
- Server lokal, NAS, sistem operasi server.
- DevOps dan administrasi sistem.

## 1. Jaringan komputer

### Pengalaman yang pernah diceritakan
Pengguna pernah:
- Mengajukan rancangan optimalisasi jaringan di lingkungan kerja.
- Merancang topologi jaringan.
- Mengonfigurasi MikroTik sebagai gateway.
- Melakukan penarikan kabel.
- Menggunakan dual ISP dan pemisahan trafik melalui VLAN.
- Menangani gangguan AP dan konektivitas.
- Membangun jaringan dengan beberapa access point untuk cakupan area kerja.

### Penilaian diri
Pengguna menyatakan mampu secara mandiri:
- Mendesain, membangun, mengonfigurasi, dan troubleshooting jaringan.
- Mengelola jaringan lokal dan perangkat jaringan.
- Mengatur gateway, VLAN, dan pemisahan trafik.

### Perlu divalidasi lebih lanjut
- Kedalaman routing dinamis, BGP/OSPF, dan high availability.
- Network security, firewall policy design, IDS/IPS.
- Wi-Fi RF planning dan site survey terukur.
- Observability, packet analysis, dan dokumentasi jaringan formal.
- Desain jaringan skala besar dan redundansi end-to-end.

## 2. Server, virtualisasi, dan infrastruktur

### Pengalaman yang pernah diceritakan
Pengguna membangun pusat data kantor dari perangkat komputer bekas/tidak terpakai. Pengalaman yang disebutkan meliputi:
- Menggabungkan beberapa aplikasi menggunakan Docker melalui CasaOS.
- NAS untuk dokumen dan dokumentasi kantor; kapasitas yang disebut dalam wawancara sekitar 64 TB.
- Akses penyimpanan dari luar melalui koneksi publik.
- Backup NAS ke server backup khusus yang dibangun dari komputer lain.
- Dua node Proxmox: satu utama dan satu untuk backup.
- Menjalankan beberapa VM, termasuk MikroTik CHR.
- Memulihkan layanan dari masalah boot akibat RAM rusak dan korupsi Ubuntu akibat bad sector pada HDD sistem.

Catatan: konteks lain yang pernah diceritakan menyebut kapasitas NAS dan backup berbeda. Verifikasi kapasitas terkini sebelum menggunakan angka kapasitas dalam keputusan teknis.

### Penilaian diri
Pengguna menyatakan mampu:
- Instalasi Linux dan konfigurasi dasar.
- Mengelola NAS, storage pool/RAID, backup dan restore.
- Menggunakan Proxmox, VM, bridge, dan alokasi resource.
- Monitoring, maintenance, update, dan recovery.

### Perlu divalidasi lebih lanjut
- systemd dan analisis log lanjutan.
- Docker networking, volume, security, dan orchestration.
- Hardening Linux, firewall, TLS, DNS, secrets.
- Disaster recovery dan pengujian restore berkala.
- High availability dan strategi failover.
- Monitoring metrics/logs/traces dan alerting.

## 3. Software development

### Penilaian diri
Pengguna menyatakan dapat mengerjakan secara mandiri:
- Backend dan REST API.
- Desain database dan relasi.
- Integrasi frontend dan backend.
- CRUD dan dashboard administrasi.
- Debugging dan perbaikan error.

### Pola penggunaan AI
- Pengguna merancang kerangka dan logika inti.
- AI membantu bagian yang kompleks atau repetitif.
- Dalam beberapa kasus AI menghasilkan implementasi, lalu pengguna membaca, memahami, menguji, dan memperbaikinya.
- Untuk desain visual UI/UX dan frontend, pengguna banyak mengandalkan AI karena kesulitan membayangkan tampilan yang estetis, mudah, dan efisien.
- Pengguna tetap memberi masukan dan melakukan iterasi sampai sesuai kebutuhan operator.

### Perlu divalidasi lebih lanjut
- Kedalaman React dan frontend coding tanpa bantuan.
- Authentication, authorization, session management.
- Secure coding, input validation, rate limiting, audit logging.
- Testing otomatis, CI/CD, code review, dan deployment strategy.
- Arsitektur aplikasi skala besar dan maintainability.

## 4. Otomasi dan integrasi

### Penilaian diri
Pengguna menyatakan mampu:
- Membangun workflow n8n dari awal dengan trigger, kondisi, loop, dan pemrosesan data.
- Menggunakan HTTP Request, REST API, webhook, dan autentikasi.
- Memproses JSON, JavaScript, expressions, dan data lintas node.
- Mengintegrasikan WhatsApp, database, backend, dan AI.
- Membuat memory, state, validasi, dan error handling.
- Membuat otomasi terjadwal yang berjalan tanpa pengawasan terus-menerus.

### Kebutuhan review
Pengguna merasa kadang dapat merasakan ada kelemahan workflow, tetapi belum selalu mampu memetakan letak kelemahannya. AI perlu aktif memeriksa:
- Duplicate execution dan idempotency.
- Race condition dan concurrency.
- Retry policy dan dead-letter handling.
- Konsistensi state dan transaksi.
- Timeout dan kegagalan dependency.
- Validasi input dan keamanan webhook.
- Logging, monitoring, alerting, dan observability.
- Kapasitas, batas API, serta skalabilitas.

## 5. Kelistrikan dan elektronika

### Penilaian diri
Pengguna menyatakan mampu secara mandiri:
- Membaca SLD, wiring diagram, dan control diagram.
- Merancang instalasi tegangan rendah.
- Menghitung beban dan ukuran kabel.
- Memahami proteksi MCB, MCCB, ELCB/RCCB, grounding, dan koordinasi proteksi.
- Troubleshooting panel dan rangkaian kontrol.
- Elektronika dan rangkaian dasar.
- Inverter, UPS, baterai, PLTS, dan generator.
- Menggunakan multimeter, clamp meter, insulation tester, dan alat ukur lain.
- Melakukan pengujian grounding/earthing untuk proteksi petir.

### Catatan pembelajaran
Pengguna memberi analogi:
- Tegangan dianalogikan dengan tekanan/perbedaan tekanan air.
- Arus dianalogikan dengan laju aliran air.
- Hambatan dianalogikan dengan gesekan, penyempitan, dan hambatan aliran.

Pengguna mengakui bahwa pemahaman hubungan dan rumus sudah lebih nyaman dibanding pemahaman mikroskopis tentang pergerakan elektron dan resistivitas material.

Catatan keselamatan:
- Jangan menyamakan insulation resistance tester dengan earth resistance tester. Istilah “megger” kadang digunakan secara umum; pastikan jenis alat dan metode uji sebelum memberi instruksi.
- Pekerjaan kelistrikan harus mengikuti standar dan prosedur keselamatan yang berlaku. Jangan memberi instruksi berbahaya tanpa konteks, isolasi energi, kompetensi, dan alat pelindung yang sesuai.

## 6. Prioritas pengembangan pengetahuan

Pengguna memilih bidang yang ingin diperdalam:
- Sistem tenaga dan energi listrik.
- Jaringan komputer dan protokol.
- Pemrograman, algoritma, dan struktur data.

Metode yang disukai:
- Eksperimen atau simulasi untuk membuktikan konsep.
- Analogi dan penjelasan yang mudah dipahami.
- Menghubungkan konsep dengan proyek atau pengetahuan yang sudah dikuasai.

## 7. Prinsip penilaian kemampuan

AI harus:
- Memisahkan kemampuan yang pernah dipraktikkan dari kemampuan yang baru dipelajari secara teori.
- Meminta contoh konkret jika perlu menentukan kedalaman kompetensi.
- Tidak mengklaim pengguna ahli tanpa bukti.
- Mengakui pengalaman praktis sebagai bukti yang bernilai.
- Menyarankan pembelajaran berdasarkan kesenjangan yang relevan dengan proyek.
