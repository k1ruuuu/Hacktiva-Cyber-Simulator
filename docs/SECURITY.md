# SECURITY.md — Security Policy & Guidelines

> **Konsolidasi dari:** `REVIEW.md` (CRITICAL-01, 02, 03), `SDD.md §9`, `RULES.md §7`, `API.md`

---

## 1. Authentication & Authorization

### 1.1 Password Policy
**Requirements:**
- Minimum 8 karakter
- Wajib kombinasi huruf (a-z, A-Z) + angka (0-9)
- Tidak ada complexity requirement lainnya (untuk balance usability vs security)

**Validation (Backend):**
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

**Hashing:**
- Algorithm: **bcrypt dengan cost 12**
- Rationale: Proven algorithm, cost 12 = ~100ms per hash (acceptable latency)
- Storage: `users.password_hash` VARCHAR(255)

**DO NOT:**
- ❌ Store plaintext passwords
- ❌ Use MD5/SHA1 (collision vulnerable)
- ❌ Use bcrypt cost < 10 (too fast, vulnerable to brute-force)
- ❌ Use custom encryption algorithms

---

### 1.2 Token Management

**Access Token (JWT):**
- Lifetime: **15 minutes**
- Algorithm: HS256 (HMAC-SHA256)
- Claims:
  ```json
  {
    "user_id": "uuid",
    "level": 5,
    "role": "junior_pentester",
    "iat": 1234567890,
    "exp": 1234568790
  }
  ```
- Secret: **WAJIB dari environment variable** (never hardcode)
  ```bash
  JWT_SECRET=<random 64-char hex string>
  ```
- Storage: Client-side (localStorage atau memory — discuss trade-off dengan team)
- Transmission: `Authorization: Bearer <token>` header

**Refresh Token:**
- Lifetime: **7 days**
- Format: Random 32-byte, base64-encoded
- Generation: `crypto/rand` (Go) atau `crypto.randomBytes` (Node)
- Storage:
  - Backend: Hashed dengan SHA-256 di tabel `refresh_tokens`
  - Client: **httpOnly cookie** (tidak accessible dari JavaScript)
- Cookie attributes:
  ```
  Set-Cookie: refresh_token=<token>; HttpOnly; Secure; SameSite=Strict; Max-Age=604800
  ```
  - `HttpOnly`: Prevent XSS theft
  - `Secure`: HTTPS only (set TRUE di production, FALSE di dev)
  - `SameSite=Strict`: Prevent CSRF

**Session Limits:**
- Max **3 concurrent sessions** per user
- Enforcement: Saat create session ke-4, delete session terlama (based on `created_at`)
- User bisa lihat active sessions di `/users/me/sessions` (device info, last active)
- User bisa revoke session secara manual (logout dari device tertentu)

---

### 1.3 CSRF Protection

**Scope:** Refresh endpoint (`POST /api/v1/auth/refresh`) karena pakai cookie.

**Method:** Double-submit cookie pattern
1. Server set cookie `csrf_token` (random value, 32-byte hex) saat login
2. Frontend include header `X-CSRF-Token` dengan value yang sama
3. Server validate: `cookie['csrf_token'] == header['X-CSRF-Token']`

**Implementation (Go):**
```go
func ValidateCSRF(r *http.Request) error {
    cookieToken, err := r.Cookie("csrf_token")
    if err != nil {
        return errors.New("missing CSRF cookie")
    }
    headerToken := r.Header.Get("X-CSRF-Token")
    if headerToken == "" {
        return errors.New("missing CSRF header")
    }
    if !hmac.Equal([]byte(cookieToken.Value), []byte(headerToken)) {
        return errors.New("CSRF token mismatch")
    }
    return nil
}
```

**Cookie attributes:**
```
Set-Cookie: csrf_token=<token>; SameSite=Strict; Secure; Path=/api/v1/auth/refresh
```

**DO NOT:**
- ❌ Skip CSRF protection untuk cookie-based endpoints
- ❌ Use predictable CSRF tokens (e.g., timestamp-based)
- ❌ Accept CSRF token dari query params (vulnerable to log exposure)

---

## 2. Input Validation & Sanitization

### 2.1 Terminal Command Sanitization (CRITICAL)

**Context:** User input dari Terminal UI untuk tool commands (e.g., `nmap -sV 10.10.10.5`).

**Risk:** Command injection, logic bugs, DOS (malicious input crash simulator).

