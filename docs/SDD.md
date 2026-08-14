# SDD.md — System & Software Design Document

## 1. Tujuan Dokumen
Menjabarkan arsitektur teknis **CyberIntern**: struktur sistem, komunikasi frontend-backend,
struktur folder, pattern yang dipakai, dan bagaimana sistem simulasi tools bekerja.

## 2. Tech Stack

### Frontend
- **Next.js 15** (App Router) + **TypeScript**
- **Node.js v22.22.0**
- **React Three Fiber** + **drei** (helper) di atas **Three.js** — render dunia kantor 3D
- **Zustand** — state management (player state, mission state, inventory tools)
- **TailwindCSS** — UI overlay (HUD, terminal, dialog, mission board)
- **Socket.io-client** — komunikasi real-time (misi update, notifikasi, leaderboard)
- **React Query (TanStack Query)** — data fetching/caching REST

### Backend
- **Go 1.23+**
- **Fiber** (web framework, mirip Express — cocok untuk REST + WebSocket)
- **PostgreSQL** — data persisten (user, progress, misi, tools)
- **Redis** — cache, session, rate limiting, daily mission pool
- **gorilla/websocket** (via Fiber websocket middleware) — real-time channel
- **GORM** atau **sqlc** (disarankan **sqlc** untuk query type-safe & performa) — akses DB
- **JWT (golang-jwt)** — autentikasi stateless
- **golang-migrate** — migrasi database

### Infrastruktur
- Docker + Docker Compose (local dev: frontend, backend, postgres, redis)
- CI/CD: GitHub Actions (lint, test, build)
- Object storage (S3-compatible / Cloudflare R2) untuk asset 3D besar (opsional, bisa CDN statis)

## 3. Arsitektur Tingkat Tinggi

```
┌─────────────────────────┐        REST / WebSocket        ┌──────────────────────────┐
│  Next.js (Frontend)     │ ───────────────────────────────▶│  Go Backend (Fiber)      │
│  - 3D World (R3F)       │◀─────────────────────────────── │  - Handler Layer         │
│  - Terminal UI          │                                  │  - Usecase/Service Layer │
│  - HUD/Mission Board    │                                  │  - Repository Layer      │
└─────────────────────────┘                                  └──────────┬───────────────┘
                                                                          │
                                                          ┌───────────────┼───────────────┐
                                                          ▼               ▼               ▼
                                                     PostgreSQL        Redis         (Object Storage)
```

## 4. Arsitektur Backend (Clean Architecture + Repository Pattern)

Layer (dari luar ke dalam):

1. **Handler (Transport Layer)** — terima HTTP/WS request, validasi input, panggil usecase.
2. **Usecase/Service Layer** — logika bisnis (mis. `MissionService.CompleteMission()`,
   `ToolSimulationService.RunTool()`).
3. **Repository Layer (Interface + Implementation)** — abstraksi akses data. Usecase hanya
   bergantung pada interface repository (Dependency Inversion / SOLID-D).
4. **Domain/Entity Layer** — struct inti (User, Mission, Tool, ToolRun, Progress).

Struktur folder backend:

```
backend/
├── cmd/
│   └── server/main.go
├── internal/
│   ├── domain/              # entity & interface (User, Mission, Tool, dst)
│   ├── handler/              # http & ws handlers (per fitur: auth, mission, tool, user)
│   ├── usecase/               # business logic per fitur
│   ├── repository/
│   │   ├── postgres/          # implementasi repo pakai Postgres
│   │   └── redis/             # implementasi cache/session
│   ├── simulation/            # engine simulasi output 38 tools (lihat §6)
│   ├── middleware/            # auth, logging, rate limit, cors
│   └── config/
├── migrations/                 # golang-migrate sql files
├── pkg/                         # helper reusable (logger, jwt, response wrapper)
└── go.mod
```

## 5. Arsitektur Frontend

Struktur folder (feature-based, App Router):

