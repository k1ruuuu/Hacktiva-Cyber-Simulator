# SCHEMAS.md — JSONB Schema Reference

> Dokumentasi lengkap untuk field JSONB di database (scenario_config, objective_config, device_info, dll.)

---

## 1. Overview

Beberapa tabel di database menggunakan JSONB untuk fleksibilitas data yang complex. Dokumen ini
mendefinisikan schema JSON yang valid untuk setiap field tersebut, termasuk TypeScript interfaces
dan Go structs.

---

## 2. ScenarioConfig (`missions.scenario_config`)

### 2.1 Purpose
Mendefinisikan "dunia fiktif" untuk 1 misi: daftar host, port, service, vulnerability, kredensial, dll.
Tool simulator membaca config ini untuk generate output yang sesuai dengan skenario.

### 2.2 TypeScript Interface
```typescript
interface ScenarioConfig {
  fictional_hosts: FictionalHost[];
  credentials?: Credential[];       // optional: untuk exploit missions
  network_traffic?: TrafficLog[];   // optional: untuk network analysis missions
  web_application?: WebAppConfig;   // optional: untuk web scanning missions
}

interface FictionalHost {
  ip: string;                       // format: "10.10.10.5"
  hostname?: string;                // optional: "aegis-webserver-01"
  os?: string;                      // optional: "Linux Ubuntu 20.04"
  open_ports: Port[];
}

interface Port {
  port: number;                     // 1-65535
  service: string;                  // "ssh", "http", "mysql", etc.
  version?: string;                 // "OpenSSH 8.2p1", "Apache 2.4.49"
  risk: "low" | "medium" | "high" | "critical";
  note_ref?: string;                // educational reference (e.g., "Mirip CVE-2021-41773")
  vulnerability?: Vulnerability;    // optional: untuk exploitation missions
}

interface Vulnerability {
  cve_id?: string;                  // "CVE-2021-41773" (educational reference)
  type: string;                     // "path_traversal", "sql_injection", "rce", etc.
  exploitable: boolean;
  notes?: string;
}

interface Credential {
  username: string;
  password: string;
  service: string;                  // "ssh", "ftp", "mysql", etc.
  valid: boolean;                   // true = credential valid, false = decoy
}

interface TrafficLog {
  protocol: string;                 // "HTTP", "FTP", "SMTP"
  src_ip: string;
  dst_ip: string;
  payload: string;                  // packet payload (text/hex)
  finding?: string;                 // "plain_text_password", "session_cookie"
}

interface WebAppConfig {
  url: string;                      // "http://10.10.10.5"
  technologies: string[];           // ["Apache", "PHP", "MySQL"]
  vulnerabilities: WebVuln[];
}

interface WebVuln {
  type: string;                     // "sql_injection", "xss", "path_traversal"
  endpoint: string;                 // "/admin.php?id=1"
  exploitable: boolean;
}
```

### 2.3 Go Struct
```go
// internal/domain/scenario.go
package domain

type ScenarioConfig struct {
    FictionalHosts []FictionalHost `json:"fictional_hosts"`
    Credentials    []Credential    `json:"credentials,omitempty"`
    NetworkTraffic []TrafficLog    `json:"network_traffic,omitempty"`
    WebApplication *WebAppConfig   `json:"web_application,omitempty"`
}

type FictionalHost struct {
    IP        string `json:"ip"`
    Hostname  string `json:"hostname,omitempty"`
    OS        string `json:"os,omitempty"`
    OpenPorts []Port `json:"open_ports"`
}

type Port struct {
    Port          int            `json:"port"`
    Service       string         `json:"service"`
    Version       string         `json:"version,omitempty"`
    Risk          string         `json:"risk"` // low/medium/high/critical
    NoteRef       string         `json:"note_ref,omitempty"`
    Vulnerability *Vulnerability `json:"vulnerability,omitempty"`
}

type Vulnerability struct {
    CVEID       string `json:"cve_id,omitempty"`
    Type        string `json:"type"`
    Exploitable bool   `json:"exploitable"`
    Notes       string `json:"notes,omitempty"`
}

type Credential struct {
    Username string `json:"username"`
    Password string `json:"password"`
    Service  string `json:"service"`
    Valid    bool   `json:"valid"`
}

type TrafficLog struct {
    Protocol string `json:"protocol"`
    SrcIP    string `json:"src_ip"`
    DstIP    string `json:"dst_ip"`
    Payload  string `json:"payload"`
    Finding  string `json:"finding,omitempty"`
}

type WebAppConfig struct {
    URL             string    `json:"url"`
    Technologies    []string  `json:"technologies"`
    Vulnerabilities []WebVuln `json:"vulnerabilities"`
}

type WebVuln struct {
    Type        string `json:"type"`
    Endpoint    string `json:"endpoint"`
    Exploitable bool   `json:"exploitable"`
}
```

