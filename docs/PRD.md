# PRD.md — CyberIntern (Working Title)

## 1. Ringkasan Produk

**CyberIntern** adalah web game edukasi cybersecurity berbasis simulasi. Pemain berperan sebagai
intern baru di perusahaan keamanan siber fiktif bernama **Aegis Cyber Solutions**. Pemain
mengeksplorasi kantor 3D bergaya kartun secara bebas (free-roam), berinteraksi dengan NPC/mentor,
membuka workstation, dan mengerjakan **5 misi harian** yang mensimulasikan pekerjaan nyata seorang
pentester/security analyst — menggunakan replika 38 tools cybersecurity dunia nyata.

Tujuan utama: mengajarkan **cara berpikir** seorang security professional (recon → analisa →
exploitasi terkontrol → dokumentasi → mitigasi), bukan sekadar hafal command.

## 2. Latar Belakang & Masalah

- Materi cybersecurity kebanyakan disampaikan lewat teks/video statis, minim engagement.
- Platform CTF/lab existing (TryHackMe, HackTheBox) powerful tapi terasa "kerja", bukan "main".
- Belum banyak game dengan narasi + eksplorasi 3D yang mensimulasikan tools nyata secara aman
  (tanpa harus punya environment nyata yang bisa disalahgunakan).

## 3. Target Pengguna

| Persona | Deskripsi | Kebutuhan |
|---|---|---|
| Pelajar/mahasiswa IT | Baru mulai belajar cybersecurity | Pembelajaran visual, gamified, low barrier to entry |
| Junior pentester/self-taught | Sudah tahu dasar, ingin latihan alur kerja | Tools & skenario yang mendekati dunia nyata |
| Instruktur/bootcamp | Butuh media ajar interaktif | Progress tracking, misi terstruktur per topik |

## 4. Tujuan Produk (Goals)

1. Pemain memahami fungsi & use-case dari 38 tools cybersecurity nyata.
2. Pemain memahami alur kerja standar: **Recon → Scanning → Exploitation → Post-Exploitation →
   Reporting/Mitigation**.
3. Retention harian lewat sistem 5 misi/hari + streak.
4. Skalabel: mudah menambah misi/tools/kantor baru di masa depan tanpa ubah arsitektur inti.

## 5. Non-Goals (Di Luar Scope v1)

- Tidak menyediakan akses ke tools nyata / eksekusi command terhadap host/jaringan sungguhan.
- Tidak ada multiplayer real-time (PvP) di v1 — kemungkinan di roadmap v2.
- Tidak ada mobile native app di v1 (web-first, responsive best-effort).

## 6. Prinsip Etika & Keamanan Produk (Wajib)

- **Semua tools adalah simulasi.** Output command di-generate dari mission state/puzzle logic yang
  sudah ditentukan di backend (deterministic/scripted), bukan hasil scan/exploit jaringan nyata.
- Tidak ada fitur yang memungkinkan pemain mengirim request ke target di luar sandbox game
  (no real network calls, no real payload execution).
- Setiap misi menyertakan disclaimer edukasi singkat + referensi konsep keamanan asli (mis. CVE
  yang dipakai sebagai inspirasi skenario, ditulis sebagai referensi, bukan exploit siap pakai).
- Narasi selalu menempatkan pemain sebagai **pihak berwenang** (internal security team / authorized
  pentest) — tidak pernah menormalisasi hacking ilegal.

## 7. Gameplay Overview

### 7.1 Setting
- Kantor **Aegis Cyber Solutions**, gaya 3D kartun (stylized low-poly), dijelajahi third-person atau
  first-person (opsi di Settings).
- Area kantor: Lobby, Ruang SOC (Security Operations Center), Ruang Server, Ruang Meeting, Meja
  Mentor, Pantry (area sosial/lore), Ruang HR (progression/karier).
- Player bisa duduk di workstation manapun untuk membuka **Terminal UI** (overlay 2D di atas dunia 3D).

### 7.2 Sistem Misi Harian
- Setiap hari (real-time, reset 00:00 sesuai timezone user) pemain mendapat **5 misi** dari pool
  misi sesuai level & kategori tools yang sudah di-unlock.
