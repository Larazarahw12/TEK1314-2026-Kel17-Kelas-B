# Purple Team Log - Kelompok 17 (SIMONAT)

**Arsitektur:**
- Target-Node: `192.168.17.5` (Ubuntu Server 22.04, SSH port 2222)
- Attacker-Node: `192.168.17.100` (Kali Linux)
- Monitoring: `192.168.17.200` (Security Onion)

---

## Skenario 1: Reconnaissance (Port/Service Scanning - nmap)

| Tahap | Red Team | Blue Team | Bukti |
|---|---|---|---|
| 1. Serang (Baseline) | Menjalankan `nmap -sV -O -p- 192.168.17.5` dari Attacker-Node untuk memetakan port terbuka, versi layanan, dan sistem operasi target | Memantau dashboard Security Onion (Squert) secara real-time selama scanning berlangsung | <img width="1600" height="900" alt="Scanning_nmap" src="https://github.com/user-attachments/assets/8e967292-3135-4ecf-bd39-d29512f9069c" /> |
| 2. Deteksi | — | Alert berhasil terdeteksi oleh Squert, ditandai munculnya beberapa signature ET SCAN (NMAP OS Detection Probe, Nmap Scripting Engine User-Agent, Possible Nmap User-Agent) di Squert | <img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/5e05472c-756d-4649-a245-d63b69fff702" /> |
| 3. Analisis | Teknik Nmap yang digunakan (-sV untuk version detection, -O untuk OS fingerprinting, -p- untuk full port scan) serta tujuannya sebagai tahap reconnaissance dalam cyber kill chain | Root cause: Meskipun Security Onion sudah mendeteksi aktivitas scan melalui ruleset ET SCAN, Target Node belum membatasi laju koneksi pada port 2222 dan masih mengekspos banner versi paket (OpenSSH 8.9p1 Ubuntu 3ubuntu0.18 dan Apache httpd) yang memudahkan identifikasi OS dan target eksploitasi. | _(catatan teks di Incident Report)_ |
| 4. Respons (Mitigasi) | — | Mengaktifkan firewall UFW dengan kebijakan default deny incoming dan whitelist hanya pada port esensial (80/tcp, 1883/tcp, 9001/tcp) serta pembatasan laju koneksi (ufw limit 2222/tcp), sehingga 65.531 port lainnya tertutup (filtered). Selain itu, diterapkan pemindahan port SSH ke 2222 serta banner hiding (DebianBanner no pada OpenSSH, ServerTokens Prod & ServerSignature Off pada Apache, dan expose_php = Off pada PHP) untuk mengurangi version disclosure. | <img width="1920" height="1080" alt="Screenshot (573)" src="https://github.com/user-attachments/assets/6d0ca33c-6b69-406c-82c1-fc0e1683061e" />|
| 5. Verifikasi | Ulangi `nmap -sV -p- 192.168.17.5` | Konfirmasi alert scan sekarang muncul | <img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/3b6b4713-fd0a-4bb9-9d28-c84cbd7b817e" /> |

---

## Skenario 2: Exploitation/Akses (Brute-force SSH - Hydra)

| Tahap | Red Team | Blue Team | Bukti |
|---|---|---|---|
| 1. Serang (Baseline) | Jalankan `hydra -l root -P rockyou.txt ssh://192.168.17.5:2222` | Memantau dashboard Security Onion (Squert) untuk alert brute-force selama serangan berlangsung | <img width="1920" height="1080" alt="Credential_stuffing_SSH" src="https://github.com/user-attachments/assets/ce22a5ff-8178-47d1-8bf8-9340283b2492" /> |
| 2. Deteksi | — | 	Alert berhasil terdeteksi: signature ET SCAN LibSSH Based Frequent SSH Connections Likely BruteForce Attack (SID 2006546) muncul di Squert. Pada Terget Node dikonfirmasi dengan `grep "Failed password" /var/log/auth.log` yang menunjukkan belasan percobaan gagal berurutan | <img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/842979f3-621a-4cb7-b23d-bdfd3f4963ae" /> <br> <img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/7e9bca18-95f3-4e25-8865-7f46ed7d129c" /> |
| 3. Analisis | Teknik brute force menggunakan wordlist rockyou.txt, tujuannya menemukan kredensial valid secara trial-and-error, dan hasil yang didapat adalah kredensial cisco/password berhasil ditemukan | Root cause: Kata sandi akun cisco masih menggunakan password umum (password), batas percobaan autentikasi OpenSSH (MaxAuthTries) belum diperketat, dan layanan Fail2Ban belum terpasang/terkonfigurasi untuk memantau port non-standar 2222. | _(catatan teks)_ |
| 4. Respons (Mitigasi) | — | Mengganti kata sandi akun cisco menjadi kombinasi kuat (kelompok17jos), memperketat sshd_config (PermitRootLogin no, MaxAuthTries 3), serta mengonfigurasi Fail2Ban pada /etc/fail2ban/jail.local (port = 2222, maxretry = 3, findtime = 60, bantime = 600) dan me-restart layanan sehingga IP penyerang otomatis terblokir. | <img width="1600" height="900" alt="Konfigurasi_hardening_pertama" src="https://github.com/user-attachments/assets/799c9d53-175c-45ad-9f7e-27f33c1243c3" /> <br> <img width="1600" height="900" alt="Konfigurasi_hardening_kedua" src="https://github.com/user-attachments/assets/cf6a07c5-6066-4089-8963-1337246f498f" /> |
| 5. Verifikasi | Ulangi `hydra -l root -P rockyou.txt ssh://192.168.17.5:2222` | Konfirmasi IP Attacker-Node ke-ban: `fail2ban-client status sshd` | <img width="1600" height="900" alt="Verifikasi_ulang" src="https://github.com/user-attachments/assets/1992d0b1-a076-47f7-ab8f-0768e7cd0b3b" /> |