### 2.4 Example JSON (Nmap Mission)
```json
{
  "fictional_hosts": [
    {
      "ip": "10.10.10.5",
      "hostname": "aegis-webserver-01",
      "os": "Linux Ubuntu 20.04",
      "open_ports": [
        {
          "port": 22,
          "service": "ssh",
          "version": "OpenSSH 8.2p1",
          "risk": "low"
        },
        {
          "port": 80,
          "service": "http",
          "version": "Apache 2.4.49",
          "risk": "high",
          "note_ref": "Mirip pola CVE-2021-41773 (path traversal)",
          "vulnerability": {
            "cve_id": "CVE-2021-41773",
            "type": "path_traversal",
            "exploitable": true,
            "notes": "Educational reference — tidak real exploit"
          }
        },
        {
          "port": 3306,
          "service": "mysql",
          "version": "MySQL 5.7",
          "risk": "medium"
        }
      ]
    }
  ]
}
```

### 2.5 Example JSON (Web Scanning Mission)
```json
{
  "fictional_hosts": [
    {
      "ip": "10.10.10.10",
      "hostname": "aegis-shop",
      "open_ports": [
        {
          "port": 80,
          "service": "http",
          "version": "Nginx 1.18",
          "risk": "medium"
        }
      ]
    }
  ],
  "web_application": {
    "url": "http://10.10.10.10",
    "technologies": ["Nginx", "PHP", "MySQL"],
    "vulnerabilities": [
      {
        "type": "sql_injection",
        "endpoint": "/product.php?id=1",
        "exploitable": true
      },
      {
        "type": "xss",
        "endpoint": "/search.php?q=test",
        "exploitable": true
      }
    ]
  }
}
```

---

## 3. ObjectiveConfig (`missions.objective_config`)

### 3.1 Purpose
Mendefinisikan kriteria kelulusan misi dan grading logic. Setiap tipe objective punya schema berbeda.

### 3.2 TypeScript Interface (Base)
```typescript
interface ObjectiveConfig {
  type: ObjectiveType;
  criteria: any;              // specific to type
  grading: GradingConfig;
}

type ObjectiveType =
  | "identify_vulnerabilities"
  | "exploit_target"
  | "analyze_traffic"
  | "enumerate_services"
  | "crack_password"
  | "extract_data";

interface GradingConfig {
  full_credit_xp: number;
  partial_credit_xp?: number;
  penalty_per_wrong?: number;
  min_xp?: number;            // default 0 (tidak bisa negatif)
}
```

### 3.3 Type-Specific Schemas

#### Type 1: Identify Vulnerabilities
```typescript
interface IdentifyVulnerabilitiesObjective {
  type: "identify_vulnerabilities";
  criteria: {
    required_ports: number[];          // ports yang HARUS diidentifikasi
    required_risk_levels: ("low" | "medium" | "high" | "critical")[];
    min_correct: number;                // minimum correct answers
    allow_extra: boolean;               // apakah boleh submit lebih dari required?
  };
  grading: {
    full_credit_xp: number;             // semua correct
    partial_credit_xp: number;          // minimal correct terpenuhi tapi tidak semua
    penalty_per_wrong: number;          // per wrong answer (negative XP)
    min_xp: number;
  };
}
```

