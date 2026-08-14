# DATABASE.md — Skema Database (PostgreSQL)

## 1. Konvensi
- Nama tabel: `snake_case`, jamak (mis. `users`, `missions`).
- Primary key: `id UUID DEFAULT gen_random_uuid()`.
- Setiap tabel punya `created_at`, `updated_at` (timestamptz); tabel yang butuh soft delete
  punya `deleted_at`.
- Foreign key selalu diberi index eksplisit.
- Migrasi dikelola via `golang-migrate`, file di `backend/migrations/` format
  `{timestamp}_{deskripsi}.up.sql` / `.down.sql`.

## 2. Entity Relationship (Ringkasan)

```
users ─┬───< user_progress
       ├───< daily_missions >─── missions >───< mission_tools >─── tools
       ├───< tool_runs
       ├───< user_tool_mastery >─── tools
       ├───< achievements_unlocked >─── achievements
       └───< leaderboard_entries
```

## 3. Tabel Inti

### 3.1 `users`
| Kolom | Tipe | Keterangan |
|---|---|---|
| id | UUID PK | |
| email | VARCHAR(255) UNIQUE NOT NULL | |
| password_hash | VARCHAR(255) NOT NULL | **bcrypt cost 12** (final decision) |
| username | VARCHAR(50) UNIQUE NOT NULL | |
| avatar_url | TEXT NULL | |
| timezone | VARCHAR(64) NOT NULL DEFAULT 'UTC' | **IANA format** (e.g., 'Asia/Jakarta', 'America/New_York') |
| level | INT NOT NULL DEFAULT 1 | |
| xp | INT NOT NULL DEFAULT 0 | |
| current_role | VARCHAR(50) NOT NULL DEFAULT 'junior_analyst' | career track |
| streak_count | INT NOT NULL DEFAULT 0 | |
| last_active_date | DATE NULL | untuk hitung streak |
| created_at / updated_at | TIMESTAMPTZ | |
| deleted_at | TIMESTAMPTZ NULL | soft delete (GDPR compliance) |

**Constraints:**
```sql
CHECK (email ~* '^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$')
CHECK (char_length(username) >= 3)
```

**Notes:**
- Password: min 8 karakter, wajib kombinasi huruf + angka (validasi di backend)
- Timezone: validasi via `time.LoadLocation()` (Go) atau `Intl.DateTimeFormat` (TS)
- Soft delete: `deleted_at` IS NOT NULL = akun dihapus (bisa restore dalam 30 hari)

### 3.2 `tools`
| Kolom | Tipe | Keterangan |
|---|---|---|
| id | UUID PK | |
| slug | VARCHAR(50) UNIQUE NOT NULL | **immutable**, lowercase-kebab-case (e.g., `nmap`, `sqlmap`) |
| display_name | VARCHAR(100) NOT NULL | |
| category | VARCHAR(50) NOT NULL | recon / web_scan / exploitation / network / forensics / blue_team |
| description | TEXT | fungsi tool asli (edukasi) |
| unlock_level | INT NOT NULL DEFAULT 1 | |
| prerequisite_tool_ids | JSONB NULL | array of tool IDs (e.g., `["uuid1", "uuid2"]`) |
| required_mastery | JSONB NULL | `{"tool_slug": 2}` = butuh mastery ≥ 2 pada tool lain |
| icon_url | TEXT NULL | path ke SVG icon (Lucide atau custom) |
| created_at / updated_at | TIMESTAMPTZ | |

**Constraints:**
```sql
CHECK (slug = lower(slug))
CHECK (slug ~ '^[a-z][a-z0-9-]*$')
CHECK (unlock_level > 0 AND unlock_level <= 50)
```

**Notes:**
- `slug` adalah **immutable identifier** untuk API (jangan pernah diubah setelah dibuat)
- `prerequisite_tool_ids`: untuk tool unlock tree (e.g., SQLMap butuh Nmap unlocked)
- `required_mastery`: untuk advanced tools (e.g., Metasploit butuh mastery Nmap ≥ 2)

### 3.3 `missions`
| Kolom | Tipe | Keterangan |
|---|---|---|
| id | UUID PK | |
| title | VARCHAR(150) NOT NULL | |
| category | VARCHAR(50) NOT NULL | selaras dengan kategori tools |
| difficulty | VARCHAR(20) NOT NULL | beginner / intermediate / advanced / red_team |
| required_level | INT NOT NULL DEFAULT 1 | |
| briefing_text | TEXT NOT NULL | dialog mentor |
| scenario_config | JSONB NOT NULL | definisi host/port/vuln fiktif (lihat §5) |
| objective_config | JSONB NOT NULL | kondisi kelulusan misi |
| xp_reward | INT NOT NULL DEFAULT 50 | |
| currency_reward | INT NOT NULL DEFAULT 10 | |
| created_at / updated_at | TIMESTAMPTZ | |