```
frontend/
├── app/
│   ├── (auth)/login/
│   ├── (game)/office/                # halaman utama game (3D canvas + HUD)
│   ├── (dashboard)/profile/
│   └── layout.tsx
├── src/
│   ├── features/
│   │   ├── world/                    # scene 3D, kamera, kontrol player
│   │   ├── mission/                  # mission board, briefing, submit
│   │   ├── terminal/                 # terminal UI + tool runner
│   │   ├── tools/                    # 38 modul tool (UI + parser output simulasi)
│   │   ├── progression/              # xp, level, mastery
│   │   └── auth/
│   ├── shared/
│   │   ├── components/               # komponen UI generik (button, modal, panel)
│   │   ├── hooks/
│   │   ├── lib/                      # api client, socket client
│   │   ├── store/                    # zustand stores
│   │   └── types/
│   └── styles/
└── public/assets/3d/                 # model .glb, texture
```

## 6. Sistem Simulasi Tools (Inti dari Gameplay)

Setiap tool **tidak** menjalankan operasi jaringan nyata. Sebagai gantinya:

1. Setiap `Mission` di database punya field `scenario_config` (JSONB) yang mendefinisikan
   "dunia fiktif"-nya: daftar host fiktif, port, service, versi, kredensial valid, vulnerability
   yang di-plant, dsb.
2. Ketika pemain menjalankan tool (mis. `nmap -sV 10.10.10.5`) di Terminal UI, request dikirim ke
   endpoint `POST /api/v1/tools/run` dengan `tool_id`, `mission_id`, dan `args`.
3. **Simulation Engine** (`internal/simulation`) di backend mem-parsing `args` (parser command
   sederhana per tool — bukan shell asli), mencocokkan dengan `scenario_config` misi tsb, lalu
   mengembalikan output **teks yang meniru format asli tool** (contoh: format tabel Nmap, format
   Burp Suite request/response, format hasil SQLMap).
4. Output disimpan sebagai `ToolRun` (log) untuk keperluan histori/replay & grading.
5. Setiap tool punya "template output generator" sendiri di
   `internal/simulation/tools/<tool_name>.go`, mengimplementasikan interface `ToolSimulator`:

```go
type ToolSimulator interface {
    Name() string
    Run(ctx context.Context, args ToolArgs, scenario ScenarioConfig) (ToolOutput, error)
}
```

Pattern ini membuat penambahan tool baru = implementasi 1 struct baru tanpa mengubah core engine
(Open/Closed Principle).

### 6.1 Command Parser & Input Sanitization (CRITICAL)

Setiap tool input dari user harus melalui sanitization pipeline untuk prevent command injection
(bahkan jika tidak di-execute sebagai shell command asli, tetap perlu prevent logic bug).

```go
// internal/simulation/parser/parser.go
type CommandParser interface {
    Parse(rawInput string) (ParsedCommand, error)
    Validate(cmd ParsedCommand, spec ToolArgSpec) error
}

type ParsedCommand struct {
    BaseCommand string            // "nmap"
    Flags       map[string]string // "-sV": "", "-p": "80,443"
    Positionals []string          // ["10.10.10.5"]
}

type ToolArgSpec struct {
    AllowedFlags  map[string]FlagType // whitelist flags per tool
    MaxPositional int                 // max jumlah positional args
    ArgPattern    *regexp.Regexp      // pattern untuk validate positional (e.g., IP address)
}

type FlagType int
const (
    NoValue   FlagType = iota // flag tanpa value (e.g., -sV)
    PortList                   // value berupa port range (e.g., -p 80,443,8000-9000)
    IPAddress                  // value berupa IP (e.g., --target 10.10.10.5)
    StringValue                // generic string value
)
```

**Sanitization Pipeline:**
```go
func SanitizeInput(raw string) (string, error) {
    // 1. Trim whitespace
    s := strings.TrimSpace(raw)
    
    // 2. Check max length (500 chars dari API spec)
    if len(s) > 500 {
        return "", ErrInputTooLong
    }
    
    // 3. Remove null bytes, control characters
    s = strings.Map(func(r rune) rune {
        if r == 0 || (r < 32 && r != '\t') {
            return -1 // drop char
        }
        return r
    }, s)
    
    // 4. Check against allowed charset (alphanumeric + common flags)
    // Regex: ^[a-zA-Z0-9\s\-\.\/:]+$
    if !allowedCharsetPattern.MatchString(s) {
        return "", ErrInvalidCharacters
    }
    
    // 5. Replace multiple spaces with single space
    s = regexp.MustCompile(`\s+`).ReplaceAllString(s, " ")
    
    return s, nil
}
```

