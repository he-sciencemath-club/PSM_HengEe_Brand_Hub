# 04 — Video Production, Openings (Intros) & Endings (Outros) Guidelines

This specification defines technical standards, motion language, **Opening sequences**, **Ending sequences**, in-video graphics, audio standards, and amendment workflows for all **Persatuan Sains & Matematik SMJK Heng Ee** video outputs.

---

## 1. Technical Delivery Specs & Safe Zones

| Channel / Format | Resolution | Aspect Ratio | Frame Rate | Codec & Profile | Critical Safe Zones |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **YouTube / School Assembly / Projector *(Master)*** | `1920 × 1080` *(4K `3840 × 2160` optional)* | `16 : 9` | `30 fps` *(or `60 fps` for screen-capture/motion)* | H.264 `.mp4`, High Profile, `15–25 Mbps` (1080p), Rec.709 | Action-safe `93%`; **Title-safe `90%`** (`x: 96–1824`, `y: 54–1026`) |
| **IG Reels / TikTok / YouTube Shorts** | `1080 × 1920` | `9 : 16` | `30 fps` / `60 fps` | H.264 `.mp4`, `12–18 Mbps`, Rec.709 | Keep logos, captions & lower thirds inside **`x: 80–900`**, **`y: 260–1480`** *(top 260 px = handle/status; right 180 px = like/comment icons; bottom 440 px = caption/audio ticker)* |
| **Instagram Feed / Square Recap** | `1080 × 1350` (`4:5`) or `1080 × 1080` (`1:1`) | `4:5` / `1:1` | `30 fps` | H.264 `.mp4`, `10–15 Mbps` | `72 px` margin on all edges |

> **Centering Rule for Motion Editors:** The preserved source PNG ([`psm_heng_ee_full_lockup_source_4096.png`](../../01_Master_Logos/Legacy_Source_DoNotEdit/psm_heng_ee_full_lockup_source_4096.png), `4096 × 4096`) is offset horizontally by `~19.5 px` inside its transparent canvas. Import the verified trimmed [`3861 × 3012` PNG](../../01_Master_Logos/PNG_Exports_4096_Trimmed/psm_heng_ee_full_lockup_3861x3012_trimmed.png) or a centered SVG into Premiere, After Effects, DaVinci Resolve, or CapCut so geometric logo reveals align symmetrically.

---

## 2. Motion Physics & Logo Protection in Video

1. **No Raw Knockouts Over Footage:** Because `恒毅中学` and `数理学会` are transparent knockouts in the source PNG, **never** fade the logo over live video B-roll without either (a) a `#FFFFFF`/`#F4F7FB` solid stage, or (b) an animated **V2 White Badge Card** behind the lockup.
2. **Signature Motion Vocabulary:**
   * **Diagonal Entry (`61°` Wipe):** Panels, blades, and scene transitions slide cleanly along **`60.8°`** (`~61°` from horizontal) — echoing the "M" mark.
   * **Arc Reveal (`S`-Orbit):** Circular masks and dual-color `#2D308D` / `#EC1A24` stroke trim-paths sweep `180°`–`270°` — echoing the "S" mark.
   * **Easing Curve:** Sharp deceleration (`cubic-bezier(0.16, 1, 0.3, 1)` / fast-in, smooth-settle) with `180°` shutter motion blur on fast slides. Avoid bouncy rubber/cartoon wobbles; keep motion crisp, engineered, and scientific.

---

## 3. Opening Sequences (Intros) — Detailed Blueprints

Choose the Opening Tier based on platform and viewer retention goals:

### Intro Tier 1: Standard Society Opening (`4.0 – 4.5 seconds`)
* **Use for:** YouTube videos, event recaps, tutorials, science experiment features, competition promos (`16:9`).
* **Canvas:** Starts on `#070A20` Midnight Ink and transitions cleanly to a bright `#FFFFFF` / `#F4F7FB` logo stage (guaranteeing `100%` legibility for both `#070A20` wordmark and `恒毅中学`/`数理学会`).