**Example JSON:**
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

**Grading Logic:**
```go
func GradeIdentifyVulnerabilities(answers map[string]interface{}, objective ObjectiveConfig) (int, error) {
    submittedPorts := answers["vulnerable_ports"].([]int)
    requiredPorts := objective.Criteria["required_ports"].([]int)
    
    correctCount := 0
    for _, port := range submittedPorts {
        if contains(requiredPorts, port) {
            correctCount++
        }
    }
    
    wrongCount := len(submittedPorts) - correctCount
    
    if correctCount == len(requiredPorts) {
        return objective.Grading.FullCreditXP, nil // full credit
    } else if correctCount >= objective.Criteria["min_correct"].(int) {
        xp := objective.Grading.PartialCreditXP - (wrongCount * objective.Grading.PenaltyPerWrong)
        if xp < objective.Grading.MinXP {
            xp = objective.Grading.MinXP
        }
        return xp, nil // partial credit
    } else {
        return objective.Grading.MinXP, nil // failed
    }
}
```

---

#### Type 2: Exploit Target
```typescript
interface ExploitTargetObjective {
  type: "exploit_target";
  criteria: {
    required_credential?: {           // optional: untuk password crack missions
      username: string;
      password: string;
    };
    required_payload?: string;        // e.g., "reverse_shell", "sql_injection"
    strict_match: boolean;            // true = exact match, false = fuzzy
  };
  grading: {
    full_credit_xp: number;
    partial_credit_xp?: number;       // jika payload benar tapi tidak complete
  };
}
```

**Example JSON:**
```json
{
  "type": "exploit_target",
  "criteria": {
    "required_credential": {
      "username": "admin",
      "password": "admin123"
    },
    "required_payload": "reverse_shell",
    "strict_match": false
  },
  "grading": {
    "full_credit_xp": 150,
    "partial_credit_xp": 75
  }
}
```

---

#### Type 3: Analyze Traffic
```typescript
interface AnalyzeTrafficObjective {
  type: "analyze_traffic";
  criteria: {
    required_protocol: string;                          // "HTTP", "FTP", etc.
    required_findings: string[];                        // ["plain_text_password", "session_cookie"]
    min_correct: number;
  };
  grading: {
    full_credit_xp: number;
    per_finding_xp: number;                             // XP per finding correct
  };
}
```

**Example JSON:**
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

---

#### Type 4: Enumerate Services
```typescript
interface EnumerateServicesObjective {
  type: "enumerate_services";
  criteria: {
    required_services: string[];                        // ["ssh", "http", "mysql"]
    min_correct: number;
  };
  grading: {
    full_credit_xp: number;
    partial_credit_xp: number;
  };
}
```

**Example JSON:**
```json
{
  "type": "enumerate_services",
  "criteria": {
    "required_services": ["ssh", "http", "mysql"],
    "min_correct": 2
  },
  "grading": {
    "full_credit_xp": 80,
    "partial_credit_xp": 40
  }
}
```

---

#### Type 5: Crack Password
```typescript
interface CrackPasswordObjective {
  type: "crack_password";
  criteria: {
    correct_password: string;
    hash_type?: string;                                 // "md5", "sha256", "bcrypt"
  };
  grading: {
    full_credit_xp: number;
  };
}
```

**Example JSON:**
```json
{
  "type": "crack_password",
  "criteria": {
    "correct_password": "password123",
    "hash_type": "md5"
  },
  "grading": {
    "full_credit_xp": 100
  }
}
```

---

#### Type 6: Extract Data
```typescript
interface ExtractDataObjective {
  type: "extract_data";
  criteria: {
    required_data: string[];                            // ["database_name", "table_count", "admin_email"]
    strict_match: boolean;
  };
  grading: {
    full_credit_xp: number;
    per_data_xp: number;
  };
}
```

