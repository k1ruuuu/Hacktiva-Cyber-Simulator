# DESIGN.md — Design System & Art Direction

## 1. Visi Visual
Kombinasi **kantor korporat modern bergaya kartun stylized (toon-shaded)** dengan **UI terminal
hacker klasik (dark, monospace, hijau/cyan neon)** sebagai kontras saat pemain masuk ke "mode
tool". Dunia 3D terasa ramah & approachable; Terminal UI terasa serius & teknis — kontras ini
memperkuat rasa "masuk ke dunia kerja security".

## 2. Palet Warna

### 2.1 Dunia 3D (Office World) — hangat, cerah, ramah
| Nama | Hex | Penggunaan |
|---|---|---|
| Office Cream | `#F5EFE3` | dinding, lantai dasar |
| Slate Blue | `#3B4B6B` | furniture, aksen korporat |
| Aegis Navy | `#1C2433` | branding perusahaan (logo, seragam NPC) |
| Warm Amber | `#E8A33D` | aksen interaktif (highlight objek yang bisa diklik) |
| Soft Teal | `#5FB3A3` | plant, elemen dekorasi |

### 2.2 Terminal / Tool UI — gelap, teknis
| Nama | Hex | Penggunaan |
|---|---|---|
| Terminal BG | `#0B0F14` | background terminal |
| Neon Green | `#39FF88` | teks output sukses/default |
| Cyber Cyan | `#4DD8E8` | highlight command, link |
| Alert Red | `#FF5C5C` | error, vulnerability critical |
| Warn Amber | `#FFC94D` | warning, risk medium |
| Muted Gray | `#8A94A6` | teks sekunder, komentar |

### 2.3 HUD / Overlay Umum
| Nama | Hex | Penggunaan |
|---|---|---|
| Panel BG | `#1C2433` @ 90% opacity | mission board, dialog box |
| Text Primary | `#F5F7FA` | |
| Text Secondary | `#A9B2C3` | |
| Success | `#39D98A` | |
| Danger | `#FF5C5C` | |

## 3. Tipografi

- **UI Umum / HUD**: `Inter` (Google Fonts) — clean, sangat legible di berbagai ukuran.
- **Terminal / Tool Output**: `JetBrains Mono` — monospace, dirancang untuk kode/terminal.
- **Judul/Headline in-game (mission board, dialog mentor)**: `Space Grotesk` — sedikit karakter
  "tech" tanpa mengorbankan keterbacaan.

Skala tipografi (rem, base 16px):
`xs 0.75 / sm 0.875 / base 1 / lg 1.125 / xl 1.25 / 2xl 1.5 / 3xl 2 / 4xl 2.5`

## 4. Gaya Visual 3D

- **Rendering**: toon/cel shading (gradient map sederhana di material Three.js), outline tipis
  pada karakter (mirip Genshin Impact-lite / Fortnite-lite, tapi lebih minim detail untuk performa
  web).
- **Karakter**: proporsi sedikit chibi (kepala agak besar), ekspresif untuk NPC mentor.
- **Environment**: low-poly modular kit (dinding, meja, kursi, komputer sebagai modul reusable)
  agar level design cepat & ringan di-load browser.
- **Lighting**: lighting statis/baked untuk performa, 1 directional light utama (siang hari kantor)
  + ambient occlusion ringan.
- **Kamera**: default third-person follow cam, opsi first-person di Settings.

## 5. Terminal UI (Tool Runner)

- Full-panel overlay saat "duduk" di workstation, dunia 3D di-blur di background (depth of field)
  untuk fokus.
- Struktur: `Prompt bar` (input command) → `Output area` (scrollable, monospace) → `Hint panel`
  (collapsible, berisi bantuan sintaks tanpa membocorkan jawaban misi).
- Output tools mengikuti format asli tool sebisa mungkin (tabel Nmap, request/response Burp,
  dsb.) agar transferable ke dunia nyata.
- Animasi output: typing effect ringan (bukan instan) untuk kesan "sedang memproses" — durasi
  singkat (300–800ms), jangan mengganggu pemain yang ingin cepat.