**Contoh ToolArgSpec untuk Nmap:**
```go
var nmapSpec = ToolArgSpec{
    AllowedFlags: map[string]FlagType{
        "-sV":     NoValue,
        "-sS":     NoValue,
        "-p":      PortList,
        "-A":      NoValue,
        "--top-ports": StringValue,
    },
    MaxPositional: 1, // hanya 1 target IP
    ArgPattern: regexp.MustCompile(`^(\d{1,3}\.){3}\d{1,3}$`), // IP address
}
```

**Wajib:** Unit test dengan malicious input (`; rm -rf /`, `$(whoami)`, null bytes, dsb.) harus ada
sebelum tool simulation di-deploy.

### 6.2 Tool Unlock System

Tools dibuka bertahap menggunakan kombinasi level + prerequisite:

```go
// internal/domain/tool.go
type Tool struct {
    ID                   uuid.UUID
    Slug                 string // immutable, e.g., "nmap"
    UnlockLevel          int
    PrerequisiteToolIDs  []uuid.UUID         // butuh tools ini unlocked dulu
    RequiredMastery      map[string]int      // {"nmap": 2} = butuh nmap mastery ≥ 2
}

// internal/usecase/tool_service.go
func (s *ToolService) IsToolUnlocked(ctx context.Context, userID uuid.UUID, toolID uuid.UUID) (bool, error) {
    user, _ := s.userRepo.GetByID(ctx, userID)
    tool, _ := s.toolRepo.GetByID(ctx, toolID)
    
    // Check level requirement
    if user.Level < tool.UnlockLevel {
        return false, nil
    }
    
    // Check prerequisite tools
    for _, prereqID := range tool.PrerequisiteToolIDs {
        unlocked, _ := s.userToolMasteryRepo.IsUnlocked(ctx, userID, prereqID)
        if !unlocked {
            return false, nil
        }
    }
    
    // Check mastery requirement
    for prereqSlug, requiredMastery := range tool.RequiredMastery {
        mastery, _ := s.userToolMasteryRepo.GetMastery(ctx, userID, prereqSlug)
        if mastery.Level < requiredMastery {
            return false, nil
        }
    }
    
    return true, nil
}
```

> Detail unlock tree per level ada di `PRD.md §8.1`.

## 7. Sistem Misi Harian

- **Mission Pool**: seluruh misi tersedia di tabel `missions` dengan atribut `category`,
  `difficulty`, `required_level`, `tool_ids`.
- Setiap hari, job scheduler (cron via `robfig/cron` di Go, dijalankan sebagai goroutine terpisah
  saat server start, atau worker terpisah untuk skala besar) melakukan:
  1. Untuk tiap user aktif (atau on-demand saat login pertama hari itu — lebih efisien),
     generate 5 `daily_mission` dari pool sesuai level & histori (hindari repeat 7 hari terakhir).
  2. Simpan ke tabel `daily_missions` dengan `reset_at` (mengikuti timezone user, disimpan di
     `users.timezone`).
- Pendekatan **lazy generation** (generate saat user login pertama di hari itu, dicek via Redis
  key `daily:{user_id}:{date}`) lebih disarankan untuk MVP dibanding cron masif ke semua user.

### 7.1 Daily Mission Generation Algorithm

```
Input: user (level, timezone, 7-day mission history)
Output: 5 missions untuk hari ini

Algorithm:
1. Determine current date di timezone user
2. Check Redis: key=daily:{user_id}:{date}
   - If exist → return cached missions
   - If not exist → continue generation

3. Filter mission pool:
   - missions.required_level <= user.level
   - missions.id NOT IN user's last 7 days history
   
4. Group eligible missions by category (A-F)

5. Calculate user's weakest category:
   - For each category, compute avg tool mastery
   - weakest_category = category dengan avg mastery terendah

6. Select missions:
   - 2 missions dari weakest_category (jika available, otherwise random)
   - 2 missions random dari eligible categories (bukan weakest)
   - 1 mission dari next difficulty tier (challenge mission)
     - If user di beginner → 1 intermediate
     - If user di intermediate → 1 advanced
     - If user di advanced → 1 red_team
     
7. Shuffle order (agar tidak predictable)

8. Save to database (daily_missions table)

9. Cache in Redis:
   - Key: daily:{user_id}:{date}
   - Value: [mission_ids]
   - TTL: 24 hours

10. Return missions
```

