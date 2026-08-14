# RULES.md — Standar Coding & Struktur Proyek

> **Catatan penting:** Brief awal menyebut PSR-12/Laravel — itu standar untuk PHP, sedangkan
> stack proyek ini adalah **Next.js + TypeScript** (frontend) dan **Go** (backend). Dokumen ini
> memakai standar yang setara & relevan untuk stack tersebut, sambil tetap mempertahankan prinsip
> universal yang lu minta: **SOLID** dan **Repository Pattern**.

## 1. Prinsip Umum (Berlaku di Semua Layer)

- **SOLID** wajib diterapkan, khususnya di backend Go (lihat §3).
- **Repository Pattern** wajib untuk semua akses data — usecase/service tidak boleh memanggil
  driver database secara langsung.
- **DRY & KISS** — hindari abstraksi prematur; duplikasi kecil (≤3 baris) lebih baik daripada
  abstraksi yang salah.
- Semua kode publik (exported function/struct/component) wajib punya komentar/doc singkat
  menjelaskan tujuan, kecuali sudah sangat jelas dari nama.
- Tidak ada `console.log` / `fmt.Println` debug yang tertinggal di kode yang di-merge.

---

## 2. Frontend — Next.js + TypeScript

### 2.1 Linting & Formatting
- **ESLint** (config `next/core-web-vitals` + `@typescript-eslint`) + **Prettier**.
- Wajib lulus `npm run lint` & `npm run typecheck` sebelum commit (gunakan Husky pre-commit hook).
- `strict: true` di `tsconfig.json` — tidak boleh ada `any` implisit. `any` eksplisit hanya boleh
  dengan komentar `// TODO: type this properly` + alasan.

### 2.2 Penamaan
| Elemen | Konvensi | Contoh |
|---|---|---|
| Komponen React | PascalCase | `MissionBoard.tsx` |
| Hook custom | camelCase, prefix `use` | `useMissionState.ts` |
| Fungsi/variabel | camelCase | `calculateXpReward()` |
| Konstanta global | UPPER_SNAKE_CASE | `MAX_DAILY_MISSIONS` |
| Tipe/Interface | PascalCase, tanpa prefix `I` | `Mission`, `ToolRunResponse` |
| File non-komponen (util, lib) | kebab-case | `api-client.ts` |
| Folder fitur | kebab-case | `features/mission-board/` |

### 2.3 Struktur Komponen
- Feature-based folder (lihat `SDD.md §5`) — komponen, hook, dan tipe yang hanya dipakai 1 fitur
  disimpan di dalam folder fitur tsb, bukan di `shared/`.
- 1 file = 1 komponen utama (boleh ada sub-komponen kecil privat di file yang sama jika tidak
  dipakai di tempat lain).
- Komponen di atas ~200 baris wajib dipecah.
- State global (Zustand) hanya untuk state lintas fitur (player, mission progress). State lokal
  UI tetap pakai `useState`/`useReducer`.

### 2.4 Data Fetching
- Semua request ke backend lewat `shared/lib/api-client.ts` (wrapper fetch/axios terpusat) — tidak
  ada `fetch()` langsung tersebar di komponen.
- Gunakan React Query untuk caching & loading/error state, bukan `useEffect` manual untuk fetch.

### 2.5 Testing
- Minimal unit test untuk: parser command terminal, logic perhitungan XP/level, reducer state
  penting.
- Naming file test: `*.test.ts(x)` bersebelahan dengan file yang diuji.

---

## 3. Backend — Go

