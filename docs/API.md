# API.md — Spesifikasi API

Base URL: `https://api.cyberintern.app/api/v1`
Auth: `Authorization: Bearer <access_token>` (kecuali endpoint yang ditandai publik)
Format response standar:

```json
{
  "success": true,
  "data": {},
  "error": null
}
```

Error:
```json
{
  "success": false,
  "data": null,
  "error": { "code": "MISSION_NOT_FOUND", "message": "Misi tidak ditemukan" }
}
```

---

## 1. Auth

### POST `/auth/register` (publik)
Body:
```json
{
  "email": "user@example.com",
  "username": "player123",
  "password": "SecurePass123",
  "timezone": "Asia/Jakarta"
}
```

**Validation:**
- `email`: valid email format, max 255 chars, unique
- `username`: 3-50 chars, alphanumeric + underscore, unique
- `password`: min 8 chars, kombinasi huruf + angka (lihat `SDD.md §9.2`)
- `timezone`: IANA timezone format (validated via `time.LoadLocation()`), default "UTC"

Response: `{ "user": {...}, "access_token": "jwt...", "refresh_token": "..." }`

**Rate Limit:** 3 attempts per hour per IP

---

### POST `/auth/login` (publik)
Body: `{ "email": "user@example.com", "password": "SecurePass123" }`

Response: `{ "user": {...}, "access_token": "jwt...", "refresh_token": "..." }`

**Notes:**
- Refresh token set sebagai httpOnly cookie (tidak di response body)
- Max 3 concurrent sessions per user (hapus session terlama otomatis)

**Rate Limit:** 5 attempts per 15 menit per IP + email combination

---

### POST `/auth/refresh` (publik, pakai refresh token cookie)
Headers: `Cookie: refresh_token=...`, `X-CSRF-Token: ...` (untuk CSRF protection)

Response: `{ "access_token": "jwt..." }`

**Rate Limit:** 10 attempts per 5 menit per user

---

### POST `/auth/logout`
Revoke refresh token aktif + hapus session.

**Rate Limit:** No limit (logout selalu allowed)

---

## 2. User & Profil

### GET `/users/me`
Response: profil lengkap (level, xp, current_role, streak_count, timezone, avatar_url).

---

### PATCH `/users/me`
Body: field yang bisa diubah (`avatar_url`, `timezone`).

**Notes:**
- Email & username tidak bisa diubah (immutable untuk security)
- Timezone harus valid IANA format

---

### GET `/users/me/progression`
Response:
```json
{
  "level": 5,
  "xp": 1200,
  "xp_to_next_level": 300,
  "xp_required_for_next": 1118,
  "current_role": "junior_pentester",
  "streak_count": 7,
  "tool_mastery": [
    {
      "tool_slug": "nmap",
      "tool_name": "Nmap",
      "mastery_level": 3,
      "usage_count": 42,
      "xp_bonus_percent": 15
    }
  ]
}
```

---

### GET `/users/me/sessions` (NEW)
Response: list active sessions dengan device info.
```json
{
  "sessions": [
    {
      "id": "uuid",
      "device_info": {
        "browser": "Chrome 120",
        "os": "Windows 11",
        "ip": "1.2.3.4"
      },
      "last_active_at": "2026-08-12T10:30:00Z",
      "created_at": "2026-08-10T08:00:00Z",
      "is_current": true
    }
  ]
}
```

---

### DELETE `/users/me/sessions/:session_id` (NEW)
Revoke specific session (logout dari device tertentu).

---

### POST `/users/me/sessions/revoke-all` (NEW)
Logout dari semua devices kecuali session saat ini.

---

## 3. Mission Board

### GET `/missions/daily`
Mengembalikan 5 misi harian pemain (generate otomatis jika belum ada untuk hari ini — lazy
generation, lihat `SDD.md §7`).

Response:
```json
{
  "assigned_date": "2026-08-12",
  "missions": [
    {
      "daily_mission_id": "uuid",
      "mission_id": "uuid",
      "title": "Kenali Jaringan",
      "category": "recon",
      "difficulty": "beginner",
      "status": "pending",
      "briefing_text": "...",
      "tools_allowed": ["nmap", "whois"],
      "xp_reward": 50,
      "estimated_time_minutes": 15
    }
  ]
}
```