**Special cases:**
- New user (belum ada history 7 hari): skip step 3 filter history
- Mission pool < 5: return semua yang available (edge case untuk testing)

### 7.2 Scalability Optimization (for 10K+ concurrent users)

**Problem:** 10,000 users login bersamaan (jam 7 pagi) → 10K DB queries untuk mission pool.

**Solution:** Pre-compute mission pools per level/role combination (nightly job):

```go
// Cron job setiap midnight UTC
func PrecomputeMissionPools() {
    for level := 1; level <= 50; level++ {
        for _, role := range []string{"junior_analyst", "pentester", "red_teamer"} {
            // Query semua missions yang eligible untuk level+role ini
            missions, _ := missionRepo.FindEligible(level, role)
            
            // Save to Redis
            key := fmt.Sprintf("mission_pool:level_%d:role_%s", level, role)
            redis.Set(key, missions, 7*24*time.Hour) // TTL 7 days
        }
    }
}

// Saat generation, fetch from Redis (O(1))
func GenerateDailyMissions(user User) []Mission {
    key := fmt.Sprintf("mission_pool:level_%d:role_%s", user.Level, user.CurrentRole)
    pool, err := redis.Get(key)
    
    if err != nil {
        // Fallback: query DB langsung
        pool, _ = missionRepo.FindEligible(user.Level, user.CurrentRole)
        // Async populate cache
        go redis.Set(key, pool, 7*24*time.Hour)
    }
    
    // Filter based on user history (in-memory, fast)
    // Then select 5 missions using algorithm above
}
```

**Trade-off:** Memory usage (Redis) vs DB load. Acceptable untuk scale 100K+ users.

## 8. Real-time Communication (WebSocket)

Channel utama:
- `mission:update` — progres misi, notifikasi selesai.
- `presence` — status online (untuk fitur sosial non-PvP di roadmap).
- `leaderboard:update` — perubahan ranking mingguan.

### 8.1 WebSocket Rate Limiting & Security

**Rate Limits (per connection/user):**
- Max 5 connections per user (reject new connections dengan error "TOO_MANY_CONNECTIONS")
- Max 10 messages/second from client (disconnect jika exceed dalam 10 detik berturut-turut)
- Reconnection backoff: 1s, 2s, 4s, 8s, max 30s (exponential backoff untuk prevent reconnection storm)
- Ping/pong: server kirim ping every 30s, disconnect if no pong in 10s (detect dead connections)

**Implementation Note:**
```go
// internal/handler/websocket/connection.go
type Connection struct {
    UserID      uuid.UUID
    Conn        *websocket.Conn
    MessageRate *rate.Limiter // 10 msg/sec
    LastPong    time.Time
}

func (h *WebSocketHandler) HandleConnection(w http.ResponseWriter, r *http.Request) {
    userID := getUserIDFromToken(r)
    
    // Check max connections
    if h.connectionManager.CountUserConnections(userID) >= 5 {
        http.Error(w, "TOO_MANY_CONNECTIONS", http.StatusTooManyRequests)
        return
    }
    
    // Upgrade to WebSocket
    conn, _ := upgrader.Upgrade(w, r, nil)
    
    // Create rate limiter (10 req/sec burst 20)
    limiter := rate.NewLimiter(10, 20)
    
    connection := &Connection{
        UserID: userID,
        Conn: conn,
        MessageRate: limiter,
        LastPong: time.Now(),
    }
    
    // Start ping/pong goroutine
    go h.pingPongHandler(connection)
    
    // Read loop with rate limiting
    for {
        if !limiter.Allow() {
            conn.Close()
            break
        }
        // Handle message...
    }
}
```

## 9. Autentikasi & Keamanan

### 9.1 Authentication Flow
- JWT access token (short-lived, 15m) + refresh token (httpOnly cookie, 7d).
- Rate limiting per endpoint kritikal (`/tools/run`, `/auth/login`) via Redis.
- Semua endpoint tools/mission tervalidasi kepemilikan (user hanya bisa run tool di misi miliknya).
- Tidak ada endpoint yang menerima target IP/host bebas dari user (mencegah SSRF/misuse).

### 9.2 Password Policy & Hashing
**Password Requirements:**
- Minimum 8 karakter
- Wajib kombinasi huruf (a-z, A-Z) + angka (0-9)
- Validasi di backend (tidak bisa bypass dari frontend)