### 3.4 `mission_tools` (many-to-many)
| Kolom | Tipe |
|---|---|
| mission_id | UUID FK → missions.id |
| tool_id | UUID FK → tools.id |

PK gabungan `(mission_id, tool_id)`.

### 3.5 `daily_missions`
| Kolom | Tipe | Keterangan |
|---|---|---|
| id | UUID PK | |
| user_id | UUID FK → users.id | |
| mission_id | UUID FK → missions.id | |
| assigned_date | DATE NOT NULL | tanggal (di timezone user) |
| status | VARCHAR(20) NOT NULL DEFAULT 'pending' | pending / in_progress / completed / expired / abandoned |
| completed_at | TIMESTAMPTZ NULL | |
| abandoned_at | TIMESTAMPTZ NULL | jika user abandon mission |
| cooldown_until | TIMESTAMPTZ NULL | cooldown 30 menit setelah abandon |
| created_at | TIMESTAMPTZ | |

**Indexes:**
```sql
CREATE UNIQUE INDEX idx_daily_missions_unique ON daily_missions(user_id, mission_id, assigned_date);
CREATE INDEX idx_daily_missions_user_date ON daily_missions(user_id, assigned_date);
CREATE INDEX idx_daily_missions_status ON daily_missions(user_id, status) WHERE status != 'expired';
```

**Notes:**
- Status `abandoned`: user bisa abandon mission yang terlalu sulit (max 1x per mission per day)
- `cooldown_until`: prevent spam abandon-restart (30 menit cooldown)

### 3.6 `tool_runs` (log penggunaan tool per misi — untuk histori & grading)
| Kolom | Tipe | Keterangan |
|---|---|---|
| id | UUID PK | |
| user_id | UUID FK → users.id | |
| daily_mission_id | UUID FK → daily_missions.id | |
| tool_id | UUID FK → tools.id | |
| input_args | JSONB NOT NULL | argumen yang dipakai pemain |
| output_result | JSONB NOT NULL | hasil simulasi yang dikembalikan |
| created_at | TIMESTAMPTZ | |

### 3.7 `user_tool_mastery`
| Kolom | Tipe | Keterangan |
|---|---|---|
| user_id | UUID FK → users.id | |
| tool_id | UUID FK → tools.id | |
| usage_count | INT NOT NULL DEFAULT 0 | |
| mastery_level | INT NOT NULL DEFAULT 1 | 1–5 |

PK gabungan `(user_id, tool_id)`.

### 3.8 `achievements`
| Kolom | Tipe |
|---|---|
| id | UUID PK |
| slug | VARCHAR(50) UNIQUE |
| title | VARCHAR(150) |
| description | TEXT |
| icon_url | TEXT |

### 3.9 `achievements_unlocked`
| Kolom | Tipe |
|---|---|
| user_id | UUID FK → users.id |
| achievement_id | UUID FK → achievements.id |
| unlocked_at | TIMESTAMPTZ |

PK gabungan `(user_id, achievement_id)`.

### 3.10 `leaderboard_entries` (materialized/refresh mingguan, atau tabel agregat)
| Kolom | Tipe | Keterangan |
|---|---|---|
| id | UUID PK | |
| user_id | UUID FK → users.id | |
| week_start_date | DATE NOT NULL | |
| xp_earned | INT NOT NULL DEFAULT 0 | |
| rank | INT NULL | dihitung via job terjadwal |

Index unik: `(user_id, week_start_date)`.

## 4. Tabel Auth Pendukung

### 4.1 `refresh_tokens`
| Kolom | Tipe | Keterangan |
|---|---|---|
| id | UUID PK | |
| user_id | UUID FK → users(id) ON DELETE CASCADE | |
| token_hash | VARCHAR(255) NOT NULL | SHA-256 hash dari random 32-byte token |
| expires_at | TIMESTAMPTZ NOT NULL | 7 hari dari created_at |
| revoked | BOOLEAN DEFAULT FALSE | manual revoke (logout) |
| created_at | TIMESTAMPTZ NOT NULL DEFAULT NOW() | |

**Index:** `idx_refresh_tokens_user_id` pada `user_id`.

**Notes:**
- Max 3 concurrent sessions per user (hapus token terlama otomatis saat create ke-4)
- Token hash menggunakan SHA-256 (bukan bcrypt — tidak perlu slow hash untuk random token)

### 4.2 `user_sessions` (NEW)
| Kolom | Tipe | Keterangan |
|---|---|---|
| id | UUID PK | |
| user_id | UUID FK → users(id) ON DELETE CASCADE | |
| refresh_token_id | UUID FK → refresh_tokens(id) ON DELETE CASCADE | |
| device_info | JSONB | `{"browser": "Chrome 120", "os": "Windows", "ip": "1.2.3.4"}` |
| last_active_at | TIMESTAMPTZ NOT NULL DEFAULT NOW() | update setiap API call |
| created_at | TIMESTAMPTZ NOT NULL DEFAULT NOW() | |

**Index:** `idx_user_sessions_user_id` pada `user_id`.