**Sanitization Pipeline:**
```go
func SanitizeInput(raw string) (string, error) {
    // 1. Trim whitespace
    s := strings.TrimSpace(raw)
    
    // 2. Check max length (500 chars)
    if len(s) > 500 {
        return "", errors.New("command terlalu panjang (max 500 chars)")
    }
    
    // 3. Remove null bytes, control characters (except tab)
    s = strings.Map(func(r rune) rune {
        if r == 0 || (r < 32 && r != '\t') {
            return -1 // drop character
        }
        return r
    }, s)
    
    // 4. Check against allowed charset
    allowedPattern := regexp.MustCompile(`^[a-zA-Z0-9\s\-\.\/:]+$`)
    if !allowedPattern.MatchString(s) {
        return "", errors.New("karakter tidak valid (hanya alphanumeric, space, dash, dot, slash, colon)")
    }
    
    // 5. Replace multiple spaces dengan single space
    s = regexp.MustCompile(`\s+`).ReplaceAllString(s, " ")
    
    return s, nil
}
```

**Whitelist Approach per Tool:**
```go
type ToolArgSpec struct {
    AllowedFlags  map[string]FlagType // "-p": PortList, "-sV": NoValue
    MaxPositional int                 // max jumlah positional args
    ArgPattern    *regexp.Regexp      // untuk validate positional (e.g., IP address)
}

// Example: Nmap
var nmapSpec = ToolArgSpec{
    AllowedFlags: map[string]FlagType{
        "-sV":     NoValue,
        "-sS":     NoValue,
        "-p":      PortList,
        "-A":      NoValue,
        "--top-ports": StringValue,
    },
    MaxPositional: 1,
    ArgPattern: regexp.MustCompile(`^(\d{1,3}\.){3}\d{1,3}$`), // IP address only
}
```

**Parser Validation:**
```go
func (p *CommandParser) Validate(cmd ParsedCommand, spec ToolArgSpec) error {
    // Check flags against whitelist
    for flag := range cmd.Flags {
        if _, allowed := spec.AllowedFlags[flag]; !allowed {
            return fmt.Errorf("flag tidak diizinkan: %s", flag)
        }
    }
    
    // Check positional args count
    if len(cmd.Positionals) > spec.MaxPositional {
        return errors.New("terlalu banyak argumen")
    }
    
    // Validate positional args pattern
    for _, arg := range cmd.Positionals {
        if !spec.ArgPattern.MatchString(arg) {
            return fmt.Errorf("format argumen tidak valid: %s", arg)
        }
    }
    
    return nil
}
```

**Testing (WAJIB):**
Unit tests dengan malicious input:
```go
func TestSanitizeInput_Malicious(t *testing.T) {
    testCases := []struct {
        input    string
        shouldErr bool
    }{
        {"; rm -rf /", true},          // shell injection
        {"$(whoami)", true},           // command substitution
        {"``whoami``", true},          // backtick command
        {"\x00DROP TABLE users", true}, // null byte
        {"<script>alert(1)</script>", true}, // XSS attempt (jika output ke web)
        {"nmap -sV 10.10.10.5", false}, // valid
    }
    
    for _, tc := range testCases {
        _, err := SanitizeInput(tc.input)
        if (err != nil) != tc.shouldErr {
            t.Errorf("input=%q, got err=%v, want err=%v", tc.input, err != nil, tc.shouldErr)
        }
    }
}
```

**DO NOT:**
- ❌ Execute user input dengan `exec.Command` / `os/exec`
- ❌ Use `eval()` atau equivalent di simulator
- ❌ Pass unsanitized input ke database query
- ❌ Skip validation karena "tool output hanya text"

---

### 2.2 API Input Validation

**General Rules:**
- Validate semua input di handler layer (sebelum masuk usecase)
- Return `422 VALIDATION_ERROR` dengan detail field errors
- Never trust client-side validation (always validate di backend)

**Examples:**
```go
// Email validation
if !regexp.MustCompile(`^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$`).MatchString(email) {
    return ValidationError{"email": "format email tidak valid"}
}

// Username validation (alphanumeric + underscore, 3-50 chars)
if len(username) < 3 || len(username) > 50 {
    return ValidationError{"username": "panjang username 3-50 karakter"}
}
if !regexp.MustCompile(`^[a-zA-Z0-9_]+$`).MatchString(username) {
    return ValidationError{"username": "username hanya boleh alphanumeric dan underscore"}
}

// Timezone validation (IANA format)
if _, err := time.LoadLocation(timezone); err != nil {
    return ValidationError{"timezone": "timezone tidak valid (gunakan IANA format, e.g., Asia/Jakarta)"}
}
```

