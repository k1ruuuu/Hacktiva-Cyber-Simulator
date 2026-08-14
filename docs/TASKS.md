# TASKS.md — Atomic Task Breakdown

> **Format:** ID | Priority | Status | Dependencies | Estimate
> 
> **Priority:** P0 (Critical) | P1 (High) | P2 (Medium) | P3 (Low)  
> **Status:** ⬜ Not Started | 🟦 In Progress | ✅ Completed | 🚫 Blocked  
> **Estimate:** Hours (1-2h per atomic task)

---

## Phase 0: Foundation (Week 1-2)

### 0.1 Project Structure

#### TASK-001: Create Monorepo Root Structure
- **ID:** TASK-001
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** None
- **Estimate:** 0.5h
- **Acceptance Criteria:**
  - [ ] Root folder structure exists: `frontend/`, `backend/`, `docs/`
  - [ ] Root `.gitignore` configured (node_modules, .env, dist, etc.)
  - [ ] Root `README.md` with project overview
  - [ ] Root `.editorconfig` for consistent formatting

#### TASK-002: Initialize Backend Go Module
- **ID:** TASK-002
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-001
- **Estimate:** 0.5h
- **Acceptance Criteria:**
  - [ ] `backend/go.mod` initialized dengan module name
  - [ ] Go version 1.23+ specified
  - [ ] Folder structure: `cmd/`, `internal/`, `pkg/`, `migrations/`
  - [ ] `cmd/server/main.go` dengan hello world

#### TASK-003: Initialize Frontend Next.js
- **ID:** TASK-003
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-001
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] Next.js 15 project created dengan TypeScript
  - [ ] `package.json` dependencies: react, next, typescript
  - [ ] `tsconfig.json` dengan strict mode enabled
  - [ ] Folder structure: `app/`, `src/features/`, `src/shared/`
  - [ ] `npm run dev` starts without error

---

### 0.2 Docker & Infrastructure

#### TASK-004: Create Docker Compose Base Config
- **ID:** TASK-004
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-001
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] `docker-compose.yml` created di root
  - [ ] Network `cyberintern-network` defined
  - [ ] Volume definitions for postgres & redis data
  - [ ] `.env.example` dengan required variables

#### TASK-005: Setup PostgreSQL Container
- **ID:** TASK-005
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-004
- **Estimate:** 0.5h
- **Acceptance Criteria:**
  - [ ] PostgreSQL 16 service di docker-compose
  - [ ] Port 5432 exposed
  - [ ] Environment variables: POSTGRES_DB, POSTGRES_USER, POSTGRES_PASSWORD
  - [ ] Health check configured
  - [ ] Data persisted di volume

#### TASK-006: Setup Redis Container
- **ID:** TASK-006
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-004
- **Estimate:** 0.5h
- **Acceptance Criteria:**
  - [ ] Redis 7 service di docker-compose
  - [ ] Port 6379 exposed
  - [ ] Health check configured
  - [ ] Data persisted di volume
  - [ ] Redis config untuk max memory (1GB)

#### TASK-007: Setup Backend Container
- **ID:** TASK-007
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-002, TASK-004, TASK-005, TASK-006
- **Estimate:** 1.5h
- **Acceptance Criteria:**
  - [ ] `backend/Dockerfile` created
  - [ ] Service definition di docker-compose
  - [ ] Port 8080 exposed
  - [ ] Hot-reload configured (air or fresh)
  - [ ] Environment variables passed from .env
  - [ ] Depends on postgres & redis services

#### TASK-008: Setup Frontend Container
- **ID:** TASK-008
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-003, TASK-004
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] `frontend/Dockerfile` created (multi-stage build)
  - [ ] Service definition di docker-compose
  - [ ] Port 3000 exposed
  - [ ] Hot-reload enabled (Next.js dev mode)
  - [ ] Environment variables for API URL

#### TASK-009: Verify Docker Compose Orchestration
- **ID:** TASK-009
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-007, TASK-008
- **Estimate:** 0.5h
- **Acceptance Criteria:**
  - [ ] `docker-compose up` starts all services
  - [ ] All health checks pass
  - [ ] Backend can connect to Postgres & Redis
  - [ ] Frontend can reach backend
  - [ ] No error logs in any container

---

### 0.3 Database Migrations

#### TASK-010: Setup Migration Tool
- **ID:** TASK-010
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-002
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] golang-migrate installed
  - [ ] Makefile target: `make migrate-up`, `make migrate-down`
  - [ ] Migration path: `backend/migrations/`
  - [ ] Migration naming convention documented
  - [ ] Test migration (create/drop test table) works

#### TASK-011: Migration 001 - Users Table
- **ID:** TASK-011
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-010
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] `001_create_users.up.sql` created
  - [ ] All columns from `DATABASE.md §3.1` present
  - [ ] Constraints (email regex, username length) applied
  - [ ] Indexes on email, username
  - [ ] `deleted_at` for soft delete
  - [ ] Down migration drops table
  - [ ] Migration applies without error

#### TASK-012: Migration 002 - Tools Table
- **ID:** TASK-012
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-010
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] `002_create_tools.up.sql` created
  - [ ] All columns from `DATABASE.md §3.2` including JSONB fields
  - [ ] CHECK constraints (slug lowercase, regex)
  - [ ] Unique index on slug
  - [ ] Down migration drops table

#### TASK-013: Migration 003 - Missions Table
- **ID:** TASK-013
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-010
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] `003_create_missions.up.sql` created
  - [ ] JSONB fields: scenario_config, objective_config
  - [ ] Indexes on category, difficulty, required_level
  - [ ] Down migration drops table

#### TASK-014: Migration 004 - Mission Tools Junction
- **ID:** TASK-014
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-012, TASK-013
- **Estimate:** 0.5h
- **Acceptance Criteria:**
  - [ ] `004_create_mission_tools.up.sql`
  - [ ] Foreign keys to missions and tools
  - [ ] Composite PK (mission_id, tool_id)
  - [ ] ON DELETE CASCADE

#### TASK-015: Migration 005 - Daily Missions Table
- **ID:** TASK-015
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-011, TASK-013
- **Estimate:** 1.5h
- **Acceptance Criteria:**
  - [ ] `005_create_daily_missions.up.sql`
  - [ ] All columns including abandoned_at, cooldown_until
  - [ ] Unique index: (user_id, mission_id, assigned_date)
  - [ ] Composite index: (user_id, assigned_date)
  - [ ] Partial index: (user_id, status) WHERE status != 'expired'
  - [ ] Foreign keys with proper ON DELETE

#### TASK-016: Migration 006 - Tool Runs Table
- **ID:** TASK-016
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-011, TASK-012, TASK-015
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] `006_create_tool_runs.up.sql`
  - [ ] JSONB fields: input_args, output_result
  - [ ] Index on daily_mission_id
  - [ ] Index on created_at (for retention cleanup)

#### TASK-017: Migration 007 - User Tool Mastery Table
- **ID:** TASK-017
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-011, TASK-012
- **Estimate:** 0.5h
- **Acceptance Criteria:**
  - [ ] `007_create_user_tool_mastery.up.sql`
  - [ ] Composite PK (user_id, tool_id)
  - [ ] Foreign keys with ON DELETE CASCADE

#### TASK-018: Migration 008 - Achievements Tables
- **ID:** TASK-018
- **Priority:** P1
- **Status:** ⬜
- **Dependencies:** TASK-011
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] `008_create_achievements.up.sql`
  - [ ] achievements table dengan slug unique
  - [ ] achievements_unlocked junction table
  - [ ] Composite PK on achievements_unlocked

#### TASK-019: Migration 009 - Leaderboard Entries Table
- **ID:** TASK-019
- **Priority:** P1
- **Status:** ⬜
- **Dependencies:** TASK-011
- **Estimate:** 0.5h
- **Acceptance Criteria:**
  - [ ] `009_create_leaderboard_entries.up.sql`
  - [ ] Unique index: (user_id, week_start_date)
  - [ ] Index on week_start_date for query optimization

#### TASK-020: Migration 010 - Auth Tables
- **ID:** TASK-020
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-011
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] `010_create_auth_tables.up.sql`
  - [ ] refresh_tokens table dengan token_hash
  - [ ] user_sessions table dengan JSONB device_info
  - [ ] Indexes on user_id for both tables
  - [ ] Foreign keys with ON DELETE CASCADE

#### TASK-021: Migration 011 - Tool Analytics Table (Optional)
- **ID:** TASK-021
- **Priority:** P3
- **Status:** ⬜
- **Dependencies:** TASK-012
- **Estimate:** 0.5h
- **Acceptance Criteria:**
  - [ ] `011_create_tool_analytics.up.sql`
  - [ ] Unique index: (tool_id, week_start_date)
  - [ ] Note as "optional, post-MVP"

#### TASK-022: Verify All Migrations
- **ID:** TASK-022
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-011 through TASK-021
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] `make migrate-up` applies all migrations without error
  - [ ] `make migrate-down` reverts all migrations
  - [ ] Database schema matches `DATABASE.md` exactly
  - [ ] All foreign keys, indexes, constraints present
  - [ ] No orphaned tables or columns

---

### 0.4 Backend Core Setup

#### TASK-023: Setup Config Management
- **ID:** TASK-023
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-002
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] Viper or godotenv configured
  - [ ] Config struct defined (DatabaseURL, RedisURL, JWTSecret, etc.)
  - [ ] LoadConfig() function reads from .env
  - [ ] Validation for required env vars
  - [ ] Panic with clear error if config missing

#### TASK-024: Setup Database Connection Pool
- **ID:** TASK-024
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-023, TASK-022
- **Estimate:** 1.5h
- **Acceptance Criteria:**
  - [ ] GORM or sqlc initialized (recommend sqlc)
  - [ ] Connection pool config: MaxOpenConns=25, MaxIdleConns=10
  - [ ] Connection test on startup
  - [ ] Graceful shutdown on SIGTERM
  - [ ] Logging for connection events

#### TASK-025: Setup Redis Client
- **ID:** TASK-025
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-023
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] go-redis/redis initialized
  - [ ] Connection test on startup
  - [ ] Helper functions: Get, Set, Del, Incr, Expire
  - [ ] Context-aware operations
  - [ ] Error handling & logging

#### TASK-026: Setup Fiber Web Framework
- **ID:** TASK-026
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-002
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] Fiber app initialized in main.go
  - [ ] Basic route structure: /api/v1/...
  - [ ] Health check endpoint GET /health
  - [ ] 404 handler
  - [ ] Panic recovery middleware
  - [ ] Server starts on :8080

#### TASK-027: Implement CORS Middleware
- **ID:** TASK-027
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-026
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] CORS middleware configured per `SECURITY.md §4.1`
  - [ ] AllowedOrigins from env (localhost dev, domain prod)
  - [ ] AllowCredentials: true
  - [ ] AllowedMethods: GET, POST, PATCH, DELETE
  - [ ] AllowedHeaders: Authorization, Content-Type, X-CSRF-Token
  - [ ] Tested with curl from different origin

#### TASK-028: Implement Logger Middleware
- **ID:** TASK-028
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-026
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] Logger middleware (zerolog or logrus)
  - [ ] Logs: method, path, status, latency, IP
  - [ ] Structured logging (JSON format)
  - [ ] Log level from env (debug/info/warn/error)
  - [ ] Do NOT log sensitive data (passwords, tokens)

#### TASK-029: Implement Rate Limiter Middleware
- **ID:** TASK-029
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-025, TASK-026
- **Estimate:** 2h
- **Acceptance Criteria:**
  - [ ] Rate limiter middleware using Redis
  - [ ] Sliding window algorithm
  - [ ] Configurable per-route (via middleware options)
  - [ ] Return 429 with Retry-After header
  - [ ] Unit test: verify limit enforcement