---

## Skenario 3: Web/API/Protokol IoT (Publish Data Palsu ke MQTT)

| Tahap | Red Team | Blue Team | Bukti |
|---|---|---|---|
| 1. Serang (Baseline) | Lakukan brute force kredensial MQTT menggunakan Metasploit (auxiliary/scanner/mqtt/connect) dan wordlist rockyou.txt hingga ditemukan kredensial lemah simonat:password123. Selain itu, kirim data sensor palsu bernilai ekstrem ke SIMONAT `mosquitto_pub -h 192.168.17.5 -u simonat -P password123 -t "simonat/SIMONAT-001/sensor" -m '{"suhu":99.5,"ph":1.2,"ntu":999,"seq":9999,"timestamp":"2026-11-29T10:30:00Z"}'` | Pantau dashboard web SIMONAT (http://192.168.17.5) | <img width="1600" height="900" alt="Hasil_dashboard_mqtt_spoofing" src="https://github.com/user-attachments/assets/ad0d6892-baab-45d9-a8eb-f8ad932a0a23" /> |
| 2. Deteksi | — | Cek alert Squert di Security Onion | <img width="1600" height="900" alt="MQTT_spoofing_29 November" src="https://github.com/user-attachments/assets/34a536e5-9d9b-436a-a28c-85c7a7eb90ea" /> |
| 3. Analisis | Menebak kredensial broker MQTT yang lemah (simonat:password123), lalu menyusupkan telemetri sensor palsu untuk memanipulasi pembacaan monitoring pada sistem SIMONAT. | Root cause: Kredensial MQTT memakai password lemah (password123) yang mudah ditembus serangan kamus. Tidak ada pemisahan hak akses topik (ACL): akun simonat yang dipakai dashboard web memiliki izin readwrite, sehingga siapa pun yang mengetahui kredensial tersebut dapat mem-publish data sensor palsu.| _(catatan teks)_ |
| 4. Respons (Mitigasi) | — | Memperkuat kata sandi akun pada password_file Mosquitto, memisahkan hak akses akun melalui acl.conf (simonat sebagai read-only dan sensor_node sebagai readwrite), mempertahankan allow_anonymous false, me-restart container broker Mosquitto, serta menambahkan custom rule Suricata (SID 9000001–9000003) di Security Onion. | <img width="1920" height="1080" alt="Screenshot (581)" src="https://github.com/user-attachments/assets/7f1f8851-9e6b-4790-be16-83abcc337f8e" /> |
| 5. Verifikasi | Mengulang brute-force Metasploit (auxiliary/scanner/mqtt/connect) dan menjalankan ulang mosquitto_pub -h 192.168.17.5 -u simonat -P simonat -t "simonat/SIMONAT-001/sensor" -m '{"suhu":99.5,"ph":1.2,"ntu":999,"seq":9999,"timestamp":"2026-11-29T10:30:00Z"}' (serta tanpa kredensial). | Konfirmasi brute-force gagal dan publish ditolak (Connection Refused: not authorised / diblokir ACL); dashboard SIMONAT tetap normal |<img width="1920" height="1080" alt="Screenshot (582)" src="https://github.com/user-attachments/assets/f201953c-51e6-4c57-902a-19902c821722" />|

---