## 6. Komponen UI Utama

| Komponen | Deskripsi |
|---|---|
| Mission Board Panel | List 5 misi harian, status badge (pending/in_progress/completed) |
| Dialog Box (NPC) | Portrait NPC kiri, teks kanan, tombol "Lanjut"/pilihan dialog |
| Terminal Window | Lihat §5 |
| Tool Reference Card | Modal berisi info edukasi 1 tool (fungsi asli, contoh command) |
| HUD Top Bar | Avatar, level, XP bar, streak counter |
| Toast Notification | XP gained, level up, achievement unlocked |
| Leaderboard Panel | Tab mingguan, list rank + avatar + xp |

## 7. Motion & Feedback

### 7.1 Interactive States
Berlaku untuk semua komponen interaktif (button, link, card yang clickable):

| State | CSS/Style | Transition |
|---|---|---|
| Default | opacity: 100% | - |
| Hover | opacity: 90% | 150ms ease |
| Active | opacity: 80%, scale: 0.98 | 100ms ease |
| Disabled | opacity: 40%, cursor: not-allowed | - |
| Loading | opacity: 60%, pulse animation 1.5s infinite | - |
| Focus (keyboard) | outline: 2px solid Cyber Cyan, offset: 2px | instant |

### 7.2 Animation Timing Constants
```css
--timing-instant: 100ms;   /* Feedback langsung (button press) */
--timing-fast: 200ms;       /* UI transition (panel open/close) */
--timing-normal: 300ms;     /* Tool output typing effect */
--timing-slow: 500ms;       /* Page transition, level up */
```

**Usage Guidelines:**
- Instant (100ms): Hover states, button feedback
- Fast (200ms): Modal/panel animations
- Normal (300ms): Terminal output, tooltip
- Slow (500ms): Screen transitions, confetti animation

### 7.3 Specific Animations

- **Level up:** Partikel/confetti ringan (durasi 2s) + sound cue singkat + scale pulse (1.0 → 1.1 → 1.0)
- **Tool run sukses:** Output text color Neon Green, subtle glow effect
- **Tool run gagal:** Output text color Alert Red, subtle shake (2px horizontal, 100ms × 3)
- **Mission complete:** Badge slide-in dari kanan (500ms ease-out) + checkmark animation
- **XP gain:** Number count-up animation (500ms) + progress bar fill

- Level up: partikel/confetti ringan + sound cue singkat.
- Tool run sukses vs gagal: warna output (hijau vs merah) + subtle screen shake sangat halus
  hanya untuk hasil kritikal (opsional, bisa dimatikan di accessibility settings).
- Semua animasi punya opsi "Reduce Motion" di Settings.

## 8. Aksesibilitas
- Kontras teks minimal WCAG AA di semua panel UI (terutama Terminal: Neon Green di atas
  Terminal BG sudah memenuhi AA).
- Ukuran font terminal bisa di-scale (Settings: Small/Medium/Large).
- Colorblind-safe alternative untuk indikator risk (ikon, bukan cuma warna: 🟢🟡🔴 + label teks).

### 8.1 Keyboard Navigation
- Semua interactive elements accessible via Tab
- Focus indicator jelas (outline 2px Cyber Cyan)
- Terminal UI: Ctrl+L untuk clear, Ctrl+C untuk cancel (browser-safe shortcuts)
- Modal/Panel: Esc untuk close
- Mission board: Arrow keys untuk navigate, Enter untuk select

### 8.2 Screen Reader Support
- Semantic HTML (nav, main, article, aside)
- ARIA labels untuk icon-only buttons
- ARIA live regions untuk dynamic content (XP updates, notifications)
- Alt text untuk 3D scene fallback (jika WebGL tidak support)

### 8.3 Reduce Motion
Setting "Reduce Motion" (mengikuti prefers-reduced-motion) akan:
- Disable confetti/particle effects
- Disable screen shake
- Replace slide/fade dengan instant appear
- Keep only essential feedback (color change, opacity)

## 9. Responsive Design