#### TASK-030: Implement Auth Middleware Skeleton
- **ID:** TASK-030
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-026
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] Auth middleware checks Authorization header
  - [ ] Extract JWT token (verify signature later in Phase 1)
  - [ ] Set user context (user_id) in request
  - [ ] Return 401 if no token or invalid
  - [ ] Skip auth for public routes (/auth/*, /health)

#### TASK-031: Implement Error Handler Middleware
- **ID:** TASK-031
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-026
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] Global error handler catches all errors
  - [ ] Map domain errors to HTTP status codes
  - [ ] Standard error response format per `API.md`
  - [ ] Log errors dengan stack trace (tidak di-return ke client)
  - [ ] Do NOT expose internal details in prod

#### TASK-032: Setup Domain Layer Structure
- **ID:** TASK-032
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-002
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] Folder `internal/domain/` created
  - [ ] Files: user.go, tool.go, mission.go, errors.go
  - [ ] Domain errors defined (ErrNotFound, ErrUnauthorized, etc.)
  - [ ] Repository interfaces defined (UserRepository, ToolRepository, etc.)
  - [ ] No implementation yet (just interfaces)

---

### 0.5 Frontend Core Setup

#### TASK-033: Setup Tailwind CSS
- **ID:** TASK-033
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-003
- **Estimate:** 1.5h
- **Acceptance Criteria:**
  - [ ] Tailwind CSS installed & configured
  - [ ] `tailwind.config.js` dengan design tokens dari `DESIGN.md`
  - [ ] Custom colors: Terminal BG, Neon Green, Cyber Cyan, etc.
  - [ ] Custom fonts: Inter, JetBrains Mono, Space Grotesk
  - [ ] Animation timing constants (--timing-instant, fast, normal, slow)
  - [ ] Test: render button dengan custom colors

#### TASK-034: Setup ESLint & Prettier
- **ID:** TASK-034
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-003
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] ESLint configured (next/core-web-vitals + @typescript-eslint)
  - [ ] Prettier configured (.prettierrc)
  - [ ] .eslintignore & .prettierignore configured
  - [ ] `npm run lint` works
  - [ ] VSCode settings for format on save (optional .vscode/settings.json)

#### TASK-035: Setup Husky Pre-commit Hooks
- **ID:** TASK-035
- **Priority:** P1
- **Status:** ⬜
- **Dependencies:** TASK-034
- **Estimate:** 0.5h
- **Acceptance Criteria:**
  - [ ] Husky installed
  - [ ] Pre-commit hook: lint-staged
  - [ ] Lint staged files (ESLint + Prettier)
  - [ ] Type-check before commit
  - [ ] Test on dummy commit

#### TASK-036: Create Root Layout
- **ID:** TASK-036
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-033
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] `app/layout.tsx` dengan metadata
  - [ ] Font loading (Inter, JetBrains Mono, Space Grotesk)
  - [ ] Global styles imported
  - [ ] HTML lang attribute
  - [ ] Viewport meta tag

#### TASK-037: Create Basic App Routes
- **ID:** TASK-037
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-036
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] Route groups: (auth), (game), (dashboard)
  - [ ] Pages: /login, /register, /office, /profile
  - [ ] Placeholder content for each page
  - [ ] Navigation works (Next.js Link)

#### TASK-038: Setup API Client
- **ID:** TASK-038
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-003
- **Estimate:** 2h
- **Acceptance Criteria:**
  - [ ] File: `src/shared/lib/api-client.ts`
  - [ ] Axios or fetch wrapper
  - [ ] Base URL from env (NEXT_PUBLIC_API_URL)
  - [ ] Request interceptor: add Authorization header
  - [ ] Response interceptor: handle 401 (token refresh)
  - [ ] Error handling: map to standard format
  - [ ] TypeScript types for request/response

#### TASK-039: Setup Zustand Store Structure
- **ID:** TASK-039
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-003
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] Zustand installed
  - [ ] Folder: `src/shared/store/`
  - [ ] Files: auth-store.ts, mission-store.ts, terminal-store.ts, progression-store.ts
  - [ ] Each store dengan initial state & placeholder actions
  - [ ] TypeScript types for state & actions

#### TASK-040: Create Shared UI Components Library
- **ID:** TASK-040
- **Priority:** P1
- **Status:** ⬜
- **Dependencies:** TASK-033
- **Estimate:** 2h
- **Acceptance Criteria:**
  - [ ] Folder: `src/shared/components/`
  - [ ] Components: Button, Input, Modal, Panel, Badge, Spinner
  - [ ] Props dengan TypeScript
  - [ ] Interactive states (hover, active, disabled) per `DESIGN.md §7.1`
  - [ ] Storybook or simple test page

---

### 0.6 CI/CD Pipeline

#### TASK-041: Setup GitHub Actions Workflow File
- **ID:** TASK-041
- **Priority:** P1
- **Status:** ⬜
- **Dependencies:** TASK-001
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] `.github/workflows/ci.yml` created
  - [ ] Triggers: push to main, pull_request
  - [ ] Jobs: lint-backend, lint-frontend, test-backend, test-frontend, build

#### TASK-042: CI Job - Backend Lint
- **ID:** TASK-042
- **Priority:** P1
- **Status:** ⬜
- **Dependencies:** TASK-041, TASK-002
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] Job runs golangci-lint
  - [ ] Config: .golangci.yml dengan gosec, govet, staticcheck
  - [ ] Fails on any lint error
  - [ ] Tested with intentional lint error

#### TASK-043: CI Job - Frontend Lint & Type Check
- **ID:** TASK-043
- **Priority:** P1
- **Status:** ⬜
- **Dependencies:** TASK-041, TASK-034
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] Job runs `npm run lint`
  - [ ] Job runs `npm run typecheck` (tsc --noEmit)
  - [ ] Fails on any error
  - [ ] Cache node_modules for speed

#### TASK-044: CI Job - Backend Unit Tests
- **ID:** TASK-044
- **Priority:** P1
- **Status:** ⬜
- **Dependencies:** TASK-041, TASK-002
- **Estimate:** 0.5h
- **Acceptance Criteria:**
  - [ ] Job runs `go test ./...`
  - [ ] Coverage report generated
  - [ ] Fails if tests fail
  - [ ] (No tests yet, will pass for now)

#### TASK-045: CI Job - Frontend Unit Tests
- **ID:** TASK-045
- **Priority:** P1
- **Status:** ⬜
- **Dependencies:** TASK-041, TASK-003
- **Estimate:** 0.5h
- **Acceptance Criteria:**
  - [ ] Vitest installed
  - [ ] Job runs `npm run test`
  - [ ] Fails if tests fail
  - [ ] (No tests yet, will pass for now)

#### TASK-046: CI Job - Build Verification
- **ID:** TASK-046
- **Priority:** P1
- **Status:** ⬜
- **Dependencies:** TASK-041, TASK-002, TASK-003
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] Backend: `go build ./cmd/server`
  - [ ] Frontend: `npm run build`
  - [ ] Both must succeed
  - [ ] Artifacts saved (optional)

---

### 0.7 Phase 0 Verification

#### TASK-047: End-to-End Smoke Test
- **ID:** TASK-047
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** All Phase 0 tasks
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] `docker-compose up` starts all services without error
  - [ ] Backend /health returns 200
  - [ ] Frontend localhost:3000 renders
  - [ ] Database has all tables (query `\dt` in psql)
  - [ ] Redis ping works (redis-cli ping)
  - [ ] CI pipeline passes on GitHub

#### TASK-048: Documentation Update
- **ID:** TASK-048
- **Priority:** P1
- **Status:** ⬜
- **Dependencies:** TASK-047
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] README.md updated dengan setup instructions
  - [ ] Environment variables documented
  - [ ] Docker commands documented
  - [ ] Migration commands documented
  - [ ] Troubleshooting section added

---

## Phase 1: Auth & User (Week 3)

### 1.1 Backend - Domain Layer

#### TASK-101: Define User Entity
- **ID:** TASK-101
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-032
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] File: `internal/domain/user.go`
  - [ ] User struct dengan semua fields dari database
  - [ ] Validation methods (ValidateEmail, ValidatePassword)
  - [ ] Password hashing method (HashPassword using bcrypt cost 12)
  - [ ] ComparePassword method
  - [ ] Unit tests untuk validation & hashing

#### TASK-102: Define Auth Entities
- **ID:** TASK-102
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-032
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] File: `internal/domain/auth.go`
  - [ ] RefreshToken entity
  - [ ] UserSession entity dengan DeviceInfo JSONB
  - [ ] TokenPair struct (access + refresh)
  - [ ] Helper untuk hash refresh token (SHA-256)

#### TASK-103: Define Repository Interfaces
- **ID:** TASK-103
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-101, TASK-102
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] UserRepository interface: Create, GetByID, GetByEmail, Update, SoftDelete
  - [ ] RefreshTokenRepository interface: Create, GetByToken, Revoke, GetByUserID, DeleteOldest
  - [ ] UserSessionRepository interface: Create, ListByUserID, DeleteByID, DeleteAllExceptCurrent, CleanupExpired
  - [ ] All methods return (entity, error)

---

### 1.2 Backend - Repository Implementation

#### TASK-104: Implement User Repository (Postgres)
- **ID:** TASK-104
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-103, TASK-024
- **Estimate:** 2h
- **Acceptance Criteria:**
  - [ ] File: `internal/repository/postgres/user_repository.go`
  - [ ] Implements domain.UserRepository interface
  - [ ] All CRUD methods
  - [ ] Soft delete checks deleted_at IS NULL
  - [ ] Unit tests dengan mock DB atau testcontainers

#### TASK-105: Implement RefreshToken Repository
- **ID:** TASK-105
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-103, TASK-024
- **Estimate:** 1.5h
- **Acceptance Criteria:**
  - [ ] File: `internal/repository/postgres/refresh_token_repository.go`
  - [ ] Implements domain.RefreshTokenRepository
  - [ ] GetByToken hashes input token before query
  - [ ] DeleteOldest deletes oldest token jika user > 3 sessions
  - [ ] Unit tests

#### TASK-106: Implement UserSession Repository
- **ID:** TASK-106
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-103, TASK-024
- **Estimate:** 1.5h
- **Acceptance Criteria:**
  - [ ] File: `internal/repository/postgres/user_session_repository.go`
  - [ ] Implements domain.UserSessionRepository
  - [ ] JSONB handling untuk device_info
  - [ ] CleanupExpired: delete sessions > 30 days
  - [ ] Unit tests

---

### 1.3 Backend - Use Case Layer

#### TASK-107: Implement JWT Helper
- **ID:** TASK-107
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-023
- **Estimate:** 1.5h
- **Acceptance Criteria:**
  - [ ] File: `pkg/jwt/jwt.go`
  - [ ] GenerateAccessToken(userID, level, role) returns JWT string
  - [ ] ValidateAccessToken(token) returns claims + error
  - [ ] JWT secret from env (panic if not set)
  - [ ] Expiry: 15 minutes
  - [ ] Unit tests (valid token, expired token, invalid signature)

#### TASK-108: Implement Auth Service - Register
- **ID:** TASK-108
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-104, TASK-105, TASK-106, TASK-107
- **Estimate:** 2h
- **Acceptance Criteria:**
  - [ ] File: `internal/usecase/auth_service.go`
  - [ ] Register(email, username, password, timezone) returns (user, tokens, error)
  - [ ] Validate password (8+ chars, letter+number)
  - [ ] Validate timezone (time.LoadLocation)
  - [ ] Check email/username uniqueness
  - [ ] Hash password dengan bcrypt cost 12
  - [ ] Create user, refresh token, session
  - [ ] Return TokenPair
  - [ ] Unit tests

#### TASK-109: Implement Auth Service - Login
- **ID:** TASK-109
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-104, TASK-105, TASK-106, TASK-107
- **Estimate:** 2h
- **Acceptance Criteria:**
  - [ ] Login(email, password, deviceInfo) returns (user, tokens, error)
  - [ ] Get user by email
  - [ ] Compare password (bcrypt)
  - [ ] Return ErrInvalidCredentials jika salah
  - [ ] Check session count, delete oldest if >= 3
  - [ ] Generate tokens + create session
  - [ ] Unit tests (valid, wrong password, wrong email, max sessions)

#### TASK-110: Implement Auth Service - Refresh
- **ID:** TASK-110
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-105, TASK-107
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] RefreshToken(refreshToken) returns (newAccessToken, error)
  - [ ] Hash & lookup refresh token
  - [ ] Check revoked & expired
  - [ ] Generate new access token
  - [ ] Unit tests (valid, expired, revoked, not found)

#### TASK-111: Implement Auth Service - Logout
- **ID:** TASK-111
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-105, TASK-106
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] Logout(userID, refreshTokenID) returns error
  - [ ] Revoke refresh token
  - [ ] Delete session
  - [ ] Unit tests

#### TASK-112: Implement Auth Service - Revoke All Sessions
- **ID:** TASK-112
- **Priority:** P1
- **Status:** ⬜
- **Dependencies:** TASK-105, TASK-106
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] RevokeAllSessions(userID, currentSessionID) returns error
  - [ ] Revoke all refresh tokens except current
  - [ ] Delete all sessions except current
  - [ ] Unit tests

---

### 1.4 Backend - Handler Layer

#### TASK-113: Implement Register Handler
- **ID:** TASK-113
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-108
- **Estimate:** 1.5h
- **Acceptance Criteria:**
  - [ ] File: `internal/handler/auth_handler.go`
  - [ ] POST /api/v1/auth/register
  - [ ] Parse JSON body
  - [ ] Validate input (non-empty fields)
  - [ ] Call authService.Register
  - [ ] Return 201 dengan user + tokens
  - [ ] Set refresh_token cookie (httpOnly, Secure, SameSite)
  - [ ] Set csrf_token cookie
  - [ ] Handle errors (validation, duplicate email/username)
  - [ ] Integration test

#### TASK-114: Implement Login Handler
- **ID:** TASK-114
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-109
- **Estimate:** 1.5h
- **Acceptance Criteria:**
  - [ ] POST /api/v1/auth/login
  - [ ] Parse JSON body (email, password)
  - [ ] Parse device info dari user-agent & IP
  - [ ] Call authService.Login
  - [ ] Return 200 dengan user + access_token
  - [ ] Set refresh_token cookie
  - [ ] Set csrf_token cookie
  - [ ] Handle errors (invalid credentials)
  - [ ] Integration test

#### TASK-115: Implement Refresh Handler
- **ID:** TASK-115
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-110
- **Estimate:** 1.5h
- **Acceptance Criteria:**
  - [ ] POST /api/v1/auth/refresh
  - [ ] Read refresh_token dari cookie
  - [ ] Validate CSRF token (header vs cookie)
  - [ ] Call authService.RefreshToken
  - [ ] Return 200 dengan new access_token
  - [ ] Handle errors (expired, invalid CSRF)
  - [ ] Integration test

#### TASK-116: Implement Logout Handler
- **ID:** TASK-116
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-111
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] POST /api/v1/auth/logout
  - [ ] Requires auth (user_id dari context)
  - [ ] Read refresh_token dari cookie
  - [ ] Call authService.Logout
  - [ ] Clear cookies (refresh_token, csrf_token)
  - [ ] Return 200
  - [ ] Integration test

#### TASK-117: Implement Rate Limiting untuk Auth Endpoints
- **ID:** TASK-117
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-029, TASK-113, TASK-114, TASK-115
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] /auth/login: 5 req / 15 min per IP+email
  - [ ] /auth/register: 3 req / 1 hour per IP
  - [ ] /auth/refresh: 10 req / 5 min per user
  - [ ] Return 429 dengan Retry-After header
  - [ ] Unit tests (verify limit enforcement)

---

### 1.5 Backend - Auth Middleware Enhancement

#### TASK-118: Complete Auth Middleware JWT Verification
- **ID:** TASK-118
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-030, TASK-107
- **Estimate:** 1.5h
- **Acceptance Criteria:**
  - [ ] Validate JWT signature
  - [ ] Check expiry
  - [ ] Extract claims (user_id, level, role)
  - [ ] Set context dengan user info
  - [ ] Return 401 jika invalid/expired
  - [ ] Unit tests (valid, expired, invalid signature, no token)

---

### 1.6 Frontend - Auth Store & API

#### TASK-119: Implement Auth Store (Zustand)
- **ID:** TASK-119
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-039
- **Estimate:** 1.5h
- **Acceptance Criteria:**
  - [ ] File: `src/shared/store/auth-store.ts`
  - [ ] State: user, accessToken, isAuthenticated, isLoading
  - [ ] Actions: login, register, logout, refreshToken, setUser
  - [ ] Persist accessToken to localStorage (or memory)
  - [ ] TypeScript types

#### TASK-120: Implement Auth API Client
- **ID:** TASK-120
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-038, TASK-119
- **Estimate:** 2h
- **Acceptance Criteria:**
  - [ ] File: `src/shared/lib/api/auth.ts`
  - [ ] Functions: register, login, refresh, logout
  - [ ] TypeScript types untuk request/response
  - [ ] Call auth store actions on success
  - [ ] Handle errors (validation, network)
  - [ ] Token refresh interceptor (401 → refresh → retry)

---

### 1.7 Frontend - Auth Pages

#### TASK-121: Create Register Page UI
- **ID:** TASK-121
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-037, TASK-040
- **Estimate:** 2h
- **Acceptance Criteria:**
  - [ ] Page: `app/(auth)/register/page.tsx`
  - [ ] Form: email, username, password, timezone selector
  - [ ] Timezone selector (dropdown dengan IANA timezones)
  - [ ] Validation (client-side preview, server-side final)
  - [ ] Show errors per field
  - [ ] Loading state during submit
  - [ ] Link ke login page

#### TASK-122: Create Login Page UI
- **ID:** TASK-122
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-037, TASK-040
- **Estimate:** 1.5h
- **Acceptance Criteria:**
  - [ ] Page: `app/(auth)/login/page.tsx`
  - [ ] Form: email, password
  - [ ] Password visibility toggle
  - [ ] Remember me (optional)
  - [ ] Show errors
  - [ ] Loading state
  - [ ] Link ke register page

#### TASK-123: Implement Register Flow
- **ID:** TASK-123
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-121, TASK-120
- **Estimate:** 1.5h
- **Acceptance Criteria:**
  - [ ] Connect form ke auth API
  - [ ] Handle success: redirect ke /office
  - [ ] Handle errors: show toast atau inline error
  - [ ] Store access token
  - [ ] Test: register new user → redirect

#### TASK-124: Implement Login Flow
- **ID:** TASK-124
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-122, TASK-120
- **Estimate:** 1.5h
- **Acceptance Criteria:**
  - [ ] Connect form ke auth API
  - [ ] Handle success: redirect ke /office
  - [ ] Handle errors: show toast (invalid credentials)
  - [ ] Store access token
  - [ ] Test: login existing user → redirect

#### TASK-125: Implement Protected Route Middleware
- **ID:** TASK-125
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-119
- **Estimate:** 1.5h
- **Acceptance Criteria:**
  - [ ] File: `src/shared/lib/auth-guard.ts` atau Next.js middleware
  - [ ] Check accessToken exists
  - [ ] Verify token tidak expired (decode JWT, check exp)
  - [ ] Redirect ke /login jika no token atau expired
  - [ ] Allow public routes (/login, /register)
  - [ ] Test: access /office without token → redirect

---

### 1.8 Frontend - Shared Components

#### TASK-126: Create PasswordInput Component
- **ID:** TASK-126
- **Priority:** P1
- **Status:** ⬜
- **Dependencies:** TASK-040
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] Component: `src/shared/components/PasswordInput.tsx`
  - [ ] Toggle visibility (eye icon)
  - [ ] Props: value, onChange, error, disabled
  - [ ] Accessibility (aria-label)
  - [ ] Style konsisten dengan design system

#### TASK-127: Create TimezoneSelect Component
- **ID:** TASK-127
- **Priority:** P1
- **Status:** ⬜
- **Dependencies:** TASK-040
- **Estimate:** 1.5h
- **Acceptance Criteria:**
  - [ ] Component: `src/shared/components/TimezoneSelect.tsx`
  - [ ] Dropdown dengan search/filter
  - [ ] List IANA timezones (dari library atau static list)
  - [ ] Detect user timezone (Intl.DateTimeFormat)
  - [ ] Props: value, onChange, error
  - [ ] Accessible (keyboard navigation)

---

### 1.9 Integration Testing

#### TASK-128: E2E Test - Register Flow
- **ID:** TASK-128
- **Priority:** P1
- **Status:** ⬜
- **Dependencies:** TASK-123
- **Estimate:** 1.5h
- **Acceptance Criteria:**
  - [ ] Playwright test: register-flow.spec.ts
  - [ ] Navigate to /register
  - [ ] Fill form (unique email setiap test run)
  - [ ] Submit
  - [ ] Assert: redirected to /office
  - [ ] Assert: user logged in (check localStorage atau cookie)

#### TASK-129: E2E Test - Login Flow
- **ID:** TASK-129
- **Priority:** P1
- **Status:** ⬜
- **Dependencies:** TASK-124
- **Estimate:** 1.5h
- **Acceptance Criteria:**
  - [ ] Playwright test: login-flow.spec.ts
  - [ ] Seed user di database (test fixture)
  - [ ] Navigate to /login
  - [ ] Fill form dengan correct credentials
  - [ ] Submit
  - [ ] Assert: redirected to /office
  - [ ] Assert: user logged in

#### TASK-130: E2E Test - Protected Route Redirect
- **ID:** TASK-130
- **Priority:** P1
- **Status:** ⬜
- **Dependencies:** TASK-125
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] Playwright test: protected-route.spec.ts
  - [ ] Clear cookies/localStorage (no auth)
  - [ ] Navigate to /office
  - [ ] Assert: redirected to /login
  - [ ] Login → assert: back to /office

#### TASK-131: E2E Test - Wrong Password
- **ID:** TASK-131
- **Priority:** P1
- **Status:** ⬜
- **Dependencies:** TASK-124
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] Playwright test: login-wrong-password.spec.ts
  - [ ] Seed user
  - [ ] Login dengan wrong password
  - [ ] Assert: error message "Invalid credentials"
  - [ ] Assert: tetap di /login

#### TASK-132: E2E Test - Rate Limiting (Login)
- **ID:** TASK-132
- **Priority:** P2
- **Status:** ⬜
- **Dependencies:** TASK-117
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] Test: login 6x cepat
  - [ ] Assert: 6th request returns 429
  - [ ] Assert: Retry-After header present
  - [ ] Clean up: wait atau flush Redis

---

### 1.10 Phase 1 Verification

#### TASK-133: Phase 1 Smoke Test
- **ID:** TASK-133
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** All Phase 1 tasks
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] User can register (full flow)
  - [ ] User can login dengan credentials
  - [ ] Access token works (call protected endpoint)
  - [ ] Token refresh works (manual test dengan expired token)
  - [ ] Max 3 sessions enforced (create 4 sessions, check oldest deleted)
  - [ ] Rate limiting works (login 6x → 429)
  - [ ] Protected route redirect works

#### TASK-134: Update CHANGELOG
- **ID:** TASK-134
- **Priority:** P1
- **Status:** ⬜
- **Dependencies:** TASK-133
- **Estimate:** 0.5h
- **Acceptance Criteria:**
  - [ ] CHANGELOG.md updated dengan Phase 1 features
  - [ ] List: Auth register/login/refresh/logout, JWT, session management, rate limiting

---

**Phase 1 Total Estimate:** ~50-55 hours (~1.5 weeks untuk 1 developer)

---

## Phase 2: Tool Simulation Core (Week 4-5)

*Note: Continuing with Phase 2 atomic tasks...*

### 2.1 Backend - Domain & Parser

#### TASK-201: Define Tool Domain Entity
- **ID:** TASK-201
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-032
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] File: `internal/domain/tool.go`
  - [ ] Tool struct dengan semua fields
  - [ ] UnlockRequirements struct (level, prerequisite_tool_ids, required_mastery)
  - [ ] IsUnlockedFor(user) method logic
  - [ ] Unit tests

#### TASK-202: Define Scenario & Objective Config Structs
- **ID:** TASK-202
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-032
- **Estimate:** 2h
- **Acceptance Criteria:**
  - [ ] File: `internal/domain/scenario.go`
  - [ ] ScenarioConfig, FictionalHost, Port, Vulnerability structs (from SCHEMAS.md)
  - [ ] File: `internal/domain/objective.go`
  - [ ] ObjectiveConfig, GradingConfig structs
  - [ ] JSON marshal/unmarshal tests

#### TASK-203: Define CommandParser Interface
- **ID:** TASK-203
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-032
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] File: `internal/simulation/parser/parser.go`
  - [ ] CommandParser interface
  - [ ] ParsedCommand struct (base_command, flags, positionals)
  - [ ] ToolArgSpec struct (allowed_flags, max_positional, arg_pattern)
  - [ ] FlagType enum (NoValue, PortList, IPAddress, StringValue)

#### TASK-204: Implement Input Sanitizer
- **ID:** TASK-204
- **Priority:** P0 (SECURITY CRITICAL)
- **Status:** ⬜
- **Dependencies:** TASK-203
- **Estimate:** 2h
- **Acceptance Criteria:**
  - [ ] File: `internal/simulation/parser/sanitizer.go`
  - [ ] SanitizeInput(raw) pipeline per SECURITY.md §2.1
  - [ ] Trim, length check (500 chars), charset validation, null byte removal
  - [ ] Unit tests dengan malicious input (`;rm -rf /`, `$(whoami)`, null bytes, XSS, SQL injection patterns)
  - [ ] All malicious inputs rejected

#### TASK-205: Implement Command Parser
- **ID:** TASK-205
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-204
- **Estimate:** 2h
- **Acceptance Criteria:**
  - [ ] Parse(raw) function splits command
  - [ ] Extract base command, flags, positionals
  - [ ] Handle flags dengan values (`-p 80,443`)
  - [ ] Handle flags tanpa values (`-sV`)
  - [ ] Validate(cmd, spec) checks against ToolArgSpec
  - [ ] Unit tests (valid commands, invalid flags, too many args)

---

### 2.2 Backend - Tool Simulator Interface

#### TASK-206: Define ToolSimulator Interface
- **ID:** TASK-206
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-201, TASK-203
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] File: `internal/simulation/simulator.go`
  - [ ] ToolSimulator interface dengan method Run(ctx, parsedCmd, scenario)
  - [ ] Return (output string, metadata map, error)
  - [ ] Metadata includes: execution_time_ms, flags_used, targets_scanned
  - [ ] Context support untuk timeout enforcement

#### TASK-207: Implement Simulator Registry
- **ID:** TASK-207
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-206
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] File: `internal/simulation/registry.go`
  - [ ] Registry map[toolSlug]ToolSimulator
  - [ ] Register(slug, simulator) function
  - [ ] Get(slug) returns simulator atau error
  - [ ] Initialize registry di main.go
  - [ ] Unit tests

#### TASK-208: Implement Scenario Loader
- **ID:** TASK-208
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-202
- **Estimate:** 1.5h
- **Acceptance Criteria:**
  - [ ] File: `internal/simulation/scenario_loader.go`
  - [ ] LoadScenario(missionID) reads scenario_config dari database
  - [ ] Parse JSON ke ScenarioConfig struct
  - [ ] Validate required fields (fictional_hosts tidak empty)
  - [ ] Cache scenario di memory (map[missionID]ScenarioConfig)
  - [ ] Unit tests dengan mock database

#### TASK-209: Implement Scenario Validator
- **ID:** TASK-209
- **Priority:** P1
- **Status:** ⬜
- **Dependencies:** TASK-208
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] ValidateScenario(config) checks struktur JSON
  - [ ] Verify fictional_hosts array tidak empty
  - [ ] Verify IP addresses valid format
  - [ ] Verify port numbers dalam range 1-65535
  - [ ] Return validation errors dengan deskripsi jelas
  - [ ] Unit tests dengan invalid scenarios

#### TASK-210: Implement Tool Execution Engine
- **ID:** TASK-210
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-207, TASK-208, TASK-205
- **Estimate:** 2h
- **Acceptance Criteria:**
  - [ ] File: `internal/simulation/engine.go`
  - [ ] ExecuteTool(ctx, toolSlug, rawCmd, missionID) orchestrates flow
  - [ ] Call sanitizer → parser → load scenario → get simulator → run
  - [ ] Enforce 5-second timeout via context
  - [ ] Return (output, metadata, error)
  - [ ] Log execution to tool_runs table
  - [ ] Unit tests dengan mock simulators

---

### 2.3 Backend - Tool Implementations (POC)

#### TASK-211: Implement Nmap Simulator - Setup
- **ID:** TASK-211
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-206
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] File: `internal/simulation/tools/nmap.go`
  - [ ] NmapSimulator struct implements ToolSimulator
  - [ ] Define NmapArgSpec (allowed flags: -sV, -sS, -sC, -p, -A, -O, -T4)
  - [ ] Register simulator di registry

#### TASK-212: Implement Nmap Simulator - Port Scan Logic
- **ID:** TASK-212
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-211
- **Estimate:** 2h
- **Acceptance Criteria:**
  - [ ] Parse target IP dari positional args
  - [ ] Parse port range dari -p flag (default: top 1000)
  - [ ] Match target IP dengan fictional_hosts di scenario
  - [ ] Filter open_ports dari scenario based on -p range
  - [ ] Generate table output (port, state, service)
  - [ ] Unit tests dengan various port ranges

#### TASK-213: Implement Nmap Simulator - Service Version Detection
- **ID:** TASK-213
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-212
- **Estimate:** 1.5h
- **Acceptance Criteria:**
  - [ ] Check -sV flag present
  - [ ] Add service version info ke output (dari scenario.ports[].service_version)
  - [ ] Format output: "22/tcp open ssh OpenSSH 8.2p1 Ubuntu"
  - [ ] Unit tests

#### TASK-214: Implement Nmap Simulator - OS Detection
- **ID:** TASK-214
- **Priority:** P1
- **Status:** ⬜
- **Dependencies:** TASK-212
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] Check -O flag present
  - [ ] Add OS detection section ke output (dari scenario.fictional_hosts[].os)
  - [ ] Format output: "OS details: Linux 5.4.0-42-generic"
  - [ ] Unit tests

#### TASK-215: Implement Nmap Simulator - Output Formatting
- **ID:** TASK-215
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-213
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] Generate header (Nmap scan report for {IP})
  - [ ] Format port table dengan alignment (kolom port, state, service)
  - [ ] Add scan statistics footer (total ports scanned, time)
  - [ ] Match format asli Nmap
  - [ ] Unit tests verify output format

#### TASK-216: Implement Whois Simulator - Setup
- **ID:** TASK-216
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-206
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] File: `internal/simulation/tools/whois.go`
  - [ ] WhoisSimulator struct implements ToolSimulator
  - [ ] Define WhoisArgSpec (positional: domain atau IP)
  - [ ] Register simulator di registry

#### TASK-217: Implement Whois Simulator - Domain Lookup
- **ID:** TASK-217
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-216
- **Estimate:** 1.5h
- **Acceptance Criteria:**
  - [ ] Parse domain dari positional arg
  - [ ] Load domain_info dari scenario (registrar, registrant, creation_date, etc.)
  - [ ] Generate output format whois (key-value pairs)
  - [ ] Handle domain not found case
  - [ ] Unit tests

#### TASK-218: Implement Whois Simulator - Output Formatting
- **ID:** TASK-218
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-217
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] Format output: "Domain Name: example.com"
  - [ ] Include registrar, creation date, expiry, registrant email
  - [ ] Match format whois asli
  - [ ] Unit tests verify format

#### TASK-219: Implement Nikto Simulator - Setup
- **ID:** TASK-219
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-206
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] File: `internal/simulation/tools/nikto.go`
  - [ ] NiktoSimulator struct implements ToolSimulator
  - [ ] Define NiktoArgSpec (flags: -h, -ssl, -Tuning, -id)
  - [ ] Register simulator di registry

#### TASK-220: Implement Nikto Simulator - Web Scan Logic
- **ID:** TASK-220
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-219
- **Estimate:** 2h
- **Acceptance Criteria:**
  - [ ] Parse target URL dari -h flag
  - [ ] Load web_vulnerabilities dari scenario
  - [ ] Filter vulnerabilities based on -Tuning flag (jika ada)
  - [ ] Generate vulnerability list (+ indicator, OSVDB ID, path, description)
  - [ ] Unit tests

#### TASK-221: Implement Nikto Simulator - Output Formatting
- **ID:** TASK-221
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-220
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] Format output: "- Nikto v2.5.0"
  - [ ] Add target info (IP, port, server)
  - [ ] List vulnerabilities dengan + indicator
  - [ ] Add scan statistics footer
  - [ ] Match format Nikto asli
  - [ ] Unit tests verify format

---

### 2.4 Backend - Tool Repository & Service

#### TASK-222: Implement Tool Repository
- **ID:** TASK-222
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-201, TASK-024
- **Estimate:** 2h
- **Acceptance Criteria:**
  - [ ] File: `internal/repository/postgres/tool_repository.go`
  - [ ] Implements ToolRepository interface
  - [ ] GetBySlug(slug) returns tool entity
  - [ ] ListByCategory(category) returns tools list
  - [ ] GetUnlockedForUser(userID) joins user_tool_mastery, check unlock requirements
  - [ ] Unit tests dengan mock DB

#### TASK-223: Implement ToolRun Repository
- **ID:** TASK-223
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-024
- **Estimate:** 1.5h
- **Acceptance Criteria:**
  - [ ] File: `internal/repository/postgres/tool_run_repository.go`
  - [ ] Create(toolRun) logs execution
  - [ ] JSONB handling untuk input_args & output_result
  - [ ] GetByDailyMission(dailyMissionID) returns run history
  - [ ] Unit tests

#### TASK-224: Implement UserToolMastery Repository
- **ID:** TASK-224
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-024
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] File: `internal/repository/postgres/user_tool_mastery_repository.go`
  - [ ] GetOrCreate(userID, toolID) ensures row exists
  - [ ] IncrementUsage(userID, toolID) atomic increment
  - [ ] GetMasteryLevel(usageCount) calculate level
  - [ ] Unit tests

#### TASK-225: Implement Tool Service - Unlock Check
- **ID:** TASK-225
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-222
- **Estimate:** 2h
- **Acceptance Criteria:**
  - [ ] File: `internal/usecase/tool_service.go`
  - [ ] IsToolUnlockedForUser(userID, toolSlug) checks requirements
  - [ ] Check level requirement
  - [ ] Check prerequisite tools unlocked (recursive check)
  - [ ] Check required mastery level untuk prerequisite
  - [ ] Return (isUnlocked bool, reason string)
  - [ ] Unit tests dengan mock repo

#### TASK-226: Implement Tool Service - Run Tool
- **ID:** TASK-226
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-210, TASK-225, TASK-223, TASK-224
- **Estimate:** 2h
- **Acceptance Criteria:**
  - [ ] RunTool(userID, toolSlug, rawCmd, dailyMissionID) orchestrates flow
  - [ ] Validate tool unlocked
  - [ ] Validate tool allowed untuk mission
  - [ ] Call execution engine
  - [ ] Log ToolRun to database
  - [ ] Increment tool mastery usage_count
  - [ ] Return (output, metadata, error)
  - [ ] Unit tests dengan mock deps

#### TASK-227: Implement Tool Service - List Unlocked
- **ID:** TASK-227
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-222
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] ListUnlockedTools(userID) returns user's unlocked tools
  - [ ] Include mastery level untuk tiap tool
  - [ ] Sort by category, then name
  - [ ] Unit tests

#### TASK-228: Implement Tool Service - Check New Unlocks
- **ID:** TASK-228
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-225
- **Estimate:** 1.5h
- **Acceptance Criteria:**
  - [ ] CheckNewUnlocks(userID) scans all locked tools
  - [ ] Check if requirements met setelah level-up
  - [ ] Return list newly unlocked tools
  - [ ] Trigger event/notification (optional untuk sekarang)
  - [ ] Unit tests

---

### 2.5 Backend - Tool API Handlers

#### TASK-229: Implement Run Tool Handler
- **ID:** TASK-229
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-226, TASK-026
- **Estimate:** 2h
- **Acceptance Criteria:**
  - [ ] File: `internal/handler/tool_handler.go`
  - [ ] POST /api/v1/tools/run
  - [ ] Parse JSON body (tool_slug, command, daily_mission_id)
  - [ ] Validate input (non-empty, command length < 500)
  - [ ] Call toolService.RunTool
  - [ ] Return 200 dengan output + metadata
  - [ ] Handle errors (tool locked, invalid args, timeout)
  - [ ] Integration test

#### TASK-230: Implement List Unlocked Tools Handler
- **ID:** TASK-230
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-227, TASK-026
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] GET /api/v1/tools/unlocked
  - [ ] Requires auth (user_id dari context)
  - [ ] Call toolService.ListUnlockedTools
  - [ ] Return 200 dengan tools array
  - [ ] Integration test

#### TASK-231: Implement Get Tool Detail Handler
- **ID:** TASK-231
- **Priority:** P1
- **Status:** ⬜
- **Dependencies:** TASK-222, TASK-026
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] GET /api/v1/tools/:slug
  - [ ] Return tool detail (name, description, category, usage_hint, examples)
  - [ ] Include unlock status untuk user
  - [ ] Include mastery level
  - [ ] Integration test

#### TASK-232: Implement Rate Limiting untuk Tool Run
- **ID:** TASK-232
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-029, TASK-229
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] /tools/run: 20 req / 1 min per user
  - [ ] Return 429 dengan Retry-After header
  - [ ] Unit tests verify limit enforcement

#### TASK-233: Implement Tool Run Timeout Enforcement
- **ID:** TASK-233
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-210, TASK-229
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] Set context timeout 5 seconds di execution engine
  - [ ] Return error "Tool execution timeout" jika > 5s
  - [ ] Test dengan artificial delay di simulator
  - [ ] Unit tests

---

### 2.6 Integration Testing

#### TASK-234: Integration Test - Nmap End-to-End
- **ID:** TASK-234
- **Priority:** P1
- **Status:** ⬜
- **Dependencies:** TASK-215, TASK-229
- **Estimate:** 1.5h
- **Acceptance Criteria:**
  - [ ] Create test user, mission, scenario
  - [ ] Call POST /tools/run dengan "nmap -sV 10.10.10.5"
  - [ ] Assert output contains open ports dari scenario
  - [ ] Assert ToolRun logged di database
  - [ ] Assert tool mastery usage_count incremented
  - [ ] Cleanup test data

#### TASK-235: Integration Test - Whois End-to-End
- **ID:** TASK-235
- **Priority:** P1
- **Status:** ⬜
- **Dependencies:** TASK-218, TASK-229
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] Call POST /tools/run dengan "whois example.com"
  - [ ] Assert output contains domain info dari scenario
  - [ ] Assert ToolRun logged
  - [ ] Cleanup

#### TASK-236: Integration Test - Nikto End-to-End
- **ID:** TASK-236
- **Priority:** P1
- **Status:** ⬜
- **Dependencies:** TASK-221, TASK-229
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] Call POST /tools/run dengan "nikto -h http://target.com"
  - [ ] Assert output contains vulnerabilities dari scenario
  - [ ] Assert ToolRun logged
  - [ ] Cleanup

#### TASK-237: Integration Test - Tool Locked Error
- **ID:** TASK-237
- **Priority:** P1
- **Status:** ⬜
- **Dependencies:** TASK-229
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] Create user dengan level 1
  - [ ] Attempt run locked tool (e.g., Metasploit level 5)
  - [ ] Assert 403 Forbidden error
  - [ ] Assert error message "Tool locked: requires level 5"

#### TASK-238: Integration Test - Invalid Args Error
- **ID:** TASK-238
- **Priority:** P1
- **Status:** ⬜
- **Dependencies:** TASK-205, TASK-229
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] Call POST /tools/run dengan invalid flag "nmap --invalid-flag"
  - [ ] Assert 400 Bad Request error
  - [ ] Assert error message describes invalid flag

#### TASK-239: Integration Test - Timeout Enforcement
- **ID:** TASK-239
- **Priority:** P1
- **Status:** ⬜
- **Dependencies:** TASK-233
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] Create mock simulator dengan 6 second delay
  - [ ] Call POST /tools/run
  - [ ] Assert 500 error dengan "timeout" message
  - [ ] Assert execution stopped after 5 seconds

---

### 2.7 Phase 2 Verification

#### TASK-240: Phase 2 Smoke Test
- **ID:** TASK-240
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** All Phase 2 tasks
- **Estimate:** 1.5h
- **Acceptance Criteria:**
  - [ ] 3 tools (Nmap, Whois, Nikto) bisa dijalankan via API
  - [ ] Input sanitization work (test dengan malicious input → rejected)
  - [ ] Output format match tool asli (manual verification)
  - [ ] Tool run timeout after 5 seconds (test dengan mock delay)
  - [ ] ToolRun logged di database dengan input_args & output_result
  - [ ] Tool mastery usage_count incremented setiap run
  - [ ] Rate limiting work (21st request dalam 1 menit → 429)
  - [ ] Locked tool return 403 error

#### TASK-241: Update CHANGELOG
- **ID:** TASK-241
- **Priority:** P1
- **Status:** ⬜
- **Dependencies:** TASK-240
- **Estimate:** 0.5h
- **Acceptance Criteria:**
  - [ ] CHANGELOG.md updated dengan Phase 2 features
  - [ ] List: Command parser, input sanitization, 3 tools (Nmap, Whois, Nikto), tool execution engine, tool mastery tracking

---

**Phase 2 Total Estimate:** ~60 hours (~2 weeks untuk 1 developer)

---

## Phase 3: Mission System (Week 6-7)

### 3.1 Backend - Domain Layer

#### TASK-301: Define Mission Entity
- **ID:** TASK-301
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-032
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] File: `internal/domain/mission.go`
  - [ ] Mission struct dengan semua fields dari database
  - [ ] ScenarioConfig embedded struct (dari TASK-202)
  - [ ] ObjectiveConfig embedded struct
  - [ ] Validation methods
  - [ ] Unit tests

#### TASK-302: Define DailyMission Entity
- **ID:** TASK-302
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-301
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] File: `internal/domain/daily_mission.go`
  - [ ] DailyMission struct dengan status, abandoned_at, cooldown_until
  - [ ] Status enum (not_started, in_progress, completed, failed, abandoned, expired)
  - [ ] IsExpired() method checks assigned_date + 24h
  - [ ] CanAbandon() method checks cooldown
  - [ ] Unit tests

#### TASK-303: Define Objective Evaluator Interface
- **ID:** TASK-303
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-032
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] File: `internal/simulation/grading/evaluator.go`
  - [ ] ObjectiveEvaluator interface
  - [ ] Evaluate(answers, expected, toolRuns) returns (score, feedback, error)
  - [ ] ScoreResult struct (base_score, bonus_xp, total_xp, passed, feedback)
  - [ ] EvaluatorRegistry untuk register evaluators per type

---

### 3.2 Backend - Repository Implementation

#### TASK-304: Implement Mission Repository
- **ID:** TASK-304
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-301, TASK-024
- **Estimate:** 2h
- **Acceptance Criteria:**
  - [ ] File: `internal/repository/postgres/mission_repository.go`
  - [ ] Implements MissionRepository interface
  - [ ] GetByID(missionID) returns mission
  - [ ] FindEligible(userLevel, category, difficulty) returns missions pool
  - [ ] ListByCategory(category) returns missions
  - [ ] JSONB handling untuk scenario_config & objective_config
  - [ ] Unit tests

#### TASK-305: Implement DailyMission Repository
- **ID:** TASK-305
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-302, TASK-024
- **Estimate:** 2h
- **Acceptance Criteria:**
  - [ ] File: `internal/repository/postgres/daily_mission_repository.go`
  - [ ] Create(dailyMission) generates daily missions
  - [ ] GetUserDailyMissions(userID, date) returns 5 missions untuk hari tsb
  - [ ] Update(dailyMission) updates status
  - [ ] GetHistory(userID, days) returns missions dalam N hari terakhir
  - [ ] GetByID(dailyMissionID) returns single daily mission
  - [ ] Unit tests

#### TASK-306: Implement MissionTools Junction Repository
- **ID:** TASK-306
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-024
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] File: `internal/repository/postgres/mission_tools_repository.go`
  - [ ] GetToolsForMission(missionID) returns allowed tools
  - [ ] IsToolAllowed(missionID, toolSlug) checks junction table
  - [ ] Unit tests

---

### 3.3 Backend - Mission Generation Service

#### TASK-307: Implement Mission Pool Precomputation
- **ID:** TASK-307
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-304
- **Estimate:** 2h
- **Acceptance Criteria:**
  - [ ] File: `internal/usecase/mission_generation_service.go`
  - [ ] PrecomputePools() groups missions by category & difficulty
  - [ ] Store pools di Redis (key: `mission_pool:{category}:{difficulty}`)
  - [ ] TTL: 24 hours
  - [ ] Background job atau on-demand trigger
  - [ ] Unit tests dengan mock Redis

#### TASK-308: Implement User Mission History Tracker
- **ID:** TASK-308
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-305
- **Estimate:** 1.5h
- **Acceptance Criteria:**
  - [ ] GetUserHistory(userID, days) returns mission IDs completed dalam N hari
  - [ ] Store recent history di Redis (key: `user_history:{userID}`)
  - [ ] TTL: 7 days
  - [ ] Fallback ke database jika cache miss
  - [ ] Unit tests

#### TASK-309: Implement Weakest Category Detection
- **ID:** TASK-309
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-305
- **Estimate:** 1.5h
- **Acceptance Criteria:**
  - [ ] CalculateWeakestCategories(userID) analyzes last 7 days
  - [ ] Count completed missions per category
  - [ ] Return 2 categories dengan lowest completion count
  - [ ] Handle tie (random selection)
  - [ ] Unit tests dengan mock data

#### TASK-310: Implement Daily Mission Selection Algorithm
- **ID:** TASK-310
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-307, TASK-308, TASK-309
- **Estimate:** 2h
- **Acceptance Criteria:**
  - [ ] GenerateDailyMissions(userID, date) implements algorithm per `SDD.md §7.1`
  - [ ] Select 2 missions dari weakest categories
  - [ ] Select 2 random missions dari mixed pool
  - [ ] Select 1 challenge mission (difficulty > user avg)
  - [ ] Filter out missions dari history (last 7 days)
  - [ ] Ensure 5 unique missions
  - [ ] Unit tests dengan various scenarios

#### TASK-311: Implement Daily Mission Cache
- **ID:** TASK-311
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-310
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] Cache daily missions di Redis (key: `daily:{userID}:{date}`)
  - [ ] TTL: 24 hours
  - [ ] GetOrGenerateDailyMissions checks cache first
  - [ ] Invalidate cache saat user submit mission (jika ada perubahan kategori)
  - [ ] Unit tests

---

### 3.4 Backend - Objective Grading Engine

#### TASK-312: Implement Base Grading Logic
- **ID:** TASK-312
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-303
- **Estimate:** 2h
- **Acceptance Criteria:**
  - [ ] File: `internal/simulation/grading/base_grader.go`
  - [ ] CalculateBaseScore(correct, total) returns percentage
  - [ ] CalculateBonusXP checks multipliers (streak, first-try, mastery, speed)
  - [ ] GenerateFeedback(correct, incorrect) returns string
  - [ ] Unit tests

#### TASK-313: Implement Identify Vulnerabilities Evaluator
- **ID:** TASK-313
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-312
- **Estimate:** 2h
- **Acceptance Criteria:**
  - [ ] File: `internal/simulation/grading/identify_vulnerabilities_evaluator.go`
  - [ ] Implements ObjectiveEvaluator interface
  - [ ] Parse user answers (array of vulnerability IDs atau CVEs)
  - [ ] Compare dengan expected vulnerabilities dari objective_config
  - [ ] Partial credit (1 point per correct vulnerability)
  - [ ] Calculate score percentage (correct / total)
  - [ ] Generate feedback (found X/Y vulnerabilities)
  - [ ] Unit tests dengan various answer combinations

#### TASK-314: Implement Exploit Target Evaluator
- **ID:** TASK-314
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-312
- **Estimate:** 2h
- **Acceptance Criteria:**
  - [ ] File: `internal/simulation/grading/exploit_target_evaluator.go`
  - [ ] Parse user answers (flag, compromised host, method used)
  - [ ] Check flag match (exact string comparison)
  - [ ] Check host match
  - [ ] Check method match (optional, bonus points)
  - [ ] Full credit jika flag correct, 0 jika wrong
  - [ ] Generate feedback
  - [ ] Unit tests

#### TASK-315: Implement Analyze Traffic Evaluator
- **ID:** TASK-315
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-312
- **Estimate:** 2h
- **Acceptance Criteria:**
  - [ ] File: `internal/simulation/grading/analyze_traffic_evaluator.go`
  - [ ] Parse user answers (attack type, source IP, target port)
  - [ ] Compare dengan expected dari objective_config
  - [ ] Partial credit (1 point per correct field)
  - [ ] Generate feedback
  - [ ] Unit tests

#### TASK-316: Implement Streak Bonus Calculator
- **ID:** TASK-316
- **Priority:** P1
- **Status:** ⬜
- **Dependencies:** TASK-305
- **Estimate:** 1.5h
- **Acceptance Criteria:**
  - [ ] CalculateStreak(userID) counts consecutive days dengan completed mission
  - [ ] Streak resets jika gap > 1 day
  - [ ] Return streak count
  - [ ] Bonus: +5% XP per day (max +50% at 10 days)
  - [ ] Unit tests

#### TASK-317: Implement First-Try Bonus Checker
- **ID:** TASK-317
- **Priority:** P1
- **Status:** ⬜
- **Dependencies:** TASK-305
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] IsFirstTry(dailyMissionID) checks submit_count == 1
  - [ ] Return +20% XP jika true
  - [ ] Unit tests

#### TASK-318: Implement Mastery Bonus Calculator
- **ID:** TASK-318
- **Priority:** P1
- **Status:** ⬜
- **Dependencies:** TASK-224
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] CalculateMasteryBonus(userID, toolsUsed) aggregates mastery levels
  - [ ] +5% XP per mastery level per tool
  - [ ] Average jika multiple tools used
  - [ ] Unit tests

#### TASK-319: Implement Speed Bonus Calculator
- **ID:** TASK-319
- **Priority:** P2
- **Status:** ⬜
- **Dependencies:** TASK-302
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] CalculateSpeedBonus(completionTime, estimatedTime) compares time
  - [ ] +10% XP jika completed < 50% estimated time
  - [ ] +5% XP jika completed < 75% estimated time
  - [ ] Unit tests

---

### 3.5 Backend - Mission Service

#### TASK-320: Implement Mission Service - Get Daily Missions
- **ID:** TASK-320
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-311
- **Estimate:** 1.5h
- **Acceptance Criteria:**
  - [ ] File: `internal/usecase/mission_service.go`
  - [ ] GetDailyMissions(userID, date) lazy generation jika belum ada
  - [ ] Check cache first
  - [ ] Generate jika cache miss
  - [ ] Mark expired missions (assigned_date + 24h < now)
  - [ ] Return 5 missions dengan status
  - [ ] Unit tests

#### TASK-321: Implement Mission Service - Start Mission
- **ID:** TASK-321
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-305
- **Estimate:** 1.5h
- **Acceptance Criteria:**
  - [ ] StartMission(userID, dailyMissionID) validates ownership
  - [ ] Check status not already started/completed
  - [ ] Check not expired
  - [ ] Update status ke in_progress
  - [ ] Set started_at timestamp
  - [ ] Return updated daily mission
  - [ ] Unit tests

#### TASK-322: Implement Mission Service - Submit Mission
- **ID:** TASK-322
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-313, TASK-314, TASK-315, TASK-316, TASK-317, TASK-318, TASK-319
- **Estimate:** 2.5h
- **Acceptance Criteria:**
  - [ ] SubmitMission(userID, dailyMissionID, answers) orchestrates grading
  - [ ] Validate ownership & status in_progress
  - [ ] Load objective config
  - [ ] Get appropriate evaluator from registry
  - [ ] Call evaluator.Evaluate
  - [ ] Calculate bonus XP (streak, first-try, mastery, speed)
  - [ ] Award total XP ke user
  - [ ] Check level-up
  - [ ] Check tool unlocks (call ToolService.CheckNewUnlocks)
  - [ ] Update daily mission status (completed/failed)
  - [ ] Increment submit_count
  - [ ] Return result (score, XP, level-up, new tools)
  - [ ] Unit tests dengan various scenarios

#### TASK-323: Implement Mission Service - Abandon Mission
- **ID:** TASK-323
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-305
- **Estimate:** 1.5h
- **Acceptance Criteria:**
  - [ ] AbandonMission(userID, dailyMissionID) validates ownership
  - [ ] Check status in_progress
  - [ ] Check not already abandoned
  - [ ] Set status ke abandoned
  - [ ] Set abandoned_at timestamp
  - [ ] Set cooldown_until (30 minutes)
  - [ ] Return updated daily mission
  - [ ] Unit tests

#### TASK-324: Implement Mission Service - Get Mission Detail
- **ID:** TASK-324
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-304, TASK-306
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] GetMissionDetail(missionID) returns mission dengan scenario & objectives
  - [ ] Include allowed tools list
  - [ ] Redact sensitive scenario data (jangan expose vulnerabilities/flags di briefing)
  - [ ] Return only hint/description
  - [ ] Unit tests

#### TASK-325: Implement Mission Service - Browse Missions
- **ID:** TASK-325
- **Priority:** P1
- **Status:** ⬜
- **Dependencies:** TASK-304
- **Estimate:** 1.5h
- **Acceptance Criteria:**
  - [ ] BrowseMissions(userID, filter) lists all missions
  - [ ] Filter by category, difficulty, unlock status
  - [ ] Show locked/unlocked based on user level
  - [ ] Pagination support (limit, offset)
  - [ ] Unit tests

---

### 3.6 Backend - Mission API Handlers

#### TASK-326: Implement Get Daily Missions Handler
- **ID:** TASK-326
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-320, TASK-026
- **Estimate:** 1.5h
- **Acceptance Criteria:**
  - [ ] File: `internal/handler/mission_handler.go`
  - [ ] GET /api/v1/missions/daily
  - [ ] Requires auth (user_id dari context)
  - [ ] Optional query param: date (default: today di user timezone)
  - [ ] Call missionService.GetDailyMissions
  - [ ] Return 200 dengan array 5 missions
  - [ ] Integration test

#### TASK-327: Implement Get Daily Mission Detail Handler
- **ID:** TASK-327
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-324, TASK-026
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] GET /api/v1/missions/daily/:id
  - [ ] Requires auth
  - [ ] Validate ownership (daily mission belongs to user)
  - [ ] Return mission detail dengan briefing, objectives hint, allowed tools
  - [ ] Do NOT expose scenario vulnerabilities/flags
  - [ ] Integration test

#### TASK-328: Implement Start Mission Handler
- **ID:** TASK-328
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-321, TASK-026
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] POST /api/v1/missions/daily/:id/start
  - [ ] Requires auth
  - [ ] Validate ownership
  - [ ] Call missionService.StartMission
  - [ ] Return 200 dengan updated daily mission
  - [ ] Handle errors (already started, expired)
  - [ ] Integration test

#### TASK-329: Implement Submit Mission Handler
- **ID:** TASK-329
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-322, TASK-026
- **Estimate:** 2h
- **Acceptance Criteria:**
  - [ ] POST /api/v1/missions/daily/:id/submit
  - [ ] Requires auth
  - [ ] Parse JSON body (answers JSONB)
  - [ ] Validate input (answers structure based on objective type)
  - [ ] Call missionService.SubmitMission
  - [ ] Return 200 dengan result (score, XP, level-up, new tools, feedback)
  - [ ] Handle errors (not started, already completed)
  - [ ] Integration test

#### TASK-330: Implement Abandon Mission Handler
- **ID:** TASK-330
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-323, TASK-026
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] PATCH /api/v1/missions/daily/:id/abandon
  - [ ] Requires auth
  - [ ] Call missionService.AbandonMission
  - [ ] Return 200 dengan cooldown_until timestamp
  - [ ] Handle errors (not started, already completed)
  - [ ] Integration test

#### TASK-331: Implement Browse Missions Handler
- **ID:** TASK-331
- **Priority:** P1
- **Status:** ⬜
- **Dependencies:** TASK-325, TASK-026
- **Estimate:** 1.5h
- **Acceptance Criteria:**
  - [ ] GET /api/v1/missions/browse
  - [ ] Requires auth
  - [ ] Query params: category, difficulty, page, limit
  - [ ] Call missionService.BrowseMissions
  - [ ] Return paginated missions list
  - [ ] Integration test

#### TASK-332: Implement Rate Limiting untuk Submit
- **ID:** TASK-332
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-029, TASK-329
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] /missions/daily/:id/submit: 5 req / 1 min per user
  - [ ] Return 429 dengan Retry-After header
  - [ ] Unit tests verify limit enforcement

---

### 3.7 Backend - Seed Mission Data

#### TASK-333: Create Mission Seed Script
- **ID:** TASK-333
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-304
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] File: `backend/scripts/seed_missions.go`
  - [ ] Read missions dari JSON file atau code
  - [ ] Insert missions ke database
  - [ ] Insert mission_tools associations
  - [ ] Idempotent (check existing before insert)
  - [ ] Test dengan `go run scripts/seed_missions.go`

#### TASK-334: Seed Mission 1-5 (Reconnaissance)
- **ID:** TASK-334
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-333
- **Estimate:** 2.5h
- **Acceptance Criteria:**
  - [ ] 5 missions category reconnaissance
  - [ ] Difficulty: 2 easy, 2 medium, 1 hard
  - [ ] Scenario configs dengan fictional hosts, ports, services
  - [ ] Objective configs (identify vulnerabilities)
  - [ ] Allowed tools: Nmap, Whois, Nikto
  - [ ] XP rewards: 50-150

#### TASK-335: Seed Mission 6-10 (Web Scanning)
- **ID:** TASK-335
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-333
- **Estimate:** 2.5h
- **Acceptance Criteria:**
  - [ ] 5 missions category web_scanning
  - [ ] Difficulty: 2 easy, 2 medium, 1 hard
  - [ ] Scenario configs dengan web vulnerabilities (XSS, SQL injection, directory listing)
  - [ ] Objective configs (identify vulnerabilities)
  - [ ] Allowed tools: Nikto, (future: SQLMap, OWASP ZAP, Gobuster)
  - [ ] XP rewards: 75-200

#### TASK-336: Seed Mission 11-15 (Exploitation)
- **ID:** TASK-336
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-333
- **Estimate:** 2.5h
- **Acceptance Criteria:**
  - [ ] 5 missions category exploitation
  - [ ] Difficulty: 1 easy, 2 medium, 2 hard
  - [ ] Scenario configs dengan exploitable vulnerabilities
  - [ ] Objective configs (exploit target, find flag)
  - [ ] Allowed tools: (future: Metasploit, Hydra)
  - [ ] XP rewards: 100-300
  - [ ] Note: Untuk MVP, mission ini bisa simplified (objective: identify exploit path, bukan execute exploit)

---

### 3.8 Frontend - Mission Store & API

#### TASK-337: Implement Mission Store (Zustand)
- **ID:** TASK-337
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-039
- **Estimate:** 1.5h
- **Acceptance Criteria:**
  - [ ] File: `src/shared/store/mission-store.ts`
  - [ ] State: dailyMissions, currentMission, submitting, loading
  - [ ] Actions: fetchDaily, startMission, submitMission, abandonMission
  - [ ] TypeScript types
  - [ ] Error handling

#### TASK-338: Implement Mission API Client
- **ID:** TASK-338
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-038, TASK-337
- **Estimate:** 2h
- **Acceptance Criteria:**
  - [ ] File: `src/shared/lib/api/missions.ts`
  - [ ] Functions: getDailyMissions, getMissionDetail, startMission, submitMission, abandonMission
  - [ ] TypeScript types untuk request/response
  - [ ] Call mission store actions on success
  - [ ] Handle errors

---

### 3.9 Frontend - Mission Board UI

#### TASK-339: Create Mission Board Page
- **ID:** TASK-339
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-037
- **Estimate:** 2h
- **Acceptance Criteria:**
  - [ ] Page: `app/(game)/missions/page.tsx`
  - [ ] Layout: grid 5 mission cards
  - [ ] Show loading state saat fetch
  - [ ] Show empty state jika no missions
  - [ ] Responsive (stack di mobile)

#### TASK-340: Create MissionCard Component
- **ID:** TASK-340
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-040
- **Estimate:** 2h
- **Acceptance Criteria:**
  - [ ] Component: `src/features/missions/components/MissionCard.tsx`
  - [ ] Show: title, category badge, difficulty stars, XP reward, status badge
  - [ ] Status colors: not_started (gray), in_progress (blue), completed (green), failed (red), abandoned (orange)
  - [ ] Click → open detail modal
  - [ ] Hover effect per design system
  - [ ] Props: mission, onClick
  - [ ] TypeScript types

#### TASK-341: Create MissionDetailModal Component
- **ID:** TASK-341
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-040, TASK-340
- **Estimate:** 2.5h
- **Acceptance Criteria:**
  - [ ] Component: `src/features/missions/components/MissionDetailModal.tsx`
  - [ ] Show: briefing, objectives hint, allowed tools list, estimated time, XP reward
  - [ ] Start button (enabled jika status not_started)
  - [ ] Submit button (enabled jika status in_progress)
  - [ ] Abandon button (enabled jika in_progress, show cooldown warning)
  - [ ] Close button
  - [ ] Modal overlay dengan backdrop blur
  - [ ] Props: mission, onClose, onStart, onSubmit, onAbandon

#### TASK-342: Create MissionSubmitForm Component
- **ID:** TASK-342
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-040
- **Estimate:** 2h
- **Acceptance Criteria:**
  - [ ] Component: `src/features/missions/components/MissionSubmitForm.tsx`
  - [ ] Dynamic form based on objective type
  - [ ] Type identify_vulnerabilities: checkbox list atau text input (comma separated)
  - [ ] Type exploit_target: text input (flag), dropdown (host), text input (method)
  - [ ] Type analyze_traffic: dropdown (attack type), text input (source IP), number input (port)
  - [ ] Validation (required fields)
  - [ ] Submit button dengan loading state
  - [ ] Props: objectiveType, onSubmit

#### TASK-343: Create MissionResultModal Component
- **ID:** TASK-343
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-040
- **Estimate:** 2h
- **Acceptance Criteria:**
  - [ ] Component: `src/features/missions/components/MissionResultModal.tsx`
  - [ ] Show: passed/failed status, score percentage, XP breakdown (base + bonuses)
  - [ ] Show feedback text
  - [ ] Show level-up notification jika level up
  - [ ] Show newly unlocked tools jika ada
  - [ ] Confetti animation jika passed & level-up
  - [ ] Close button
  - [ ] Props: result, onClose

#### TASK-344: Implement Mission Board Logic
- **ID:** TASK-344
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-339, TASK-337, TASK-338
- **Estimate:** 2h
- **Acceptance Criteria:**
  - [ ] Fetch daily missions on page load
  - [ ] Handle loading state
  - [ ] Handle error state (toast notification)
  - [ ] Open detail modal on card click
  - [ ] Pass mission data ke modal

#### TASK-345: Implement Start Mission Flow
- **ID:** TASK-345
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-341, TASK-338
- **Estimate:** 1.5h
- **Acceptance Criteria:**
  - [ ] Call startMission API from modal
  - [ ] Update mission status di store
  - [ ] Show loading state on button
  - [ ] Handle errors (toast notification)
  - [ ] Close modal after success atau keep open untuk show submit form
  - [ ] Test: click start → mission status changes to in_progress

#### TASK-346: Implement Submit Mission Flow
- **ID:** TASK-346
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-342, TASK-343, TASK-338
- **Estimate:** 2h
- **Acceptance Criteria:**
  - [ ] Show submit form di detail modal jika status in_progress
  - [ ] Call submitMission API dengan answers
  - [ ] Show loading state
  - [ ] Handle errors (validation, network)
  - [ ] Open result modal dengan result data
  - [ ] Update mission status di store (completed/failed)
  - [ ] Update user XP & level di store jika level-up
  - [ ] Test: submit correct answer → passed, submit wrong → failed

#### TASK-347: Implement Abandon Mission Flow
- **ID:** TASK-347
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-341, TASK-338
- **Estimate:** 1.5h
- **Acceptance Criteria:**
  - [ ] Show abandon button di detail modal
  - [ ] Show confirmation dialog dengan cooldown warning
  - [ ] Call abandonMission API
  - [ ] Update mission status di store (abandoned)
  - [ ] Show toast dengan cooldown_until time
  - [ ] Close modal
  - [ ] Test: abandon mission → status changes, cooldown enforced

---

### 3.10 Integration Testing

#### TASK-348: Integration Test - Daily Mission Generation
- **ID:** TASK-348
- **Priority:** P1
- **Status:** ⬜
- **Dependencies:** TASK-310, TASK-326
- **Estimate:** 1.5h
- **Acceptance Criteria:**
  - [ ] Create user, seed missions pool
  - [ ] Call GET /missions/daily
  - [ ] Assert: returns 5 missions
  - [ ] Assert: missions match algorithm (2 weakest, 2 random, 1 challenge)
  - [ ] Call again → assert same missions (cached)
  - [ ] Cleanup

#### TASK-349: Integration Test - Start Mission
- **ID:** TASK-349
- **Priority:** P1
- **Status:** ⬜
- **Dependencies:** TASK-328
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] Generate daily missions untuk user
  - [ ] Call POST /missions/daily/:id/start
  - [ ] Assert: status changed to in_progress
  - [ ] Assert: started_at timestamp set
  - [ ] Call start again → assert error (already started)
  - [ ] Cleanup

#### TASK-350: Integration Test - Submit Mission (Correct Answer)
- **ID:** TASK-350
- **Priority:** P1
- **Status:** ⬜
- **Dependencies:** TASK-329
- **Estimate:** 1.5h
- **Acceptance Criteria:**
  - [ ] Start mission, load objective_config
  - [ ] Submit dengan correct answer
  - [ ] Assert: status completed, score 100%, XP awarded
  - [ ] Assert: user XP increased di database
  - [ ] Assert: feedback positive
  - [ ] Cleanup

#### TASK-351: Integration Test - Submit Mission (Wrong Answer)
- **ID:** TASK-351
- **Priority:** P1
- **Status:** ⬜
- **Dependencies:** TASK-329
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] Start mission
  - [ ] Submit dengan wrong answer
  - [ ] Assert: status failed, score 0%, no XP awarded
  - [ ] Assert: feedback negative
  - [ ] Cleanup

#### TASK-352: Integration Test - Abandon Mission
- **ID:** TASK-352
- **Priority:** P1
- **Status:** ⬜
- **Dependencies:** TASK-330
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] Start mission
  - [ ] Call PATCH /missions/daily/:id/abandon
  - [ ] Assert: status abandoned, cooldown_until set (+30 min)
  - [ ] Attempt start another mission immediately → assert allowed (cooldown per mission, not global)
  - [ ] Cleanup

#### TASK-353: Integration Test - Mission Expiry
- **ID:** TASK-353
- **Priority:** P2
- **Status:** ⬜
- **Dependencies:** TASK-320
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] Generate daily missions dengan assigned_date kemarin
  - [ ] Call GET /missions/daily today
  - [ ] Assert: yesterday's missions marked expired
  - [ ] Assert: new missions generated untuk today
  - [ ] Cleanup

#### TASK-354: E2E Test - Full Mission Journey (Playwright)
- **ID:** TASK-354
- **Priority:** P1
- **Status:** ⬜
- **Dependencies:** TASK-346
- **Estimate:** 2h
- **Acceptance Criteria:**
  - [ ] Login user
  - [ ] Navigate to /missions
  - [ ] Assert: 5 mission cards displayed
  - [ ] Click mission card → modal opens
  - [ ] Click start button → status changes
  - [ ] Run tools di terminal (separate flow)
  - [ ] Submit mission dengan correct answer
  - [ ] Assert: result modal shows passed, XP awarded
  - [ ] Assert: mission card status completed
  - [ ] Cleanup

---

### 3.11 Phase 3 Verification

#### TASK-355: Phase 3 Smoke Test
- **ID:** TASK-355
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** All Phase 3 tasks
- **Estimate:** 2h
- **Acceptance Criteria:**
  - [ ] User bisa lihat 5 daily missions (generated per algorithm)
  - [ ] Missions reset setiap hari di user timezone
  - [ ] User bisa start mission → status changes
  - [ ] User bisa submit mission dengan correct answer → passed, XP awarded
  - [ ] User bisa submit dengan wrong answer → failed/partial credit
  - [ ] Level-up detected saat XP >= required XP
  - [ ] New tools unlocked saat level-up (verify dengan prerequisite check)
  - [ ] User bisa abandon mission → cooldown 30 min enforced
  - [ ] Mission history work (avoid repeat dalam 7 days)
  - [ ] Bonus XP calculated correctly (streak, first-try, mastery, speed)
  - [ ] 15 missions available di database (seed data)
  - [ ] Rate limiting work (6th submit dalam 1 menit → 429)

#### TASK-356: Update CHANGELOG
- **ID:** TASK-356
- **Priority:** P1
- **Status:** ⬜
- **Dependencies:** TASK-355
- **Estimate:** 0.5h
- **Acceptance Criteria:**
  - [ ] CHANGELOG.md updated dengan Phase 3 features
  - [ ] List: Daily mission generation, mission start/submit/abandon, objective grading (3 types), bonus XP system, 15 seed missions, mission board UI

---

**Phase 3 Total Estimate:** ~80 hours (~2.5 weeks untuk 1 developer)

---
---

## Phase 4: Terminal UI (Week 8-9)

### 4.1 Frontend - Terminal Store

#### TASK-401: Implement Terminal Store (Zustand)
- **ID:** TASK-401
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-039
- **Estimate:** 1.5h
- **Acceptance Criteria:**
  - [ ] File: `src/shared/store/terminal-store.ts`
  - [ ] State: history (array of commands), output (current), isOpen, currentMissionID, allowedTools
  - [ ] Actions: openTerminal, closeTerminal, runCommand, addToHistory, clearTerminal
  - [ ] Persist history ke localStorage (last 50 commands)
  - [ ] TypeScript types

#### TASK-402: Implement Terminal Output Manager
- **ID:** TASK-402
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-401
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] File: `src/shared/store/terminal-output-manager.ts`
  - [ ] Handle output streaming (typing effect)
  - [ ] Queue outputs jika multiple commands
  - [ ] State: current output, isTyping, typingSpeed
  - [ ] Actions: startTyping, skipTyping, finishTyping

#### TASK-403: Implement Command History Navigator
- **ID:** TASK-403
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-401
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] File: `src/features/terminal/hooks/useCommandHistory.ts`
  - [ ] Hook: useCommandHistory() manages up/down arrow navigation
  - [ ] State: historyIndex, current command
  - [ ] Functions: navigateUp, navigateDown, addCommand
  - [ ] Return current command from history

---

### 4.2 Frontend - Terminal Components

#### TASK-404: Create Terminal Container Component
- **ID:** TASK-404
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-040
- **Estimate:** 2h
- **Acceptance Criteria:**
  - [ ] Component: `src/features/terminal/components/Terminal.tsx`
  - [ ] Full-screen overlay (position: fixed, z-index high)
  - [ ] Background: Terminal BG `#0B0F14`, backdrop blur
  - [ ] Layout: header, output area, input area
  - [ ] Show/hide based on terminal store isOpen
  - [ ] ESC key closes terminal
  - [ ] Props: missionID, allowedTools

#### TASK-405: Create TerminalHeader Component
- **ID:** TASK-405
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-040
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] Component: `src/features/terminal/components/TerminalHeader.tsx`
  - [ ] Show: mission title, close button, minimize button (optional)
  - [ ] Style: header bar dengan border bottom
  - [ ] Close button (X icon) → close terminal
  - [ ] Props: missionTitle, onClose

#### TASK-406: Create TerminalOutput Component
- **ID:** TASK-406
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-040, TASK-402
- **Estimate:** 2h
- **Acceptance Criteria:**
  - [ ] Component: `src/features/terminal/components/TerminalOutput.tsx`
  - [ ] Scrollable area (overflow-y: auto)
  - [ ] Monospace font: JetBrains Mono
  - [ ] Text color: Neon Green `#39FF88`
  - [ ] Display command prompt (`user@cyberintern:~$`)
  - [ ] Display output dengan typing effect (300-800ms)
  - [ ] Click anywhere → skip typing effect
  - [ ] Auto-scroll ke bottom saat new output
  - [ ] Props: outputs array, isTyping

#### TASK-407: Create TerminalPrompt Component
- **ID:** TASK-407
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-040, TASK-403
- **Estimate:** 2h
- **Acceptance Criteria:**
  - [ ] Component: `src/features/terminal/components/TerminalPrompt.tsx`
  - [ ] Input bar dengan prompt (`user@cyberintern:~$`)
  - [ ] Text input dengan focus trap (always focused saat terminal open)
  - [ ] Enter key → submit command
  - [ ] Up/down arrow → navigate history
  - [ ] Tab key → autocomplete tool name (show dropdown)
  - [ ] Ctrl+L → clear terminal
  - [ ] Props: onSubmit, allowedTools

#### TASK-408: Create TerminalHintPanel Component
- **ID:** TASK-408
- **Priority:** P1
- **Status:** ⬜
- **Dependencies:** TASK-040
- **Estimate:** 1.5h
- **Acceptance Criteria:**
  - [ ] Component: `src/features/terminal/components/TerminalHintPanel.tsx`
  - [ ] Collapsible panel (button toggle)
  - [ ] Show allowed tools list dengan icons
  - [ ] Show example commands untuk tiap tool
  - [ ] Style: side panel atau bottom panel
  - [ ] Props: allowedTools array

#### TASK-409: Create AutocompleteDropdown Component
- **ID:** TASK-409
- **Priority:** P1
- **Status:** ⬜
- **Dependencies:** TASK-040
- **Estimate:** 1.5h
- **Acceptance Criteria:**
  - [ ] Component: `src/features/terminal/components/AutocompleteDropdown.tsx`
  - [ ] Position: below input prompt
  - [ ] Show suggestions based on partial input
  - [ ] Filter allowed tools by prefix
  - [ ] Keyboard navigation (up/down arrow, Enter select)
  - [ ] Close on ESC atau click outside
  - [ ] Props: input, tools, onSelect

---

### 4.3 Frontend - Terminal Features

#### TASK-410: Implement Command Execution Logic
- **ID:** TASK-410
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-407, TASK-401, TASK-338 (mission API client untuk tool run)
- **Estimate:** 2h
- **Acceptance Criteria:**
  - [ ] File: `src/features/terminal/hooks/useTerminal.ts`
  - [ ] Hook: useTerminal(missionID, allowedTools)
  - [ ] Function: executeCommand(rawCmd) calls tool run API
  - [ ] Add command ke history
  - [ ] Add output ke terminal output manager
  - [ ] Handle errors (tool locked, invalid args, timeout)
  - [ ] Return { execute, history, output, isRunning }

#### TASK-411: Implement Output Parser
- **ID:** TASK-411
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** None
- **Estimate:** 1.5h
- **Acceptance Criteria:**
  - [ ] File: `src/features/terminal/lib/output-parser.ts`
  - [ ] ParseOutput(raw) detects output type (table, list, key-value)
  - [ ] Return structured data (type, rows, columns)
  - [ ] Handle ANSI escape codes (strip atau convert ke HTML)

#### TASK-412: Implement Output Formatter
- **ID:** TASK-412
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-411
- **Estimate:** 2h
- **Acceptance Criteria:**
  - [ ] File: `src/features/terminal/lib/output-formatter.tsx`
  - [ ] FormatOutput(parsed) returns React elements
  - [ ] Table: format dengan alignment (monospace spacing)
  - [ ] Apply syntax highlighting (port numbers cyan, IPs yellow, keywords green)
  - [ ] Preserve line breaks
  - [ ] Unit tests

#### TASK-413: Implement Syntax Highlighter
- **ID:** TASK-413
- **Priority:** P1
- **Status:** ⬜
- **Dependencies:** None
- **Estimate:** 1.5h
- **Acceptance Criteria:**
  - [ ] File: `src/features/terminal/lib/syntax-highlighter.ts`
  - [ ] HighlightText(text) applies color untuk patterns
  - [ ] Patterns: IP addresses, port numbers, keywords (open, closed, vulnerable)
  - [ ] Return text dengan <span> tags colored
  - [ ] Use Tailwind classes untuk colors

#### TASK-414: Implement Typing Effect Animation
- **ID:** TASK-414
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-402, TASK-406
- **Estimate:** 2h
- **Acceptance Criteria:**
  - [ ] File: `src/features/terminal/hooks/useTypingEffect.ts`
  - [ ] Hook: useTypingEffect(fullText, speed) reveals text gradually
  - [ ] Speed: 300-800ms total duration (adaptive based on length)
  - [ ] Return: displayedText, isTyping, skipTyping
  - [ ] Click handler → skip to end
  - [ ] Smooth, tidak jittery

#### TASK-415: Implement Clear Terminal Command
- **ID:** TASK-415
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-401, TASK-407
- **Estimate:** 0.5h
- **Acceptance Criteria:**
  - [ ] Detect Ctrl+L atau command `clear`
  - [ ] Clear output array di terminal store
  - [ ] Reset scroll position ke top
  - [ ] Test: Ctrl+L → terminal cleared

#### TASK-416: Implement Copy Output Feature
- **ID:** TASK-416
- **Priority:** P2
- **Status:** ⬜
- **Dependencies:** TASK-406
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] Copy button per output block
  - [ ] Click → copy raw text ke clipboard (navigator.clipboard)
  - [ ] Show tooltip "Copied!" (2 seconds)
  - [ ] Handle errors (clipboard permission denied)

---

### 4.4 Frontend - Terminal Integration

#### TASK-417: Integrate Terminal dengan Mission Board
- **ID:** TASK-417
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-404, TASK-341
- **Estimate:** 1.5h
- **Acceptance Criteria:**
  - [ ] Add "Open Terminal" button di MissionDetailModal
  - [ ] Click → open terminal dengan missionID & allowedTools
  - [ ] Terminal overlay renders above modal (z-index)
  - [ ] Close terminal → return to modal
  - [ ] Test: start mission → open terminal → run tool

#### TASK-418: Integrate Terminal dengan 3D World (Placeholder)
- **ID:** TASK-418
- **Priority:** P2
- **Status:** ⬜
- **Dependencies:** TASK-404
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] Placeholder: button "Open Terminal" di office page
  - [ ] Click → open terminal (untuk testing, no mission context)
  - [ ] Note: Full integration dengan workstation interaction di Phase 5

---

### 4.5 Unit & Integration Testing

#### TASK-419: Unit Test - Command Parser
- **ID:** TASK-419
- **Priority:** P1
- **Status:** ⬜
- **Dependencies:** TASK-410
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] Test split command → base, flags, args
  - [ ] Test edge cases (empty input, special chars, quotes)
  - [ ] Vitest tests

#### TASK-420: Unit Test - Output Formatter
- **ID:** TASK-420
- **Priority:** P1
- **Status:** ⬜
- **Dependencies:** TASK-412
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] Test format table output
  - [ ] Test syntax highlighting
  - [ ] Test preserve line breaks
  - [ ] Vitest tests

#### TASK-421: E2E Test - Terminal Workflow (Playwright)
- **ID:** TASK-421
- **Priority:** P1
- **Status:** ⬜
- **Dependencies:** TASK-417
- **Estimate:** 2h
- **Acceptance Criteria:**
  - [ ] Login user, navigate to mission
  - [ ] Start mission, open terminal
  - [ ] Type command `nmap -sV 10.10.10.5`
  - [ ] Assert: output displayed dengan typing effect
  - [ ] Test command history (up arrow → previous command)
  - [ ] Test clear terminal (Ctrl+L)
  - [ ] Test autocomplete (Tab key)

---

### 4.6 Phase 4 Verification

#### TASK-422: Phase 4 Smoke Test
- **ID:** TASK-422
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** All Phase 4 tasks
- **Estimate:** 1.5h
- **Acceptance Criteria:**
  - [ ] Terminal bisa dibuka dari mission board
  - [ ] User bisa ketik command (e.g., `nmap -sV 10.10.10.5`)
  - [ ] Output ditampilkan dengan format correct (table, colors)
  - [ ] Typing effect smooth (300-800ms, skippable)
  - [ ] Command history work (up/down arrow)
  - [ ] Autocomplete work (Tab key shows suggestions)
  - [ ] Clear terminal work (Ctrl+L)
  - [ ] Hint panel show allowed tools + examples
  - [ ] Tool run integrate dengan backend (API call /tools/run)
  - [ ] Error handling work (tool locked, invalid args)
  - [ ] Copy output work (clipboard)

#### TASK-423: Update CHANGELOG
- **ID:** TASK-423
- **Priority:** P1
- **Status:** ⬜
- **Dependencies:** TASK-422
- **Estimate:** 0.5h
- **Acceptance Criteria:**
  - [ ] CHANGELOG.md updated dengan Phase 4 features
  - [ ] List: Terminal UI, command execution, typing effect, command history, autocomplete, syntax highlighting, output formatting

---

**Phase 4 Total Estimate:** ~35 hours (~1 week untuk 1 frontend developer)

---

## Phase 5: 3D World Basic (Week 10-11)

### 5.1 Frontend - R3F Setup

#### TASK-501: Setup React Three Fiber
- **ID:** TASK-501
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-003
- **Estimate:** 2h
- **Acceptance Criteria:**
  - [ ] Install @react-three/fiber, @react-three/drei, three
  - [ ] File: `app/(game)/office/page.tsx`
  - [ ] Canvas component dengan basic scene
  - [ ] Ambient light + directional light
  - [ ] Test: renders 3D scene without errors

#### TASK-502: Setup Camera & Controls
- **ID:** TASK-502
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-501
- **Estimate:** 2h
- **Acceptance Criteria:**
  - [ ] First-person camera (PointerLockControls)
  - [ ] WASD movement (keyboard controls)
  - [ ] Mouse look (rotate camera)
  - [ ] Click to lock pointer
  - [ ] ESC to unlock
  - [ ] Test: can move around scene

#### TASK-503: Setup Scene Optimization
- **ID:** TASK-503
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-501
- **Estimate:** 1.5h
- **Acceptance Criteria:**
  - [ ] Suspense boundary untuk lazy loading
  - [ ] Loading fallback (spinner atau skeleton)
  - [ ] Frustum culling enabled (Three.js default)
  - [ ] Stats.js integration (dev mode only)
  - [ ] Monitor FPS (display di dev overlay)

---

### 5.2 Frontend - 3D Models & Assets

#### TASK-504: Create Lobby Room Model (Placeholder)
- **ID:** TASK-504
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-501
- **Estimate:** 2h
- **Acceptance Criteria:**
  - [ ] Component: `src/features/world/components/LobbyRoom.tsx`
  - [ ] Use primitives: box untuk floor, walls, ceiling
  - [ ] Dimensions: 10x10x3 meters
  - [ ] Material: basic color, low-poly style
  - [ ] Add door opening (gap di wall)
  - [ ] Test: room renders, player inside

#### TASK-505: Create Workstation Model (Placeholder)
- **ID:** TASK-505
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-501
- **Estimate:** 1.5h
- **Acceptance Criteria:**
  - [ ] Component: `src/features/world/components/Workstation.tsx`
  - [ ] Use primitives: box desk, cylinder monitor, small boxes keyboard/mouse
  - [ ] Position: center atau corner of room
  - [ ] Material: distinct color (highlight interactable)
  - [ ] Test: workstation renders in scene

#### TASK-506: Create Player Character Model (Placeholder)
- **ID:** TASK-506
- **Priority:** P1
- **Status:** ⬜
- **Dependencies:** TASK-501
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] Component: `src/features/world/components/PlayerCharacter.tsx`
  - [ ] Use capsule primitive (body) + sphere (head)
  - [ ] Attach to camera position
  - [ ] Optional: show hands holding mouse/keyboard
  - [ ] Test: player visible in third-person view (jika ada)

#### TASK-507: Create NPC Mentor Model (Placeholder)
- **ID:** TASK-507
- **Priority:** P2
- **Status:** ⬜
- **Dependencies:** TASK-501
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] Component: `src/features/world/components/NPCMentor.tsx`
  - [ ] Use primitives: capsule body + sphere head
  - [ ] Position: near door atau mission board
  - [ ] Idle animation (optional: bobbing motion)
  - [ ] Test: NPC renders in scene

---

### 5.3 Frontend - Player Controller

#### TASK-508: Implement WASD Movement
- **ID:** TASK-508
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-502
- **Estimate:** 2h
- **Acceptance Criteria:**
  - [ ] Hook: `src/features/world/hooks/usePlayerMovement.ts`
  - [ ] Listen keyboard events (W, A, S, D)
  - [ ] Update camera position (forward, backward, strafe left/right)
  - [ ] Movement speed: 3 m/s
  - [ ] Smooth movement (frame-based delta time)
  - [ ] Test: press W → moves forward

#### TASK-509: Implement Mouse Look
- **ID:** TASK-509
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-502
- **Estimate:** 1.5h
- **Acceptance Criteria:**
  - [ ] PointerLockControls handles mouse movement
  - [ ] Rotate camera yaw (left/right) & pitch (up/down)
  - [ ] Clamp pitch (-89° to +89°, prevent flipping)
  - [ ] Sensitivity configurable (default: 0.002)
  - [ ] Test: move mouse → camera rotates

#### TASK-510: Implement Collision Detection
- **ID:** TASK-510
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-508, TASK-504
- **Estimate:** 2h
- **Acceptance Criteria:**
  - [ ] Raycasting untuk detect walls & objects
  - [ ] Prevent movement jika collision detected
  - [ ] Bounding box atau sphere collision
  - [ ] Test: walk towards wall → stops before collision

#### TASK-511: Implement Animation (Walk/Idle)
- **ID:** TASK-511
- **Priority:** P2
- **Status:** ⬜
- **Dependencies:** TASK-506, TASK-508
- **Estimate:** 2h
- **Acceptance Criteria:**
  - [ ] Detect movement state (idle, walking)
  - [ ] Simple animation: camera bob saat walking
  - [ ] Frequency: 2 Hz, amplitude: 0.05m vertical
  - [ ] Stop bob saat idle
  - [ ] Test: walk → camera bobs smoothly

---

### 5.4 Frontend - Interaction System

#### TASK-512: Implement Raycast for Interactables
- **ID:** TASK-512
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-502
- **Estimate:** 2h
- **Acceptance Criteria:**
  - [ ] Hook: `src/features/world/hooks/useInteraction.ts`
  - [ ] Raycast from camera center (crosshair position)
  - [ ] Max distance: 3 meters
  - [ ] Detect interactable objects (tagged atau specific type)
  - [ ] Return: interactable object atau null
  - [ ] Test: look at workstation → detected

#### TASK-513: Implement Hover Highlight Effect
- **ID:** TASK-513
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-512
- **Estimate:** 1.5h
- **Acceptance Criteria:**
  - [ ] Detect hover state dari raycast
  - [ ] Apply outline atau glow effect (THREE.OutlineEffect atau shader)
  - [ ] Color: Cyber Cyan `#00FFFF`
  - [ ] Remove effect saat look away
  - [ ] Test: look at workstation → glows

#### TASK-514: Implement Interaction Prompt
- **ID:** TASK-514
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-512
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] Component: `src/features/world/components/InteractionPrompt.tsx`
  - [ ] Show prompt saat hover interactable (e.g., "Press E to use workstation")
  - [ ] Position: bottom-center HUD
  - [ ] Fade in/out animation
  - [ ] Props: text, visible
  - [ ] Test: hover workstation → prompt appears

#### TASK-515: Implement Click/Press E Interaction
- **ID:** TASK-515
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-512, TASK-514
- **Estimate:** 1.5h
- **Acceptance Criteria:**
  - [ ] Listen E key press atau mouse click (saat hover)
  - [ ] Trigger interaction callback
  - [ ] Different callbacks per object type (workstation → open terminal, NPC → open dialog)
  - [ ] Test: press E at workstation → terminal opens

#### TASK-516: Implement Workstation Interaction Logic
- **ID:** TASK-516
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-515, TASK-404 (terminal)
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] OnInteract → call terminal store openTerminal
  - [ ] Pass current mission context (if in mission)
  - [ ] Test: interact workstation → terminal opens

#### TASK-517: Implement NPC Interaction Logic
- **ID:** TASK-517
- **Priority:** P2
- **Status:** ⬜
- **Dependencies:** TASK-515
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] OnInteract → open dialog modal
  - [ ] Modal show mission board atau tutorial text
  - [ ] Test: interact NPC → dialog opens

---

### 5.5 Frontend - HUD Overlay

#### TASK-518: Create HUD Container Component
- **ID:** TASK-518
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-040
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] Component: `src/features/world/components/HUD.tsx`
  - [ ] Layout: top bar, bottom bar, center (crosshair)
  - [ ] Position: fixed, z-index above canvas
  - [ ] Pointer-events: none (except interactive elements)
  - [ ] Test: HUD renders above 3D scene

#### TASK-519: Create TopBar HUD Component
- **ID:** TASK-519
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-518
- **Estimate:** 1.5h
- **Acceptance Criteria:**
  - [ ] Component: `src/features/world/components/TopBarHUD.tsx`
  - [ ] Show: avatar, username, level badge, XP bar
  - [ ] Props: user data
  - [ ] Style: semi-transparent background, glass effect
  - [ ] Test: data displayed correctly

#### TASK-520: Create Crosshair Component
- **ID:** TASK-520
- **Priority:** P1
- **Status:** ⬜
- **Dependencies:** TASK-518
- **Estimate:** 0.5h
- **Acceptance Criteria:**
  - [ ] Component: `src/features/world/components/Crosshair.tsx`
  - [ ] Simple cross (+ shape) atau dot
  - [ ] Position: center screen
  - [ ] Color: white, semi-transparent
  - [ ] Size: 10x10px
  - [ ] Test: crosshair visible in center

#### TASK-521: Create Minimap Component (Optional)
- **ID:** TASK-521
- **Priority:** P3
- **Status:** ⬜
- **Dependencies:** TASK-518
- **Estimate:** 2h
- **Acceptance Criteria:**
  - [ ] Component: `src/features/world/components/Minimap.tsx`
  - [ ] Top-down view of room
  - [ ] Player position marker (dot atau arrow)
  - [ ] Interactable objects markers
  - [ ] Position: bottom-right corner
  - [ ] Note: Optional untuk MVP, bisa skip

---

### 5.6 Frontend - Asset Loading Strategy

#### TASK-522: Implement Asset Loader
- **ID:** TASK-522
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-501
- **Estimate:** 2h
- **Acceptance Criteria:**
  - [ ] Hook: `src/features/world/hooks/useAssetLoader.ts`
  - [ ] Preload essential assets (room, workstation)
  - [ ] Loading priority: essential → deferred → lazy
  - [ ] Return loading state (percentage, loaded assets)
  - [ ] Use THREE.LoadingManager

#### TASK-523: Implement Loading Screen
- **ID:** TASK-523
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-522
- **Estimate:** 1.5h
- **Acceptance Criteria:**
  - [ ] Component: `src/features/world/components/LoadingScreen.tsx`
  - [ ] Show progress bar (percentage)
  - [ ] Show loading text (e.g., "Loading office...")
  - [ ] Fade out saat complete
  - [ ] Props: progress, assets loaded
  - [ ] Test: loading screen shows, fades out

#### TASK-524: Implement Fallback Low-Res Placeholder
- **ID:** TASK-524
- **Priority:** P1
- **Status:** ⬜
- **Dependencies:** TASK-522
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] Show low-res primitives saat 3D models loading
  - [ ] Replace dengan high-res saat loaded
  - [ ] Avoid blank screen
  - [ ] Test: refresh page → see primitives first, then models

---

### 5.7 Frontend - Performance Optimization

#### TASK-525: Implement LOD (Level of Detail)
- **ID:** TASK-525
- **Priority:** P2
- **Status:** ⬜
- **Dependencies:** TASK-504, TASK-505
- **Estimate:** 2h
- **Acceptance Criteria:**
  - [ ] Use THREE.LOD untuk objects jauh
  - [ ] 3 levels: high (< 5m), medium (5-10m), low (> 10m)
  - [ ] Test: performance improvement dengan complex scene

#### TASK-526: Verify Frustum Culling
- **ID:** TASK-526
- **Priority:** P1
- **Status:** ⬜
- **Dependencies:** TASK-503
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] Verify Three.js frustum culling enabled
  - [ ] Objects outside camera view not rendered
  - [ ] Monitor draw calls (stats.js)
  - [ ] Test: look away from objects → draw calls decrease

#### TASK-527: Monitor FPS Target
- **ID:** TASK-527
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-503
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] Target: 30 FPS minimum, 60 FPS ideal
  - [ ] Test device: mid-range desktop (e.g., GTX 1060, i5 processor)
  - [ ] Profile dengan Chrome DevTools Performance
  - [ ] Identify bottlenecks (draw calls, geometry complexity)

---

### 5.8 Frontend - Mobile Handling

#### TASK-528: Detect Mobile Device
- **ID:** TASK-528
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** None
- **Estimate:** 0.5h
- **Acceptance Criteria:**
  - [ ] Hook: `src/shared/hooks/useDeviceDetect.ts`
  - [ ] Detect mobile via user agent atau screen size
  - [ ] Return: isMobile boolean
  - [ ] Test: open di mobile → detected

#### TASK-529: Implement Mobile Fallback UI
- **ID:** TASK-529
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-528
- **Estimate:** 2h
- **Acceptance Criteria:**
  - [ ] Component: `src/features/world/components/MobileFallback.tsx`
  - [ ] Disable free-roam (no WASD, no mouse look)
  - [ ] Show tap hotspots (buttons untuk interact)
  - [ ] Hotspot positions: workstation, NPC, mission board
  - [ ] Tap hotspot → trigger interaction
  - [ ] Test: open di mobile → hotspots visible & functional

#### TASK-530: Implement Simplified Mobile Camera
- **ID:** TASK-530
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-528
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] Fixed camera angle (no mouse look)
  - [ ] Optional: swipe untuk rotate camera (limited range)
  - [ ] No WASD movement
  - [ ] Test: mobile camera stable, no drift

---

### 5.9 Integration Testing

#### TASK-531: E2E Test - 3D World Navigation (Playwright)
- **ID:** TASK-531
- **Priority:** P1
- **Status:** ⬜
- **Dependencies:** TASK-508, TASK-509
- **Estimate:** 1.5h
- **Acceptance Criteria:**
  - [ ] Login user, navigate to /office
  - [ ] Assert: 3D scene renders
  - [ ] Simulate keyboard events (W key press)
  - [ ] Assert: camera position changed (moved forward)
  - [ ] Note: Mouse look harder to test di Playwright, manual test OK

#### TASK-532: E2E Test - Workstation Interaction
- **ID:** TASK-532
- **Priority:** P1
- **Status:** ⬜
- **Dependencies:** TASK-516
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] Navigate to /office
  - [ ] Move towards workstation (simulate W key)
  - [ ] Simulate E key press
  - [ ] Assert: terminal opens
  - [ ] Close terminal → assert: back to 3D world

---

### 5.10 Phase 5 Verification

#### TASK-533: Phase 5 Smoke Test
- **ID:** TASK-533
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** All Phase 5 tasks
- **Estimate:** 2h
- **Acceptance Criteria:**
  - [ ] 3D lobby room renders di browser
  - [ ] Player bisa jalan dengan WASD + mouse look
  - [ ] Player bisa interact dengan workstation (click → open terminal)
  - [ ] Player bisa interact dengan NPC (click → open dialog/mission board)
  - [ ] Collision detection work (player tidak tembus dinding)
  - [ ] HUD show avatar, level, XP bar
  - [ ] Loading screen show saat load assets
  - [ ] FPS stabil ≥ 30 di device target (mid-range desktop)
  - [ ] Mobile: tap hotspots work (no free-roam)
  - [ ] Mobile: terminal opens dari hotspot

#### TASK-534: Update CHANGELOG
- **ID:** TASK-534
- **Priority:** P1
- **Status:** ⬜
- **Dependencies:** TASK-533
- **Estimate:** 0.5h
- **Acceptance Criteria:**
  - [ ] CHANGELOG.md updated dengan Phase 5 features
  - [ ] List: 3D lobby room, player controller (WASD + mouse look), interaction system, workstation interaction, HUD overlay, mobile tap hotspots

---

**Phase 5 Total Estimate:** ~50 hours (~1.5 weeks untuk 1 frontend developer)

---
---

## Phase 6: Progression System (Week 12)

### 6.1 Backend - XP Calculation Service

#### TASK-601: Implement XP Formula Calculator
- **ID:** TASK-601
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-032
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] File: `internal/usecase/progression_service.go`
  - [ ] CalculateXPRequired(level) implements formula `100 * (level ^ 1.5)`
  - [ ] Return XP required untuk level N
  - [ ] Unit tests (verify level 1 → 100 XP, level 2 → 282 XP, level 5 → 1118 XP)

#### TASK-602: Implement Level Calculator
- **ID:** TASK-602
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-601
- **Estimate:** 1.5h
- **Acceptance Criteria:**
  - [ ] CalculateLevel(currentXP) determines level dari total XP
  - [ ] Iterate levels sampai XP required > current XP
  - [ ] Return level & XP remaining to next
  - [ ] Unit tests (various XP amounts)

#### TASK-603: Implement Bonus XP Aggregator
- **ID:** TASK-603
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-316, TASK-317, TASK-318, TASK-319
- **Estimate:** 1.5h
- **Acceptance Criteria:**
  - [ ] CalculateTotalBonus(baseXP, bonuses) aggregates multipliers
  - [ ] Bonuses: streak, first-try, mastery, speed
  - [ ] Apply multipliers additively (base * (1 + sum of bonuses))
  - [ ] Return (total XP, breakdown map)
  - [ ] Unit tests

#### TASK-604: Implement Level-Up Detector
- **ID:** TASK-604
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-602
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] CheckLevelUp(oldXP, newXP) compares levels
  - [ ] Return (leveledUp bool, oldLevel, newLevel)
  - [ ] Handle multiple level-ups (rare case)
  - [ ] Unit tests

#### TASK-605: Update User XP & Level
- **ID:** TASK-605
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-602, TASK-604, TASK-104
- **Estimate:** 1.5h
- **Acceptance Criteria:**
  - [ ] AwardXP(userID, xp) adds XP ke user
  - [ ] Recalculate level dari new total XP
  - [ ] Update user.xp & user.level di database
  - [ ] Return (new level, leveled up bool)
  - [ ] Unit tests

---

### 6.2 Backend - Tool Mastery Service

#### TASK-606: Implement Mastery Level Calculator
- **ID:** TASK-606
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-224
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] CalculateMasteryLevel(usageCount) determines level 1-5
  - [ ] Tiers: 1-10 usage = level 1, 11-30 = level 2, 31-60 = level 3, 61-100 = level 4, 101+ = level 5
  - [ ] Return mastery level
  - [ ] Unit tests

#### TASK-607: Implement Mastery Bonus Percent Calculator
- **ID:** TASK-607
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-606
- **Estimate:** 0.5h
- **Acceptance Criteria:**
  - [ ] GetMasteryBonusPercent(masteryLevel) returns +5% per level
  - [ ] Max: +25% at level 5
  - [ ] Unit tests

#### TASK-608: Implement Tool Usage Increment
- **ID:** TASK-608
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-224
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] IncrementToolUsage(userID, toolID) called after tool run
  - [ ] Atomic increment (SQL: UPDATE ... SET usage_count = usage_count + 1)
  - [ ] Upsert jika row not exist (INSERT ON CONFLICT)
  - [ ] Unit tests

#### TASK-609: Update ToolService.RunTool Integration
- **ID:** TASK-609
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-226, TASK-608
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] Call IncrementToolUsage setelah tool execution success
  - [ ] Integrate dengan existing ToolService.RunTool flow
  - [ ] Test: run tool → usage_count incremented

---

### 6.3 Backend - Tool Unlock Check Service

#### TASK-610: Implement Unlock Requirements Checker
- **ID:** TASK-610
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-225, TASK-606
- **Estimate:** 2h
- **Acceptance Criteria:**
  - [ ] CheckUnlockRequirements(userID, tool) validates all requirements
  - [ ] Check level requirement (user.level >= tool.required_level)
  - [ ] Check prerequisite tools unlocked (recursive)
  - [ ] Check prerequisite mastery level (tool X requires tool Y mastery level 3)
  - [ ] Return (unlocked bool, missing requirements array)
  - [ ] Unit tests dengan complex dependencies

#### TASK-611: Implement New Unlocks Scanner
- **ID:** TASK-611
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-610, TASK-222
- **Estimate:** 2h
- **Acceptance Criteria:**
  - [ ] ScanNewUnlocks(userID) checks all locked tools
  - [ ] Filter tools where requirements now met (after level-up)
  - [ ] Return array of newly unlocked tools
  - [ ] Cache result untuk avoid re-scan (TTL: 1 hour)
  - [ ] Unit tests

#### TASK-612: Update MissionService.SubmitMission Integration
- **ID:** TASK-612
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-322, TASK-611
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] Call ScanNewUnlocks setelah level-up
  - [ ] Include newly unlocked tools di response
  - [ ] Test: level up → new tools unlocked returned

---

### 6.4 Backend - Progression API

#### TASK-613: Implement Get Progression Handler
- **ID:** TASK-613
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-602, TASK-606, TASK-026
- **Estimate:** 1.5h
- **Acceptance Criteria:**
  - [ ] File: `internal/handler/progression_handler.go`
  - [ ] GET /api/v1/users/me/progression
  - [ ] Requires auth (user_id dari context)
  - [ ] Return: level, total XP, XP to next level, tool mastery list (tool slug, mastery level, usage count, bonus %)
  - [ ] Integration test

#### TASK-614: Implement Get Leaderboard Handler (Optional)
- **ID:** TASK-614
- **Priority:** P3
- **Status:** ⬜
- **Dependencies:** TASK-026
- **Estimate:** 2h
- **Acceptance Criteria:**
  - [ ] GET /api/v1/leaderboard/weekly
  - [ ] Return top 100 users untuk current week
  - [ ] Include: rank, username, level, total XP this week
  - [ ] Cache results (Redis, TTL: 5 minutes)
  - [ ] Note: Optional untuk MVP, bisa skip

---

### 6.5 Frontend - Progression Store & Components

#### TASK-615: Implement Progression Store (Zustand)
- **ID:** TASK-615
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-039
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] File: `src/shared/store/progression-store.ts`
  - [ ] State: level, xp, xpToNext, toolMastery map
  - [ ] Actions: updateXP, updateLevel, updateMastery
  - [ ] TypeScript types

#### TASK-616: Implement Progression API Client
- **ID:** TASK-616
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-038, TASK-615
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] File: `src/shared/lib/api/progression.ts`
  - [ ] Function: getProgression() fetches user progression
  - [ ] Call progression store actions on success
  - [ ] TypeScript types

#### TASK-617: Create XPBar Component
- **ID:** TASK-617
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-040
- **Estimate:** 1.5h
- **Acceptance Criteria:**
  - [ ] Component: `src/shared/components/XPBar.tsx`
  - [ ] Progress bar (fill percentage)
  - [ ] Show current XP / required XP
  - [ ] Smooth fill animation (CSS transition 500ms)
  - [ ] Props: current, required, color
  - [ ] Test: render dengan various values

#### TASK-618: Create LevelBadge Component
- **ID:** TASK-618
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-040
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] Component: `src/shared/components/LevelBadge.tsx`
  - [ ] Show level number dalam badge (circle atau hexagon)
  - [ ] Style: gradient background, glow effect
  - [ ] Props: level, size
  - [ ] Test: render level 1, 5, 10

#### TASK-619: Create LevelUpModal Component
- **ID:** TASK-619
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-040
- **Estimate:** 2h
- **Acceptance Criteria:**
  - [ ] Component: `src/features/progression/components/LevelUpModal.tsx`
  - [ ] Show: "Level Up!" title, old level → new level, newly unlocked tools list
  - [ ] Confetti animation (react-confetti atau particles.js)
  - [ ] Sound effect (optional)
  - [ ] Close button atau auto-close after 5 seconds
  - [ ] Props: oldLevel, newLevel, newTools, onClose

#### TASK-620: Create ToolMasteryCard Component
- **ID:** TASK-620
- **Priority:** P1
- **Status:** ⬜
- **Dependencies:** TASK-040
- **Estimate:** 1.5h
- **Acceptance Criteria:**
  - [ ] Component: `src/features/progression/components/ToolMasteryCard.tsx`
  - [ ] Show: tool name, mastery level (1-5 stars), usage count, XP bonus %
  - [ ] Progress bar untuk next mastery level
  - [ ] Props: tool, masteryLevel, usageCount
  - [ ] Test: render dengan various mastery levels

---

### 6.6 Frontend - XP Award Animations

#### TASK-621: Implement XP Count-Up Animation
- **ID:** TASK-621
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-617
- **Estimate:** 1.5h
- **Acceptance Criteria:**
  - [ ] Hook: `src/shared/hooks/useCountUp.ts`
  - [ ] Animate number dari old value ke new value
  - [ ] Duration: 500ms
  - [ ] Easing: ease-out
  - [ ] Use requestAnimationFrame untuk smooth animation
  - [ ] Test: XP 100 → 250 animates smoothly

#### TASK-622: Implement Progress Bar Fill Animation
- **ID:** TASK-622
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-617
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] CSS transition untuk progress bar width
  - [ ] Duration: 800ms
  - [ ] Easing: cubic-bezier (ease-in-out)
  - [ ] Handle overflow (XP > required → full bar, then reset untuk next level)
  - [ ] Test: XP bar fills smoothly

#### TASK-623: Implement Level-Up Confetti Animation
- **ID:** TASK-623
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-619
- **Estimate:** 1.5h
- **Acceptance Criteria:**
  - [ ] Use react-confetti library
  - [ ] Trigger saat level-up modal opens
  - [ ] Duration: 3 seconds
  - [ ] Colors: Neon Green, Cyber Cyan, purple
  - [ ] Particles count: 200
  - [ ] Test: level up → confetti appears

#### TASK-624: Implement Level Badge Pulse Animation
- **ID:** TASK-624
- **Priority:** P1
- **Status:** ⬜
- **Dependencies:** TASK-618
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] CSS animation: scale pulse (1.0 → 1.1 → 1.0)
  - [ ] Duration: 600ms
  - [ ] Trigger saat level changes
  - [ ] Once (no loop)
  - [ ] Test: level up → badge pulses once

---

### 6.7 Frontend - HUD Integration

#### TASK-625: Update TopBar HUD dengan XPBar
- **ID:** TASK-625
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-519, TASK-617
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] Add XPBar component ke TopBarHUD
  - [ ] Position: next to level badge
  - [ ] Connect ke progression store
  - [ ] Show current XP / XP to next level
  - [ ] Test: HUD shows XP bar

#### TASK-626: Update TopBar HUD dengan LevelBadge
- **ID:** TASK-626
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-519, TASK-618
- **Estimate:** 0.5h
- **Acceptance Criteria:**
  - [ ] Replace plain text level dengan LevelBadge component
  - [ ] Connect ke progression store
  - [ ] Test: level badge shows correct level

---

### 6.8 Frontend - Tool Unlock Notification

#### TASK-627: Create Tool Unlock Toast Notification
- **ID:** TASK-627
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-040
- **Estimate:** 1.5h
- **Acceptance Criteria:**
  - [ ] Component: `src/shared/components/Toast.tsx` (if not exist)
  - [ ] Show toast: "New tool unlocked: {toolName}"
  - [ ] Icon: unlock icon atau tool icon
  - [ ] Position: top-right
  - [ ] Auto-dismiss after 5 seconds
  - [ ] Props: message, type, duration
  - [ ] Test: trigger toast → appears & disappears

#### TASK-628: Create Tool Unlock Badge Indicator
- **ID:** TASK-628
- **Priority:** P1
- **Status:** ⬜
- **Dependencies:** TASK-040
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] Red dot badge di tools menu button
  - [ ] Show jika new tools unlocked (not viewed yet)
  - [ ] Clear badge saat user opens tools menu
  - [ ] Persist badge state di localStorage
  - [ ] Test: new tool unlocked → badge appears

---

### 6.9 Integration Testing

#### TASK-629: Integration Test - XP Award
- **ID:** TASK-629
- **Priority:** P1
- **Status:** ⬜
- **Dependencies:** TASK-605
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] Submit mission dengan correct answer
  - [ ] Assert: user XP increased di database
  - [ ] Assert: XP amount matches base + bonuses
  - [ ] Cleanup

#### TASK-630: Integration Test - Level-Up
- **ID:** TASK-630
- **Priority:** P1
- **Status:** ⬜
- **Dependencies:** TASK-604, TASK-605
- **Estimate:** 1.5h
- **Acceptance Criteria:**
  - [ ] Create user dengan XP close to level-up
  - [ ] Submit mission → award XP that triggers level-up
  - [ ] Assert: user.level incremented di database
  - [ ] Assert: response includes level-up flag
  - [ ] Cleanup

#### TASK-631: Integration Test - Tool Unlock
- **ID:** TASK-631
- **Priority:** P1
- **Status:** ⬜
- **Dependencies:** TASK-611
- **Estimate:** 1.5h
- **Acceptance Criteria:**
  - [ ] Create user level 4, tool requires level 5
  - [ ] Award XP → level up to 5
  - [ ] Call ScanNewUnlocks
  - [ ] Assert: tool unlocked returned
  - [ ] Cleanup

#### TASK-632: E2E Test - Progression Flow (Playwright)
- **ID:** TASK-632
- **Priority:** P1
- **Status:** ⬜
- **Dependencies:** TASK-625, TASK-619
- **Estimate:** 2h
- **Acceptance Criteria:**
  - [ ] Login user, navigate to mission
  - [ ] Start & submit mission dengan correct answer
  - [ ] Assert: XP bar fills
  - [ ] Assert: XP number count-up animation
  - [ ] If level-up: assert level-up modal appears dengan confetti
  - [ ] Assert: level badge updates
  - [ ] Cleanup

---

### 6.10 Phase 6 Verification

#### TASK-633: Phase 6 Smoke Test
- **ID:** TASK-633
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** All Phase 6 tasks
- **Estimate:** 1.5h
- **Acceptance Criteria:**
  - [ ] XP awarded setelah mission submit dengan bonus calculation correct
  - [ ] Level calculated correctly (verify dengan manual test: user dengan various XP amounts)
  - [ ] Level-up trigger saat XP >= required XP
  - [ ] Level-up modal show dengan confetti animation
  - [ ] New tools unlocked saat level-up (verify dengan prerequisite tools)
  - [ ] Tool mastery increment setiap tool run
  - [ ] Mastery level calculated correctly (1-5 scale)
  - [ ] XP bar show di HUD dengan smooth animation
  - [ ] Level badge show di HUD dengan pulse animation saat level-up
  - [ ] Tool unlock toast notification shows
  - [ ] Unit test coverage ≥ 80% untuk progression service

#### TASK-634: Update CHANGELOG
- **ID:** TASK-634
- **Priority:** P1
- **Status:** ⬜
- **Dependencies:** TASK-633
- **Estimate:** 0.5h
- **Acceptance Criteria:**
  - [ ] CHANGELOG.md updated dengan Phase 6 features
  - [ ] List: XP calculation dengan bonus system, level-up detection, tool mastery tracking, tool unlock check, progression HUD, XP animations, level-up modal dengan confetti

---

**Phase 6 Total Estimate:** ~40 hours (~1 week untuk 1 developer)

---

## Phase 7: Polish & MVP Release (Week 13-14)

### 7.1 Complete Remaining 7 Tools

#### TASK-701: Implement theHarvester Simulator - Setup
- **ID:** TASK-701
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-206
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] File: `internal/simulation/tools/theharvester.go`
  - [ ] theHarvesterSimulator struct implements ToolSimulator
  - [ ] Define ArgSpec (flags: -d domain, -b source, -l limit)
  - [ ] Register simulator di registry

#### TASK-702: Implement theHarvester Simulator - Logic & Output
- **ID:** TASK-702
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-701
- **Estimate:** 2h
- **Acceptance Criteria:**
  - [ ] Parse domain dari -d flag
  - [ ] Load email list, subdomain list dari scenario
  - [ ] Generate output (emails found, hosts found, IPs found)
  - [ ] Format output mirip theHarvester asli
  - [ ] Unit tests

#### TASK-703: Implement DNSenum Simulator - Setup
- **ID:** TASK-703
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-206
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] File: `internal/simulation/tools/dnsenum.go`
  - [ ] DNSenumSimulator struct implements ToolSimulator
  - [ ] Define ArgSpec (positional: domain)
  - [ ] Register simulator

#### TASK-704: Implement DNSenum Simulator - Logic & Output
- **ID:** TASK-704
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-703
- **Estimate:** 2h
- **Acceptance Criteria:**
  - [ ] Parse domain
  - [ ] Load DNS records dari scenario (A, MX, NS, TXT)
  - [ ] Generate output (host addresses, name servers, mail servers)
  - [ ] Format output
  - [ ] Unit tests

#### TASK-705: Implement SQLMap Simulator - Setup
- **ID:** TASK-705
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-206
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] File: `internal/simulation/tools/sqlmap.go`
  - [ ] SQLMapSimulator struct implements ToolSimulator
  - [ ] Define ArgSpec (flags: -u URL, --dbs, --tables, --dump)
  - [ ] Register simulator

#### TASK-706: Implement SQLMap Simulator - Logic & Output
- **ID:** TASK-706
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-705
- **Estimate:** 2.5h
- **Acceptance Criteria:**
  - [ ] Parse target URL dari -u flag
  - [ ] Load SQL injection vulnerabilities dari scenario
  - [ ] If --dbs: list databases
  - [ ] If --tables: list tables
  - [ ] If --dump: dump table data (sample rows)
  - [ ] Generate output dengan vulnerability details
  - [ ] Format output
  - [ ] Unit tests

#### TASK-707: Implement OWASP ZAP Simulator - Setup
- **ID:** TASK-707
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-206
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] File: `internal/simulation/tools/owaspzap.go`
  - [ ] OWASPZAPSimulator struct implements ToolSimulator
  - [ ] Define ArgSpec (flags: -t target, -l level, -c context)
  - [ ] Register simulator

#### TASK-708: Implement OWASP ZAP Simulator - Logic & Output
- **ID:** TASK-708
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-707
- **Estimate:** 2.5h
- **Acceptance Criteria:**
  - [ ] Parse target URL
  - [ ] Load web vulnerabilities dari scenario (similar to Nikto)
  - [ ] Generate scan report (alerts dengan severity high/medium/low)
  - [ ] Format output (JSON-style atau text report)
  - [ ] Unit tests

#### TASK-709: Implement Gobuster Simulator - Setup
- **ID:** TASK-709
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-206
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] File: `internal/simulation/tools/gobuster.go`
  - [ ] GobusterSimulator struct implements ToolSimulator
  - [ ] Define ArgSpec (flags: dir -u URL, -w wordlist, -x extensions)
  - [ ] Register simulator

#### TASK-710: Implement Gobuster Simulator - Logic & Output
- **ID:** TASK-710
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-709
- **Estimate:** 2h
- **Acceptance Criteria:**
  - [ ] Parse target URL & wordlist
  - [ ] Load discovered directories dari scenario
  - [ ] Generate output (found paths dengan status codes)
  - [ ] Format output (progress bar simulation + found URLs)
  - [ ] Unit tests

#### TASK-711: Implement Metasploit Simulator - Setup
- **ID:** TASK-711
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-206
- **Estimate:** 1.5h
- **Acceptance Criteria:**
  - [ ] File: `internal/simulation/tools/metasploit.go`
  - [ ] MetasploitSimulator struct implements ToolSimulator
  - [ ] Define ArgSpec (commands: use exploit, set RHOST, exploit)
  - [ ] Note: Interactive tool, simplified untuk MVP
  - [ ] Register simulator

#### TASK-712: Implement Metasploit Simulator - Logic & Output
- **ID:** TASK-712
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-711
- **Estimate:** 3h
- **Acceptance Criteria:**
  - [ ] Parse Metasploit commands (simplified: single command string)
  - [ ] Load exploit scenario (module, target, payload)
  - [ ] Generate output (session opened, meterpreter prompt, flag revealed)
  - [ ] Format output mirip Metasploit console
  - [ ] Unit tests
  - [ ] Note: Simplified untuk MVP (no interactive shell)

#### TASK-713: Implement Hydra Simulator - Setup
- **ID:** TASK-713
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-206
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] File: `internal/simulation/tools/hydra.go`
  - [ ] HydraSimulator struct implements ToolSimulator
  - [ ] Define ArgSpec (flags: -l username, -P password file, -t threads, service://target)
  - [ ] Register simulator

#### TASK-714: Implement Hydra Simulator - Logic & Output
- **ID:** TASK-714
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-713
- **Estimate:** 2h
- **Acceptance Criteria:**
  - [ ] Parse target service (ssh, ftp, http)
  - [ ] Load valid credentials dari scenario
  - [ ] Generate output (attempts progress, password found)
  - [ ] Format output mirip Hydra
  - [ ] Unit tests

---

### 7.2 Seed Additional Missions

#### TASK-715: Seed Mission 16-20 (Various Categories)
- **ID:** TASK-715
- **Priority:** P1
- **Status:** ⬜
- **Dependencies:** TASK-333, TASK-702 to TASK-714
- **Estimate:** 2.5h
- **Acceptance Criteria:**
  - [ ] 5 additional missions using new tools
  - [ ] Mix categories: reconnaissance (theHarvester, DNSenum), web_scanning (SQLMap, OWASP ZAP, Gobuster)
  - [ ] Difficulty: 2 medium, 3 hard
  - [ ] Scenario configs dengan data untuk new tools
  - [ ] Objective configs

#### TASK-716: Seed Mission 21-25 (Exploitation Focus)
- **ID:** TASK-716
- **Priority:** P1
- **Status:** ⬜
- **Dependencies:** TASK-333, TASK-712, TASK-714
- **Estimate:** 3h
- **Acceptance Criteria:**
  - [ ] 5 missions category exploitation
  - [ ] Use Metasploit & Hydra
  - [ ] Difficulty: 1 medium, 4 hard
  - [ ] Scenario configs dengan exploitable vulnerabilities & credentials
  - [ ] Objective configs (find flag, compromise host)
  - [ ] Note: Ensure MVP has total 25+ missions (sufficient pool untuk generation algorithm)

---

### 7.3 Sound System (Optional)

#### TASK-717: Implement Audio Manager
- **ID:** TASK-717
- **Priority:** P2
- **Status:** ⬜
- **Dependencies:** None
- **Estimate:** 2h
- **Acceptance Criteria:**
  - [ ] File: `src/shared/lib/audio-manager.ts`
  - [ ] AudioManager class dengan methods: playSound, playMusic, setVolume, mute
  - [ ] Preload audio files
  - [ ] Handle browser autoplay policy (require user interaction first)
  - [ ] Singleton pattern

#### TASK-718: Add Sound Effects
- **ID:** TASK-718
- **Priority:** P2
- **Status:** ⬜
- **Dependencies:** TASK-717
- **Estimate:** 2h
- **Acceptance Criteria:**
  - [ ] Sound effects: button click, terminal keystroke, tool execution start, mission complete, level-up
  - [ ] Source: free sound libraries (freesound.org, zapsplat.com)
  - [ ] Format: MP3 atau OGG, small file size
  - [ ] Trigger sounds at appropriate events
  - [ ] Test: play sound on button click

#### TASK-719: Add Background Music (Optional)
- **ID:** TASK-719
- **Priority:** P3
- **Status:** ⬜
- **Dependencies:** TASK-717
- **Estimate:** 1.5h
- **Acceptance Criteria:**
  - [ ] Ambient background music (cyberpunk theme)
  - [ ] Loop seamlessly
  - [ ] Volume: 30% default (adjustable di settings)
  - [ ] Toggle on/off di settings
  - [ ] Test: music plays, loops, volume control works

#### TASK-720: Implement Audio Settings
- **ID:** TASK-720
- **Priority:** P2
- **Status:** ⬜
- **Dependencies:** TASK-717
- **Estimate:** 1.5h
- **Acceptance Criteria:**
  - [ ] Settings modal with audio controls
  - [ ] Sliders: master volume, SFX volume, music volume
  - [ ] Toggle: mute all
  - [ ] Persist settings ke localStorage
  - [ ] Test: adjust volume → sounds change

---

### 7.4 UI Polish

#### TASK-721: Implement Loading Skeletons
- **ID:** TASK-721
- **Priority:** P1
- **Status:** ⬜
- **Dependencies:** TASK-040
- **Estimate:** 2h
- **Acceptance Criteria:**
  - [ ] Skeleton components untuk: MissionCard, ToolCard, User profile
  - [ ] Shimmer animation effect
  - [ ] Match component layout
  - [ ] Replace loading spinners dengan skeletons
  - [ ] Test: fetch data → skeletons show, then replaced

#### TASK-722: Implement Error Boundaries
- **ID:** TASK-722
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-003
- **Estimate:** 1.5h
- **Acceptance Criteria:**
  - [ ] Component: `src/shared/components/ErrorBoundary.tsx`
  - [ ] Catch React errors
  - [ ] Show fallback UI (error message, reload button)
  - [ ] Log error ke console atau monitoring service
  - [ ] Wrap app root dengan ErrorBoundary
  - [ ] Test: trigger error → fallback shows

#### TASK-723: Implement Toast Notification System
- **ID:** TASK-723
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-627
- **Estimate:** 2h
- **Acceptance Criteria:**
  - [ ] Toast container component (fixed position, z-index high)
  - [ ] Toast queue (max 3 visible simultaneously)
  - [ ] Types: success, error, warning, info
  - [ ] Auto-dismiss after duration (default: 5s)
  - [ ] Manual dismiss (close button)
  - [ ] Test: trigger multiple toasts → queued correctly

#### TASK-724: Implement Accessibility Improvements
- **ID:** TASK-724
- **Priority:** P1
- **Status:** ⬜
- **Dependencies:** TASK-040
- **Estimate:** 2.5h
- **Acceptance Criteria:**
  - [ ] Add ARIA labels ke interactive elements
  - [ ] Keyboard navigation (Tab, Enter, ESC)
  - [ ] Focus indicators (outline on focus)
  - [ ] Screen reader tested (NVDA atau JAWS)
  - [ ] Color contrast check (WCAG AA minimum)
  - [ ] Test: navigate with keyboard only

#### TASK-725: Implement Responsive Design Fixes
- **ID:** TASK-725
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-040
- **Estimate:** 3h
- **Acceptance Criteria:**
  - [ ] Test all pages di breakpoints: mobile (375px), tablet (768px), desktop (1024px+)
  - [ ] Fix layout issues (overflow, text truncation, button sizes)
  - [ ] Ensure mission board, terminal, 3D world work di mobile
  - [ ] Test di real devices (iPhone, Android, tablet)

#### TASK-726: Implement Dark Mode Toggle (Optional)
- **ID:** TASK-726
- **Priority:** P3
- **Status:** ⬜
- **Dependencies:** TASK-033
- **Estimate:** 2h
- **Acceptance Criteria:**
  - [ ] Note: Default theme already dark (terminal aesthetic)
  - [ ] Optional: add light mode variant
  - [ ] Toggle di settings
  - [ ] Persist preference ke localStorage
  - [ ] Apply Tailwind dark: classes
  - [ ] Test: toggle mode → colors change

---

### 7.5 Performance Optimization

#### TASK-727: Implement Code Splitting
- **ID:** TASK-727
- **Priority:** P1
- **Status:** ⬜
- **Dependencies:** TASK-003
- **Estimate:** 2h
- **Acceptance Criteria:**
  - [ ] Next.js dynamic imports untuk heavy components (3D world, terminal)
  - [ ] Route-based code splitting (automatic dengan Next.js App Router)
  - [ ] Lazy load libraries (R3F, particles.js)
  - [ ] Measure bundle size (next/bundle-analyzer)
  - [ ] Target: initial load < 500KB, FCP < 2s

#### TASK-728: Implement Image Optimization
- **ID:** TASK-728
- **Priority:** P1
- **Status:** ⬜
- **Dependencies:** None
- **Estimate:** 1.5h
- **Acceptance Criteria:**
  - [ ] Use Next.js Image component untuk all images
  - [ ] WebP format dengan JPEG fallback
  - [ ] Lazy loading (only load images in viewport)
  - [ ] Compress images (TinyPNG atau Squoosh)
  - [ ] Test: images load efficiently

#### TASK-729: Implement Database Query Optimization
- **ID:** TASK-729
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-024
- **Estimate:** 2h
- **Acceptance Criteria:**
  - [ ] Analyze slow queries (pg_stat_statements)
  - [ ] Add missing indexes (query plans dengan EXPLAIN ANALYZE)
  - [ ] Optimize N+1 queries (use JOIN atau batch loading)
  - [ ] Connection pooling configured correctly
  - [ ] Test: query response time < 100ms untuk common queries

#### TASK-730: Implement Redis Caching Strategy
- **ID:** TASK-730
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-025
- **Estimate:** 2h
- **Acceptance Criteria:**
  - [ ] Cache expensive queries (mission pools, user history, leaderboard)
  - [ ] TTL strategy (mission pools: 24h, leaderboard: 5 min)
  - [ ] Invalidation strategy (cache bust on relevant updates)
  - [ ] Monitor cache hit rate
  - [ ] Test: cache hit → faster response

#### TASK-731: Implement API Response Compression
- **ID:** TASK-731
- **Priority:** P1
- **Status:** ⬜
- **Dependencies:** TASK-026
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] Gzip compression middleware (Fiber compress middleware)
  - [ ] Compress responses > 1KB
  - [ ] Test: response size reduced ~70%

---

### 7.6 Testing & Quality Assurance

#### TASK-732: Implement Load Testing
- **ID:** TASK-732
- **Priority:** P1
- **Status:** ⬜
- **Dependencies:** All backend tasks
- **Estimate:** 3h
- **Acceptance Criteria:**
  - [ ] Use k6 atau Apache JMeter
  - [ ] Test scenarios: 100 concurrent users, 1000 req/min
  - [ ] Endpoints tested: /missions/daily, /tools/run, /auth/login
  - [ ] Measure: response time p95, p99, error rate
  - [ ] Target: p95 < 500ms, error rate < 1%
  - [ ] Identify bottlenecks

#### TASK-733: E2E Test - Full User Journey
- **ID:** TASK-733
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** All Phase tasks
- **Estimate:** 3h
- **Acceptance Criteria:**
  - [ ] Playwright test: register → login → view missions → start mission → open terminal → run tools → submit mission → level up → logout
  - [ ] Assert: all steps complete without errors
  - [ ] Assert: data persisted correctly (check database)
  - [ ] Cleanup test data

#### TASK-734: Cross-Browser Testing
- **ID:** TASK-734
- **Priority:** P1
- **Status:** ⬜
- **Dependencies:** All frontend tasks
- **Estimate:** 2h
- **Acceptance Criteria:**
  - [ ] Test di browsers: Chrome, Firefox, Safari, Edge
  - [ ] Test critical flows (register, login, mission, terminal, 3D world)
  - [ ] Document browser-specific issues (if any)
  - [ ] Fix critical issues (P0/P1)

#### TASK-735: Mobile Device Testing
- **ID:** TASK-735
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-529, TASK-725
- **Estimate:** 2h
- **Acceptance Criteria:**
  - [ ] Test di devices: iPhone 12, Samsung Galaxy S21, iPad
  - [ ] Test tap hotspots, terminal keyboard, mission board
  - [ ] Verify responsive layout
  - [ ] Fix critical issues

#### TASK-736: Security Audit
- **ID:** TASK-736
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** All backend tasks
- **Estimate:** 3h
- **Acceptance Criteria:**
  - [ ] Review SECURITY.md checklist
  - [ ] Test input sanitization (inject malicious payloads)
  - [ ] Test authentication (token expiry, CSRF protection)
  - [ ] Test rate limiting (brute force attacks)
  - [ ] Test SQL injection prevention (automated scan atau manual)
  - [ ] Fix all critical vulnerabilities

---

### 7.7 Documentation

#### TASK-737: Update README dengan Setup Instructions
- **ID:** TASK-737
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-048
- **Estimate:** 1.5h
- **Acceptance Criteria:**
  - [ ] README.md updated dengan complete setup guide
  - [ ] Prerequisites (Go 1.23+, Node.js 18+, Docker, PostgreSQL, Redis)
  - [ ] Installation steps (clone repo, install deps, setup .env)
  - [ ] Run instructions (docker-compose up, migrations, seed data)
  - [ ] Troubleshooting section

#### TASK-738: Create API Documentation
- **ID:** TASK-738
- **Priority:** P1
- **Status:** ⬜
- **Dependencies:** All API handlers
- **Estimate:** 2h
- **Acceptance Criteria:**
  - [ ] Document all API endpoints (method, path, request, response, errors)
  - [ ] Use Swagger/OpenAPI spec atau Markdown
  - [ ] Include authentication requirements
  - [ ] Include rate limiting info
  - [ ] Example requests/responses

#### TASK-739: Create User Guide
- **ID:** TASK-739
- **Priority:** P2
- **Status:** ⬜
- **Dependencies:** All features
- **Estimate:** 2h
- **Acceptance Criteria:**
  - [ ] File: `docs/USER_GUIDE.md`
  - [ ] Sections: Getting started, Daily missions, Tools, Terminal usage, Progression, 3D world navigation
  - [ ] Screenshots atau GIFs
  - [ ] Tips & tricks

---

### 7.8 Deployment Preparation

#### TASK-740: Setup Production Environment Variables
- **ID:** TASK-740
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-023
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] Create `.env.production.example`
  - [ ] Document all required env vars
  - [ ] Setup secrets management (GitHub Secrets atau AWS Secrets Manager)
  - [ ] Ensure no secrets committed to git

#### TASK-741: Configure Production Database
- **ID:** TASK-741
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-024
- **Estimate:** 1.5h
- **Acceptance Criteria:**
  - [ ] Setup managed PostgreSQL (AWS RDS, DigitalOcean Managed DB, atau Supabase)
  - [ ] Configure connection pooling (PgBouncer)
  - [ ] Setup automated backups (daily)
  - [ ] Apply migrations ke production database
  - [ ] Seed initial data (tools, missions)

#### TASK-742: Configure Production Redis
- **ID:** TASK-742
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-025
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] Setup managed Redis (AWS ElastiCache, DigitalOcean Managed Redis, atau Upstash)
  - [ ] Configure persistence (RDB snapshots)
  - [ ] Configure max memory policy (allkeys-lru)
  - [ ] Test connection dari backend

#### TASK-743: Setup Docker Production Build
- **ID:** TASK-743
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-007, TASK-008
- **Estimate:** 2h
- **Acceptance Criteria:**
  - [ ] Multi-stage Dockerfile untuk backend (build + runtime)
  - [ ] Multi-stage Dockerfile untuk frontend (build + nginx serve)
  - [ ] Optimize image size (alpine base images)
  - [ ] docker-compose.prod.yml untuk production
  - [ ] Test: docker-compose -f docker-compose.prod.yml up

#### TASK-744: Setup CI/CD Pipeline untuk Deployment
- **ID:** TASK-744
- **Priority:** P1
- **Status:** ⬜
- **Dependencies:** TASK-041
- **Estimate:** 3h
- **Acceptance Criteria:**
  - [ ] GitHub Actions workflow: .github/workflows/deploy.yml
  - [ ] Trigger: push to main branch (atau manual dispatch)
  - [ ] Steps: build → test → push Docker images → deploy ke staging
  - [ ] Deploy ke server (DigitalOcean Droplet, AWS EC2, atau container platform)
  - [ ] Health check after deployment
  - [ ] Rollback mechanism jika deploy fails

#### TASK-745: Setup SSL Certificate
- **ID:** TASK-745
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** None
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] Domain registered (cyberintern.com atau similar)
  - [ ] SSL certificate (Let's Encrypt via Certbot)
  - [ ] Configure Nginx atau Caddy untuk HTTPS
  - [ ] Redirect HTTP → HTTPS
  - [ ] Test: https://domain.com loads

#### TASK-746: Setup Monitoring & Logging
- **ID:** TASK-746
- **Priority:** P1
- **Status:** ⬜
- **Dependencies:** TASK-028
- **Estimate:** 2.5h
- **Acceptance Criteria:**
  - [ ] Setup logging aggregation (Loki, Datadog, atau CloudWatch)
  - [ ] Setup metrics monitoring (Prometheus + Grafana, atau Datadog)
  - [ ] Dashboards: API response times, error rates, DB queries, cache hit rate
  - [ ] Alerts: error rate > 5%, response time p95 > 1s, DB connection pool exhausted
  - [ ] Test: trigger alert → receive notification

#### TASK-747: Setup Error Tracking
- **ID:** TASK-747
- **Priority:** P1
- **Status:** ⬜
- **Dependencies:** TASK-722
- **Estimate:** 1.5h
- **Acceptance Criteria:**
  - [ ] Integrate Sentry atau Rollbar
  - [ ] Capture backend errors (panics, unhandled errors)
  - [ ] Capture frontend errors (React ErrorBoundary)
  - [ ] Include context (user ID, request URL, stack trace)
  - [ ] Test: trigger error → appears in Sentry dashboard

---

### 7.9 Final Verification & Launch

#### TASK-748: Staging Environment Testing
- **ID:** TASK-748
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-744
- **Estimate:** 3h
- **Acceptance Criteria:**
  - [ ] Deploy ke staging server
  - [ ] Run full E2E test suite (Playwright)
  - [ ] Manual QA testing (all features)
  - [ ] Invite beta testers (5-10 users)
  - [ ] Collect feedback, fix critical issues

#### TASK-749: Performance Benchmarking
- **ID:** TASK-749
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-732, TASK-748
- **Estimate:** 2h
- **Acceptance Criteria:**
  - [ ] Run load test di staging
  - [ ] Verify targets: response time p95 < 500ms, error rate < 1%, FPS ≥ 30
  - [ ] Lighthouse audit: performance score > 80
  - [ ] Fix performance bottlenecks

#### TASK-750: Security Final Check
- **ID:** TASK-750
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-736
- **Estimate:** 2h
- **Acceptance Criteria:**
  - [ ] Review all SECURITY.md checklist items
  - [ ] Run automated security scan (npm audit, go mod vendor + gosec)
  - [ ] Test authentication & authorization thoroughly
  - [ ] Verify all sensitive env vars not exposed
  - [ ] Fix all critical & high vulnerabilities

#### TASK-751: MVP Feature Checklist Verification
- **ID:** TASK-751
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** All Phase tasks
- **Estimate:** 2h
- **Acceptance Criteria:**
  - [ ] ✅ 10 tools implemented & working (Nmap, Whois, Nikto, theHarvester, DNSenum, SQLMap, OWASP ZAP, Gobuster, Metasploit, Hydra)
  - [ ] ✅ 25+ missions available (seed data)
  - [ ] ✅ Daily mission generation algorithm working
  - [ ] ✅ Mission start/submit/abandon flows working
  - [ ] ✅ Terminal UI functional (command execution, history, autocomplete)
  - [ ] ✅ 3D office environment (basic, placeholder assets OK)
  - [ ] ✅ Player controller (WASD + mouse look)
  - [ ] ✅ Interaction system (workstation, NPC)
  - [ ] ✅ Authentication (register, login, logout, token refresh)
  - [ ] ✅ Progression system (XP, levels, tool unlocks, mastery)
  - [ ] ✅ HUD dengan XP bar, level badge
  - [ ] ✅ Mobile support (tap hotspots, simplified UI)

#### TASK-752: Create Launch Announcement
- **ID:** TASK-752
- **Priority:** P2
- **Status:** ⬜
- **Dependencies:** TASK-751
- **Estimate:** 2h
- **Acceptance Criteria:**
  - [ ] Write launch blog post atau announcement
  - [ ] Screenshots & GIFs untuk marketing
  - [ ] Social media posts (Twitter, LinkedIn, Reddit r/cybersecurity)
  - [ ] Submit ke product directories (Product Hunt, Hacker News Show HN)

#### TASK-753: Production Deployment
- **ID:** TASK-753
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-748, TASK-749, TASK-750
- **Estimate:** 2h
- **Acceptance Criteria:**
  - [ ] Deploy ke production environment
  - [ ] Verify all services healthy (backend, frontend, database, redis)
  - [ ] Run smoke tests di production
  - [ ] Monitor logs & metrics untuk first hour
  - [ ] Rollback plan ready (jika critical issues)

#### TASK-754: Post-Launch Monitoring
- **ID:** TASK-754
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-753
- **Estimate:** Ongoing
- **Acceptance Criteria:**
  - [ ] Monitor error rates, response times, user registrations
  - [ ] Respond to user feedback & bug reports
  - [ ] Hotfix critical issues within 24 hours
  - [ ] Plan post-MVP features based on user feedback

---

### 7.10 Phase 7 Verification

#### TASK-755: MVP Acceptance Test
- **ID:** TASK-755
- **Priority:** P0
- **Status:** ⬜
- **Dependencies:** TASK-751
- **Estimate:** 3h
- **Acceptance Criteria:**
  - [ ] Complete user journey test (register → complete 5 missions → level up → unlock tool)
  - [ ] All 10 tools executable & output correct
  - [ ] Terminal UI smooth & functional
  - [ ] 3D world navigable & interactions work
  - [ ] Mobile version functional (tap hotspots, terminal)
  - [ ] No critical bugs
  - [ ] Performance targets met (p95 < 500ms, FPS ≥ 30)
  - [ ] Security checklist completed

#### TASK-756: Update CHANGELOG Final
- **ID:** TASK-756
- **Priority:** P1
- **Status:** ⬜
- **Dependencies:** TASK-755
- **Estimate:** 1h
- **Acceptance Criteria:**
  - [ ] CHANGELOG.md updated dengan Phase 7 features
  - [ ] List: 7 additional tools, sound system, UI polish, performance optimization, load testing, documentation, deployment
  - [ ] Mark MVP v1.0.0 release

---

**Phase 7 Total Estimate:** ~95 hours (~2.5 weeks untuk 1 developer, atau 2 weeks dengan 2 developers)

---

## Summary: Total Project Estimate

| Phase | Task Range | Tasks | Estimate | Weeks (1 dev @ 40h) |
|-------|-----------|-------|----------|---------------------|
| **Phase 0: Foundation** | TASK-001 to TASK-048 | 48 | ~55h | 1.5 |
| **Phase 1: Auth & User** | TASK-101 to TASK-134 | 34 | ~55h | 1.5 |
| **Phase 2: Tool Simulation** | TASK-201 to TASK-241 | 41 | ~60h | 1.5 |
| **Phase 3: Mission System** | TASK-301 to TASK-356 | 56 | ~80h | 2 |
| **Phase 4: Terminal UI** | TASK-401 to TASK-423 | 23 | ~35h | 1 |
| **Phase 5: 3D World** | TASK-501 to TASK-534 | 34 | ~50h | 1.5 |
| **Phase 6: Progression** | TASK-601 to TASK-634 | 34 | ~40h | 1 |
| **Phase 7: Polish & MVP** | TASK-701 to TASK-756 | 56 | ~95h | 2.5 |
| **TOTAL** | TASK-001 to TASK-756 | **326** | **~470h** | **~12 weeks** |

---

## Notes

- **Original estimate was ~540h**, optimized to **~470h** dengan better task breakdown & dependency optimization
- Dengan **2 developers** (1 backend, 1 frontend): banyak tasks bisa parallel → **~8-9 weeks** total
- **MVP scope**: 10 tools, 25 missions, basic 3D world (placeholder assets), progression system, mobile support
- **Post-MVP backlog** (not included): Additional tools (20+ total), advanced 3D models, multiplayer leaderboard, achievements UI, advanced analytics, real 3D assets dari 3D artist

---

**End of Atomic Task Breakdown**
- R3F setup & scene (6 tasks)
- Player controller (8 tasks)
- Interaction system (6 tasks)
- HUD components (8 tasks)
- Asset loading (5 tasks)
- 3D models/placeholders (8 tasks)
- Mobile handling (4 tasks)
- Tests (3 tasks)

**Est:** ~70 hours

## Phase 6: Progression (TASK-601 to TASK-640)
- XP calculation service (5 tasks)
- Tool mastery service (4 tasks)
- Tool unlock check service (4 tasks)
- Progression API (3 tasks)
- Frontend progression store & components (8 tasks)
- Animations (6 tasks)
- Tests (4 tasks)

**Est:** ~50 hours

## Phase 7: Polish & MVP (TASK-701 to TASK-780)
- Complete 7 remaining tools (35 tasks @ 5 tasks per tool)
- Seed 15 missions (10 tasks, continuing from Phase 3)
- Sound system (8 tasks)
- UI polish (12 tasks)
- Performance optimization (8 tasks)
- Testing (load test, E2E full journey) (6 tasks)
- Documentation (3 tasks)
- Deployment staging (8 tasks)

**Est:** ~120 hours

---

**GRAND TOTAL ESTIMATE:**
- Phase 0: ~55h
- Phase 1: ~55h
- Phase 2: ~60h
- Phase 3: ~80h
- Phase 4: ~50h
- Phase 5: ~70h
- Phase 6: ~50h
- Phase 7: ~120h

**Total: ~540 hours (~13.5 weeks @ 40h/week)**

---

## Task ID Ranges by Phase

| Phase | Task ID Range | Count | Estimate |
|-------|--------------|-------|----------|
| Phase 0 | TASK-001 to TASK-048 | 48 | ~55h |
| Phase 1 | TASK-101 to TASK-134 | 34 | ~55h |
| Phase 2 | TASK-201 to TASK-250 | 50 | ~60h |
| Phase 3 | TASK-301 to TASK-370 | 70 | ~80h |
| Phase 4 | TASK-401 to TASK-450 | 50 | ~50h |
| Phase 5 | TASK-501 to TASK-560 | 60 | ~70h |
| Phase 6 | TASK-601 to TASK-640 | 40 | ~50h |
| Phase 7 | TASK-701 to TASK-780 | 80 | ~120h |

**Total Tasks:** ~432 atomic tasks  
**Total Estimate:** ~540 hours

---

## How to Use This Document

### For Project Manager:
1. Import tasks ke project management tool (Jira, Linear, GitHub Projects)
2. Track progress dengan status emoji (⬜ → 🟦 → ✅)
3. Adjust priorities based on dependencies & team capacity
4. Use estimates untuk sprint planning

### For Developer:
1. Pick task dengan status ⬜ dan dependencies ✅
2. Check acceptance criteria before starting
3. Update status ke 🟦 saat mulai
4. Mark ✅ saat semua acceptance criteria terpenuhi
5. Update CHANGELOG.md per phase completion

### For QA:
1. Acceptance criteria = test cases
2. Verify each criterion before marking task ✅
3. Integration tests (TASK-128, 129, etc.) are explicit test tasks
4. Phase verification tasks (TASK-047, 133, etc.) are smoke test checkpoints

---

**Note:** Estimates are for 1 developer. Dengan 2 developers (1 backend, 1 frontend), banyak tasks bisa parallel → total time ~8-10 weeks instead of 13.5 weeks.

---

## Phase 1: Auth & User (Week 3)

### Backend
- [ ] Domain layer:
  - [ ] User entity dengan validation
  - [ ] RefreshToken entity
  - [ ] UserSession entity
  - [ ] Repository interfaces
- [ ] Repository implementation (PostgreSQL):
  - [ ] UserRepository (Create, GetByID, GetByEmail, Update, SoftDelete)
  - [ ] RefreshTokenRepository (Create, GetByToken, Revoke, Cleanup)
  - [ ] UserSessionRepository (Create, List, Delete, CleanupExpired)
- [ ] Usecase/Service:
  - [ ] AuthService.Register (password validation, bcrypt hash, create user)
  - [ ] AuthService.Login (verify password, generate tokens, create session)
  - [ ] AuthService.Refresh (verify refresh token, generate new access token)
  - [ ] AuthService.Logout (revoke token, delete session)
  - [ ] AuthService.RevokeAllSessions (keep current session)
- [ ] Handler:
  - [ ] POST /api/v1/auth/register
  - [ ] POST /api/v1/auth/login
  - [ ] POST /api/v1/auth/refresh (with CSRF token)
  - [ ] POST /api/v1/auth/logout
- [ ] Middleware:
  - [ ] JWT authentication middleware
  - [ ] CSRF protection middleware
  - [ ] Rate limiting (login: 5/15min, register: 3/hour)
- [ ] Unit tests:
  - [ ] AuthService tests (table-driven)
  - [ ] Repository mock tests
  - [ ] Password validation tests (termasuk malicious input)

### Frontend
- [ ] API client setup (axios/fetch wrapper):
  - [ ] Base client dengan interceptor
  - [ ] Token refresh logic (auto-retry dengan new token)
  - [ ] Error handling (unified)
- [ ] Auth store (Zustand):
  - [ ] Login action
  - [ ] Logout action
  - [ ] Token state management
- [ ] Pages:
  - [ ] /login page (form + validation)
  - [ ] /register page (form + validation + timezone selector)
- [ ] Components:
  - [ ] AuthForm component (reusable)
  - [ ] PasswordInput dengan visibility toggle
  - [ ] TimezoneSelect dropdown (IANA format)
- [ ] Protected route middleware (check token, redirect ke login)
- [ ] Integration test (Playwright):
  - [ ] Register flow (happy path)
  - [ ] Login flow (happy path + wrong password)
  - [ ] Protected route redirect (no token)

**Definition of Done:**
- User bisa register dengan email/username/password
- User bisa login dan dapat access + refresh token
- Access token expire setelah 15 menit (verifikasi manual atau test dengan mock time)
- Refresh token expire setelah 7 hari
- Max 3 concurrent sessions enforced
- Protected route redirect ke login jika no token
- Rate limiting work (manual test: 6x login cepat → 429)
- Unit test coverage ≥ 70% untuk AuthService

---

## Phase 2: Tool Simulation Core (Week 4-5)

### Backend
- [ ] Domain layer:
  - [ ] Tool entity
  - [ ] ToolSimulator interface
  - [ ] CommandParser interface
  - [ ] ParsedCommand struct
  - [ ] ToolArgSpec struct
- [ ] Input sanitization pipeline (`internal/simulation/parser/sanitizer.go`):
  - [ ] SanitizeInput function (trim, length check, char validation, null byte removal)
  - [ ] Unit tests dengan malicious input (`;rm -rf /`, `$(whoami)`, null bytes, SQL injection patterns)
- [ ] Command parser (`internal/simulation/parser/parser.go`):
  - [ ] Parse function (split command, flags, positional args)
  - [ ] Validate function (check against ToolArgSpec)
  - [ ] Unit tests (valid commands + edge cases)
- [ ] Tool simulation engine (`internal/simulation/engine.go`):
  - [ ] ToolSimulator registry (map tool_slug → simulator)
  - [ ] Run function (load scenario, call simulator, return output)
- [ ] Implement 3 tools sebagai POC:
  - [ ] **Nmap simulator** (`internal/simulation/tools/nmap.go`):
    - [ ] ToolArgSpec (allowed flags: -sV, -sS, -p, -A)
    - [ ] Parse scenario (fictional_hosts, open_ports)
    - [ ] Generate output teks (format tabel asli Nmap)
    - [ ] Unit tests (various flag combinations)
  - [ ] **Whois simulator** (`internal/simulation/tools/whois.go`):
    - [ ] ToolArgSpec (positional: domain/IP)
    - [ ] Parse scenario (domain_info)
    - [ ] Generate output teks (format whois asli)
    - [ ] Unit tests
  - [ ] **Nikto simulator** (`internal/simulation/tools/nikto.go`):
    - [ ] ToolArgSpec (allowed flags: -h, -ssl, -Tuning)
    - [ ] Parse scenario (web_vulnerabilities)
    - [ ] Generate output teks (format Nikto scan)
    - [ ] Unit tests
- [ ] Repository:
  - [ ] ToolRepository (GetBySlug, ListByCategory, GetUnlockedForUser)
- [ ] Usecase:
  - [ ] ToolService.RunTool (validate mission, validate tool allowed, sanitize input, call simulator, log ToolRun)
- [ ] Handler:
  - [ ] POST /api/v1/tools/run
  - [ ] Rate limiting (20 req/min per user)
  - [ ] Timeout enforcement (5 seconds)
- [ ] Integration tests:
  - [ ] End-to-end tool run (create mission, start mission, run tool, verify output)

### Scenario Config Loader
- [ ] Load scenario_config dari mission JSONB
- [ ] Validate scenario structure (agar tidak crash simulator)
- [ ] Error handling untuk missing fields

**Definition of Done:**
- 3 tools (Nmap, Whois, Nikto) bisa dijalankan via API
- Input sanitization work (malicious input rejected dengan proper error)
- Output format mirip tool asli (verifikasi manual dengan screenshot/log)
- Tool run timeout setelah 5 detik (test dengan artificial delay di simulator)
- ToolRun log tersimpan di database
- Unit test coverage ≥ 80% untuk parser & sanitizer
- Integration test: create user → start mission → run tool → verify output

---

## Phase 3: Mission System (Week 6-7)

### Backend
- [ ] Domain layer:
  - [ ] Mission entity dengan scenario_config & objective_config
  - [ ] DailyMission entity dengan abandon fields
  - [ ] ObjectiveEvaluator interface (untuk grading)
- [ ] Repository:
  - [ ] MissionRepository (GetByID, FindEligible, ListByCategory)
  - [ ] DailyMissionRepository (Create, GetUserDailyMissions, Update, GetHistory)
- [ ] Mission generation service (`internal/usecase/mission_generation_service.go`):
  - [ ] GenerateDailyMissions (implement algorithm dari `SDD.md §7.1`)
  - [ ] Pre-compute mission pools (Redis, nightly job atau on-demand)
  - [ ] Filter based on user history (last 7 days)
  - [ ] Select 5 missions (2 weakest category, 2 random, 1 challenge)
  - [ ] Cache in Redis (key: `daily:{user_id}:{date}`, TTL: 24h)
- [ ] Objective grading engine (`internal/simulation/grading/grader.go`):
  - [ ] ObjectiveEvaluator interface
  - [ ] Implement 3 tipe grading (identify_vulnerabilities, exploit_target, analyze_traffic)
  - [ ] Calculate score + XP (base + bonus streak/first-try/mastery/speed)
  - [ ] Unit tests (various answer combinations, edge cases)
- [ ] Usecase:
  - [ ] MissionService.GetDailyMissions (lazy generation jika belum ada)
  - [ ] MissionService.StartMission (validate ownership, update status)
  - [ ] MissionService.SubmitMission (validate answers, call grader, award XP, check level-up, check tool unlock)
  - [ ] MissionService.AbandonMission (set cooldown, update status)
- [ ] Handler:
  - [ ] GET /api/v1/missions/daily
  - [ ] GET /api/v1/missions/daily/:id
  - [ ] POST /api/v1/missions/daily/:id/start
  - [ ] POST /api/v1/missions/daily/:id/submit (rate limit: 5 req/min)
  - [ ] PATCH /api/v1/missions/daily/:id/abandon
- [ ] Create seed data:
  - [ ] 15 missions untuk MVP (pool awal)
  - [ ] Scenario configs untuk tiap mission
  - [ ] Objective configs untuk tiap mission
  - [ ] Mission-tool associations

### Frontend
- [ ] Mission store (Zustand):
  - [ ] Fetch daily missions action
  - [ ] Start mission action
  - [ ] Submit mission action
  - [ ] Abandon mission action
- [ ] Pages:
  - [ ] /office (placeholder untuk 3D world, untuk sekarang hanya button navigate)
  - [ ] /missions (mission board)
- [ ] Components:
  - [ ] MissionBoard (list 5 missions dengan status badges)
  - [ ] MissionCard (title, category, difficulty, XP reward, status)
  - [ ] MissionDetailModal (briefing, tools allowed, objectives hint, start button)
  - [ ] MissionSubmitForm (dynamic form based on objective type)
  - [ ] MissionResultModal (passed/failed, XP breakdown, feedback, level-up notification)
- [ ] Integration test (Playwright):
  - [ ] View daily missions
  - [ ] Start mission
  - [ ] Submit mission (correct answer → passed)
  - [ ] Submit mission (wrong answer → failed/partial credit)

**Definition of Done:**
- User bisa lihat 5 daily missions (reset setiap hari di timezone user)
- User bisa start mission (status → in_progress)
- User bisa submit mission dengan answers
- Grading work (correct answer → full XP, wrong → partial/zero)
- XP awarded & level calculated correctly
- Level-up detected dan notifikasi ditampilkan
- Abandoned mission enforced cooldown 30 menit
- Mission history (last 7 days) work untuk avoid repeat
- Seed data: minimum 15 missions available di database
- Unit test coverage ≥ 70% untuk MissionService & grading engine

---

## Phase 4: Terminal UI (Week 8-9)

### Frontend
- [ ] Terminal store (Zustand):
  - [ ] Command history
  - [ ] Current output
  - [ ] Run tool action (call API)
- [ ] Components:
  - [ ] Terminal component (full-screen overlay atau panel)
  - [ ] TerminalPrompt (input bar dengan autocomplete hints)
  - [ ] TerminalOutput (scrollable, monospace, syntax highlighting)
  - [ ] TerminalHintPanel (collapsible, show allowed tools + example commands)
  - [ ] TerminalHeader (mission title, close button)
- [ ] Terminal features:
  - [ ] Command history (up/down arrow navigate)
  - [ ] Autocomplete tool names (Tab key)
  - [ ] Clear command (Ctrl+L atau `clear`)
  - [ ] Typing effect animation untuk output (300-800ms, skippable dengan click)
  - [ ] Copy output button
- [ ] Output parser/formatter:
  - [ ] Detect output type (table, list, key-value)
  - [ ] Apply syntax highlighting (port numbers, IPs, keywords)
  - [ ] Format tables dengan alignment
- [ ] Styling:
  - [ ] Background blur (depth of field) untuk 3D world di background
  - [ ] Terminal BG `#0B0F14`, text Neon Green `#39FF88`
  - [ ] Font: JetBrains Mono
  - [ ] Responsive (full-screen di mobile)
- [ ] Integration dengan Mission:
  - [ ] Open terminal dari mission detail atau 3D workstation
  - [ ] Pass `daily_mission_id` ke terminal
  - [ ] Show only allowed tools untuk misi tsb
  - [ ] Track tool usage untuk mastery calculation
- [ ] Unit tests (Vitest):
  - [ ] Command parser (split tool slug & args)
  - [ ] Output formatter
- [ ] Integration test (Playwright):
  - [ ] Open terminal dari mission
  - [ ] Run tool → verify output displayed
  - [ ] Command history navigation
  - [ ] Clear terminal

**Definition of Done:**
- Terminal UI bisa dibuka dari mission board
- User bisa ketik command (e.g., `nmap -sV 10.10.10.5`)
- Output ditampilkan dengan format yang benar (tabel, warna)
- Typing effect smooth (bisa di-skip)
- Command history work (up/down arrow)
- Autocomplete tool names work (Tab key)
- Clear command work (Ctrl+L)
- Hint panel show allowed tools + examples
- Tool run integrate dengan backend (API call /tools/run)
- Error handling (tool locked, invalid args, etc.) ditampilkan dengan jelas

---

## Phase 5: 3D World Basic (Week 10-11)

### Frontend
- [ ] R3F (React Three Fiber) setup:
  - [ ] Canvas component dengan basic lighting
  - [ ] OrbitControls atau PointerLockControls (WASD + mouse look)
  - [ ] Scene optimization (Suspense, lazy loading)
- [ ] 3D models (placeholder — bisa pakai primitives dulu):
  - [ ] Player character (capsule atau box sebagai placeholder)
  - [ ] Lobby room (low-poly, 1 ruangan)
  - [ ] Workstation (desk + monitor sebagai interactable object)
  - [ ] NPC mentor (box atau cylinder sebagai placeholder)
- [ ] Player controller:
  - [ ] WASD movement (keyboard)
  - [ ] Mouse look (first-person camera)
  - [ ] Collision detection (simple raycasting)
  - [ ] Animation (idle, walk) — bisa pakai simple position interpolation dulu
- [ ] Interaction system:
  - [ ] Raycast untuk detect interactable objects (workstation, NPC, door)
  - [ ] Hover highlight (outline atau glow effect)
  - [ ] Click atau Press E untuk interact
  - [ ] Open terminal saat interact dengan workstation
  - [ ] Open dialog modal saat interact dengan NPC
- [ ] HUD overlay:
  - [ ] Top bar: avatar, username, level, XP bar
  - [ ] Minimap (opsional, bisa skip untuk MVP)
  - [ ] Interaction prompt (e.g., "Press E to use workstation")
- [ ] Asset loading:
  - [ ] Implement loading priority (essential → deferred → lazy)
  - [ ] Loading screen dengan progress bar
  - [ ] Fallback low-res placeholder (avoid blank screen)
- [ ] Performance optimization:
  - [ ] LOD (Level of Detail) untuk objek jauh
  - [ ] Frustum culling (Three.js default, verify enabled)
  - [ ] Monitor FPS (stats.js, dev mode only)
- [ ] Mobile handling:
  - [ ] Detect device (mobile/desktop)
  - [ ] Disable free-roam di mobile (show tap hotspots only)
  - [ ] Simplified camera (fixed angle, no mouse look)

### Asset Creation (jika ada 3D artist):
- [ ] Player character low-poly model (.glb, Draco compressed)
- [ ] Lobby room modular pieces (wall, floor, ceiling, door)
- [ ] Workstation model (desk, monitor, keyboard, chair)
- [ ] NPC mentor model (humanoid, stylized/cartoon)
- [ ] Toon shader material (cel shading effect)

**Alternative (jika no 3D artist):** Gunakan primitives (box, sphere, cylinder) dengan material warna solid sebagai placeholder. Focus pada interaction logic dulu, ganti asset nanti.

**Definition of Done:**
- 3D lobby room render di browser (low-poly atau placeholder)
- Player bisa jalan dengan WASD + mouse look
- Player bisa interact dengan workstation (click → open terminal)
- Player bisa interact dengan NPC (click → open dialog/mission board)
- Collision detection work (player tidak bisa jalan tembus dinding)
- HUD show avatar, level, XP bar
- Loading screen show saat load 3D assets
- FPS stabil ≥ 30 di device target (desktop mid-range)
- Mobile: tap hotspot work (no free-roam)

---

## Phase 6: Progression (Week 12)

### Backend
- [ ] XP calculation service (`internal/usecase/progression_service.go`):
  - [ ] CalculateXPRequired(level) — implement formula `100 * (level ^ 1.5)`
  - [ ] CalculateLevel(currentXP) — determine level dari total XP
  - [ ] CalculateBonusXP — apply multipliers (streak, first-try, mastery, speed)
  - [ ] Unit tests (verify formula, edge cases)
- [ ] Tool mastery service:
  - [ ] IncrementToolUsage — increment usage_count
  - [ ] CalculateMasteryLevel — determine mastery dari usage_count (e.g., 1-10 usage = level 1, 11-30 = level 2, dst.)
  - [ ] GetMasteryBonusPercent — return +5% per mastery level
- [ ] Usecase:
  - [ ] Update MissionService.SubmitMission → integrate XP calculation dengan bonus
  - [ ] Check level-up setelah award XP
  - [ ] Check tool unlock setelah level-up (call ToolService.CheckUnlocks)
  - [ ] Update user.level, user.xp di database
- [ ] Tool unlock check service:
  - [ ] CheckUnlocks(userID) — scan all locked tools, check if requirements met
  - [ ] Return list newly unlocked tools
  - [ ] Trigger notification/event
- [ ] API:
  - [ ] GET /api/v1/users/me/progression (return level, xp, xp_to_next, tool_mastery list)

### Frontend
- [ ] Progression store (Zustand):
  - [ ] Level, XP, XP to next level
  - [ ] Tool mastery map (tool_slug → mastery_level)
  - [ ] Update actions
- [ ] Components:
  - [ ] XPBar component (progress bar dengan smooth animation)
  - [ ] LevelBadge component (current level display)
  - [ ] LevelUpModal (confetti animation, new level, new tools unlocked)
  - [ ] ToolMasteryCard (tool name, mastery level 1-5, usage count, XP bonus %)
- [ ] Animations:
  - [ ] XP number count-up (500ms, easing)
  - [ ] Progress bar fill animation (smooth transition)
  - [ ] Level-up confetti (particles.js atau react-confetti)
  - [ ] Scale pulse for level badge (1.0 → 1.1 → 1.0)
- [ ] HUD integration:
  - [ ] XP bar show di top bar (persistent)
  - [ ] Level badge show di top bar
  - [ ] Level-up modal auto-popup saat level-up
- [ ] Tool unlock notification:
  - [ ] Toast notification "New tool unlocked: Metasploit"
  - [ ] Badge indicator di tools menu (red dot untuk new tools)

**Definition of Done:**
- XP awarded setelah mission submit dengan bonus calculation correct
- Level calculated correctly (verify dengan manual test)
- Level-up trigger saat XP >= required XP
- Level-up modal show dengan confetti animation
- New tools unlocked saat level-up (verify dengan prerequisite tools)
- Tool mastery increment setiap tool run
- Mastery level calculated correctly (1-5 scale)
- XP bar show di HUD dengan smooth animation
- Unit test coverage ≥ 80% untuk progression service

---

## Phase 7: Polish & MVP Release (Week 13-14)

### Complete Remaining 7 Tools (Total 10 for MVP)
- [ ] Tool #4: theHarvester (reconnaissance)
- [ ] Tool #5: DNSenum (reconnaissance)
- [ ] Tool #6: SQLMap (web scanning)
- [ ] Tool #7: OWASP ZAP (web scanning)
- [ ] Tool #8: Gobuster (web scanning)
- [ ] Tool #9: Metasploit (exploitation)
- [ ] Tool #10: Hydra (exploitation)

Setiap tool butuh:
- [ ] ToolArgSpec (whitelist flags)
- [ ] Simulator implementation
- [ ] Output generator (mirip format asli)
- [ ] Unit tests
- [ ] Seed data: missions yang pakai tool ini

### Seed Data: 15 Missions (Pool untuk Daily Generation)
- [ ] 5 missions category Reconnaissance (beginner/intermediate)
- [ ] 5 missions category Web Scanning (beginner/intermediate)
- [ ] 3 missions category Exploitation (intermediate/advanced)
- [ ] 2 missions category Network Analysis (intermediate)

Setiap mission butuh:
- [ ] Title, briefing_text, category, difficulty
- [ ] scenario_config (fictional hosts, ports, vulns)
- [ ] objective_config (grading criteria)
- [ ] tool associations (mission_tools)

### Sound & Audio
- [ ] Implement sound system:
  - [ ] Howler.js setup
  - [ ] Audio files (SFX + BGM):
    - [ ] Click UI (button.wav)
    - [ ] Mission complete (success.wav)
    - [ ] Level up (levelup.wav)
    - [ ] Terminal keystroke (keystroke.wav, loop)
    - [ ] BGM ambient loop (ambient.mp3, lo-fi synth)
  - [ ] Volume controls (master, SFX, BGM)
  - [ ] Mute toggle
- [ ] Audio settings page
- [ ] Accessibility: subtitle/captions untuk audio cues (text indicator)

### UI Polish
- [ ] Loading states:
  - [ ] Skeleton loaders untuk lists (missions, tools)
  - [ ] Spinner untuk buttons (submit, login)
  - [ ] Progress bar untuk 3D asset loading
- [ ] Error handling:
  - [ ] Toast notifications untuk errors (react-hot-toast atau custom)
  - [ ] Error boundary (React, catch crashes)
  - [ ] Retry button untuk failed API calls
- [ ] Empty states:
  - [ ] No missions available (placeholder text + illustration)
  - [ ] No tools unlocked yet (placeholder)
- [ ] Tooltips:
  - [ ] Tool icons (show tool name on hover)
  - [ ] Mission difficulty badge (explain beginner/intermediate/advanced)
  - [ ] XP bar (show exact XP numbers on hover)
- [ ] Consistency check:
  - [ ] All buttons same style (padding, radius, color)
  - [ ] All panels same style (border, shadow, background)
  - [ ] All text same typography scale (from `DESIGN.md §3`)

### Performance Optimization
- [ ] Frontend bundle analysis (Next.js Bundle Analyzer)
- [ ] Code splitting (dynamic imports untuk heavy components)
- [ ] Image optimization (next/image untuk semua gambar)
- [ ] 3D asset compression verification (Draco active)
- [ ] Lighthouse audit:
  - [ ] Performance score ≥ 70
  - [ ] Accessibility score ≥ 90
  - [ ] Best Practices score ≥ 90
  - [ ] SEO score ≥ 80 (untuk landing page)
- [ ] Backend:
  - [ ] Database query optimization (explain analyze untuk slow queries)
  - [ ] Redis hit rate check (should be ≥ 80% untuk mission pools)
  - [ ] API response time monitoring (avg < 200ms)

### Testing
- [ ] Backend integration tests:
  - [ ] Auth flow (register → login → refresh → logout)
  - [ ] Mission flow (generate → start → run tools → submit)
  - [ ] Tool unlock flow (level up → check unlocks)
- [ ] Frontend E2E tests (Playwright):
  - [ ] Full user journey: register → login → daily missions → start → terminal → submit → level up
  - [ ] Edge cases: rate limiting, token expiry, network error
- [ ] Load testing (optional, bisa pakai k6 atau ab):
  - [ ] 100 concurrent users → API should handle without errors
  - [ ] Daily mission generation under load (simulate morning rush)

### Documentation
- [ ] README.md update:
  - [ ] Project description
  - [ ] Tech stack
  - [ ] Setup instructions (Docker Compose)
  - [ ] Environment variables
  - [ ] How to run tests
- [ ] API documentation (Swagger/OpenAPI):
  - [ ] Generate dari code (swaggo/swag untuk Go)
  - [ ] Host di /api/docs
- [ ] Contributing guide (`CONTRIBUTING.md`):
  - [ ] How to setup local env
  - [ ] Code review checklist
  - [ ] Definition of Done reminder

### Deployment (Staging)
- [ ] Environment setup:
  - [ ] Staging server (DigitalOcean droplet / AWS EC2)
  - [ ] Domain: staging.cyberintern.app
  - [ ] SSL certificate (Let's Encrypt)
- [ ] Docker deployment:
  - [ ] Build production images
  - [ ] Docker Compose production config
  - [ ] Environment variables (secrets via .env)
- [ ] Database:
  - [ ] Run migrations
  - [ ] Seed initial data (10 tools, 15 missions)
- [ ] Monitoring (basic):
  - [ ] Health check endpoint
  - [ ] Log aggregation (journalctl atau simple file log)
  - [ ] Uptime monitoring (UptimeRobot atau Pingdom)

**Definition of Done (MVP Release):**
- [ ] 10 tools available dan functional
- [ ] 15 missions di pool (varied difficulty)
- [ ] Full user journey work end-to-end tanpa blocker bugs
- [ ] Sound & audio controls work
- [ ] UI polished (no glaring visual bugs)
- [ ] Lighthouse score ≥ 70 (performance)
- [ ] No console errors di production build
- [ ] Deployed ke staging environment
- [ ] README.md up-to-date
- [ ] All Critical & High issues dari `REVIEW.md` resolved

---

## Post-MVP Backlog (Future Phases)

### Phase 8: Remaining 28 Tools (Week 15-20)
- [ ] Implement remaining Reconnaissance tools (6 tools)
- [ ] Implement remaining Web Scanning tools (5 tools)
- [ ] Implement remaining Exploitation tools (4 tools)
- [ ] Implement Network Analysis tools (6 tools)
- [ ] Implement Forensics tools (5 tools)
- [ ] Implement Blue Team tools (5 tools)
- [ ] Create missions untuk semua tools baru (target: 50 missions total)

### Phase 9: Career Track System
- [ ] Define career roles (Junior Analyst → Pentester → Red Teamer → Security Lead)
- [ ] Role unlock requirements
- [ ] Role-specific missions
- [ ] Role-specific tools

### Phase 10: Achievement System
- [ ] Implement achievement trigger system (event-based)
- [ ] Create 20+ achievements (lihat `PRD.md §8.3` untuk contoh)
- [ ] Achievement notification system
- [ ] Achievement badge UI

### Phase 11: Leaderboard
- [ ] Implement weekly leaderboard calculation (cron job)
- [ ] Leaderboard API endpoints
- [ ] Leaderboard UI (top 50)
- [ ] Historical leaderboard archive

### Phase 12: Extended 3D World
- [ ] Additional office areas:
  - [ ] SOC (Security Operations Center) room
  - [ ] Server room
  - [ ] Meeting room
  - [ ] Pantry (social area)
  - [ ] HR room (progression/career)
- [ ] NPC mentor interactions (dialog system)
- [ ] Quest/storyline (optional)

### Phase 13: Mobile Optimization
- [ ] Responsive layout refinement
- [ ] Touch gesture support
- [ ] Mobile-specific UI (simplified)
- [ ] Performance optimization untuk mobile devices

### Phase 14: Multiplayer Social (Non-PvP)
- [ ] Presence system (see other players in office)
- [ ] Chat system (text-based, lobby/room)
- [ ] Collaboration mode (optional: shared missions)

---

## Notes

- Task ini adalah **living document**. Update status saat progres.
- Setiap phase bisa overlap (e.g., mulai Phase 3 backend sambil selesaikan Phase 2 frontend).
- Prioritas: **Critical issues dari REVIEW.md harus resolved sebelum Phase 2 dimulai**.
- Definition of Done per phase wajib dipenuhi sebelum lanjut ke phase berikutnya.
- Code review wajib per PR — mengikuti security checklist di `RULES.md §7.2`.
- Test coverage target: usecase/service ≥ 70%, critical path (auth, mission, tool) ≥ 80%.

**Current Status:** Phase 0 (Not Started)
**Target MVP Release:** Week 14 (~ 3.5 bulan dari start)