**DO NOT:**
- ❌ Accept arbitrary strings tanpa length limit
- ❌ Skip regex validation untuk structured data (email, URL, IP)
- ❌ Allow special characters di field yang tidak perlu (username, slug)

---

## 3. Rate Limiting

### 3.1 Rate Limits per Endpoint

Implementasi via Redis (sliding window algorithm):

| Endpoint | Limit | Window | Key | Reason |
|---|---|---|---|---|
| `POST /auth/login` | 5 requests | 15 min | `rl:login:{ip}:{email}` | Prevent brute-force password |
| `POST /auth/register` | 3 requests | 1 hour | `rl:register:{ip}` | Prevent spam accounts |
| `POST /auth/refresh` | 10 requests | 5 min | `rl:refresh:{user_id}` | Prevent token refresh abuse |
| `POST /tools/run` | 20 requests | 1 min | `rl:toolrun:{user_id}` | Prevent tool spam / DOS |
| `POST /missions/daily/:id/submit` | 5 requests | 1 min | `rl:submit:{daily_mission_id}` | Prevent brute-force grading |

**Implementation (Go with Redis):**
```go
func (m *RateLimitMiddleware) CheckLimit(key string, limit int, window time.Duration) error {
    ctx := context.Background()
    
    // Increment counter
    count, err := m.redis.Incr(ctx, key).Result()
    if err != nil {
        return err
    }
    
    // Set expiry jika ini first request
    if count == 1 {
        m.redis.Expire(ctx, key, window)
    }
    
    // Check limit
    if count > int64(limit) {
        ttl, _ := m.redis.TTL(ctx, key).Result()
        return &RateLimitError{
            Limit: limit,
            Window: window,
            RetryAfter: ttl,
        }
    }
    
    return nil
}
```

**Response (429 Too Many Requests):**
```json
{
  "success": false,
  "error": {
    "code": "RATE_LIMITED",
    "message": "Terlalu banyak request",
    "details": {
      "limit": "5 requests per 15 minutes",
      "retry_after_seconds": 450
    }
  }
}
```

**Headers:**
```
X-RateLimit-Limit: 5
X-RateLimit-Remaining: 2
X-RateLimit-Reset: 1234567890
Retry-After: 450
```

---

### 3.2 WebSocket Rate Limiting

**Limits:**
- Max **5 connections** per user (reject 6th connection dengan error)
- Max **10 messages/second** dari client (disconnect jika exceed selama 10 detik berturut-turut)
- Reconnection backoff: 1s, 2s, 4s, 8s, max 30s (exponential)
- Ping/pong: server ping every 30s, disconnect if no pong dalam 10s

**Implementation:**
```go
type Connection struct {
    UserID      uuid.UUID
    Conn        *websocket.Conn
    MessageRate *rate.Limiter // golang.org/x/time/rate
    LastPong    time.Time
}

func (h *WebSocketHandler) HandleConnection(w http.ResponseWriter, r *http.Request) {
    userID := getUserIDFromToken(r)
    
    // Check max connections
    if h.connectionManager.CountUserConnections(userID) >= 5 {
        http.Error(w, "TOO_MANY_CONNECTIONS", http.StatusTooManyRequests)
        return
    }
    
    // Create rate limiter (10 msg/sec, burst 20)
    limiter := rate.NewLimiter(10, 20)
    
    // ... WebSocket upgrade & connection management
}
```

---

## 4. CORS & CSP

### 4.1 CORS Policy

**Development:**
```go
AllowedOrigins: []string{
    "http://localhost:3000",
    "http://127.0.0.1:3000",
}
AllowedMethods: []string{"GET", "POST", "PATCH", "DELETE"}
AllowedHeaders: []string{"Authorization", "Content-Type", "X-CSRF-Token"}
AllowCredentials: true
MaxAge: 300 // 5 minutes preflight cache
```

**Production:**
```go
AllowedOrigins: []string{
    "https://cyberintern.app",
    "https://www.cyberintern.app",
}
// Same methods, headers, credentials as dev
```

**DO NOT:**
- ❌ Use `AllowedOrigins: ["*"]` di production
- ❌ Allow credentials dengan wildcard origin (security risk)
- ❌ Expose internal headers (X-Powered-By, Server)

---

### 4.2 Content Security Policy (CSP)

**Implementation:** Next.js middleware atau HTTP headers dari backend.