**Hashing:**
- Algorithm: **bcrypt dengan cost 12** (final decision)
- Rationale: bcrypt sudah proven, cost 12 = balance antara security vs performance (~100ms per hash di server modern)

**Validation Example:**
```go
func ValidatePassword(password string) error {
    if len(password) < 8 {
        return errors.New("password minimal 8 karakter")
    }
    hasLetter := regexp.MustCompile(`[a-zA-Z]`).MatchString(password)
    hasNumber := regexp.MustCompile(`[0-9]`).MatchString(password)
    if !hasLetter || !hasNumber {
        return errors.New("password harus kombinasi huruf dan angka")
    }
    return nil
}
```

### 9.3 Token Management
**Access Token (JWT):**
- Lifetime: 15 menit
- Claims: `user_id`, `role`, `level`, `issued_at`, `expires_at`
- Signed dengan HS256 (secret key dari environment variable)
- Tidak di-store di database (stateless)

**Refresh Token:**
- Lifetime: 7 hari
- Format: random 32-byte (base64 encoded)
- Stored hashed (SHA-256) di database (`refresh_tokens` table)
- HttpOnly cookie (tidak accessible dari JavaScript → prevent XSS)
- Secure flag (hanya HTTPS di production)
- SameSite=Strict (prevent CSRF)

**Session Limits:**
- Max 3 concurrent sessions per user
- Jika create session ke-4 → hapus session terlama otomatis
- User bisa lihat active sessions di profile dan manual revoke

### 9.4 CSRF Protection
- **Refresh endpoint** (cookie-based) wajib CSRF token via double-submit cookie pattern:
  1. Server set cookie `csrf_token` (random value) saat login
  2. Frontend include header `X-CSRF-Token` dengan value yang sama
  3. Server validate: cookie value == header value

### 9.5 Rate Limiting (Redis-based)
**Auth Endpoints:**
- `/auth/login`: 5 attempts per 15 menit per IP + email combination
- `/auth/register`: 3 attempts per hour per IP
- `/auth/refresh`: 10 attempts per 5 menit per user

**Game Endpoints:**
- `/tools/run`: 20 requests per menit per user (sliding window)
- `/missions/daily/:id/submit`: 5 requests per menit per mission (prevent brute-force grading)

**Implementation:**
```go
func (m *RateLimitMiddleware) CheckLimit(key string, limit int, window time.Duration) error {
    count, _ := m.redis.Incr(key)
    if count == 1 {
        m.redis.Expire(key, window)
    }
    if count > limit {
        return ErrRateLimitExceeded
    }
    return nil
}
```

### 9.6 CORS Policy
**Development:**
```go
AllowedOrigins: []string{
    "http://localhost:3000",
    "http://127.0.0.1:3000",
}
```

**Production:**
```go
AllowedOrigins: []string{
    "https://cyberintern.app",
    "https://www.cyberintern.app",
}
AllowedMethods: []string{"GET", "POST", "PATCH", "DELETE"}
AllowedHeaders: []string{"Authorization", "Content-Type", "X-CSRF-Token"}
AllowCredentials: true // untuk refresh token cookie
MaxAge: 300 // preflight cache 5 menit
```

### 9.7 Content Security Policy (CSP)
Implementasi di Next.js middleware atau HTTP headers:

```
Content-Security-Policy:
  default-src 'self';
  script-src 'self' 'wasm-unsafe-eval';
  style-src 'self' 'unsafe-inline';
  img-src 'self' https://cdn.cyberintern.app data:;
  font-src 'self' https://fonts.gstatic.com;
  connect-src 'self' https://api.cyberintern.app wss://api.cyberintern.app;
  frame-ancestors 'none';
```

**Notes:**
- `wasm-unsafe-eval`: diperlukan untuk Three.js WebGL
- `unsafe-inline` untuk style: diperlukan untuk Tailwind (consider switching ke compiled CSS di production)
- `frame-ancestors 'none'`: prevent clickjacking

### 9.8 SQL Injection Prevention
**Rules (WAJIB):**
1. Gunakan parameterized query / prepared statement:
   ```go
   // ✅ GOOD
   db.Where("email = ?", email).First(&user)
   
   // ❌ BAD
   db.Where(fmt.Sprintf("email = '%s'", email)).First(&user)
   ```