- Tiap misi punya: brief dari NPC mentor, target simulasi (fiktif), tools yang boleh dipakai,
  objective, dan reward (XP, currency internal, unlock tools baru).
- Streak harian memberi bonus reward (tidak mempengaruhi progres wajib, agar tetap fair untuk
  pemain yang tidak bisa main tiap hari).
- Kesulitan misi mengikuti level pemain (Beginner → Intermediate → Advanced → Red Team).

### 7.3 Progression
- **XP & Level**: menyelesaikan misi memberi XP → naik level → unlock tools/area kantor baru.
- **Tool Mastery**: tiap tool punya mastery level tersendiri (dipakai berkali-kali → makin cepat/
  makin banyak insight ditampilkan saat dipakai).
- **Career Track**: Level tertentu membuka "role" baru (Junior Analyst → Pentester → Red Teamer →
  Security Lead), memengaruhi tools & misi yang tersedia.

### 7.4 Loop Utama
1. Masuk kantor → cek papan misi (mission board) / NPC mentor.
2. Pilih 1 dari 5 misi harian.
3. Baca briefing → buka workstation → gunakan tools yang relevan via Terminal UI.
4. Analisa hasil simulasi tools → ambil keputusan (exploit yang mana, kredensial yang valid, dsb).
5. Submit temuan/laporan singkat (mini quiz/keputusan bercabang) → dapat reward.
6. Kembali eksplorasi kantor / lanjut misi berikutnya.

## 8. Fitur Utama

| # | Fitur | Prioritas |
|---|---|---|
| 1 | Eksplorasi kantor 3D free-roam | Must |
| 2 | Sistem 5 misi harian dengan reset harian | Must |
| 3 | Terminal UI simulasi 38 tools | Must |
| 4 | Sistem XP/Level/Tool Mastery | Must |
| 5 | NPC mentor + dialog sistem (briefing misi) | Must |
| 6 | Auth & profil pemain (progress tersimpan) | Must |
| 7 | Leaderboard mingguan | Should |
| 8 | Achievement/Badge system | Should |
| 9 | Career track / role unlock | Should |
| 10 | Mode multiplayer sosial (lihat pemain lain di kantor, non-PvP) | Could |
| 11 | Mobile responsive layout | Could |

### 8.1 Tool Unlock Progression
Tools dibuka bertahap sesuai level pemain untuk menjaga learning curve:

**Level 1 (Onboarding):**
- Nmap (Reconnaissance)
- Whois Lookup (Reconnaissance)

**Level 3:**
- theHarvester (perlu Nmap mastery ≥ 2)
- DNSenum
- Nikto (Web Scanning)

**Level 5:**
- SQLMap (perlu ≥ 3 recon tools unlocked)
- OWASP ZAP
- Gobuster

**Level 7:**
- Metasploit Framework (Exploitation)
- Hydra
- Wireshark (Network Analysis)

**Level 10+:**
- Advanced tools (Forensics, C2, Blue Team)

> Unlock logic: kombinasi level + mastery prerequisite + jumlah tools di kategori sebelumnya.
> Detail lengkap di `SDD.md §6.2` dan `DATABASE.md §3.2`.

### 8.2 XP & Progression Formula
XP required per level menggunakan formula eksponensial untuk mempertahankan engagement:

```
xp_required(level) = 100 * (level ^ 1.5)

Contoh:
Level 1 → 2: 100 XP
Level 2 → 3: 282 XP  
Level 5 → 6: 1118 XP
Level 10 → 11: 3162 XP
Level 20 → 21: 8944 XP
```

**Bonus XP:**
- Streak 7 hari: +20%
- First-try completion (submit tanpa retry): +10%
- Tool mastery bonus: +5% per mastery level (max +25% di mastery 5)
- Speed bonus: complete dalam 50% estimated time: +15%

### 8.3 Achievement Examples
Sistem achievement memotivasi eksplorasi berbagai aspek game:

