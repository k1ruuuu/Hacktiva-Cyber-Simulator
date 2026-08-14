# REVIEW.md — Laporan Audit Technical Lead

**Tanggal Audit:** 2025-01-XX  
**Auditor:** Technical Lead  
**Scope:** Seluruh dokumentasi proyek CyberIntern

---

## Executive Summary

Proyek CyberIntern memiliki dokumentasi yang **sangat solid dan komprehensif** untuk fase awal. Prinsip arsitektur, tech stack, dan standar koding sudah jelas. Namun, audit menemukan **beberapa gap kritis dan inkonsistensi** yang perlu diselesaikan sebelum masuk fase development aktif.

**Severity Level:**
- 🔴 **Critical** — harus diperbaiki sebelum development dimulai
- 🟡 **High** — dapat menghambat development, prioritas tinggi
- 🟠 **Medium** — perlu diperbaiki untuk konsistensi
- 🔵 **Low** — nice-to-have, tidak menghambat

---

## 1. Inkonsistensi Antar Dokumen

### 🟡 HIGH-01: File TASKS.md Tidak Ditemukan
**Lokasi:** `docs/TASKS.md` (referenced di request audit)  
**Issue:** Dokumen task/project management tidak ada, padang diperlukan untuk tracking progres development.

**Rekomendasi:**
- Buat `TASKS.md` dengan breakdown task implementasi berdasarkan roadmap di `PRD.md §13`
- Gunakan format checklist atau Kanban-style untuk tracking
- Integrasikan dengan definition of done di `RULES.md §6`

---

### 🟠 MEDIUM-01: Inkonsistensi Nama Tools di Database vs API
**Lokasi:** `DATABASE.md §3.2` vs `API.md §4`

**Issue:**
- `DATABASE.md` menggunakan `slug` (e.g., `nmap`, `sqlmap`) sebagai identifier
- `API.md §4` endpoint `/tools/:slug` konsisten
- Namun, tidak ada dokumentasi eksplisit bahwa slug adalah **immutable** dan wajib lowercase-kebab-case

**Rekomendasi:**
- Tambahkan constraint `CHECK (slug = lower(slug))` di migrasi database
- Dokumentasikan di `DATABASE.md §3.2` bahwa slug adalah immutable identifier
- Tambahkan validasi regex di backend: `^[a-z][a-z0-9-]*$`

---

### 🟠 MEDIUM-02: Timezone Handling Tidak Sepenuhnya Clear
**Lokasi:** `DATABASE.md §3.1`, `SDD.md §7`, `API.md §3`

**Issue:**
- Database menyimpan `users.timezone` (VARCHAR 64)
- Daily mission reset menggunakan timezone user (`SDD.md §7`)
- Namun tidak dijelaskan:
  - Format timezone yang diterima (IANA format? Offset?)
  - Validasi timezone saat register/update
  - Default behavior jika timezone invalid

**Rekomendasi:**
- Gunakan IANA timezone database format (e.g., `Asia/Jakarta`, `America/New_York`)
- Validasi timezone menggunakan library standar (Go: `time.LoadLocation()`, TS: `Intl.DateTimeFormat`)
- Tambahkan dokumentasi di `API.md §1` (POST /auth/register)
- Tambahkan example di `DATABASE.md §3.1`

---

### 🔵 LOW-01: Inkonsistensi Naming Convention untuk Config
**Lokasi:** `DATABASE.md §3.3`, `SDD.md §6`

**Issue:**
- Field database: `scenario_config`, `objective_config` (snake_case)
- Go struct biasanya: `ScenarioConfig`, `ObjectiveConfig` (PascalCase)
- Tidak dijelaskan apakah field JSONB di-unmarshal ke struct spesifik atau tetap `map[string]interface{}`

**Rekomendasi:**
- Definisikan struct Go untuk `ScenarioConfig` dan `ObjectiveConfig` di `internal/domain/mission.go`
- Tambahkan contoh struct di `SDD.md §6` atau buat file `SCHEMAS.md` terpisah untuk JSONB schemas

---

## 2. Requirements Yang Belum Ter-Cover

### 🔴 CRITICAL-01: Authentication Security Missing Details
**Lokasi:** `SDD.md §9`, `API.md §1`, `DATABASE.md §4.1`

**Gap:**
- Tidak dijelaskan algoritma hashing password (disebutkan bcrypt/argon2 di `DATABASE.md` tapi tidak dipilih)
- Tidak ada rate limiting spec untuk `/auth/login` (disebutkan di `SDD.md §9` tapi tidak ada nilai konkret)
- Tidak ada spec untuk password policy (min length, complexity)
- Tidak ada session management detail (berapa banyak concurrent session diizinkan?)
- Tidak ada spec untuk CSRF protection

**Rekomendasi:**
```markdown
### Password Policy
- Min 8 karakter, wajib kombinasi huruf + angka
- Hashing: bcrypt dengan cost 12
- Max login attempt: 5x dalam 15 menit per IP/email (Redis rate limit)

### Token Management
- Access token: JWT, 15 menit, claim: user_id, role, level
- Refresh token: random 32-byte, 7 hari, stored hashed di database
- Max 3 concurrent sessions per user (hapus session terlama otomatis)

### CSRF
- Refresh endpoint (cookie-based) wajib CSRF token (double-submit cookie pattern)
```

