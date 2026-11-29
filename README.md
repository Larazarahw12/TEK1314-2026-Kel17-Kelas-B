# Purple Team Loop pada Replika Sistem IoT SIMONAT

**PBL Keamanan Siber, Kelompok 17**

Proyek ini membangun dan menguji keamanan siber pada replika **SIMONAT** (Sistem Informasi Monitoring Kualitas Air dan Pakan Otomatis), sebuah sistem IoT untuk memantau kualitas air kolam ikan air tawar dan mengontrol pemberian pakan otomatis. Seluruh pengujian dijalankan di lingkungan lab terisolasi dengan data dummy/sintetis, bukan pada sistem produksi milik mitra.

## Ringkasan Akhir Proyek

### Arsitektur Lab (192.168.17.0/24)

| Node | IP Address | OS | Peran |
|---|---|---|---|
| Target-Node | 192.168.17.5 | Ubuntu Server 22.04 | Server backend replika (MySQL, Mosquitto MQTT, dashboard web PHP) |
| Attacker-Node | 192.168.17.100 | Kali Linux | Red Team: menjalankan skenario serangan |
| Monitoring-SecurityOnion | 192.168.17.200 | Security Onion | Blue Team: SIEM/IDS, menghasilkan alert |

### Hardening Baseline (8 dari 8 kontrol selesai)

- **A. Access Control:** root login SSH dimatikan, port SSH dipindah ke 2222, Fail2ban aktif.
- **B. Network Control:** UFW default deny dengan whitelist port 2222, 80, dan 1883; sistem diperbarui (apt update & upgrade).
- **C. Service/Data & Application Hardening:** banner hiding dan anti-directory browsing, restriksi hak akses berkas web (755/644), autentikasi broker MQTT dan auditing log.

### Skenario Serangan dan Hasil

| No. | Skenario | Tools | Deteksi Security Onion | Hasil Setelah Mitigasi |
|---|---|---|---|---|
| 1 | Reconnaissance (port/service scanning) | nmap | Terdeteksi (signature ET SCAN, 20 event pada sesi 29 Nov) | Dari 65.535 port, hanya 3 port (80, 1883, 2222) yang merespons; sisanya filtered |
| 2 | Credential attack SSH | Hydra + rockyou.txt | Terdeteksi (SID 2006546) | Baseline: kredensial lemah `cisco` berhasil ditebak. Setelah password diperkuat dan Fail2Ban (maxretry = 3) aktif, serangan gagal dan IP penyerang terblokir otomatis |
| 3 | Brute-force dan injeksi data palsu MQTT | Metasploit, mosquitto_pub | Terdeteksi lewat custom rule (SID 9000001-9000003) | Setelah password diperkuat dan ACL diterapkan, publish data palsu ditolak broker dan tidak masuk ke database maupun dashboard |

Pengujian dilakukan pada dua sesi (8 dan 29 November 2026) karena perbedaan konfigurasi custom rule di Security Onion.

### Mitigasi (Containment, Eradication & Recovery)

**Skenario 1: Pengurangan attack surface (nmap)**
- Firewall UFW dengan kebijakan default deny incoming; hanya port 2222/tcp, 80/tcp, dan 1883/tcp yang dibuka (65.532 port lain berstatus filtered).
- Port SSH dipindah dari 22 ke 2222 dan dibatasi laju koneksinya (`ufw limit 2222/tcp`).
- Pembaruan sistem (`apt update && apt upgrade`) dan banner hiding: `DebianBanner no` (OpenSSH), `ServerTokens Prod` (web server), `expose_php = Off`.

**Skenario 2: Credential attack SSH (Hydra)**
- Penguatan kredensial: password akun `cisco` diganti dengan kombinasi kompleks yang tidak ada di wordlist rockyou.txt.
- Pengetatan `/etc/ssh/sshd_config`: `PermitRootLogin no` dan `MaxAuthTries 3`.
- Fail2Ban (`/etc/fail2ban/jail.local`) pada jail `[sshd]` dengan `port = 2222`, `maxretry = 3`, `findtime = 60`, `bantime = 600`, sehingga IP penyerang otomatis diblokir setelah 3 kali gagal autentikasi.

