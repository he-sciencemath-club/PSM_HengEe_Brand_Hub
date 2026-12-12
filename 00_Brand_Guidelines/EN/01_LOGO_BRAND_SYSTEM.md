# 01 — Logo Anatomy, Master Specifications & Brand System

This document defines the structure, technical properties, official variants, clear space, minimum sizes, and permitted/prohibited treatments of the **Persatuan Sains & Matematik, Sekolah Menengah (J.K.) Heng Ee** logo.

---

## 1. Symbolism & Visual Anatomy

The official lockup fuses three tightly integrated components into a single locked identity (`1.282:1` overall aspect ratio):

1. **The "S" Emblem (*Sains / Science*):**
   * Constructed from two interlocking semicircular assemblies tilted in dynamic equilibrium.
   * **Outer Crescents (`#2D308D` Royal Blue):** Carry the Simplified Chinese institutional and society names curved cleanly inside the thick outer arc — **`恒毅中学`** (upper-left arc, reading top-right to bottom-left along the curve) and **`数理学会`** (lower-right arc, reading top-to-bottom along the curve).
   * **Inner Semicircles (`#EC1A24` Crimson Red):** Offset eccentrically inside the blue crescents, separated by a crisp horizontal central channel. Visually evokes scientific balance, cyclical inquiry, and atomic/orbital geometry.

2. **The "M" Emblem (*Matematik / Mathematics*):**
   * Positioned immediately right of the "S" emblem, sharing a cohesive baseline with the lower "S" curve.
   * Built from three sharply beveled geometric polygons sloping upward at **`60.8°` from horizontal** (`~29.2°` off vertical):
     * **Left Ascending Blade (`#00AAEA` Cyan Blue):** Represents forward STEM innovation, optics, and digital technology.
     * **Lower Center Wedge (`#EC1A24` Crimson Red):** Anchors the middle valley of the "M" with energy and focus.
     * **Right Structural Pillar (`#25215F` Deep Navy):** A vertical-right polygon whose `60.8°` left shoulder runs parallel to the cyan-red diagonal channel, representing mathematical rigor and institutional strength.

3. **The Wordmark (`#070A20` Midnight Ink):**
   * Two horizontally aligned lines placed `121 px` (approx. `4.0%` of total logo height) beneath the emblem:
     * **Line 1:** `PERSATUAN SAINS & MATEMATIK`
     * **Line 2:** `SEKOLAH MENENGAH (J.K.) HENG EE`
   * Styled in **Copperplate Gothic Small Caps** (full-height initial capitals with slightly shorter uppercase small caps for subsequent letters, subtle flared glyphic terminals). Note that the wordmark color is **Midnight Ink (`#070A20`)**, *not* pure `#000000` black.

---

## 2. Master File Audit & Critical Engineering Alerts

Inspecting the preserved source PNG ([`psm_heng_ee_full_lockup_source_4096.png`](../../01_Master_Logos/Legacy_Source_DoNotEdit/psm_heng_ee_full_lockup_source_4096.png), `4096 × 4096 px`, 8-bit RGBA) reveals three technical characteristics every designer and video editor **must** handle properly:

### Alert A — Transparent Knockout Interiors (Zero White Pixels)
* The source PNG contains **zero opaque white (`#FFFFFF`) pixels**.
* The horizontal slit in the "S", the channels inside the "M", and all eight Chinese characters (`恒毅中学` and `数理学会`) are **transparent cutouts (`alpha = 0`)**.
* **Consequence:** If placed directly over a dark background, colored gradient, photograph, or video clip, the Chinese characters will turn into the background color/texture and become unreadable, while the `#070A20` wordmark and `#25215F`/`#2D308D` shapes will vanish.
* **Mandatory Fix:** Never place the unbacked cutout PNG over anything darker than `#EEF3F9` or over photography/video. Always use an approved **White-Filled Master** on light tints or the **White-Badge Container Lockup** on dark/photographic media.

### Alert B — Asymmetric Source Canvas Padding
* Tight artwork bounds inside the `4096 × 4096 px` PNG:
  * **Horizontal:** `x = 137` to `3997` (`Width = 3861 px`) — Left margin `137 px`, Right margin `98 px` (`19.5 px` horizontal center offset).
  * **Vertical:** `y = 553` to `3564` (`Height = 3012 px`) — Top margin `553 px`, Bottom margin `531 px`.
