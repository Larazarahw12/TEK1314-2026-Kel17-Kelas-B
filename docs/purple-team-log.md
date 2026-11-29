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
| 3. Analisis | Teknik Nmap yang digunakan (-sV untuk version detection, -O untuk OS fingerprinting, -p- untuk full port scan) serta tujuannya sebagai tahap reconnaissance dalam cyber kill chain | _Root cause: apakah IDS belum punya rule untuk port scan_ | _(catatan teks di Incident Report)_ |
| 4. Respons (Mitigasi) | — | Tambahkan/aktifkan rule deteksi scan (Suricata) di Security Onion | _[SS config/rule sebelum]_ <br> _[SS config/rule sesudah]_ |
| 5. Verifikasi | Ulangi `nmap -sV -p- 192.168.17.5` | Konfirmasi alert scan sekarang muncul | _[SS alert baru muncul]_ |

---

## Skenario 2: Exploitation/Akses (Brute-force SSH - Hydra)

| Tahap | Red Team | Blue Team | Bukti |
|---|---|---|---|
| 1. Serang (Baseline) | Jalankan `hydra -l root -P rockyou.txt ssh://192.168.17.5:2222` | Memantau dashboard Security Onion (Squert) untuk alert brute-force selama serangan berlangsung | <img width="1920" height="1080" alt="Credential_stuffing_SSH" src="https://github.com/user-attachments/assets/ce22a5ff-8178-47d1-8bf8-9340283b2492" /> |
| 2. Deteksi | — | 	Alert berhasil terdeteksi: signature ET SCAN LibSSH Based Frequent SSH Connections Likely BruteForce Attack (SID 2006546) muncul di Squert. Pada Terget Node dikonfirmasi dengan `grep "Failed password" /var/log/auth.log` yang menunjukkan belasan percobaan gagal berurutan | <img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/842979f3-621a-4cb7-b23d-bdfd3f4963ae" />
 <br> <img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/7e9bca18-95f3-4e25-8865-7f46ed7d129c" />
 |
| 3. Analisis | Teknik brute force menggunakan wordlist rockyou.txt, tujuannya menemukan kredensial valid secara trial-and-error, dan hasil yang didapat adalah kredensial cisco/password berhasil ditemukan | _Root cause: Fail2ban aktif tapi threshold kurang ketat / belum optimal_ | _(catatan teks)_ |
| 4. Respons (Mitigasi) | — | Perketat `maxretry` & `bantime` di `/etc/fail2ban/jail.local`, restart service | _[SS diff config jail.local sebelum]_ <br> _[SS diff config jail.local sesudah]_ |
| 5. Verifikasi | Ulangi `hydra -l root -P rockyou.txt ssh://192.168.17.5:2222` | Konfirmasi IP Attacker-Node ke-ban: `fail2ban-client status sshd` | _[SS status fail2ban menunjukkan IP di-ban]_ |

---

## Skenario 3: Web/API/Protokol IoT (Publish Data Palsu ke MQTT)

| Tahap | Red Team | Blue Team | Bukti |
|---|---|---|---|
| 1. Serang (Baseline) | Jalankan `mosquitto_pub -h 192.168.17.5 -t "sensor/ph" -m "99.9"` tanpa kredensial | Cek apakah data palsu masuk ke dashboard/database | _[SS data palsu terkirim/muncul di dashboard]_ |
| 2. Deteksi | — | Cek log Mosquitto (`/var/log/mosquitto/mosquitto.log`) atau alert Security Onion | _[SS log, atau catatan "tidak ada alert"]_ |
| 3. Analisis | _Jelaskan tujuan: menyusupkan data sensor palsu karena broker tanpa autentikasi (`allow_anonymous true`)_ | _Root cause: broker MQTT belum menerapkan autentikasi (checklist hardening poin 8 - Belum)_ | _(catatan teks)_ |
| 4. Respons (Mitigasi) | — | Edit `/etc/mosquitto/mosquitto.conf`: set `allow_anonymous false`, buat `password_file`, restart broker | _[SS config sebelum]_ <br> _[SS config sesudah]_ |
| 5. Verifikasi | Ulangi `mosquitto_pub -h 192.168.17.5 -t "sensor/ph" -m "99.9"` tanpa kredensial | Konfirmasi publish ditolak (connection refused/not authorized) | _[SS pesan gagal/ditolak]_ |

---

## Ringkasan Status

| Skenario | Terdeteksi di Baseline? | Mitigasi Diterapkan | Berhasil Digagalkan Setelah Mitigasi? |
|---|---|---|---|
| 1. Nmap Scan | _____ | _____ | _____ |
| 2. SSH Brute-force | _____ | _____ | _____ |
| 3. MQTT Fake Publish | _____ | _____ | _____ |