**Example JSON:**
```json
{
  "type": "extract_data",
  "criteria": {
    "required_data": ["customers_db", "users_table", "admin@example.com"],
    "strict_match": false
  },
  "grading": {
    "full_credit_xp": 150,
    "per_data_xp": 50
  }
}
```

---

### 3.4 Go Struct (Union Type via Interface)

```go
// internal/domain/objective.go
package domain

type ObjectiveConfig struct {
    Type     string                 `json:"type"`
    Criteria map[string]interface{} `json:"criteria"`
    Grading  GradingConfig          `json:"grading"`
}

type GradingConfig struct {
    FullCreditXP    int `json:"full_credit_xp"`
    PartialCreditXP int `json:"partial_credit_xp,omitempty"`
    PenaltyPerWrong int `json:"penalty_per_wrong,omitempty"`
    MinXP           int `json:"min_xp,omitempty"`
    PerFindingXP    int `json:"per_finding_xp,omitempty"`
    PerDataXP       int `json:"per_data_xp,omitempty"`
}

// Type-specific unmarshaling dapat dilakukan di usecase layer
```

---

## 4. DeviceInfo (`user_sessions.device_info`)

### 4.1 Purpose
Tracking device info untuk session management & security audit.

### 4.2 TypeScript Interface
```typescript
interface DeviceInfo {
  browser: string;      // "Chrome 120", "Firefox 115", "Safari 16"
  os: string;           // "Windows 11", "macOS Ventura", "Ubuntu 22.04", "iOS 17"
  ip: string;           // "1.2.3.4"
  user_agent?: string;  // full user-agent string (optional)
}
```

### 4.3 Go Struct
```go
type DeviceInfo struct {
    Browser   string `json:"browser"`
    OS        string `json:"os"`
    IP        string `json:"ip"`
    UserAgent string `json:"user_agent,omitempty"`
}
```

### 4.4 Example JSON
```json
{
  "browser": "Chrome 120",
  "os": "Windows 11",
  "ip": "192.168.1.100",
  "user_agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0.0.0 Safari/537.36"
}
```

### 4.5 Parsing (Backend)
```go
import "github.com/mssola/user_agent"

func ParseDeviceInfo(r *http.Request) DeviceInfo {
    ua := user_agent.New(r.Header.Get("User-Agent"))
    
    browser, version := ua.Browser()
    os := ua.OS()
    ip := getClientIP(r) // helper function, check X-Forwarded-For, X-Real-IP, RemoteAddr
    
    return DeviceInfo{
        Browser:   fmt.Sprintf("%s %s", browser, version),
        OS:        os,
        IP:        ip,
        UserAgent: r.Header.Get("User-Agent"),
    }
}
```

---

## 5. ToolArgs (`tool_runs.input_args`)

### 5.1 Purpose
Log input arguments yang dipakai user untuk run tool (untuk replay & analytics).

### 5.2 TypeScript Interface
```typescript
interface ToolArgs {
  raw_command: string;        // original command user input (e.g., "nmap -sV 10.10.10.5")
  parsed: ParsedCommand;
}

interface ParsedCommand {
  base_command: string;       // "nmap"
  flags: Record<string, string>; // {"-sV": "", "-p": "80,443"}
  positionals: string[];      // ["10.10.10.5"]
}
```

### 5.3 Go Struct
```go
type ToolArgs struct {
    RawCommand string        `json:"raw_command"`
    Parsed     ParsedCommand `json:"parsed"`
}

type ParsedCommand struct {
    BaseCommand string            `json:"base_command"`
    Flags       map[string]string `json:"flags"`
    Positionals []string          `json:"positionals"`
}
```