---

### GET `/missions/daily/:daily_mission_id`
Detail lengkap 1 misi (termasuk objective, tanpa membocorkan jawaban).

Response:
```json
{
  "daily_mission_id": "uuid",
  "mission_id": "uuid",
  "title": "Kenali Jaringan",
  "briefing_text": "Mentor: Hai! Hari ini kita...",
  "category": "recon",
  "difficulty": "beginner",
  "status": "pending",
  "tools_allowed": ["nmap", "whois"],
  "xp_reward": 50,
  "objective_hint": "Identifikasi port yang berisiko tinggi",
  "estimated_time_minutes": 15
}
```

**Notes:**
- `objective_hint`: petunjuk umum tanpa membocorkan jawaban spesifik
- `scenario_config` dan `objective_config` TIDAK dikembalikan (backend only)

---

### POST `/missions/daily/:daily_mission_id/start`
Ubah status `pending` → `in_progress`.

Response: `{ "status": "in_progress", "started_at": "2026-08-12T10:00:00Z" }`

**Validation:**
- Mission harus milik user yang login
- Status harus `pending` (tidak bisa start mission yang sudah `completed` atau `abandoned`)

---

### POST `/missions/daily/:daily_mission_id/submit`
Body: jawaban/keputusan pemain (bentuk bervariasi per misi, contoh):
```json
{
  "answers": {
    "vulnerable_port": 80,
    "risk_level": "high",
    "justification": "Apache 2.4.49 has CVE-2021-41773 path traversal"
  }
}
```

Response:
```json
{
  "passed": true,
  "score": 100,
  "xp_awarded": 160,
  "xp_breakdown": {
    "base": 100,
    "streak_bonus": 20,
    "first_try_bonus": 10,
    "mastery_bonus": 15,
    "speed_bonus": 15
  },
  "feedback": "Excellent! Port 80 memang berisiko tinggi karena...",
  "leveled_up": false,
  "new_tools_unlocked": []
}
```

**Validation:**
- Mission harus `in_progress`
- `answers` format di-validate berdasarkan `objective_config` (lihat `DATABASE.md §6`)

**Rate Limit:** 5 requests per menit per mission (prevent brute-force grading)

---

### PATCH `/missions/daily/:daily_mission_id/abandon` (NEW)
Abandon mission yang terlalu sulit.

Body:
```json
{
  "reason": "too_hard" | "wrong_mission" | "other"
}
```

Response:
```json
{
  "status": "abandoned",
  "cooldown_until": "2026-08-12T10:30:00Z"
}
```

**Notes:**
- Cooldown 30 menit untuk prevent spam abandon-restart
- Max 1x abandon per mission per day
- Abandoned mission tidak mengurangi streak (tidak dihitung sebagai "gagal")

---

### GET `/missions` (NEW - Optional, post-MVP)
Browse all available missions (untuk practice mode / admin).

Query params:
- `category`: filter by category (recon, web_scan, etc.)
- `difficulty`: filter by difficulty (beginner, intermediate, advanced, red_team)
- `page`: pagination (default 1)
- `limit`: items per page (default 20, max 100)

Response:
```json
{
  "missions": [...],
  "total": 150,
  "page": 1,
  "limit": 20
}
```

---

## 4. Tools & Terminal

### GET `/tools`
List semua tools yang sudah unlock untuk user (+ status lock untuk yang belum, dengan
`unlock_level` dan `unlock_requirements`).

Response:
```json
{
  "tools": [
    {
      "id": "uuid",
      "slug": "nmap",
      "display_name": "Nmap",
      "category": "recon",
      "description": "Network Mapper - tool untuk network discovery dan security auditing",
      "unlocked": true,
      "unlock_level": 1,
      "mastery_level": 3,
      "usage_count": 42,
      "icon_url": "/assets/icons/tools/nmap.svg"
    },
    {
      "id": "uuid",
      "slug": "metasploit",
      "display_name": "Metasploit Framework",
      "category": "exploitation",
      "description": "Framework untuk penetration testing dan exploit development",
      "unlocked": false,
      "unlock_level": 7,
      "unlock_requirements": {
        "required_level": 7,
        "prerequisite_tools": ["nmap", "nikto"],
        "required_mastery": {"nmap": 2}
      },
      "icon_url": "/assets/icons/tools/metasploit.svg"
    }
  ]
}
```