| Timecode | Visual Choreography | Audio / SFX Cue |
| :--- | :--- | :--- |
| **`0.00s – 0.55s`** | Two parallel **`61°` blades** (`#00AAEA` Cyan + `#EC1A24` Crimson) slash upward from bottom-left across `#070A20`, pulling open a crisp **`#FFFFFF` / `#F4F7FB`** stage behind them. | Crisp digital whoosh + subtle sub-bass thump |
| **`0.55s – 1.45s`** | Center-left: the two `#2D308D` Royal Blue and `#EC1A24` Crimson **"S" arcs** draw/rotate smoothly into their interlocking offset positions while `恒毅中学` and `数理学会` fade up cleanly inside the arcs. Simultaneously on the right, the `#00AAEA`, `#EC1A24`, and `#25215F` **"M" polygons** slide upward along `61°` into place. | Clean crystalline chime / soft modular synth arpeggio |
| **`1.45s – 2.20s`** | The `121 px` baseline clears via a crisp horizontal mask wipe, revealing **`PERSATUAN SAINS & MATEMATIK`** followed `0.15s` later by **`SEKOLAH MENENGAH (J.K.) HENG EE`** (`#070A20`), settling at `0°` level. | Light mechanical click / harmonic resolve chord |
| **`2.20s – 3.55s`** | **Clean Static Hold (`1.35s`):** Entire lockup breathes slightly (`100% → 102%` gentle optical push) with faint `8%` opacity `#DCE4F0` coordinate grid pulsing lightly behind. | Main music bed establishes rhythm |
| **`3.55s – 4.15s`** | **Exit Transition:** A `61°` `#00AAEA` + `#25215F` slash wipes diagonally across screen to reveal **Scene 1** of the video cleanly. | Quick reverse-slash SFX seamlessly ducking music into voiceover |

### Intro Tier 2: Short-Form Social Hook Bumper (`9:16` Reels / TikTok / Shorts)
* **Golden Retention Rule:** On Reels, TikTok, and Shorts, **DO NOT place a 4-second logo animation at `0.00s`**—viewers scroll away before your content starts!
* **Approved Structure:**
  1. **`0.00s – 2.50s` (The Hook):** Open immediately on engaging STEM action, experiment reaction, or bold question (`Montserrat ExtraBold` + `Noto Sans SC` hook caption in `#FFFFFF` inside `#070A20` pill).
  2. **`0.50s – 3.00s` (Compact Society Tag):** Slide in a small **`61°`-beveled white pill** in the safe top-left (`y ≈ 280 px`) displaying **V3 Emblem-Only** + `"PSM SMJK Heng Ee"` for `2.5s`, then slide out cleanly.
  3. Save the full logo lockup for the punchy **Ending Bumper** (`Tier 3 Outro`).

### Intro Tier 3: Formal Ceremony / Event Title Opening (`6.0 – 8.0 seconds`)
* **Use for:** Annual Science & Maths Week launches, assembly montages, Olympiad opening ceremonies, prize-giving reels.
* **Choreography:**
  * **`0.0s – 3.2s`:** Run **Intro Tier 1** (`0.0s–3.2s`), optionally showing SMJK Heng Ee School Crest first (`1.5s`) or side-by-side (`05` Co-Branding Lockup).
  * **`3.2s – 4.0s`:** Society logo shifts cleanly upward or shrinks into a top header pill (`V2`), as a `61°` `#25215F` Navy title slate slides open.
  * **`4.0s – 7.5s`:** Displays Event Title (`Montserrat Bold`), Chinese Title (`Noto Sans SC Bold`), Theme/Year, and subtle STEM grid motion before cross-dissolving or `61°`-wiping into the main presentation.

---

## 4. Ending Sequences (Outros) — Detailed Blueprints

Every video must end cleanly on brand—never abruptly cut to black on mid-sentence audio!