### 3.1 Format & Lint
- Wajib `gofmt` (otomatis) + `golangci-lint` (termasuk `govet`, `staticcheck`, `errcheck`).
- Ikuti [Effective Go](https://go.dev/doc/effective_go) & [Uncle Bob Clean Architecture]
  sebagai referensi struktur (sudah diadaptasi di `SDD.md §4`).

### 3.2 Penamaan
| Elemen | Konvensi | Contoh |
|---|---|---|
| Package | lowercase, singular, tanpa underscore | `mission`, `simulation` |
| Struct/Interface exported | PascalCase | `MissionService`, `ToolRepository` |
| Fungsi/method exported | PascalCase | `GetDailyMissions()` |
| Fungsi/variabel unexported | camelCase | `parseToolArgs()` |
| File | snake_case | `mission_service.go` |
| Interface repository | suffix `Repository` | `UserRepository`, `MissionRepository` |
| Interface usecase/service | suffix `Service` atau `Usecase` (konsisten pilih satu — proyek ini
  pakai `Service`) | `MissionService` |

### 3.3 SOLID di Konteks Go
- **S**: 1 struct/fungsi = 1 tanggung jawab. Contoh: `ToolRunHandler` hanya urus HTTP, bukan
  logic simulasi.
- **O**: Tool simulator baru = implementasi interface `ToolSimulator` baru, tanpa mengubah engine
  inti (`SDD.md §6`).
- **L**: Semua implementasi `Repository` interface harus bisa saling menggantikan tanpa merusak
  behavior yang diharapkan (termasuk mock untuk testing).
- **I**: Interface kecil & spesifik per kebutuhan (`MissionReader`, `MissionWriter` jika perlu
  dipisah), hindari 1 interface raksasa.
- **D**: Usecase bergantung pada interface (`internal/domain`), bukan implementasi konkret
  (`internal/repository/postgres`) — wiring dependency dilakukan di `cmd/server/main.go`.

### 3.4 Repository Pattern (Wajib)
```go
// domain/mission.go
type MissionRepository interface {
    GetByID(ctx context.Context, id uuid.UUID) (*Mission, error)
    ListDailyByUser(ctx context.Context, userID uuid.UUID, date time.Time) ([]DailyMission, error)
}

// repository/postgres/mission_repository.go
type missionRepositoryPG struct{ db *sql.DB }
func NewMissionRepository(db *sql.DB) domain.MissionRepository { return &missionRepositoryPG{db} }
```
Usecase hanya menerima `domain.MissionRepository` (interface), tidak pernah `*sql.DB` langsung.

### 3.5 Error Handling
- Selalu cek & propagate error (`errcheck` akan menolak error yang di-ignore diam-diam).
- Gunakan `fmt.Errorf("context: %w", err)` untuk wrapping, jaga error chain agar bisa di-`errors.Is/As`.
- Error domain (mis. `ErrMissionNotFound`) didefinisikan di `internal/domain/errors.go`, di-mapping
  ke HTTP status code di handler layer — bukan di usecase.

### 3.6 Testing
- Table-driven test standar Go untuk usecase & simulation tool.
- Mock repository via interface (gunakan `mockery` atau hand-written mock sederhana).
- Target coverage: usecase & simulation layer minimal 70%.

### 3.7 SQL Injection Prevention (WAJIB)

**Rules:**
1. **WAJIB** gunakan parameterized query / prepared statement:
   ```go
   // ✅ GOOD
   db.Where("email = ?", email).First(&user)
   db.Exec("UPDATE users SET level = ? WHERE id = ?", level, userID)
   
   // ❌ BAD
   db.Where(fmt.Sprintf("email = '%s'", email)).First(&user)
   query := "UPDATE users SET level = " + strconv.Itoa(level) + " WHERE id = " + userID
   db.Exec(query)
   ```

2. Jika terpaksa raw query (complex query yang susah di-build dengan ORM):
   ```go
   // ✅ GOOD (with placeholder)
   db.Raw("SELECT * FROM users WHERE id = ? AND status = ?", id, status).Scan(&user)
   
   // ✅ GOOD (gunakan sqlc untuk type-safe query)
   // sqlc generate code dari .sql files, tidak bisa injection
   
   // ❌ BAD (string concatenation)
   query := fmt.Sprintf("SELECT * FROM users WHERE id = %s", id)
   db.Raw(query).Scan(&user)
   ```

3. **DILARANG KERAS** string concatenation atau interpolation untuk build query

4. **Code review wajib menolak PR** yang melanggar rule ini (no exception)

5. Dynamic table/column names (jika tidak bisa dihindari): gunakan whitelist validation
   ```go
   // ✅ GOOD
   allowedColumns := map[string]bool{"name": true, "email": true, "level": true}
   if !allowedColumns[sortColumn] {
       return errors.New("invalid sort column")
   }
   query := fmt.Sprintf("SELECT * FROM users ORDER BY %s", sortColumn) // safe karena sudah validated
   ```

---

## 4. Struktur Folder (Rangkuman — detail penuh di `SDD.md`)

```
project-root/
├── frontend/        # Next.js + TS
├── backend/         # Go
├── docs/            # PRD.md, SDD.md, DATABASE.md, API.md, DESIGN.md, RULES.md, CHANGELOG.md
└── docker-compose.yml
```

## 5. Git & Commit Convention
- **Conventional Commits**: `feat:`, `fix:`, `docs:`, `refactor:`, `test:`, `chore:`.
  Contoh: `feat(mission): tambah endpoint POST /missions/daily/:id/submit`
- 1 branch = 1 task/fitur, penamaan `feat/<nama-fitur>`, `fix/<nama-bug>`.
- Setiap PR wajib: lulus lint + test, deskripsi singkat, dan **update `CHANGELOG.md`** sesuai
  format di file tersebut (ini bagian dari Definition of Done, lihat §6).

## 6. Definition of Done (Setiap Task)
Sebuah task baru dianggap selesai jika:
1. Kode lulus lint & type-check (frontend) / `golangci-lint` (backend).
2. Ada test untuk logic baru yang non-trivial.
3. `CHANGELOG.md` sudah diupdate sesuai format di file tersebut.
4. Jika mengubah skema DB/API/design token → dokumen terkait (`DATABASE.md`/`API.md`/`DESIGN.md`)
   sudah disinkronkan di PR yang sama.

## 7. Prinsip Keamanan Kode (Khusus Proyek Ini)
- Tidak boleh ada kode yang melakukan request jaringan nyata ke host di luar sistem sendiri dari
  fitur "tool simulation" (lihat `PRD.md §6` & `SDD.md §6`) — ini non-negotiable, review wajib
  menolak PR yang melanggar ini.
- Semua input command dari user (`Terminal UI`) diperlakukan sebagai **data**, di-parse dengan
  parser terbatas per tool (whitelist flag/format), **tidak pernah** dieksekusi sebagai shell
  command asli di server (no `exec.Command` dari input user).

### 7.1 Input Sanitization Pipeline (Terminal Commands)

**Lihat `SDD.md §6.1` untuk detail lengkap.** Ringkasan:

1. Trim whitespace
2. Check max length (500 chars)
3. Remove null bytes & control characters
4. Validate charset: `^[a-zA-Z0-9\s\-\.\/:]+$` only
5. Replace multiple spaces dengan single space
6. Parse dengan `CommandParser` yang whitelist flags per tool
7. Validate positional args dengan regex pattern (e.g., IP address format)

**Wajib:** Unit test dengan malicious input (`; rm -rf /`, `$(whoami)`, null bytes, SQL injection patterns, etc.) untuk setiap tool parser.

### 7.2 Security Checklist (Pre-Merge)

Setiap PR wajib lulus checklist berikut:

- [ ] Tidak ada `console.log` / `fmt.Println` debug yang tertinggal
- [ ] Tidak ada hardcoded secrets (API keys, passwords, JWT secret)
- [ ] Semua input dari user di-sanitize sebelum dipakai
- [ ] SQL query menggunakan parameterized query (no string concat)
- [ ] Tidak ada `exec.Command` dengan input dari user
- [ ] Error message tidak membocorkan internal info (path, stack trace)
- [ ] CORS config sesuai environment (localhost untuk dev, production domain untuk prod)
- [ ] Rate limiting sudah implemented untuk endpoint kritikal
- [ ] Authentication required untuk endpoint non-publik

**Reject PR jika ada item yang tidak terpenuhi.**