---

### GET `/tools/:slug`
Detail 1 tool: deskripsi asli, contoh command edukasi, kategori, unlock requirements.

Response:
```json
{
  "id": "uuid",
  "slug": "nmap",
  "display_name": "Nmap",
  "category": "recon",
  "description": "Network Mapper...",
  "unlocked": true,
  "unlock_requirements": {...},
  "mastery_level": 3,
  "usage_count": 42,
  "educational_reference": {
    "official_docs": "https://nmap.org/docs.html",
    "example_commands": [
      {"command": "nmap -sV 192.168.1.1", "description": "Scan dengan service version detection"},
      {"command": "nmap -p 80,443 target.com", "description": "Scan port spesifik"}
    ],
    "common_use_cases": [
      "Network discovery",
      "Port scanning",
      "Service/version detection",
      "OS detection"
    ]
  }
}
```

---

### POST `/tools/run`
Menjalankan simulasi tool dalam konteks 1 misi aktif.

Body:
```json
{
  "daily_mission_id": "uuid",
  "tool_slug": "nmap",
  "args": "-sV 10.10.10.5"
}
```

**Validation Rules:**
- `args`: string, **max 500 chars**
- `args`: regex `^[a-zA-Z0-9\s\-\.\/:]+$` (alphanumeric + common flags only)
- `tool_slug`: must be **unlocked** untuk user
- `tool_slug`: must be in mission's `tools_allowed` list
- `daily_mission_id`: must belong to authenticated user
- `daily_mission.status`: must be `in_progress`

Response:
```json
{
  "tool_slug": "nmap",
  "execution_time_ms": 234,
  "raw_output": "PORT     STATE  SERVICE  VERSION\n22/tcp   open   ssh      OpenSSH 8.2p1\n80/tcp   open   http     Apache 2.4.49\n3306/tcp open   mysql    MySQL 5.7",
  "parsed_result": {
    "open_ports": [22, 80, 3306],
    "services": [
      {"port": 22, "service": "ssh", "version": "OpenSSH 8.2p1"},
      {"port": 80, "service": "http", "version": "Apache 2.4.49"},
      {"port": 3306, "service": "mysql", "version": "MySQL 5.7"}
    ]
  }
}
```

**Rate Limit:** 20 requests per menit per user (Redis sliding window)

**Timeout:** Tool simulation max 5 seconds, return error if exceed

**Error Responses:**
- `TOOL_LOCKED` (403): Tool belum unlocked
- `TOOL_NOT_ALLOWED` (403): Tool tidak termasuk dalam misi ini
- `MISSION_NOT_STARTED` (409): Mission belum di-start (status bukan `in_progress`)
- `INVALID_ARGS` (422): Args tidak valid (terlalu panjang / karakter tidak diizinkan)
- `RATE_LIMITED` (429): Terlalu banyak request
- `SIMULATION_TIMEOUT` (408): Simulasi timeout (> 5 detik)

---

## 5. Achievements & Leaderboard

### GET `/achievements`
List semua achievement + status unlocked untuk user.

### GET `/leaderboard/weekly`
Query param: `?limit=50`
Response: daftar top user minggu berjalan (username, xp_earned, rank).

---

## 6. WebSocket Events

Endpoint: `wss://api.cyberintern.app/ws?token=<access_token>`

| Event (server → client) | Payload | Keterangan |
|---|---|---|
| `mission:update` | `{ daily_mission_id, status }` | status misi berubah |
| `xp:update` | `{ xp, level, leveled_up }` | setelah submit misi |
| `leaderboard:update` | `{ rank, xp_earned }` | perubahan ranking |

| Event (client → server) | Payload |
|---|---|
| `presence:ping` | `{}` |

---

## 7. Kode Error Umum