```
Content-Security-Policy:
  default-src 'self';
  script-src 'self' 'wasm-unsafe-eval';
  style-src 'self' 'unsafe-inline';
  img-src 'self' https://cdn.cyberintern.app data:;
  font-src 'self' https://fonts.gstatic.com;
  connect-src 'self' https://api.cyberintern.app wss://api.cyberintern.app;
  frame-ancestors 'none';
  base-uri 'self';
  form-action 'self';
```

**Explanation:**
- `script-src 'wasm-unsafe-eval'`: Required untuk Three.js WebGL
- `style-src 'unsafe-inline'`: Required untuk Tailwind (consider compiled CSS di prod)
- `frame-ancestors 'none'`: Prevent clickjacking (no iframe embed)
- `connect-src`: Whitelist API & WebSocket endpoints only

**Testing:**
- Verify CSP dengan browser DevTools (Console → CSP violations)
- Use CSP Evaluator: https://csp-evaluator.withgoogle.com/

**DO NOT:**
- ❌ Use `'unsafe-eval'` untuk script-src (XSS risk)
- ❌ Allow `*` untuk any directive di production
- ❌ Disable CSP "karena ribet" (ini critical security layer)

---

## 5. SQL Injection Prevention

**Rule #1: ALWAYS use parameterized queries / prepared statements.**

**Good Examples:**
```go
// ✅ GOOD (GORM)
db.Where("email = ?", email).First(&user)
db.Exec("UPDATE users SET level = ? WHERE id = ?", level, userID)

// ✅ GOOD (Raw query with placeholders)
db.Raw("SELECT * FROM users WHERE id = ? AND status = ?", id, status).Scan(&user)

// ✅ GOOD (sqlc — type-safe code generation dari .sql files)
user, err := queries.GetUserByEmail(ctx, email) // generated code, no injection possible
```

**Bad Examples:**
```go
// ❌ BAD (string concatenation)
db.Where(fmt.Sprintf("email = '%s'", email)).First(&user)

// ❌ BAD (string interpolation)
query := "SELECT * FROM users WHERE id = " + userID
db.Raw(query).Scan(&user)
```

**Special Case: Dynamic table/column names**

Jika tidak bisa dihindari (e.g., user bisa sort by column), gunakan **whitelist validation**:

```go
// ✅ GOOD (whitelist)
allowedColumns := map[string]bool{
    "name": true,
    "email": true,
    "level": true,
    "created_at": true,
}

if !allowedColumns[sortColumn] {
    return errors.New("invalid sort column")
}

// Safe karena sudah validated (tidak dari user input langsung)
query := fmt.Sprintf("SELECT * FROM users ORDER BY %s %s", sortColumn, sortOrder)
db.Raw(query).Scan(&users)
```

**Code Review Checklist:**
- [ ] Tidak ada string concatenation untuk build SQL query
- [ ] Tidak ada `fmt.Sprintf` dengan user input di SQL query
- [ ] Dynamic column/table names sudah validated via whitelist
- [ ] Semua user input di-escape via placeholder (`?`)

**Automated Detection:**
- Use `golangci-lint` dengan `gosec` (detect SQL injection patterns)
- CI/CD wajib fail jika ada violation

---

## 6. Secrets Management

### 6.1 Environment Variables (Wajib)

**NEVER hardcode secrets di code.**

**Required secrets:**
```bash
# Backend (.env)
DATABASE_URL=postgresql://user:pass@localhost:5432/cyberintern
REDIS_URL=redis://localhost:6379
JWT_SECRET=<random 64-char hex string>
REFRESH_TOKEN_SECRET=<random 64-char hex string>
CSRF_SECRET=<random 64-char hex string>
```

**Generation:**
```bash
# Generate secure random secrets
openssl rand -hex 32
```

**Storage:**
- Local dev: `.env` file (add ke `.gitignore`)
- Production: Environment variables di hosting platform (Heroku Config Vars, AWS Secrets Manager, etc.)

**DO NOT:**
- ❌ Commit `.env` ke Git
- ❌ Hardcode secrets di code
- ❌ Use default/example secrets di production
- ❌ Share secrets via Slack/email (use password manager)

---

### 6.2 Reading Secrets (Avoid Log Exposure)

**Good:**
```go
// Read secret from env, mask in logs
jwtSecret := os.Getenv("JWT_SECRET")
log.Info("JWT secret loaded") // DO NOT log secret value
```

**Bad:**
```go
// ❌ BAD (secret exposed di log)
jwtSecret := os.Getenv("JWT_SECRET")
log.Infof("JWT secret: %s", jwtSecret)
```