### Outro Tier 1: Standard `16:9` YouTube / Event Outro (`6.0 – 8.0 seconds`)
* **Background:** `#F4F7FB` Ice Surface (with subtle `#DCE4F0` coordinate grid) OR `#070A20` Midnight Ink (only if logo sits inside a crisp **V2 White Badge Card**).
* **Layout Zones (Respecting YouTube End-Screen Overlays):**
  * **Left Third (`x: 120–720 px`):** Centered **V1/V2 Logo Lockup** (`~480 px` wide) + concise tagline / social handles (`@psm_hengee` or official link) + subtle `"Terima Kasih / Thank You / 谢谢观看"` in `#25215F`/`#00AAEA`.
  * **Right Two-Thirds (`x: 780–1780 px`):** Reserved cleanly for **two `16:9` End-Screen video frames** (or in non-YouTube event promos: a **High-Contrast QR Code Card** on `#FFFFFF` + Registration Date/Venue summary).
* **Timeline:**
  * `0.00s – 0.60s`: `61°` `#00AAEA`/`#EC1A24` wipe enters from bottom-right over final video shot, landing on Outro canvas.
  * `0.60s – 1.40s`: Logo lockup and CTA elements fade/slide cleanly (`15 px` upward settle).
  * `1.40s – 6.80s`: Steady hold for viewers to scan QR or click YouTube cards.
  * `6.80s – 7.50s`: Audio reaches clean final downbeat; visuals hold `0.4s` after chime/music tail before gentle `0.3s` fade to `#070A20` / `#FFFFFF`.

### Outro Tier 2: Recap / Documentary Credit Roll (`8.0 – 12.0 seconds`)
* **Use for:** Science Week aftermovies, committee handover videos, project showcases.
* **Choreography:**
  * **`0.0s – 7.5s`:** `#070A20` Midnight Ink backdrop with faint moving `61°` `#2D308D` geometric lines. Clean **paged cards** (preferred over fast blurry scrolling!) listing roles in `#00AAEA` (`JetBrains Mono` / `Montserrat SemiBold` uppercase) and student/teacher names in `#FFFFFF` (`Inter` / `Noto Sans SC`). Include music attribution if required by license.
  * **`7.5s – 11.5s`:** Wipe cleanly to centered **V2 White Badge Lockup** (`PERSATUAN SAINS & MATEMATIK / SEKOLAH MENENGAH (J.K.) HENG EE`) with `"© 2026 Persatuan Sains & Matematik SMJK Heng Ee"` below in `#4A5168`/`#FFFFFF`.

### Outro Tier 3: Short-Form Social Ending (`2.0 – 3.0 seconds`, `9:16`)
* **Layout (Strict UI Safe Box `y: 350–1350 px`):**
  * **`0.00s – 0.35s`:** Fast `61°` diagonal wipe covering vertical frame (`#FFFFFF` or `#070A20` with `#FFFFFF` card).
  * **`0.35s – 2.50s`:** Centered **V1/V2 Logo Lockup** (`540 px` wide) + single punchy CTA badge (`#EC1A24` pill with `"FOLLOW / DAFTAR SEKARANG / 立即追踪"`) directly beneath. Keep bottom `440 px` completely clear so TikTok/IG captions never cover the society name!

---

## 5. In-Video Graphic Elements & Production Standards

### A. Lower Thirds (Speaker Identification)
* **Structure:** Compact horizontal bar anchored bottom-left (`16:9` at `x: 96 px`, `y: 840 px`; `9:16` centered-left at `x: 80 px`, `y: 1280 px`).
* **Styling:** Left edge features a **`61°` slanted twin accent stripe** (`#00AAEA` `8 px` + `#EC1A24` `4 px`) leading into a `#FFFFFF` (or `#070A20` `92%` opacity) pill card:
  * **Line 1 (Name):** `Montserrat Bold` + `Noto Sans SC Bold`, `32–36 px` (`#070A20` on white, `#FFFFFF` on dark).
  * **Line 2 (Role / Class / Title):** `Inter Medium`, `22–24 px` (`#2D308D` on white, `#00AAEA` on dark — e.g., `Pengerusi / 5S1` or `Guru Penasihat`).
