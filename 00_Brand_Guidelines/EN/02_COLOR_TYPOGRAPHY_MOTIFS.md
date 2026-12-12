# 02 — Color System, Accessibility, Typography & Visual Motifs

Every color, typeface pairing, and geometric element used in **Persatuan Sains & Matematik SMJK Heng Ee** posters and videos traces directly back to the DNA of the society logo.

---

## 1. Official Color System

### A. Primary Brand Palette (Extracted Directly from Master Logo)
These five colors are fixed and must never be approximated by eye:

| Color Name | Swatch Source in Logo | HEX | RGB | HSL | Approx. CMYK (Print) | Functional Role |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Crimson Red** | "S" inner semicircles & "M" lower wedge | `#EC1A24` | `236, 26, 36` | `357°, 85%, 51%` | `0, 89, 85, 7` | Urgent CTAs, registration deadlines, competition badges, energy highlights |
| **Royal Blue** | "S" outer crescents (`恒毅中学`/`数理学会`) | `#2D308D` | `45, 48, 141` | `238°, 52%, 36%` | `68, 66, 0, 45` | Academic headlines, formal certificates, category tags, secondary panels |
| **Deep Navy** | "M" right structural pillar | `#25215F` | `37, 33, 95` | `244°, 48%, 25%` | `61, 65, 0, 63` | Structural headers, dark poster cards, video lower-third backing |
| **Cyan Blue** | "M" left ascending blade | `#00AAEA` | `0, 170, 234` | `196°, 100%, 46%` | `100, 27, 0, 8` | STEM accents, icons, motion trails, data callouts, highlights on dark navy |
| **Midnight Ink** | 2-line Malay wordmark | `#070A20` | `7, 10, 32` | `233°, 64%, 8%` | `78, 69, 0, 87` | Primary dark text (replaces harsh `#000000` black), dark video stage backgrounds |

### B. Supporting Surface & Neutral Palette (For Layouts & Video UI)
| Role | Name | HEX | RGB | Usage |
| :--- | :--- | :--- | :--- | :--- |
| **Primary Light Canvas** | Pure White | `#FFFFFF` | `255, 255, 255` | Clean poster ground, logo badge cards, light-mode video intros/outros |
| **Secondary Surface** | Lab Ice Tint | `#F4F7FB` | `244, 247, 251` | Subtle card containers, metadata boxes, table zebra rows, info panels |
| **Hairline / Grid** | Slate Rule | `#DCE4F0` | `220, 228, 240` | `1 px` STEM background coordinate grids, dividers between co-brands |
| **Secondary Text** | Muted Navy-Slate | `#4A5168` | `74, 81, 104` | Captions, footnotes, image credits, subtle English/BM sub-labels on light |
| **Accessible Cyan (Text on White)** | Deep Cerulean *(UI only)* | `#0076A8` | `0, 118, 168` | *Only* when blue/cyan small links or clickable labels must sit on `#FFFFFF` (`5.05:1` contrast) |

### C. Color Proportion Rules (60–30–10 Balance)
* **Light Academic Theme** *(Workshops, AGM Notices, Seminars, Certificates)*:
  * **65%** `#FFFFFF` / `#F4F7FB` (Clean breathing space)
  * **25%** `#070A20` / `#25215F` / `#2D308D` (Typographic authority & header bars)
  * **10%** `#00AAEA` + `#EC1A24` (Sharp directional accents & focal CTAs)
* **Dark STEM / Olympiad Theme** *(Competitions, Robotics/Math Quests, Video Openings)*:
  * **60%** `#070A20` / `#25215F` (Deep stage backdrop)
  * **25%** `#FFFFFF` (High-contrast copy + white badge card housing the logo)
  * **15%** `#00AAEA` + `#EC1A24` (High-energy `61°` geometric slashes & highlight stats)

> **Print Note (CMYK):** `#00AAEA` Cyan and `#2D308D` Royal Blue shift duller on uncoated photocopy paper. When printing high-impact posters on coated art card (`157–260 gsm`), request digital/offset CMYK proofs; avoid printing dark `#070A20` large solid backgrounds on school inkjets (prefer Light Academic Theme to save ink and avoid banding).

---

## 2. Accessibility & Contrast Pairing Matrix

Verified WCAG 2.1 contrast ratios for exact brand colors:

| Foreground / Text | Background | Contrast Ratio | Design Ruling |
| :--- | :--- | :--- | :--- |
| `#070A20` Midnight Ink | `#FFFFFF` White | **`19.57:1`** | **PASS (AAA)** — Ideal for all body copy, dates, venues, and fine print |
| `#25215F` Deep Navy | `#FFFFFF` White | **`14.37:1`** | **PASS (AAA)** — Ideal for poster headlines and section banners |
| `#2D308D` Royal Blue | `#FFFFFF` White | **`10.94:1`** | **PASS (AAA)** — Ideal for subheadings and bilingual category headers |
| `#00AAEA` Cyan Blue | `#070A20` Midnight Ink | **`7.40:1`** | **PASS (AAA)** — Ideal for glowing labels, timecodes, and highlighted stats in dark mode/video |
| `#00AAEA` Cyan Blue | `#25215F` Deep Navy | **`5.43:1`** | **PASS (AA)** — Approved for bold subheadings and lower-third role labels |
| `#EC1A24` Crimson Red | `#FFFFFF` White | **`4.43:1`** | **LARGE TEXT / GRAPHIC ONLY** — Passes AA Large (`≥18 pt` or `≥14 pt` bold). Do **not** use for small body text on white |
| `#FFFFFF` White | `#EC1A24` Crimson Red | **`4.43:1`** | Use bold/semibold `≥14 pt` (`≥19 px`) inside Crimson CTA pills (`"DAFTAR SEKARANG"`) |
| `#00AAEA` Cyan Blue | `#FFFFFF` White | **`2.65:1`** | **FAILS WCAG** — **Strictly prohibited for text on white.** Use only for decorative bars, icons, or triangles, or substitute `#0076A8` (`5.05:1`) for small text |
| `#EC1A24` Crimson Red | `#2D308D` / `#25215F` | **`2.47:1` / `3.24:1`** | **FAILS WCAG** — Never set red text on dark blue or blue text on red |