**Error Handling:**
```go
// ✅ GOOD (don't expose secret in error message)
token, err := jwt.Parse(tokenString, func(token *jwt.Token) (interface{}, error) {
    return []byte(jwtSecret), nil
})
if err != nil {
    return errors.New("invalid token") // generic error
}

// ❌ BAD (exposes secret or internal detail)
return fmt.Errorf("invalid token: %v", err)
```

---

## 7. Security Checklist (Pre-Merge)

Setiap PR wajib lulus checklist berikut sebelum merge:

### 7.1 General
- [ ] Tidak ada `console.log` / `fmt.Println` debug yang tertinggal
- [ ] Tidak ada hardcoded secrets (API keys, passwords, JWT secret)
- [ ] Error messages tidak membocorkan internal info (path, stack trace, database schema)

### 7.2 Input Validation
- [ ] Semua input dari user di-sanitize sebelum dipakai
- [ ] Regex validation untuk structured data (email, URL, IP, timezone)
- [ ] Length limits enforced (username, password, command args)

### 7.3 Authentication & Authorization
- [ ] Password hashed dengan bcrypt cost 12
- [ ] JWT secret dari environment variable (not hardcoded)
- [ ] Refresh token stored hashed di database
- [ ] CSRF protection enabled untuk cookie-based endpoints
- [ ] Session limits enforced (max 3 concurrent)

### 7.4 Database Security
- [ ] SQL query menggunakan parameterized query (no string concatenation)
- [ ] Dynamic column/table names validated via whitelist
- [ ] Tidak ada raw `fmt.Sprintf` dengan user input di SQL

### 7.5 Command Execution
- [ ] Tidak ada `exec.Command` / `os/exec` dengan user input
- [ ] Tool command parser validates via whitelist (allowed flags)
- [ ] Input sanitization pipeline applied untuk Terminal commands

### 7.6 API Security
- [ ] Authentication required untuk endpoint non-publik
- [ ] Rate limiting implemented untuk endpoint kritikal
- [ ] CORS config sesuai environment (localhost dev, production domain prod)

### 7.7 Frontend Security
- [ ] CSP headers configured (no unsafe-eval di script-src)
- [ ] No sensitive data di localStorage (hanya access token, atau use httpOnly cookie)
- [ ] XSS prevention: sanitize user-generated content sebelum render

### 7.8 Testing
- [ ] Unit tests dengan malicious input untuk parser & sanitizer
- [ ] Integration tests untuk auth flow (login, token refresh, rate limiting)
- [ ] Security-focused test cases (SQL injection attempts, XSS payloads, command injection)

---

## 8. Incident Response

### 8.1 Security Issue Reporting

**If you discover a security vulnerability:**
1. **DO NOT** create public GitHub issue
2. Email: security@cyberintern.app (to be setup)
3. Include:
   - Description of the vulnerability
   - Steps to reproduce
   - Impact assessment (low/medium/high/critical)
   - Suggested fix (if any)

**Response SLA:**
- Acknowledgment: 24 hours
- Initial assessment: 72 hours
- Fix & deploy (critical): 7 days
- Fix & deploy (high): 14 days

---

### 8.2 Security Patch Process

1. Triage severity (CVSS score)
2. Develop fix di private branch
3. Test thoroughly (no regression)
4. Deploy to production ASAP (hotfix if critical)
5. Notify users via in-app notification (if data breach / credential reset required)
6. Publish post-mortem (sanitized, no exploit detail) di `CHANGELOG.md`

---

## 9. Compliance & Best Practices

### 9.1 GDPR Compliance (Basic)
- Soft delete untuk `users` table (retention 30 days)
- User bisa request data export (future: API endpoint `/users/me/export`)
- User bisa request account deletion (`DELETE /users/me` → soft delete)
- Privacy policy (frontend page) explain data collection & usage

### 9.2 Logging (Security Relevant)
**DO log:**
- Authentication attempts (success & failure) dengan IP address
- Password change events
- Session revoke events
- Rate limit violations
- Tool usage pada advanced/red_team missions (audit trail)

**DO NOT log:**
- Passwords (plaintext or hashed)
- JWT tokens (full token — log only user_id)
- Sensitive user data (email hashed di log jika perlu untuk correlation)

---

## 10. References

- OWASP Top 10: https://owasp.org/www-project-top-ten/
- OWASP Cheat Sheet Series: https://cheatsheetseries.owasp.org/
- Go Security Best Practices: https://github.com/guardrailsio/awesome-golang-security
- Next.js Security Headers: https://nextjs.org/docs/advanced-features/security-headers

---

**Last Updated:** 2025-01-XX (after REVIEW.md audit resolution)
**Next Review:** Before production release