* **Duration:** Animate in `0.35s` → Hold `4.0–5.5s` → Slide back into `61°` bar `0.30s`.

### B. Corner Watermark / Bug
* Use **V3 (Emblem-Only "S+M" inside a faint circular `#FFFFFF` disc)** or **V5 (Monochrome White)** at **`65–75%` opacity**, sized `80–96 px` wide (`1080p`), positioned in the top-right title-safe corner (`16:9`) or top-left below `260 px` (`9:16`).
* **Hide the bug** during Opening, Ending, full-screen slides, and whenever another graphic occupies that corner.

### C. Subtitles & Captions (Bilingual / Accessibility)
* **Style:** `Inter SemiBold` + `Noto Sans SC Medium`, `44–52 px` (`16:9`) or `54–64 px` (`9:16`), centered cleanly inside safe zones.
* **Readability:** Place text inside a `#070A20` rounded pill (`82%` opacity) with `#FFFFFF` text, OR crisp `#FFFFFF` text with `#070A20` `4 px` outline + subtle shadow. Highlight emphasis keywords in `#00AAEA` (never `#00AAEA` over white, and avoid bright `#EC1A24` for whole sentences).
* **Line Limit:** Max 2 lines per cue, max ~38 Latin characters or ~18 Chinese characters per line.

### D. Filming, Lab Safety & Framing Standards
* **Uniform & Safety First:** All student presenters must wear tidy SMJK Heng Ee school uniform or society T-shirt; laboratory demonstrations **must** strictly follow lab safety (lab coats, safety goggles, tied-back hair) — never publish unsafe lab clips!
* **Framing:** Eye-line on upper-third horizontal grid line (`Rule of Thirds`); clean uncluttered lab/classroom backgrounds; avoid shooting directly against bright windows.
* **Color Grading:** Maintain natural skin tones and accurate white balance so society/uniform blues and logo reds stay true to Rec.709.

### E. Audio & Music Guidelines
| Audio Element | Target Level | Guidance |
| :--- | :--- | :--- |
| **Integrated Master Loudness** | **`-14 LUFS`** (Web/Social) / **`-16 LUFS`** (School Hall) | True Peak ceiling **`≤ -1.0 dBTP`** (no clipping/distortion) |
| **Dialogue / Voiceover** | **`-12 dB` to `-6 dB`** peaks | Record with clip-on/shotgun mic in quiet room; apply gentle high-pass (`80 Hz`) & noise reduction |
| **Background Music (BGM)** | **`-22 dB` to `-28 dB`** under voice; **`-14 dB`** in music-only intro/outro | Use upbeat, modern royalty-free STEM tracks (clean synth-pop, light orchestral-tech, lo-fi curiosity). **Check YouTube/IG copyright clearance!** |
| **SFX (Wipes & Callouts)** | **`-16 dB` to `-20 dB`** | Subtle clean whooshes, glass clicks, and UI ticks aligned precisely to `61°` graphic motion |

---

## 6. Amending Existing Video Projects

When updating last year's promo or fixing a published video:
1. **Modular Master Templates:** Store Openings, Endings, and Lower Thirds as reusable **MOGRT / After Effects / CapCut templates** with editable text fields (never bake text directly over the video before saving the project file!).
2. **Changing Event Dates / Details:** Replace the text/QR layer only, verify audio-to-cut timing if spoken dates changed (re-record audio snippet or use a clean `#F4F7FB` updated-date slate card rather than awkward jump cuts), and render a fresh dated version (`_v02`).
3. **Resizing `16:9` Video to `9:16` Reels:** Never leave huge black bars top and bottom with tiny unread text! Re-frame footage (`178%` scale or `Auto Reframe`), swap to **Outro Tier 3**, and re-position lower thirds and captions inside the `y: 260–1480 px` UI safe box.