**Skenario 3: Brute-force dan injeksi data palsu MQTT**
- Penguatan kredensial dan pemisahan akun (`password_file`): password broker diperbarui dengan `mosquitto_passwd`; akun `simonat` khusus dashboard web/listener, akun `sensor_node` khusus perangkat/simulator sensor.
- Pembatasan hak akses topik (`acl.conf`): `simonat` hanya read (`topic read simonat/#`), sedangkan `sensor_node` readwrite (`topic readwrite simonat/#`).
- Custom rule deteksi IDS (`local.rules` di Security Onion): SID 9000001 (koneksi MQTT), SID 9000002 (aktivitas topik `simonat/`), dan SID 9000003 (brute-force port 1883) untuk menutup blind spot protokol IoT.

**Hasil verifikasi:** setelah mitigasi diterapkan, nmap tetap hanya menemukan 3 port terbuka, Hydra digagalkan dan IP Attacker-Node masuk daftar banned Fail2Ban, Metasploit tidak lagi menemukan kredensial valid, dan publish data palsu dengan akun `simonat` ditolak broker sementara telemetri normal dari `sensor_node` tetap berjalan.

### Temuan Utama

1. Deteksi IDS saja tidak cukup menghentikan serangan jika lapisan autentikasi dan otorisasi masih lemah.
2. Status kontrol hardening "Selesai" bukan jaminan seluruh serangan gagal; pengujian nyata tetap diperlukan.
3. Pengujian berulang pada sesi berbeda membuktikan pola deteksi konsisten.

### Rekomendasi Lanjutan

- Kebijakan password kuat dan/atau SSH key-based authentication untuk akun administratif.
- Pemisahan hak akses ACL pada broker MQTT berdasarkan peran akun.
- Enkripsi jalur komunikasi (MQTTS dan HTTPS) serta validasi input.
- Purple Team Loop berkala, bukan hanya sekali.

## Struktur Repositori dan Tautan Dokumen

### Dokumen Final

| Link | Isi |
|---|---|
| [docs/final/incident_report.pdf](docs/final/incident_report.pdf) | Incident Report final (format PDF) |
| (https://drive.google.com/drive/folders/1utC57sxdRvg-GlhfzAfTyZJqaGZknn-F?usp=sharing) | Video demo siklus penuh Purple Team Loop. Jika file terlalu besar, lihat tautan video di bawah |
| [docs/presentation-final/slides.pdf](docs/presentation-final/slides.pdf) | Slide presentasi final (format PDF) |

**Tautan video demo (unlisted):** [MASUKKAN TAUTAN VIDEO]

### Dokumen Fase 1-3

| Fase | Link | Isi |
|---|---|---|
| Desain | (https://github.com/Larazarahw12/TEK1314-2026-Kel17-Kelas-B/tree/7eab5210071200eb6fe0685618fd16370ee1e9d4/docs/design) | Diagram topologi jaringan (`Topology.png`) dan rencana alamat IP (`ip_plan.md`) |
| Blue Team | (https://github.com/Larazarahw12/TEK1314-2026-Kel17-Kelas-B/tree/7eab5210071200eb6fe0685618fd16370ee1e9d4/docs/blueteam) | Hardening baseline (`hardening_checklist.md`) dan dokumentasi konfigurasi mitigasi |
| Blue Team | (https://github.com/Larazarahw12/TEK1314-2026-Kel17-Kelas-B/tree/7eab5210071200eb6fe0685618fd16370ee1e9d4/docs/blueteam/evidence) | Bukti tangkapan layar hasil hardening |
| Red Team | (https://github.com/Larazarahw12/TEK1314-2026-Kel17-Kelas-B/tree/7eab5210071200eb6fe0685618fd16370ee1e9d4/docs/redteam) | Perencanaan skenario serangan (`attack_plan.md`) |
| Red Team | (https://github.com/Larazarahw12/TEK1314-2026-Kel17-Kelas-B/tree/7eab5210071200eb6fe0685618fd16370ee1e9d4/docs/redteam/evidence) | Bukti tangkapan layar eksekusi simulasi serangan |
| Purple Team | (https://github.com/Larazarahw12/TEK1314-2026-Kel17-Kelas-B/blob/7eab5210071200eb6fe0685618fd16370ee1e9d4/docs/purple-team-log.md)| Catatan lengkap siklus Purple Team Loop (Tahap 1-5) |


## Catatan

Seluruh pengujian dilakukan pada replika di jaringan lab tertutup untuk keperluan pembelajaran. Jangan menjalankan teknik serupa pada sistem tanpa izin tertulis dari pemiliknya.