* **Consequence:** Centering the raw `4096 × 4096` square file via auto-align tools shifts the logo visibly off-center to the left.
* **Mandatory Fix:** Trim transparent outer padding to the tight `3861 × 3012 px` artwork bounds before exporting master working PNGs/SVGs, or align visually using the trimmed bounding box.

### Alert C — Legacy Baseline Micro-Tilt (`~0.22°`)
* In the source raster file, the wordmark baseline and the "S" horizontal slit exhibit a slight `~0.22°` clockwise tilt (`~15 px` drop across `3852 px` width).
* **Mandatory Fix:** When building the permanent **Master Vector (`SVG` / `AI` / `PDF`)**, rotate `-0.22°` counter-clockwise to level the horizontal wordmark baseline and "M" bottom edges cleanly, and convert the Chinese text knockouts into crisp vector compound paths paired with an optional solid `#FFFFFF` underlay layer.

### Exact Component Proportions (Reference on Tight Artwork Bounds)
| Component | Pixel Span (`4096` source) | Dimensions (`W × H`) | Share of Total Bounds |
| :--- | :--- | :--- | :--- |
| **Complete Full Lockup** | `x: 137–3997`, `y: 553–3564` | `3861 × 3012 px` | `100%` (`1.282:1`) |
| **Emblem Only ("S" + "M")** | `x: 137–3997`, `y: 553–2837` | `3861 × 2285 px` | `75.9%` of total height |
| **"S" Mark Alone** | `x: 137–2507`, `y: 554–2795` | `2371 × 2242 px` | `61.4%` of total width |
| **"M" Mark Alone** | `x: 1996–3996`, `y: 692–2836` | `2001 × 2145 px` | `51.8%` of total width (nested beside "S") |
| **Emblem-to-Text Gap** | `y: 2837–2957` | `121 px` vertical gap | `4.0%` of total height |
| **Wordmark Block (2 Lines)** | `x: 142–3993`, `y: 2957–3563` | `3852 × 607 px` | `20.2%` of total height |

---

## 3. Official Logo Variants & When to Use Each

To protect legibility across print, social media, merchandise, and video, maintain **five standardized master files** in the society's asset repository:

| Variant ID | Visual Treatment | Approved Backgrounds | Primary Use Cases |
| :--- | :--- | :--- | :--- |
| **V1: Primary Full-Color (White-Backed Glyphs)** | Full 5-color emblem + `#070A20` wordmark, with `#FFFFFF` solid fill behind the `恒毅中学` / `数理学会` glyphs and inner emblem channels | Pure White (`#FFFFFF`), Ice Tint (`#F4F7FB`) | Official letters, white posters, presentation title slides, clean video intros/outros |
| **V2: Contained Badge / White Card Lockup** | V1 centered inside a `#FFFFFF` container (`corner radius = 6–8%` of card height, or a `60.8°`-beveled architectural tab) with mandatory clear space inside | Dark Navy (`#070A20`, `#25215F`), gradients, busy photography, video footage | Dark-mode STEM posters, event banners, Instagram photo overlays, video lower-end cards |
| **V3: Emblem-Only Mark ("S" + "M")** | Full-color "S" + "M" without the 2-line Malay wordmark (with `#FFFFFF` glyph fills) | Light surfaces (`#FFFFFF`/`#F4F7FB`) or inside a circular/square white avatar badge | Social media profile icons, favicons, small badges (`< 40 mm`), subtle video corner bugs |
| **V4: Monochrome Midnight (`#070A20`)** | Single-color dark conversion; emblem channels and Chinese characters remain cut out or `#FFFFFF` | Light paper, official stamps, black-and-white worksheets, engraving | Exam headers, B&W photocopies, rubber stamps, watermark certificates |
| **V5: Monochrome Reversed White (`#FFFFFF`)** | Entire emblem & wordmark converted to pure `#FFFFFF` (solid outer ring with knocked-out Chinese glyphs; "M" separated by clear gaps) | Solid `#070A20`, `#25215F`, `#2D308D`, or dark video scenes **only** | Subtle translucent video bugs (`70%` opacity), single-color dark hoodies/lanyards |

> **Preference Rule:** Whenever possible in posters and video openings/endings, prefer **V1 (Light Stage)** or **V2 (White Badge Card)** over V5 so the society's signature four-color STEM palette remains intact.

---

## 4. Clear Space & Minimum Size Standards