### 5.4 Example JSON
```json
{
  "raw_command": "nmap -sV -p 80,443 10.10.10.5",
  "parsed": {
    "base_command": "nmap",
    "flags": {
      "-sV": "",
      "-p": "80,443"
    },
    "positionals": ["10.10.10.5"]
  }
}
```

---

## 6. ToolOutput (`tool_runs.output_result`)

### 6.1 Purpose
Log output hasil simulasi tool (untuk replay & grading).

### 6.2 TypeScript Interface
```typescript
interface ToolOutput {
  raw_output: string;                   // text output (mirip tool asli)
  parsed_result: any;                   // structured data (specific to tool)
  execution_time_ms: number;
  error?: string;                       // jika tool run gagal
}
```

### 6.3 Go Struct
```go
type ToolOutput struct {
    RawOutput       string                 `json:"raw_output"`
    ParsedResult    map[string]interface{} `json:"parsed_result"`
    ExecutionTimeMs int                    `json:"execution_time_ms"`
    Error           string                 `json:"error,omitempty"`
}
```

### 6.4 Example JSON (Nmap)
```json
{
  "raw_output": "PORT     STATE  SERVICE  VERSION\n22/tcp   open   ssh      OpenSSH 8.2p1\n80/tcp   open   http     Apache 2.4.49\n3306/tcp open   mysql    MySQL 5.7",
  "parsed_result": {
    "open_ports": [22, 80, 3306],
    "services": [
      {"port": 22, "service": "ssh", "version": "OpenSSH 8.2p1"},
      {"port": 80, "service": "http", "version": "Apache 2.4.49"},
      {"port": 3306, "service": "mysql", "version": "MySQL 5.7"}
    ]
  },
  "execution_time_ms": 234,
  "error": null
}
```

---

## 7. PrerequisiteToolIDs (`tools.prerequisite_tool_ids`)

### 7.1 Purpose
Array of tool UUIDs yang harus unlocked sebelum tool ini bisa unlocked.

### 7.2 TypeScript
```typescript
type PrerequisiteToolIDs = string[]; // array of UUIDs
```

### 7.3 Go
```go
type PrerequisiteToolIDs []string // []uuid.UUID in practice
```

### 7.4 Example JSON
```json
["a1b2c3d4-uuid-tool-nmap", "e5f6g7h8-uuid-tool-nikto"]
```

---

## 8. RequiredMastery (`tools.required_mastery`)

### 8.1 Purpose
Map tool slug → required mastery level (e.g., butuh Nmap mastery ≥ 2).

### 8.2 TypeScript
```typescript
type RequiredMastery = Record<string, number>; // { "nmap": 2, "whois": 1 }
```

### 8.3 Go
```go
type RequiredMastery map[string]int
```

### 8.4 Example JSON
```json
{
  "nmap": 2,
  "whois": 1
}
```

---

## 9. Validation Rules (Summary)

### 9.1 ScenarioConfig
- `fictional_hosts` WAJIB ada (min 1 host)
- `ip` harus valid IPv4 format
- `port` harus 1-65535
- `risk` harus salah satu dari: low, medium, high, critical

### 9.2 ObjectiveConfig
- `type` harus valid ObjectiveType
- `criteria` wajib sesuai dengan type (validate di backend saat save mission)
- `grading.full_credit_xp` harus > 0
- `grading.min_xp` default 0 (tidak boleh negatif)

### 9.3 DeviceInfo
- `browser` & `os` bisa free text (hasil parsing user-agent)
- `ip` harus valid IPv4/IPv6

### 9.4 ToolArgs
- `raw_command` max 500 chars (sesuai `SECURITY.md §2.1`)
- `parsed.base_command` harus match tool slug

---

## 10. Version History

| Version | Date | Changes |
|---|---|---|
| 1.0 | 2025-01-XX | Initial schema documentation |

---

**Note:** Schema ini dapat evolve seiring development. Update dokumen ini setiap kali ada perubahan
struktur JSONB. Jika adding new ObjectiveType, tambahkan di section 3.3 dengan contoh lengkap.
