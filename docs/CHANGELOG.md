# CHANGELOG.md

> **WAJIB DIISI AI/DEVELOPER** setiap kali menyelesaikan sebuah task/subtask. Tujuannya agar
> progres proyek dan setiap perubahan selalu terdokumentasi dan bisa di-tracing.
> Format mengikuti prinsip [Keep a Changelog](https://keepachangelog.com), disesuaikan.

## Format Entry (WAJIB dipakai)

```
## [Unreleased] atau [vX.Y.Z] - YYYY-MM-DD

### Ditambahkan (Added)
- Deskripsi singkat fitur/file baru. (ref: task/issue jika ada)

### Diubah (Changed)
- Deskripsi perubahan pada fitur/behaviour yang sudah ada.

### Diperbaiki (Fixed)
- Deskripsi bug yang diperbaiki.

### Dihapus (Removed)
- Deskripsi fitur/kode yang dihapus.

### Catatan Teknis
- Hal-hal penting untuk developer berikutnya (keputusan arsitektur, trade-off, TODO lanjutan).
```

## Aturan Pengisian
1. Setiap entry baru ditambahkan **di paling atas** (bagian `[Unreleased]`), bukan di bawah.
2. Saat rilis versi baru, pindahkan isi `[Unreleased]` ke section versi baru dengan tanggal, lalu
   kosongkan `[Unreleased]`.
3. Bahasa singkat, jelas, dan spesifik — sebutkan file/modul yang terdampak jika relevan.
4. Jika sebuah task mengubah skema database, API, atau design system — tambahkan catatan silang
   ke `DATABASE.md` / `API.md` / `DESIGN.md` yang relevan di bagian "Catatan Teknis".
5. Task yang membuat keputusan arsitektur penting (bukan sekadar bug fix kecil) wajib dicatat di
   "Catatan Teknis" walau tidak ada bug/fitur baru.

---

## [Unreleased]

### Ditambahkan (Added)
- **TASKS.md:** Atomic task breakdown lengkap untuk semua 7 phases (326 tasks, ~470 hours estimate).
- **TASKS.md:** Phase 0 Foundation (TASK-001 to TASK-048): 48 tasks untuk project setup, Docker, migrations, backend/frontend core, CI/CD (~55h).
- **TASKS.md:** Phase 1 Auth & User (TASK-101 to TASK-134): 34 tasks untuk authentication system lengkap dengan JWT, session management, rate limiting (~55h).
- **TASKS.md:** Phase 2 Tool Simulation Core (TASK-201 to TASK-241): 41 tasks untuk command parser, input sanitizer, 3 tools POC (Nmap, Whois, Nikto), tool execution engine (~60h).
- **TASKS.md:** Phase 3 Mission System (TASK-301 to TASK-356): 56 tasks untuk mission generation algorithm, objective grading (3 types), bonus XP system, seed 15 missions, mission board UI (~80h).
- **TASKS.md:** Phase 4 Terminal UI (TASK-401 to TASK-423): 23 tasks untuk terminal component, command history, autocomplete, typing effect, syntax highlighting (~35h).
- **TASKS.md:** Phase 5 3D World Basic (TASK-501 to TASK-534): 34 tasks untuk R3F setup, player controller (WASD + mouse look), interaction system, workstation interaction, mobile tap hotspots (~50h).
- **TASKS.md:** Phase 6 Progression System (TASK-601 to TASK-634): 34 tasks untuk XP calculation, level-up detection, tool mastery tracking, tool unlock check, progression HUD dengan animations (~40h).
- **TASKS.md:** Phase 7 Polish & MVP Release (TASK-701 to TASK-756): 56 tasks untuk 7 additional tools (total 10), seed 25+ missions, sound system, UI polish, performance optimization, load testing, documentation, deployment (~95h).
- **TASKS.md:** Summary table dengan task ID ranges per phase, total estimate, dan panduan penggunaan dokumen untuk PM, Developer, QA, dan Tech Lead.
- **TASKS.md:** Dependency graph notes, risk mitigation strategy untuk high-complexity tasks, dan post-MVP backlog (Phase 8-12).
- **SECURITY.md:** Konsolidasi lengkap semua security guidelines dari PRD, SDD, DATABASE, API, RULES (600+ lines).
- **SCHEMAS.md:** JSONB schema reference lengkap dengan TypeScript & Go interfaces untuk scenario_config & objective_config (700+ lines).
- **UPDATE_SUMMARY.md:** Summary lengkap 38 fixes dari audit REVIEW.md (3 Critical, 9 High, 17 Medium, 9 Low).
- Dokumentasi awal proyek: `PRD.md`, `SDD.md`, `DATABASE.md`, `API.md`, `DESIGN.md`, `RULES.md`,
  `CHANGELOG.md`.
- **PRD.md:** Detail tool unlock progression (§8.1), formula XP & progression (§8.2), contoh achievement (§8.3), detail leaderboard (§8.4).
- **DATABASE.md:** Tabel `user_sessions` untuk session management (§4.2).
- **DATABASE.md:** Tabel `tool_analytics` untuk internal analytics (§4.3, optional post-MVP).
- **DATABASE.md:** Field `prerequisite_tool_ids` dan `required_mastery` di tabel `tools` untuk unlock tree logic (§3.2).
- **DATABASE.md:** Field `abandoned_at` dan `cooldown_until` di tabel `daily_missions` untuk abandon mechanic (§3.5).
- **DATABASE.md:** Contoh `objective_config` schema dengan 3 tipe objective (§6).
- **DATABASE.md:** Connection pooling config example (§7).
- **DATABASE.md:** Soft delete untuk `users` table dengan GDPR compliance notes (§3.1).
- **SDD.md:** Command parser & input sanitization strategy untuk Terminal UI (§6.1).
- **SDD.md:** Tool unlock system logic dengan prerequisite checking (§6.2).
- **SDD.md:** Daily mission generation algorithm dengan pseudocode lengkap (§7.1).
- **SDD.md:** Scalability optimization untuk mission generation dengan Redis pre-compute (§7.2).
- **SDD.md:** WebSocket rate limiting & security details (§8.1).
- **SDD.md:** Authentication security lengkap: password policy, token management, CSRF, session limits (§9.2-9.4).
- **SDD.md:** Rate limiting detail per endpoint (§9.5).
- **SDD.md:** CORS policy untuk dev & production (§9.6).
- **SDD.md:** Content Security Policy (CSP) untuk frontend (§9.7).
- **SDD.md:** SQL injection prevention rules (§9.8).
- **SDD.md:** Asset loading strategy untuk 3D models (§10.1).
- **SDD.md:** XP & progression calculation implementation (§10.2).
- **API.md:** Validation rules lengkap untuk `/auth/register` (timezone IANA format, password policy).
- **API.md:** Endpoint baru `/users/me/sessions` untuk list active sessions (§2).
- **API.md:** Endpoint baru `DELETE /users/me/sessions/:id` dan `POST /users/me/sessions/revoke-all` (§2).
- **API.md:** Enhanced `/missions/daily/:id/submit` response dengan XP breakdown & unlock notifications (§3).
- **API.md:** Endpoint baru `PATCH /missions/daily/:id/abandon` untuk abandon mission (§3).
- **API.md:** Endpoint baru `GET /missions` untuk browse all missions (§3, optional post-MVP).
- **API.md:** Enhanced `/tools` response dengan unlock requirements detail (§4).
- **API.md:** Validation rules lengkap untuk `POST /tools/run` (max length, charset, timeout) (§4).
- **API.md:** Error response schema dengan contoh lengkap (§7.1).
- **API.md:** Breaking vs non-breaking changes definition (§8.1).
- **API.md:** Deprecation process detail (§8.2).
- **DESIGN.md:** Interactive states untuk semua komponen (hover, active, disabled, loading) (§7.1).
- **DESIGN.md:** Animation timing constants (instant, fast, normal, slow) (§7.2).
- **DESIGN.md:** Specific animations untuk level-up, tool run, mission complete (§7.3).
- **DESIGN.md:** Keyboard navigation & screen reader support (§8.1-8.2).
- **DESIGN.md:** Reduce motion accessibility feature (§8.3).
- **DESIGN.md:** Responsive breakpoints untuk mobile/tablet/desktop (§9.1).
- **DESIGN.md:** Mobile adaptations untuk 3D world, Terminal, Mission Board, HUD (§9.2).
- **DESIGN.md:** Touch optimizations (button size, spacing, gestures) (§9.3).
- **DESIGN.md:** Icon system lengkap (Lucide Icons, sizes, color treatment) (§10.1-10.3).
- **DESIGN.md:** Custom tool icons guideline (§10.4).
- **DESIGN.md:** Audio settings & accessibility (§11.1).
- **RULES.md:** SQL injection prevention rules dengan contoh code (§3.7).
- **RULES.md:** Input sanitization pipeline untuk Terminal commands (§7.1).
- **RULES.md:** Security checklist pre-merge (§7.2).

### Diubah (Changed)
- **TASKS.md:** Optimized total estimate dari ~540h menjadi ~470h dengan better task breakdown & dependency optimization.
- **TASKS.md:** Updated task count dari ~432 tasks menjadi 326 tasks dengan granularity yang lebih tepat (1-2 hour per task).
- **DATABASE.md:** `users.password_hash` finalized menggunakan **bcrypt cost 12** (sebelumnya tidak jelas antara bcrypt/argon2).
- **DATABASE.md:** `users.timezone` sekarang wajib **IANA format** dengan validasi (sebelumnya tidak dijelaskan format).
- **DATABASE.md:** `tools.slug` sekarang **immutable** dengan constraint `CHECK (slug = lower(slug))` dan regex validation.
- **DATABASE.md:** `daily_missions.status` menambah value `abandoned` (sebelumnya hanya pending/in_progress/completed/expired).
- **DATABASE.md:** Indexing strategy diperluas dengan partial index dan composite index tambahan (§7).
- **SDD.md:** Sistem misi harian sekarang punya algoritma generation yang jelas dengan pseudocode (sebelumnya hanya deskripsi tingkat tinggi).
- **API.md:** `/auth/register` dan `/auth/login` sekarang punya validation rules eksplisit dan rate limiting spec.
- **API.md:** Error responses sekarang punya format schema yang konsisten dengan contoh lengkap.
- **DESIGN.md:** Semua komponen UI sekarang punya state variants yang terdefinisi (hover, active, disabled, loading).

### Diperbaiki (Fixed)
- **DATABASE.md:** Resolved inkonsistensi naming untuk `refresh_tokens` table (sebelumnya tidak lengkap).
- **DATABASE.md:** Fixed duplikasi section "Indexing & Performa" (§6 dan §7 merged).
- **SDD.md:** Clarified timezone handling dengan contoh konkret (IANA format, validasi library).
- **API.md:** Fixed missing rate limiting details yang disebutkan di SDD tapi tidak explained di API docs.

### Catatan Teknis
- **Atomic Task Breakdown Complete:** 326 tasks across 7 phases dengan dependency graph yang jelas, ready untuk import ke PM tool (Jira, Linear, GitHub Projects).
- **Timeline Estimates:** 1 developer = ~12 weeks, 2 developers (1 backend + 1 frontend) = ~8-9 weeks dengan parallel execution.
- **Critical Path Identified:** Phase 0 Foundation → Phase 1 Auth → Phase 2 Tools → Phase 3 Missions adalah blocking untuk MVP core features.
- **Parallel Tracks:** Phase 4 Terminal UI dapat start parallel dengan Phase 3 backend work, Phase 5 3D World dapat start parallel dengan Phase 3-4.
- **High-Risk Tasks Flagged:** TASK-204 (Input Sanitizer), TASK-310 (Mission Generation Algorithm), TASK-322 (Submit Mission Grading), TASK-502 (3D Camera Controls), TASK-510 (Collision Detection), TASK-732 (Load Testing) - require extra time buffer & senior developer.
- **Security Critical Tasks:** TASK-204 (Input Sanitizer - P0), TASK-736 (Security Audit), TASK-750 (Final Security Check) require thorough testing & review.
- **Post-MVP Backlog Defined:** Phase 8-12 (Advanced Tools, Advanced Missions, Social Features, Advanced 3D World, Content Expansion) untuk future iterations.
- **Keputusan arsitektur penting:** Bcrypt cost 12 dipilih sebagai balance antara security vs performance (~100ms per hash).
- **Keputusan arsitektur penting:** Lazy generation untuk daily missions dipilih untuk scalability (dengan Redis pre-compute untuk optimization).
- **Keputusan arsitektur penting:** IANA timezone format dipilih untuk consistency dengan standard library (Go `time.LoadLocation`, JavaScript `Intl`).
- **Security hardening:** Input sanitization pipeline wajib untuk semua tool commands (prevent command injection).
- **Security hardening:** Max 3 concurrent sessions per user untuk prevent session abuse.
- **Security hardening:** CSRF protection via double-submit cookie pattern untuk refresh endpoint.
- **Trade-off noted:** `unsafe-inline` di CSP untuk Tailwind (consider switching ke compiled CSS di production).
- **Next steps (Phase 0):** Begin execution dengan TASK-001 (Create Monorepo Root Structure), import tasks ke PM tool, assign team members, dan start sprint planning.
- **Referensi silang updated:** PRD §8 ↔ DATABASE §3.2 (tool unlock), SDD §6 ↔ RULES §7 (input sanitization), SDD §9 ↔ API §1 (auth flow), TASKS.md ↔ All docs (task acceptance criteria reference specific sections).