2. Jika terpaksa raw query (complex query):
   ```go
   // ✅ GOOD (with placeholder)
   db.Raw("SELECT * FROM users WHERE id = ?", id).Scan(&user)
   
   // ❌ BAD (string concat)
   db.Raw("SELECT * FROM users WHERE id = " + id).Scan(&user)
   ```

3. **DILARANG KERAS** string concatenation untuk query
4. Code review wajib menolak PR yang melanggar rule ini

> Lihat juga `RULES.md §3.6` untuk detail lengkap SQL injection prevention.

## 10. 3D Rendering Notes

- Gaya visual: **stylized/toon shading** (lihat `DESIGN.md`), bukan realistis — asset lebih ringan.
- Level of Detail (LOD) sederhana untuk objek kantor jauh dari kamera.
- Kantor dibagi jadi beberapa `Scene Chunk` (Lobby, SOC, Server Room, dst) dengan lazy loading
  (`React.lazy` + `Suspense`) agar initial load cepat.
- Kontrol: WASD + mouse look (first-person) atau klik-untuk-jalan (opsional, dipilih di Settings).

### 10.1 Asset Loading Strategy

**Problem:** 3D models (.glb) + textures bisa besar (total ~50-100MB untuk full office).

**Solution:**
1. **Compression:** Semua .glb menggunakan Draco compression (reduce ~60-80% size)
2. **Loading Priority:**
   - **Essential** (load immediately): player character, lobby area, basic UI
   - **Deferred** (load saat mendekati area): other office rooms (SOC, Server, Meeting)
   - **Lazy** (load setelah essential): decorative objects (plants, paintings, non-interactive props)

3. **CDN:** Serve dari object storage (Cloudflare R2 atau S3 + CloudFront)
   - URL format: `https://cdn.cyberintern.app/assets/3d/lobby-v{hash}.glb`
   - Aggressive browser cache: `Cache-Control: public, max-age=31536000, immutable`
   - Version hash di filename untuk cache busting

4. **Fallback:** Low-res placeholder (simple cube/sphere) saat loading (avoid blank screen)

5. **Monitoring:** Track asset load time via performance API:
   ```typescript
   performance.mark('asset-load-start')
   await loadModel('lobby.glb')
   performance.mark('asset-load-end')
   performance.measure('asset-load', 'asset-load-start', 'asset-load-end')
   ```

> Target: Initial load (essential assets) < 5 seconds di koneksi 4G (10 Mbps).

### 10.2 XP & Progression Calculation

**XP Formula (Exponential):**
```
xp_required(level) = 100 * (level ^ 1.5)

Examples:
Level 1 → 2: 100 XP
Level 2 → 3: 282 XP
Level 5 → 6: 1118 XP
Level 10 → 11: 3162 XP
Level 20 → 21: 8944 XP
```

**Implementation:**
```go
func CalculateXPRequired(level int) int {
    return int(100 * math.Pow(float64(level), 1.5))
}

func CalculateLevel(currentXP int) int {
    level := 1
    for currentXP >= CalculateXPRequired(level) {
        currentXP -= CalculateXPRequired(level)
        level++
    }
    return level
}
```

**Bonus XP Multipliers:**
- Streak 7 hari: +20%
- First-try completion (submit tanpa retry): +10%
- Tool mastery bonus: +5% per mastery level (max +25% di mastery 5)
- Speed bonus: complete dalam ≤50% estimated time: +15%

**Example:**
```
Base XP reward: 100
+ Streak bonus (7 days): +20 (20%)
+ First-try: +10 (10%)
+ Mastery bonus (mastery 3): +15 (15%)
+ Speed bonus: +15 (15%)
= Total XP: 160
```

**Stacking:** Semua bonus bisa stack (cumulative %).

## 11. Testing Strategy

- **Backend**: unit test per usecase & simulation tool (table-driven test, standar Go), mock
  repository via interface.
- **Frontend**: unit test komponen kritikal (terminal parser, mission logic) pakai Vitest +
  React Testing Library; E2E dasar dengan Playwright untuk flow login → misi → submit.

## 12. Skalabilitas (Catatan untuk Masa Depan)
- Simulation engine stateless per-request → mudah di-scale horizontal.
- WebSocket bisa dipindah ke layanan terpisah (mis. dengan Redis pub/sub sebagai backbone) jika
  concurrent user besar.