### 9.1 Breakpoints (Tailwind)
| Breakpoint | Width | Layout Adaptations |
|---|---|---|
| **sm** | 640px+ | Mobile landscape — minimal UI, simplified HUD |
| **md** | 768px+ | Tablet — sidebar collapse, touch-friendly buttons |
| **lg** | 1024px+ | Desktop — full UI, keyboard shortcuts enabled |
| **xl** | 1280px+ | Wide desktop — sidebar + info panels side-by-side |
| **2xl** | 1536px+ | Ultra-wide — mission board + terminal side-by-side layout |

### 9.2 Mobile Adaptations (sm/md)
**Office 3D World:**
- Disable free-roam (performance constraint)
- Tap hotspots only untuk interaksi (workstation, NPC, door)
- Simplified camera: fixed angle, no mouse look
- Lower polygon count untuk models (LOD aggressive)

**Terminal UI:**
- Full-screen modal (no 3D background blur — save GPU)
- Virtual keyboard friendly (avoid iOS keyboard bugs)
- Font size larger (16px min untuk readability)
- Hint panel collapse by default (save screen space)

**Mission Board:**
- Vertical list instead of grid
- Accordion-style expansion per mission
- Swipe gesture untuk navigate missions

**HUD:**
- Bottom bar (mobile ergonomics) instead of top-right
- Simplified stats (hide less important info)
- Hamburger menu untuk settings

### 9.3 Touch Optimizations
- Button min height 44px (Apple HIG recommendation)
- Spacing between interactive elements min 8px
- Swipe gestures: left/right untuk navigate, down untuk close modal
- Long-press untuk context menu (tool info, mission details)

## 10. Icon System

### 10.1 Icon Library
- **Primary:** Lucide Icons (https://lucide.dev)
  - Rationale: Open-source, React support, consistent style, 1000+ icons
  - Style: Outline (stroke-based), modern, minimal
  - Format: SVG (inline untuk performance)

### 10.2 Icon Sizes
```css
--icon-sm: 16px;   /* Inline text, badges */
--icon-base: 24px; /* Buttons, menu items */
--icon-lg: 32px;   /* Tool cards, feature highlights */
--icon-xl: 48px;   /* Achievement badges, level-up */
```

### 10.3 Color Treatment
- **Default:** inherit text color via `currentColor` (SVG fill/stroke)
- **Hover:** inherit hover state dari parent
- **Status icons:**
  - Success: `#39D98A` (Success green)
  - Warning: `#FFC94D` (Warn Amber)
  - Error: `#FF5C5C` (Alert Red)
  - Info: `#4DD8E8` (Cyber Cyan)

### 10.4 Custom Tool Icons (38 tools)
- Path: `public/assets/icons/tools/`
- Format: SVG, 32×32 viewBox, monochrome (single color untuk consistency)
- Naming: `{tool-slug}.svg` (e.g., `nmap.svg`, `metasploit.svg`)
- Design: Simplified representation tool function (bukan logo asli — licensing concern)
  - Nmap: Radar/network grid icon
  - SQLMap: Database + magnifying glass
  - Metasploit: Shield + wrench
  - Wireshark: Shark fin + network cable
  - Etc.

> Custom icons di-design konsisten dengan Lucide style (outline, 2px stroke).

## 11. Sound Design (Ringkas)
- Ambient kantor (keyboard typing jauh, obrolan samar) — loop halus, volume rendah default.
- SFX: klik UI, notifikasi misi, keystroke di terminal, level up jingle pendek.
- BGM: lo-fi/synth ringan saat eksplorasi; sedikit lebih tense (synth minor) saat mode terminal
  aktif untuk misi difficulty tinggi.

### 11.1 Audio Settings
- Master volume slider (0-100%)
- SFX volume (separate dari BGM)
- BGM volume (separate dari SFX)
- Mute all (quick toggle)

**Accessibility:** Subtitles/captions untuk semua audio cues (e.g., "Mission complete sound")

## 12. Referensi Style (Mood)
Kombinasi mood: kehangatan visual **Cult of the Lamb / Untitled Goose Game** (untuk dunia office)
+ estetika terminal **hacker retro-futuristik** (mirip Hacknet/Uplink) untuk mode tool.