### Clear Space (`X`)
* **Definition:** Define **`1X`** as the vertical span from the top of Wordmark Line 1 (`PERSATUAN...`) to the top of Wordmark Line 2 (`SEKOLAH...`), which equals **`~10%` of the rendered logo width** (e.g., for a `1000 px` wide logo, `X = 100 px`; on the `3861 px` master, `X ≈ 386 px`).
* **Rule:** Maintain a minimum unobstructed buffer of **`1X` on all four sides** (Top, Bottom, Left, Right). No headlines, borders, QR codes, partner logos, or graphic patterns may cross inside the `1X` boundary.
* **Inside a White Badge (V2):** Minimum internal padding between the artwork bounds and the badge edge is **`0.75X` to `1X`** (`8–10%` of logo width).

```text
+-------------------------------------------------------+
|                        1X                             |
|    +---------------------------------------------+    |
| 1X |   [  S  ][  M  ]                            | 1X |
|    |   PERSATUAN SAINS & MATEMATIK               |    |
|    |   SEKOLAH MENENGAH (J.K.) HENG EE           |    |
|    +---------------------------------------------+    |
|                        1X                             |
+-------------------------------------------------------+
```

### Minimum Sizes (Legibility Thresholds)
Because the wordmark contains small caps (`(J.K.)`) and detailed Chinese strokes (`毅`, `数`), shrinking the full lockup too far destroys readability:

| Format / Medium | Full Lockup (V1 / V2) Minimum Width | Emblem-Only (V3) Minimum Width | Notes |
| :--- | :--- | :--- | :--- |
| **Print (300 DPI)** | **`40 mm`** (`~4.0 cm`) | **`18 mm`** (`~1.8 cm`) | Below `40 mm`, switch to V3 Emblem-Only and set society name in body type |
| **Digital / Web / Posters** | **`200 px`** | **`48 px`** | `48 px` or smaller favicons/app icons must use V3 |
| **Video (`1920×1080`)** | **`280 px`** (outro / card) | **`90 px`** (corner bug) | Ensure crisp visibility on mobile phones watching 1080p streams |

---

## 5. Placement & Co-Branding Rules

1. **Primary Poster Placement:** Top-left (formal/academic reading flow), Top-center (symmetrical event titles), or Bottom-center/Bottom-left anchor footer. Never tuck the logo tightly into a rounded corner without `1X` padding.
2. **Pairing with SMJK Heng Ee Main School Crest:** When both logos appear on official school posters or certificates:
   * The **SMJK Heng Ee School Crest** always sits **first** (Left in horizontal lockups, or Top-center above society branding).
   * Separate the School Crest and the Society Logo with a vertical `1.5 px` hairline rule (`#DCE4F0` on light, `#FFFFFF` at `35%` opacity on dark), spaced `1X` apart on each side.
   * Match **optical visual weight / height** (typically align emblem heights rather than total width).
3. **External Partners / Sponsors:** Place society identity in the header or primary left footer; place sponsors/partners in a clearly labeled secondary strip (`"Dengan Kerjasama"` / `"In Collaboration With"` / `"联办单位"`).

---

## 6. Prohibited Usage ("Do Not" Rules)

Never alter the master artwork in any of the following ways:

1. **Do NOT stretch or squash:** Always lock aspect ratio (`1.282:1`). Never force-fit into a square or narrow banner by distorting X/Y scales.
2. **Do NOT leave knockouts unbacked on dark/busy surfaces:** Never let dark blue, black, or photos bleed into `恒毅中学` / `数理学会`.
3. **Do NOT recolor individual emblem parts:** Never change `#00AAEA` cyan to neon green, `#EC1A24` red to orange, or merge `#2D308D` and `#25215F` inside the emblem.
4. **Do NOT retype or substitute the wordmark:** Do not delete the wordmark and retype it in Arial, Calibri, or Times New Roman.
5. **Do NOT crop or separate "S" from "M":** Never use only the "S" half or only the "M" half as an official logo (abstract background watermarks at `< 8%` opacity in templates are the only decorative exception).
6. **Do NOT apply heavy effects:** No 3D bevels, outer neon glows, heavy black drop shadows, or harsh outlines around the logo.
7. **Do NOT rotate the static logo:** Keep the baseline horizontal (`0°`). (Dynamic rotation is permitted only mid-animation during the approved Opening reveal before snapping cleanly to `0°`.)