---

## 3. Bilingual / Trilingual Typography System

Because SMJK Heng Ee materials regularly span **Bahasa Melayu, English, and Simplified Chinese (`简体中文`)**, the typography stack pairs geometric precision with crisp CJK legibility across free tools (Canva, Figma, Google Workspace, CapCut, DaVinci Resolve, Premiere Pro).

### A. Locked Reference Faces (Logo Only — Do Not Retype)
* **Latin Wordmark:** Copperplate Gothic (Small Caps style).
* **Chinese Emblem Characters (`恒毅中学` / `数理学会`):** Rounded-corner Geometric Heiti (`黑体`).

### B. Approved Working Typefaces (Posters & Video)
| Role | Primary Choice (Free / Google Fonts) | Fallback (Office / Canva / System) | Styling Notes |
| :--- | :--- | :--- | :--- |
| **Latin Display / Headlines** | **Montserrat** *(Bold `700`, ExtraBold `800`)* | **Poppins** / **Outfit** | Clean geometric stems match the "M" geometry; use tight tracking (`-0.02em`) on large titles |
| **Latin Body / Metadata / Captions** | **Inter** *(Regular `400`, Medium `500`, SemiBold `600`)* | **Plus Jakarta Sans** / **Arial** | High x-height makes dates, rooms, and QR instructions legible at a glance |
| **Simplified Chinese (`中文`)** | **Noto Sans SC (`思源黑体`)** *(Bold `700`, Medium `500`, Regular `400`)* | **PingFang SC** / **Microsoft YaHei** | Matches the clean modern Heiti inside the "S" emblem; never use Ming/Songti serif for modern STEM promos unless strictly ceremonial |
| **STEM / Data / Timecodes / Formulas** | **JetBrains Mono** *(Medium `500`, Bold `700`)* | **Roboto Mono** / **Consolas** | Tabular numerals (`tabular-nums`) for timestamps, competition codes, countdowns, and math notation |
| **Ceremonial Accent *(Optional)*** | **Cinzel** *(SemiBold `600`)* | **Copperplate** | Strictly for formal award certificates or plaque headers echoing the wordmark — never use in body copy or social captions |

### C. Optical Sizing & Trilingual Alignment Rules
1. **CJK-to-Latin Optical Balance:** Simplified Chinese characters occupy a fuller square em-box than Latin letters. When placing Chinese alongside English/BM on the same line or stacked badge, set **`Noto Sans SC` ~`6–8%` smaller** than `Montserrat`/`Inter` (e.g., `24 pt` Latin paired with `22 pt` Chinese) so visual weights match.
2. **Line Height:**
   * Latin Headlines: `1.08 – 1.15`
   * Latin Body Copy: `1.35 – 1.45`
   * Chinese Body / Subtitles: `1.45 – 1.55` (Chinese needs slightly taller leading to prevent dense stroke crowding).
3. **Letter Case Discipline:**
   * All-caps headlines are approved for short event titles (`"MINGGU SAINS & MATEMATIK 2026"`) with `+0.04em` letter spacing.
   * Keep multi-sentence descriptions, rules, and instructions in **Sentence Case** (`Inter Regular`) for rapid reading.

---

## 4. Brand Graphic Motifs (Derived from the Logo)

To ensure every poster and video frame feels unmistakably like **Persatuan Sains & Matematik SMJK Heng Ee**—even before the viewer spots the logo—build layouts using three signature geometric motifs:

### Motif 1: The `61°` M-Slash (`60.8°` Angle)
* **Source:** Both the `#00AAEA` cyan blade and `#25215F` navy shoulder inside the "M" rise at **`60.8°` from horizontal** (`29.2°` off vertical).
* **How to Use:**
  * Slanted split backgrounds (e.g., left `61°` navy panel meeting a crisp white canvas).
  * Angled photo frames or slanted end-caps on headline banners and video lower thirds.
  * Accent corner wedges using paired `#00AAEA` Cyan + `#EC1A24` Crimson strips separated by a clean white channel (mirroring the M's diagonal channel).
* **Rule:** Always lock diagonals to **`61°` (or `-61°`)**. Never mix arbitrary `45°` or `30°` diagonal cuts in the same design.

### Motif 2: The Interlocking S-Arc
* **Source:** The overlapping `#2D308D` royal-blue and `#EC1A24` crimson crescent arcs of the "S" emblem.
* **How to Use:**
  * Circular speaker/student portrait frames surrounded by a dual-tone `270°` `#2D308D` arc and `180°` `#EC1A24` offset inner ring.
  * Animated circular progress rings, orbital diagrams, and video countdowns.

### Motif 3: Precision STEM Coordinate Grid
* **Source:** Scientific precision and mathematical graphing.
* **How to Use:**
  * Subtle `1 px` square grid (`#DCE4F0` at `40–60%` opacity on white; `#FFFFFF` at `6–10%` opacity on `#070A20`) placed behind focal art.
  * Minimal vector annotations (`+` crosshairs, `π`, `∑`, `Δ`, geometric vector lines) strictly as quiet texture—never overlapping body copy or QR codes.