**Purpose:** 
- User bisa lihat active sessions di profile (Security → Active Devices)
- Admin bisa track suspicious login patterns
- Support "Logout from all devices" feature

### 4.3 `tool_analytics` (NEW - Optional, post-MVP)
| Kolom | Tipe | Keterangan |
|---|---|---|
| id | UUID PK | |
| tool_id | UUID FK → tools(id) ON DELETE CASCADE | |
| week_start_date | DATE NOT NULL | Monday minggu berjalan |
| total_runs | INT NOT NULL DEFAULT 0 | berapa kali tool dijalankan |
| unique_users | INT NOT NULL DEFAULT 0 | berapa user unik pakai tool ini |
| avg_run_duration_ms | INT | rata-rata waktu eksekusi (jika diukur) |
| success_rate | DECIMAL(5,2) | % mission yang berhasil dengan tool ini |
| updated_at | TIMESTAMPTZ NOT NULL DEFAULT NOW() | |

**Index:** `CREATE UNIQUE INDEX idx_tool_analytics_week ON tool_analytics(tool_id, week_start_date)`.

**Purpose:** Internal analytics dashboard untuk monitor tool usage patterns.

## 5. Contoh Struktur `scenario_config` (JSONB, Mission `nmap-101`)

```json
{
  "fictional_hosts": [
    {
      "ip": "10.10.10.5",
      "hostname": "aegis-webserver-01",
      "open_ports": [
        { "port": 22, "service": "ssh", "version": "OpenSSH 8.2p1", "risk": "low" },
        { "port": 80, "service": "http", "version": "Apache 2.4.49", "risk": "high",
          "note_ref": "Mirip pola CVE-2021-41773 (path traversal) — untuk pembelajaran konsep" },
        { "port": 3306, "service": "mysql", "version": "MySQL 5.7", "risk": "medium" }
      ]
    }
  ]
}
```

> `note_ref` bersifat referensi edukasi (nama/konsep CVE), **bukan** payload/exploit siap pakai.

---

## 6. Contoh Struktur `objective_config` (JSONB)

Mission objective menentukan kriteria kelulusan dan grading logic.

### Tipe 1: Identify Vulnerabilities
```json
{
  "type": "identify_vulnerabilities",
  "criteria": {
    "required_ports": [80],
    "required_risk_levels": ["high"],
    "min_correct": 1,
    "allow_extra": true
  },
  "grading": {
    "full_credit_xp": 100,
    "partial_credit_xp": 50,
    "penalty_per_wrong": -10,
    "min_xp": 0
  }
}
```

### Tipe 2: Exploit Target
```json
{
  "type": "exploit_target",
  "criteria": {
    "required_credential": {"username": "admin", "password": "admin123"},
    "required_payload": "reverse_shell",
    "strict_match": false
  },
  "grading": {
    "full_credit_xp": 150,
    "partial_credit_xp": 75
  }
}
```

### Tipe 3: Analyze Traffic
```json
{
  "type": "analyze_traffic",
  "criteria": {
    "required_protocol": "HTTP",
    "required_findings": ["plain_text_password", "session_cookie"],
    "min_correct": 1
  },
  "grading": {
    "full_credit_xp": 120,
    "per_finding_xp": 30
  }
}
```

> **Referensi lengkap** semua tipe objective + grading logic ada di `SCHEMAS.md` (to be created).

---

## 7. Indexing & Performa
- Index composite pada `daily_missions(user_id, assigned_date)` — query paling sering (buka mission board harian).
- Index composite pada `daily_missions(user_id, status)` dengan partial index `WHERE status != 'expired'` — untuk filter status.
- Index pada `tool_runs(daily_mission_id)` — untuk histori per misi.
- Index pada `user_tool_mastery(user_id, tool_id)` — untuk lookup cepat mastery level.
- Index pada `refresh_tokens(user_id)` + `user_sessions(user_id)` — untuk session management.
- Partial index `WHERE deleted_at IS NULL` pada tabel `users` untuk query soft-deleted accounts.

**Connection Pooling (Production):**
```go
db.SetMaxOpenConns(25)       // max connection per backend instance
db.SetMaxIdleConns(10)       // idle connection pool
db.SetConnMaxLifetime(1 * time.Hour)
db.SetConnMaxIdleTime(10 * time.Minute)
```

> Rule of thumb: `max_open_conns` × (jumlah instance backend) < `postgres max_connections` (default 100)

## 8. Retensi Data
- `tool_runs` disimpan minimal 90 hari untuk analitik, bisa diarsipkan/dipartisi per bulan jika
  volume besar (partitioning by `created_at`, opsional — bukan MVP).
- `user_sessions` older than 30 days di-cleanup otomatis (expired sessions).
- `refresh_tokens` expired/revoked di-cleanup setelah 7 hari.
- Soft-deleted `users` (deleted_at IS NOT NULL) permanent delete setelah 30 hari (GDPR compliance).