| Code | HTTP Status | Keterangan |
|---|---|---|
| `UNAUTHORIZED` | 401 | Token invalid/expired |
| `FORBIDDEN` | 403 | User tidak punya akses ke resource |
| `MISSION_NOT_FOUND` | 404 | Mission ID tidak ditemukan |
| `TOOL_NOT_FOUND` | 404 | Tool slug tidak ditemukan |
| `MISSION_NOT_STARTED` | 409 | Coba run tool sebelum start misi |
| `MISSION_ALREADY_COMPLETED` | 409 | Mission sudah completed |
| `TOOL_NOT_ALLOWED` | 403 | Tool tidak termasuk dalam misi ini |
| `TOOL_LOCKED` | 403 | Level user belum cukup atau prerequisite belum terpenuhi |
| `RATE_LIMITED` | 429 | Terlalu banyak request |
| `VALIDATION_ERROR` | 422 | Input tidak sesuai format/requirement |
| `SIMULATION_TIMEOUT` | 408 | Tool simulation melebihi 5 detik |
| `INVALID_ARGS` | 422 | Tool args tidak valid (chars/length) |
| `TOO_MANY_SESSIONS` | 429 | Max 3 concurrent sessions exceeded |

### 7.1 Error Response Schema

Semua error mengikuti format berikut:

**404 Example:**
```json
{
  "success": false,
  "data": null,
  "error": {
    "code": "MISSION_NOT_FOUND",
    "message": "Misi dengan ID tersebut tidak ditemukan",
    "details": {
      "mission_id": "a1b2c3d4-...",
      "hint": "Pastikan ID misi benar dan belum expired"
    }
  }
}
```

**422 Validation Error:**
```json
{
  "success": false,
  "data": null,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Input tidak valid",
    "details": {
      "fields": {
        "email": "Format email tidak valid",
        "password": "Password minimal 8 karakter kombinasi huruf dan angka"
      }
    }
  }
}
```

**429 Rate Limit:**
```json
{
  "success": false,
  "data": null,
  "error": {
    "code": "RATE_LIMITED",
    "message": "Terlalu banyak request, coba lagi nanti",
    "details": {
      "retry_after_seconds": 45,
      "limit": "20 requests per minute"
    }
  }
}
```

**403 Tool Locked:**
```json
{
  "success": false,
  "data": null,
  "error": {
    "code": "TOOL_LOCKED",
    "message": "Tool belum unlocked",
    "details": {
      "tool_slug": "metasploit",
      "unlock_requirements": {
        "required_level": 7,
        "current_level": 5,
        "prerequisite_tools": ["nmap", "nikto"],
        "missing_prerequisites": ["nikto"],
        "required_mastery": {"nmap": 2},
        "current_mastery": {"nmap": 1}
      }
    }
  }
}
```

---

## 8. Versioning

- Semua endpoint di-prefix `/api/v1`. Breaking change → naikkan ke `/api/v2`, versi lama
  di-deprecate minimal 3 bulan sebelum dimatikan (dicatat di `CHANGELOG.md`).

### 8.1 Breaking vs Non-Breaking Changes

**Breaking Changes** (require version bump):
- Removing/renaming fields dalam response
- Changing field types (e.g., string → int, int → float)
- Removing endpoints
- Changing authentication method
- Changing required parameters atau validation rules yang lebih ketat

**Non-Breaking Changes** (dapat dilakukan di v1 yang sama):
- Adding new fields ke response (tidak mengubah existing fields)
- Adding new endpoints
- Adding new optional parameters
- Relaxing validation rules (lebih permisif)

### 8.2 Deprecation Process

1. Announce di `CHANGELOG.md` minimum 3 bulan sebelum removal
2. Add response header `X-API-Deprecated: true` ke deprecated endpoints
3. Return warning di response body untuk deprecated fields:
   ```json
   {
     "success": true,
     "data": {...},
     "warnings": [
       {
         "code": "DEPRECATED_FIELD",
         "message": "Field 'old_field' akan dihapus di v2 (2027-01-01)",
         "replacement": "Gunakan 'new_field' sebagai gantinya"
       }
     ]
   }
   ```
4. Update documentation dengan **"DEPRECATED"** badge
5. Setelah 3 bulan, release v2 dan matikan v1 setelah grace period 1 bulan

### 8.3 API Version Header (Optional)

Client bisa specify version via header (alternative ke URL versioning):
```
Accept-Version: v1
```

Jika tidak ada header, default ke latest stable version.