**Action:** Tambahkan section baru di `SDD.md §9` atau buat `SECURITY.md` terpisah

---

### 🟡 HIGH-02: Tool Simulation Engine — Missing Core Logic
**Lokasi:** `SDD.md §6`

**Gap:**
- Interface `ToolSimulator` sudah didefinisikan, tapi **parser command** tidak dijelaskan
- 38 tools punya sintaks command yang sangat berbeda (flags, subcommands, etc.)
- Tidak ada strategi untuk:
  - Validasi argumen (whitelist flags per tool)
  - Error handling untuk invalid command
  - Partial matching (user typo flag)

**Rekomendasi:**
```go
type CommandParser interface {
    Parse(rawInput string) (ParsedCommand, error)
    Validate(cmd ParsedCommand, allowedFlags []string) error
}

type ParsedCommand struct {
    BaseCommand string            // "nmap"
    Flags       map[string]string // "-sV": "", "-p": "80,443"
    Positionals []string          // ["10.10.10.5"]
}
```

- Setiap tool punya `AllowedFlags` (whitelist)
- Parser umum di `internal/simulation/parser/` dengan template per tool category
- Tambahkan dokumentasi ke `SDD.md §6.1` (subsection baru)

**Priority:** HIGH karena ini **core gameplay logic**

---

### 🟡 HIGH-03: Mission Objective Validation Logic Missing
**Lokasi:** `DATABASE.md §3.3`, `API.md §3`

**Gap:**
- Field `objective_config` (JSONB) tidak punya schema konkret
- Endpoint `POST /missions/daily/:id/submit` menerima `answers` tapi tidak dijelaskan:
  - Bagaimana grading dilakukan?
  - Apakah strict match atau fuzzy?
  - Apakah ada partial credit?
  - Bagaimana objective config di-evaluate?

**Contoh Objective Config yang Perlu Didefinisikan:**
```json
{
  "type": "identify_vulnerabilities",
  "criteria": {
    "required_ports": [80],
    "required_risk_levels": ["high"],
    "min_correct": 1
  },
  "grading": {
    "full_credit": 100,
    "partial_credit": 50,
    "penalty_per_wrong": -10
  }
}
```

**Rekomendasi:**
- Buat `SCHEMAS.md` atau section di `SDD.md` untuk mendefinisikan:
  - `ObjectiveConfig` schema (berbagai tipe: identify, exploit, analyze, mitigate)
  - Grading logic per tipe objective
  - Contoh real untuk 5 kategori tools (A-F di `PRD.md §9`)

**Priority:** HIGH karena ini inti dari "mission completion"

---

### 🟠 MEDIUM-03: Missing: Tool Unlock Progression Logic
**Lokasi:** `PRD.md §7.3`, `DATABASE.md §3.2`, `API.md §4`

**Gap:**
- Tools punya `unlock_level` di database
- `/tools` endpoint mengembalikan status lock/unlock
- **TAPI**: tidak dijelaskan:
  - Apakah unlock purely level-based, atau ada prerequisite tools?
  - Apakah ada unlock via achievement/quest?
  - Apakah tools category tertentu harus unlock berurutan? (e.g., recon dulu baru exploitation)

**Rekomendasi:**
- Definisikan unlock tree sederhana untuk MVP:
  ```
  Level 1: Nmap, Whois (onboarding)
  Level 3: theHarvester, DNSenum (butuh mastery Nmap ≥ 2)
  Level 5: Nikto, SQLMap (butuh ≥ 3 recon tools unlocked)
  ...
  ```
- Tambahkan field opsional `prerequisite_tool_ids` (JSONB array) di tabel `tools`
- Update `API.md §4` GET `/tools` response untuk include `unlock_requirements`

---

### 🟠 MEDIUM-04: Missing: XP Calculation Formula
**Lokasi:** `PRD.md §7.3`, `DATABASE.md §3.1`, `API.md §2`

**Gap:**
- Database punya `xp` dan `level`
- Mission punya `xp_reward`
- **Tapi tidak ada formula**:
  - XP required per level (linear? exponential?)
  - Apakah ada XP bonus dari streak/mastery/speed?
  - Apakah ada XP decay atau cap harian?

**Rekomendasi:**
```
Level-up formula (exponential):
xp_required(level) = 100 * (level ^ 1.5)

Level 1 → 2: 100 XP
Level 2 → 3: 282 XP
Level 5 → 6: 1118 XP
Level 10 → 11: 3162 XP

Bonus XP:
- Streak 7 hari: +20%
- First-try completion: +10%
- Tool mastery bonus: +5% per mastery level
```

Tambahkan ke `SDD.md` section baru "Progression System Details" atau `GAME_DESIGN.md` terpisah

---

### 🟠 MEDIUM-05: Missing: Daily Mission Generation Algorithm
**Lokasi:** `SDD.md §7`