| Achievement | Trigger | Reward |
|---|---|---|
| "First Blood" | Complete first mission | +50 XP, badge |
| "Recon Master" | Mastery 5 pada semua recon tools | +500 XP, "Recon" title |
| "Speed Demon" | Complete mission < 5 menit | +100 XP, badge |
| "Perfect Week" | 7-day streak | +300 XP, streak multiplier unlock |
| "Tool Collector" | Unlock 20 tools | +200 XP, badge |
| "Pentester" | Reach level 10 | Career role upgrade |
| "Vulnerability Hunter" | Identify 50 vulnerabilities | +250 XP, badge |

> Achievement trigger di-evaluate di backend setelah setiap mission complete, XP update, atau tool unlock.

### 8.4 Leaderboard Details
**Weekly Leaderboard:**
- Period: Monday 00:00 UTC - Sunday 23:59 UTC
- Metric: Total XP earned dalam periode tersebut (bukan cumulative total)
- Tie-breaker: Timestamp mencapai XP tersebut (yang lebih cepat rank lebih tinggi)
- Calculation: Cron job setiap Monday 00:05 UTC, materialize ranks ke tabel `leaderboard_entries`
- Display: Top 50 users, update real-time via WebSocket
- Archival: Historical leaderboard disimpan untuk statistik

## 9. Kategori & Daftar 38 Tools

### A. Reconnaissance (8)
Nmap, Whois Lookup, theHarvester, Shodan (simulasi), Recon-ng, DNSenum, Maltego, Sublist3r

### B. Web & Application Scanning (8)
Nikto, SQLMap, OWASP ZAP, Burp Suite, WPScan, Gobuster/Dirbuster, XSStrike, Wfuzz

### C. Exploitation (6)
Metasploit Framework, Hydra, Hashcat, John the Ripper, Mimikatz (simulasi), BeEF

### D. Network & Traffic Analysis (6)
Wireshark, tcpdump, Netcat, Aircrack-ng, Ettercap, Responder

### E. Forensics & Post-Exploitation (5)
Volatility, Autopsy, Cuckoo Sandbox, PowerShell Empire (simulasi C2), Cobalt Strike (simulasi C2)

### F. Blue Team / Defense (5)
Snort, Suricata, OSSEC, YARA, Splunk

> Setiap tool: 1 halaman referensi in-game (fungsi asli, contoh command asli untuk edukasi,
> tampilan output simulasi mirip tool asli). Detail lengkap ada di `DESIGN.md` & `SDD.md`.

## 10. User Journey Singkat (Contoh Misi Hari 1)

1. Pemain login pertama kali → onboarding tutorial (kantor kosong, mentor menyambut).
2. Misi #1: "Kenali Jaringan" → gunakan **Nmap** untuk scan simulasi jaringan kantor fiktif.
3. Hasil scan menunjukkan port terbuka → mentor menjelaskan risiko tiap service.
4. Submit laporan (pilih port mana yang berisiko) → dapat XP + unlock Whois.

## 11. Metrik Keberhasilan (Success Metrics)

- D1/D7/D30 retention (target awal: D7 ≥ 25%).
- Rata-rata misi diselesaikan per pemain aktif/hari (target ≥ 3 dari 5).
- Completion rate onboarding ≥ 70%.
- Tool mastery: rata-rata pemain menyentuh ≥ 15 tools berbeda dalam 30 hari pertama.

## 12. Batasan Teknis (Ringkas — detail di SDD.md)

- Frontend: Next.js + TypeScript, Node.js v22.22.0.
- Backend: Go.
- 3D rendering: React Three Fiber (Three.js) dengan gaya stylized/cartoon (toon shading).

## 13. Roadmap Tingkat Tinggi

| Fase | Fokus |
|---|---|
| v0.1 (MVP) | 1 area kantor, 10 tools awal, 5 misi harian dari pool 15 misi, auth, terminal UI |
| v0.2 | Semua 38 tools, career track, achievement |
| v0.3 | Leaderboard, area kantor tambahan, mobile responsive |
| v1.0 | Polish, balancing, sound design, tutorial lanjutan |
| v1.1+ (opsional) | Multiplayer sosial non-PvP, event musiman |