**Gap:**
- Dijelaskan "lazy generation" saat user login
- Disebutkan "avoid repeat 7 hari terakhir"
- **Tidak dijelaskan**:
  - Algoritma selection (random? weighted by difficulty?)
  - Distribusi kategori tool dalam 5 misi (apakah harus balanced?)
  - Bagaimana handle new user (belum ada history 7 hari)?
  - Apakah difficulty scaling otomatis berdasarkan performa?

**Rekomendasi:**
```
Algorithm (simplified for MVP):
1. Filter missions: level ≤ user.level, not in last 7 days
2. Group by category (A-F)
3. Select:
   - 2 missions from user's weakest category (lowest avg mastery)
   - 2 missions random from eligible categories
   - 1 mission from next difficulty tier (challenge mission)
4. Shuffle order
5. Cache in Redis: key=daily:{user_id}:{date}, TTL=24h
```

Tambahkan pseudocode ke `SDD.md §7`

---

### 🔵 LOW-02: Missing: Achievement Definition
**Lokasi:** `PRD.md §8` (feature #8), `DATABASE.md §3.8`, `API.md §5`

**Gap:**
- Tabel dan API endpoint untuk achievement sudah ada
- **Tapi tidak ada contoh achievement konkret**
- Tidak ada trigger logic untuk unlock achievement

**Rekomendasi:**
- Buat `ACHIEVEMENTS.md` atau section di `PRD.md` dengan contoh:
  ```
  - "First Blood": Complete first mission
  - "Recon Master": Reach mastery 5 on all recon tools
  - "Speed Demon": Complete mission in < 5 minutes
  - "Perfect Week": 7-day streak
  - "Tool Collector": Unlock 20 tools
  ```
- Achievement trigger dievaluate di backend via event system (e.g., setelah mission complete, cek conditions)

---

### 🔵 LOW-03: Missing: Leaderboard Calculation Detail
**Lokasi:** `DATABASE.md §3.10`, `API.md §5`

**Gap:**
- Tabel `leaderboard_entries` sudah ada
- Disebutkan "refresh mingguan"
- **Tidak dijelaskan**:
  - Kapan reset (hari apa, jam berapa UTC?)
  - Apakah weekly atau rolling 7-day?
  - Apakah tie-breaking rule (jika XP sama)?

**Rekomendasi:**
```
Weekly leaderboard:
- Period: Monday 00:00 UTC - Sunday 23:59 UTC
- Metric: Total XP earned in period
- Tie-breaker: timestamp of reaching that XP (earlier = higher rank)
- Calculation: cron job every Monday 00:05 UTC, materialize ranks
- Archival: leaderboard_archive table for historical data
```

---

## 3. Database Schema — Gap & Missing Tables

### 🟡 HIGH-04: Missing Table: user_sessions
**Issue:** Refresh token ada (`DATABASE.md §4.1`) tapi tidak ada session management untuk tracking device/location/last_active.

**Rekomendasi:**
```sql
CREATE TABLE user_sessions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  refresh_token_id UUID NOT NULL REFERENCES refresh_tokens(id),
  device_info JSONB, -- { "browser", "os", "ip" }
  last_active_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE INDEX idx_user_sessions_user_id ON user_sessions(user_id);
```

**Purpose:** Untuk feature "Manage Active Sessions" di user profile (security best practice)

---

### 🟠 MEDIUM-06: Missing Table: tool_usage_analytics
**Issue:** `tool_runs` menyimpan setiap run, tapi tidak ada agregasi untuk analytics (most used tool, avg success rate, etc.)

**Rekomendasi:**
```sql
CREATE TABLE tool_analytics (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tool_id UUID NOT NULL REFERENCES tools(id),
  week_start_date DATE NOT NULL,
  total_runs INT NOT NULL DEFAULT 0,
  unique_users INT NOT NULL DEFAULT 0,
  avg_run_duration_ms INT,
  success_rate DECIMAL(5,2), -- percentage
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE UNIQUE INDEX idx_tool_analytics_week ON tool_analytics(tool_id, week_start_date);
```

**Priority:** MEDIUM — ini untuk internal analytics/admin dashboard, bukan user-facing (bisa post-MVP)

---

### 🟠 MEDIUM-07: Missing Index: daily_missions.status
**Lokasi:** `DATABASE.md §3.5`

**Issue:**
- Query common: "show all completed missions" atau "show pending missions"
- Tapi tidak ada index pada `status`

**Rekomendasi:**
```sql
CREATE INDEX idx_daily_missions_status ON daily_missions(user_id, status) WHERE status != 'expired';
```

Gunakan partial index untuk skip expired missions (tidak sering di-query)

---

### 🔵 LOW-04: Missing: Soft Delete Pattern
**Lokasi:** `DATABASE.md §1` menyebut `deleted_at` untuk soft delete

**Issue:**
- Tidak ada tabel yang implement soft delete di schema
- Tidak dijelaskan tabel mana yang perlu soft delete vs hard delete

**Rekomendasi:**
- Soft delete untuk: `users` (GDPR compliance, bisa restore), `missions` (jika ingin archive), `achievements`
- Hard delete untuk: `tool_runs` (bisa archive ke cold storage), `refresh_tokens` (tidak perlu preserve)
- Tambahkan catatan eksplisit per tabel di `DATABASE.md`

---

## 4. API — Missing Endpoints & Validation

### 🟡 HIGH-05: Missing Endpoint: GET /missions (All Missions Pool)
**Issue:** Hanya ada `/missions/daily` (user's daily 5 missions), tapi tidak ada endpoint untuk:
- Browse all available missions (untuk "practice mode" di roadmap?)
- Admin melihat mission pool
- Filter missions by category/difficulty

**Rekomendasi:**
```
GET /missions?category=recon&difficulty=beginner&page=1&limit=20
Response: { missions: [...], total, page, limit }
```

**Priority:** Bisa post-MVP jika practice mode belum ada, tapi perlu dicatat di roadmap

---

### 🟡 HIGH-06: Missing Validation Spec for Tool Args
**Lokasi:** `API.md §4` POST `/tools/run`

**Issue:**
- Body hanya contoh: `"args": "-sV 10.10.10.5"`
- **Tidak ada**:
  - Max length args (untuk prevent abuse)
  - Allowed characters (untuk prevent injection attempt)
  - Rate limiting detail (disebutkan 20 req/min, tapi per endpoint atau total?)

**Rekomendasi:**
```markdown
### POST /tools/run — Validation Rules
- `args`: string, max 500 chars, regex `^[a-zA-Z0-9\s\-\.\/:]+$` (alphanumeric + common flags)
- `tool_slug`: must be in mission's allowed tools
- Rate limit: 20 requests / minute / user (Redis sliding window)
- Timeout: tool simulation max 5 seconds, return error if exceed
```

Tambahkan subsection "Validation Rules" di `API.md §4`

---

### 🟠 MEDIUM-08: Missing Endpoint: PATCH /missions/daily/:id/abandon
**Issue:** User bisa start mission tapi tidak ada cara untuk abandon/reset jika stuck (selain tunggu expire)

**Rekomendasi:**
```
PATCH /missions/daily/:id/abandon
Body: { reason: "too_hard" | "wrong_mission" | "other" }
Response: { status: "pending", cooldown_until: "2026-08-12T10:00:00Z" }
```

Tambahkan cooldown 30 menit untuk prevent abuse (spam abandon-restart)

---

### 🟠 MEDIUM-09: Missing: Error Response Examples
**Lokasi:** `API.md §7`

**Issue:**
- Error codes terdefinisi tapi tidak ada example payload
- Tidak ada consistency untuk error message format

**Rekomendasi:**
```json
// 404 Mission Not Found
{
  "success": false,
  "data": null,
  "error": {
    "code": "MISSION_NOT_FOUND",
    "message": "Misi dengan ID tersebut tidak ditemukan",
    "details": {
      "mission_id": "uuid-here",
      "hint": "Pastikan ID misi benar dan belum expired"
    }
  }
}

// 422 Validation Error
{
  "success": false,
  "data": null,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Input tidak valid",
    "details": {
      "fields": {
        "email": "Format email tidak valid",
        "password": "Password minimal 8 karakter"
      }
    }
  }
}
```

Tambahkan section "Error Response Schema" di `API.md`

---

### 🔵 LOW-05: Missing: API Versioning Strategy Detail
**Lokasi:** `API.md §8`

**Issue:**
- Disebutkan `/api/v1` dan v2 untuk breaking changes
- Tapi tidak dijelaskan:
  - Apa yang termasuk "breaking change"?
  - Bagaimana deprecation notice dikomunikasikan? (response header? docs?)

**Rekomendasi:**
```markdown
### Breaking Changes Definition
- Removing/renaming fields in response
- Changing field types (string → int)
- Removing endpoints
- Changing authentication method

### Non-Breaking Changes (dapat dilakukan di v1 yang sama)
- Adding new fields to response
- Adding new endpoints
- Adding new optional parameters

### Deprecation Process
1. Announce in CHANGELOG.md minimum 3 months before removal
2. Add `X-API-Deprecated: true` header to deprecated endpoints
3. Return warning in response body for deprecated fields
4. Update docs with "DEPRECATED" badge
```

---

## 5. Design System — Gap & Inkonsistensi

### 🟠 MEDIUM-10: Missing: Component State Variants
**Lokasi:** `DESIGN.md §6`

**Issue:**
- List komponen UI tapi tidak ada state variants (hover, active, disabled, loading)
- Tidak ada animation timing constants

**Rekomendasi:**
```markdown
### Interactive States (berlaku untuk semua komponen interaktif)
- Default: opacity 100%
- Hover: opacity 90%, transition 150ms ease
- Active: opacity 80%, scale 0.98
- Disabled: opacity 40%, cursor not-allowed
- Loading: opacity 60%, pulse animation 1.5s infinite

### Animation Timing
- Instant: 100ms (feedback langsung, e.g. button press)
- Fast: 200ms (UI transition, e.g. panel open/close)
- Normal: 300ms (tool output typing)
- Slow: 500ms (page transition)
```

Tambahkan ke `DESIGN.md §7` atau buat `DESIGN_TOKENS.md`

---

### 🟠 MEDIUM-11: Missing: Responsive Breakpoints
**Lokasi:** `DESIGN.md` tidak menyebutkan responsive design detail padahal `PRD.md §8` punya "Mobile responsive layout (Could)"

**Issue:**
- Tailwind CSS default breakpoints tidak selalu cocok untuk game UI
- Tidak ada spec untuk mobile layout Terminal UI (apakah full screen? apakah ada simplified mode?)

**Rekomendasi:**
```markdown
### Breakpoints (Tailwind)
- sm: 640px (mobile landscape, minimal UI)
- md: 768px (tablet, sidebar collapse)
- lg: 1024px (desktop, full UI)
- xl: 1280px (wide desktop, sidebar + panels)
- 2xl: 1536px (ultra-wide, mission board + terminal side-by-side)

### Mobile Adaptations
- Office 3D: disable free-roam, tap hotspots only (performance)
- Terminal UI: full-screen modal (no 3D background blur)
- Mission Board: vertical list (no grid)
- HUD: bottom bar instead of top-right
```

Tambahkan section "Responsive Design" di `DESIGN.md`

---

### 🔵 LOW-06: Missing: Icon System
**Lokasi:** `DESIGN.md §6`

**Issue:**
- Disebutkan icon untuk tools (`tools.icon_url`) dan achievements
- Tapi tidak ada spec:
  - Icon set yang dipakai (custom? Heroicons? Lucide?)
  - Size variants (16x16, 24x24, 32x32)
  - Color treatment (inherit text color? always neutral?)

**Rekomendasi:**
- Gunakan **Lucide Icons** (open-source, React support, konsisten dengan aesthetic minimal/tech)
- Sizes: `sm: 16px, base: 24px, lg: 32px, xl: 48px`
- Color: inherit dari parent text color (gunakan `currentColor`)
- Custom tool icons (38 tools) bisa SVG custom, simpan di `public/assets/icons/tools/`

---

## 6. Security Concerns

### 🔴 CRITICAL-02: No Input Sanitization Strategy for Terminal
**Lokasi:** `RULES.md §7`, `SDD.md §6`

**Issue:**
- Disebutkan "tidak pernah dieksekusi sebagai shell command asli"
- **Tapi parser belum diimplementasikan dan tidak ada spec untuk sanitization**
- Risk: Command injection jika parser salah implementasi (bahkan jika tidak di-exec, bisa ada logic bug)

**Rekomendasi:**
```go
// Whitelist approach (strictest, recommended)
type ToolArgSpec struct {
    AllowedFlags map[string]FlagType // "-p": PortList, "-sV": NoValue
    MaxArgs      int
    ArgPattern   *regexp.Regexp // untuk positional args (e.g., IP address)
}

// Sanitization pipeline
func SanitizeInput(raw string) string {
    // 1. Trim whitespace
    // 2. Replace multiple spaces with single space
    // 3. Remove null bytes, control characters
    // 4. Limit length to 500 chars (dari HIGH-06)
    // 5. Check against allowed charset (dari HIGH-06)
}
```

**Action:** Implementasikan parser + sanitizer **SEBELUM** tool simulation engine. Wajib ada unit test dengan malicious input.

---

### 🔴 CRITICAL-03: No CORS Policy Defined
**Lokasi:** `SDD.md §9` menyebut CORS middleware tapi tidak ada spec

**Issue:**
- Frontend Next.js (domain berbeda jika dihost terpisah dari backend)
- WebSocket juga perlu CORS
- Tidak ada whitelist domain

**Rekomendasi:**
```go
// Development
AllowedOrigins: []string{"http://localhost:3000", "http://127.0.0.1:3000"}

// Production
AllowedOrigins: []string{"https://cyberintern.app", "https://www.cyberintern.app"}

AllowedMethods: []string{"GET", "POST", "PATCH", "DELETE"}
AllowedHeaders: []string{"Authorization", "Content-Type"}
AllowCredentials: true // untuk refresh token cookie
MaxAge: 300 // preflight cache 5 menit
```

Tambahkan ke `SDD.md §9` atau buat `SECURITY.md`

---

### 🟡 HIGH-07: No Rate Limiting Detail for WebSocket
**Lokasi:** `SDD.md §8`

**Issue:**
- WebSocket untuk real-time update tapi tidak ada protection terhadap:
  - Connection spam (DOS)
  - Message spam dari client
  - Reconnection storm

**Rekomendasi:**
```
Rate Limits (per connection/user):
- Max 5 connections per user (reject new connections)
- Max 10 messages/second from client (disconnect if exceed)
- Reconnection backoff: 1s, 2s, 4s, 8s, max 30s (exponential)
- Ping/pong: every 30s, disconnect if no pong in 10s (detect dead connections)
```

---

### 🟠 MEDIUM-12: Missing: SQL Injection Prevention Strategy
**Lokasi:** `SDD.md §4`, `RULES.md §3.4`

**Issue:**
- Disebutkan "gunakan sqlc atau GORM"
- GORM bisa prevent SQL injection jika pakai query builder, tapi **masih bisa vulnerable jika pakai raw query**
- Tidak ada guideline eksplisit

**Rekomendasi:**
```markdown
### SQL Query Rules
1. **WAJIB** gunakan parameterized query / prepared statement:
   ✅ db.Where("email = ?", email)
   ❌ db.Where(fmt.Sprintf("email = '%s'", email))

2. Jika terpaksa raw query (complex query yang susah di-build):
   - Gunakan sqlc (code generation, type-safe)
   - ATAU gunakan GORM db.Raw dengan placeholder: db.Raw("SELECT * FROM users WHERE id = ?", id)

3. **DILARANG KERAS** string concatenation untuk query

4. Code review wajib menolak PR yang melanggar rule ini
```

Tambahkan ke `RULES.md §3.6` atau `SECURITY.md`

---

### 🟠 MEDIUM-13: No CSP (Content Security Policy) Mentioned
**Issue:** Frontend game dengan 3D rendering (Three.js) + WebSocket + API calls tapi tidak ada CSP untuk protect XSS

**Rekomendasi:**
```
Content-Security-Policy:
  default-src 'self';
  script-src 'self' 'wasm-unsafe-eval'; /* untuk Three.js WebGL */
  style-src 'self' 'unsafe-inline'; /* untuk Tailwind */
  img-src 'self' https://cdn.cyberintern.app data:;
  font-src 'self' https://fonts.gstatic.com;
  connect-src 'self' https://api.cyberintern.app wss://api.cyberintern.app;
  frame-ancestors 'none'; /* prevent clickjacking */
```

Implementasi: Next.js middleware atau meta tag. Tambahkan ke `SDD.md §9` atau `SECURITY.md`

---

### 🔵 LOW-07: Missing: Audit Log for Sensitive Actions
**Issue:** Tidak ada logging untuk actions seperti:
- Password change
- Session revoke
- Tool usage on sensitive missions (red team level)

**Rekomendasi:** (Post-MVP, tapi catat di roadmap)
```sql
CREATE TABLE audit_logs (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id),
  action VARCHAR(50) NOT NULL, -- 'password_change', 'session_revoke', etc.
  details JSONB,
  ip_address INET,
  user_agent TEXT,
  created_at TIMESTAMPTZ DEFAULT NOW()
);
```

---

## 7. Scalability Concerns

### 🟡 HIGH-08: Daily Mission Generation at Scale
**Lokasi:** `SDD.md §7`

**Issue:**
- "Lazy generation" saat user login bagus untuk MVP
- **Tapi** jika ada 10,000 active users login bersamaan (jam pagi), akan hit database 10k kali untuk query mission pool
- Redis cache hanya untuk result (setelah generation), bukan untuk query optimization

**Rekomendasi:**
```
Optimization Strategy:
1. Pre-compute mission pools per level/role combination (nightly job):
   Redis key: mission_pool:level_{X}:role_{Y} → [mission_ids]
   TTL: 7 days, refresh nightly

2. Generation query jadi:
   - Fetch pre-computed pool from Redis (O(1))
   - Filter based on user's 7-day history (fetch dari Redis atau DB)
   - Random select 5 (in-memory)

3. Fallback: jika Redis miss, generate on-demand dan async populate cache

Trade-off: Memory vs DB load (acceptable untuk MVP scale)
```

Tambahkan ke `SDD.md §7` catatan "Scalability Consideration"

---

### 🟠 MEDIUM-14: No Connection Pooling Config
**Lokasi:** `SDD.md §2` menyebut PostgreSQL tapi tidak ada config

**Issue:**
- Default connection pool bisa tidak cukup untuk load tinggi
- Tidak ada guideline untuk production tuning

**Rekomendasi:**
```go
// database/config.go
db.SetMaxOpenConns(25)       // max connection per backend instance
db.SetMaxIdleConns(10)       // idle connection pool
db.SetConnMaxLifetime(1 * time.Hour) // recycle long-lived connections
db.SetConnMaxIdleTime(10 * time.Minute)

// Catatan: adjust berdasarkan load testing
// Rule of thumb: max_open_conns = (jumlah instance backend) * 25 < postgres max_connections (default 100)
```

Tambahkan ke `SDD.md §2` atau buat `DEPLOYMENT.md`

---

### 🟠 MEDIUM-15: Missing: Asset Loading Strategy for 3D
**Lokasi:** `DESIGN.md §4` menyebut low-poly tapi tidak ada spec untuk asset management

**Issue:**
- 3D models (.glb), textures bisa besar (total ~50-100MB untuk full office)
- Tidak ada strategy untuk:
  - Progressive loading (prioritas aset mana dulu)
  - Compression (glTF Draco compression?)
  - CDN untuk static assets

**Rekomendasi:**
```
Asset Strategy:
1. Compression: semua .glb menggunakan Draco compression (reduce ~60-80%)
2. Loading priority:
   - Essential: player character, lobby (load immediately)
   - Deferred: other office areas (load saat mendekati area)
   - Lazy: decorative objects (load setelah essential)
3. CDN: serve dari object storage (Cloudflare R2 atau S3 + CloudFront)
4. Caching: aggressive browser cache (1 year) + version hash di filename
5. Fallback: low-res placeholder saat loading (avoid blank screen)
```

Tambahkan section baru di `DESIGN.md §10` atau `SDD.md §10`

---

### 🔵 LOW-08: Missing: Database Backup Strategy
**Issue:** Production database tapi tidak ada mention backup/recovery

**Rekomendasi:** (bisa post-MVP tapi harus ada di production)
```
Backup Strategy:
- Automated daily backup (PostgreSQL pg_dump atau managed service auto-backup)
- Retention: 7 daily + 4 weekly + 3 monthly
- Test restore quarterly
- RTO (Recovery Time Objective): 1 hour
- RPO (Recovery Point Objective): 24 hours (daily backup)
```

Buat `OPERATIONS.md` untuk production concerns

---

## 8. Task Yang Belum Lengkap

*Catatan: File `TASKS.md` tidak ditemukan (lihat HIGH-01), jadi section ini berdasarkan inference dari roadmap di `PRD.md §13` dan gaps yang ditemukan di audit.*

### Missing Pre-Development Tasks
1. ✅ **Dokumentasi** — Done (PRD, SDD, DATABASE, API, DESIGN, RULES)
2. ❌ **Setup project structure** — belum ada code
3. ❌ **Setup Docker Compose** (PostgreSQL, Redis, backend, frontend)
4. ❌ **Database migration awal** (sesuai `DATABASE.md §3`)
5. ❌ **Authentication implementation** (lihat CRITICAL-01)
6. ❌ **Tool simulation parser + engine** (lihat HIGH-02)
7. ❌ **Mission objective grading logic** (lihat HIGH-03)
8. ❌ **3D office environment basic** (1 room, player controller)
9. ❌ **Terminal UI mockup** (tanpa backend integration dulu)
10. ❌ **Integration test setup** (CI/CD pipeline)

### Suggested Task Breakdown (untuk `TASKS.md`)
```markdown
## Phase 0: Foundation (Week 1-2)
- [ ] Setup monorepo structure (frontend/, backend/, docs/)
- [ ] Docker Compose: Postgres 16 + Redis 7
- [ ] Database migration files (all tables dari DATABASE.md)
- [ ] Backend skeleton: Fiber + routing + middleware (CORS, logger)
- [ ] Frontend skeleton: Next.js 15 + Tailwind + basic layout

## Phase 1: Auth & User (Week 3)
- [ ] Backend: User registration + login (bcrypt, JWT)
- [ ] Backend: Refresh token flow
- [ ] Frontend: Login/Register form
- [ ] Frontend: Protected route middleware
- [ ] Test: Auth integration test

## Phase 2: Tool Simulation Core (Week 4-5)
- [ ] Backend: ToolSimulator interface + parser
- [ ] Backend: Implement 3 tools (Nmap, Whois, Nikto) sebagai POC
- [ ] Backend: Scenario config loader (from mission JSONB)
- [ ] Test: Unit test untuk parser + 3 tools

## Phase 3: Mission System (Week 6-7)
- [ ] Backend: Daily mission generation logic
- [ ] Backend: Mission start/submit endpoint
- [ ] Backend: Objective grading engine (basic: exact match)
- [ ] Frontend: Mission board UI (list 5 missions)
- [ ] Frontend: Mission detail modal (briefing)

## Phase 4: Terminal UI (Week 8-9)
- [ ] Frontend: Terminal component (input + output display)
- [ ] Frontend: Tool run API integration
- [ ] Frontend: Output parser (basic formatting)
- [ ] Integration: Terminal ↔ Backend tool simulation

## Phase 5: 3D World Basic (Week 10-11)
- [ ] Frontend: R3F scene setup + basic lighting
- [ ] Frontend: 1 room office (low-poly placeholder)
- [ ] Frontend: Player controller (WASD + mouse look)
- [ ] Frontend: Workstation interaction (click → open Terminal)
- [ ] Asset: Placeholder 3D models (cube/sphere sebagai temporary)

## Phase 6: Progression (Week 12)
- [ ] Backend: XP calculation + level-up logic
- [ ] Backend: Tool mastery tracking
- [ ] Frontend: XP bar + level display (HUD)
- [ ] Frontend: Level-up animation
- [ ] Test: Progression integration test

## Phase 7: Polish & MVP Release (Week 13-14)
- [ ] Complete remaining 7 tools (total 10 for MVP)
- [ ] 15 missions (pool) sesuai PRD §13 v0.1
- [ ] Sound: basic SFX + BGM loop
- [ ] UI polish: loading states, error handling
- [ ] Performance: lighthouse score > 70
- [ ] Deploy ke staging environment
```

---

## 9. Additional Recommendations

### 🟡 HIGH-09: Create SECURITY.md
Konsolidasikan semua security concerns (CRITICAL-01, CRITICAL-02, CRITICAL-03, MEDIUM-12, MEDIUM-13) ke satu file `SECURITY.md` dengan sections:
1. Authentication & Authorization
2. Input Validation & Sanitization
3. Rate Limiting
4. CORS & CSP
5. SQL Injection Prevention
6. Secure Coding Checklist

---

### 🟠 MEDIUM-16: Create SCHEMAS.md
Untuk semua JSONB fields yang complex (`scenario_config`, `objective_config`, `device_info`), buat file terpisah dengan TypeScript interfaces + contoh JSON.

Contoh structure:
```markdown
# SCHEMAS.md

## ScenarioConfig (missions.scenario_config)
TypeScript: ...
Go: ...
Example: ...

## ObjectiveConfig (missions.objective_config)
TypeScript: ...
Go: ...
Example: ...
```

Ini akan memudahkan frontend-backend contract + validation.

---

### 🟠 MEDIUM-17: Setup Linter & Formatter Config ASAP
Buat files berikut di root proyek:
- `.eslintrc.json` (frontend)
- `.prettierrc.json` (frontend)
- `.golangci.yml` (backend)
- `.editorconfig` (universal)
- `.husky/pre-commit` (run lint sebelum commit)

Jangan tunggu sampai ada code banyak — setup dari hari pertama.

---

### 🔵 LOW-09: Consider Adding CONTRIBUTING.md
Untuk onboarding developer baru (atau AI agent lain di masa depan), buat guide:
- How to setup local environment
- How to run tests
- How to create migration
- Code review checklist
- Definition of Done (ref dari RULES.md §6)

---

## 10. Summary & Priority Matrix

| Priority | Count | Action Required |
|----------|-------|-----------------|
| 🔴 Critical | 3 | **Harus selesai sebelum coding dimulai** |
| 🟡 High | 9 | **Harus selesai sebelum MVP release** |
| 🟠 Medium | 17 | **Should have, bisa parallel dengan development** |
| 🔵 Low | 9 | **Nice to have, bisa post-MVP** |

### Top 5 Action Items (Segera)
1. **CRITICAL-01**: Definisikan authentication security detail (`SECURITY.md`)
2. **CRITICAL-02**: Implementasi input sanitization strategy untuk Terminal
3. **CRITICAL-03**: Definisikan CORS policy
4. **HIGH-01**: Buat `TASKS.md` dengan breakdown task (gunakan template di §8)
5. **HIGH-02**: Definisikan tool simulation parser architecture

### Blockers untuk Development Start
- ✅ Dokumentasi inti sudah ada (PRD, SDD, DATABASE, API, DESIGN, RULES)
- ❌ Security spec belum lengkap (CRITICAL-01, 02, 03)
- ❌ Task breakdown belum ada (HIGH-01)
- ❌ Core gameplay logic belum ter-detail (HIGH-02, HIGH-03)

**Estimasi waktu untuk resolve blockers: 2-3 hari** (jika fokus pada Critical + HIGH items)

---

## 11. Positive Findings (Dokumentasi yang Sudah Baik)

1. ✅ **Prinsip SOLID & Clean Architecture** jelas dan konsisten di `RULES.md` + `SDD.md`
2. ✅ **Repository Pattern** sudah well-defined dengan interface di domain layer
3. ✅ **Tech stack** solid dan cohesive (Go + Next.js + PostgreSQL + Redis)
4. ✅ **Design system** komprehensif dengan color palette dan typography yang clear
5. ✅ **Ethical safeguards** sangat kuat di `PRD.md §6` — simulasi, bukan tools nyata
6. ✅ **Scalability consideration** sudah disebutkan (stateless simulation engine, horizontal scaling)
7. ✅ **Documentation discipline** dengan CHANGELOG.md + Definition of Done
8. ✅ **Database schema** normalized dan dengan indexing yang thoughtful

---

## Conclusion

Proyek **CyberIntern** memiliki **fondasi dokumentasi yang sangat baik**. Visi produk jelas, arsitektur solid, dan prinsip engineering sound. Namun, masih ada **gaps kritis di security, core gameplay logic, dan task management** yang harus diselesaikan sebelum development aktif dimulai.

**Rekomendasi prioritas:**
1. Resolve 3 Critical issues (security) — **1-2 hari**
2. Buat TASKS.md + detail core logic (HIGH-02, HIGH-03) — **1-2 hari**
3. Setup project structure + Docker Compose — **1 hari**
4. Mulai Phase 0 development (lihat §8)

Setelah semua Critical + High items resolved, proyek siap untuk development sprint.

---

**Next Steps:**
- [ ] Review laporan ini dengan tim
- [ ] Assign owner untuk tiap Critical/High issue
- [ ] Target deadline untuk resolve blockers: **[DATE]**
- [ ] Schedule kickoff meeting setelah blockers resolved

---

*Laporan ini dibuat sebagai living document. Update seiring progres resolusi issues.*
