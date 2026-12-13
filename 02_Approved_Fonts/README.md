# 02 — Approved Fonts & Usage Guide

**Persatuan Sains & Matematik, Sekolah Menengah (J.K.) Heng Ee**<br>
Language: English · [Chinese version](README_zh-CN.md)

This directory contains the society's approved fonts for posters, videos, slides, official letters, and certificates. All included families use the **SIL Open Font License 1.1 (OFL-1.1)**. Keep the license file in each font folder when using or redistributing the files.

> **Golden rule:** This library contains static `.ttf` fonts only. Do not mix variable-font copies of these families with the approved static files; keeping one static set makes family and weight selection more consistent across the society's target apps.

## 1. Font inventory

| Folder | Family | Included styles | Primary role | License |
| :--- | :--- | :--- | :--- | :--- |
| `01_Montserrat/` | **Montserrat** | Regular (400), Italic, Medium (500), Medium Italic, SemiBold (600), SemiBold Italic, Bold (700), Bold Italic, ExtraBold (800), ExtraBold Italic, Black (900) | Latin headlines and focal text: English/Malay poster headlines, event labels, video hooks, and the first line of lower thirds. | SIL OFL 1.1 |
| `02_Inter/` | **Inter** | Regular (400), Italic, Medium (500), Medium Italic, SemiBold (600), SemiBold Italic, Bold (700), Bold Italic | Latin body and information text: dates, venues, rules, italic scientific names, lower-third roles, bilingual captions, and credits. | SIL OFL 1.1 |
| `03_Noto_Sans_SC/` | **Noto Sans SC** | Regular (400), Medium (500), SemiBold (600), Bold (700), ExtraBold (800) | The approved family for Simplified Chinese headlines, body copy, captions, buttons, and certificate headings. | SIL OFL 1.1 |
| `04_JetBrains_Mono/` | **JetBrains Mono** | Regular (400), Italic, Medium (500), Medium Italic, SemiBold (600), Bold (700), Bold Italic | Monospaced STEM and technical data: competition IDs, timecodes, countdowns, formulas, code, short URLs, and end-credit role labels. | SIL OFL 1.1 |
| `05_Cinzel/` | **Cinzel** | Regular (400), SemiBold (600), Bold (700) | Ceremonial serif, restricted to formal certificates (`Sijil Penghargaan`) and plaque headings. | SIL OFL 1.1 |

## 2. Font selection by use

### A. Society logo — do not retype

| Element | Rule |
| :--- | :--- |
| English wordmark `PERSATUAN SAINS & MATEMATIK` / `SEKOLAH MENENGAH (J.K.) HENG EE` | Never recreate it with a font. Use the official vector SVG or high-resolution trimmed PNG in `01_Master_Logos/`. |
| Chinese school and society names inside the emblem | Never retype or alter them. Use an official master with a white backing or the approved white badge card (V1/V2). |

### B. Posters and promotional materials

| Element | English / Malay | Simplified Chinese | Styling |
| :--- | :--- | :--- | :--- |
| Event headline | **Montserrat** ExtraBold (800) or Bold (700) | **Noto Sans SC** ExtraBold (800) or Bold (700) | Latin tracking `−0.02em` (`+0.04em` for short all-caps titles); line height `1.08–1.15`. Chinese should be `6–8%` smaller than same-level Latin text. |
| Oversized number / year / prize (`2026`, `RM 500`, `61°`) | **Montserrat** Black (900) or ExtraBold (800) | — | Use only for focal statistics or competition slogans. |
| Category tag / subheading / card title | **Montserrat** SemiBold (600) or Medium (500) | **Noto Sans SC** SemiBold (600) or Medium (500) | Examples: `BENGKEL STEM`, `PERTANDINGAN`, `NOTIS MESYUARAT`. |
| Urgent CTA / deadline extension badge | **Montserrat** Bold (700) or **Inter** SemiBold (600) | **Noto Sans SC** Bold (700) or SemiBold (600) | White text on a `61°`-cut `#EC1A24` badge; minimum `14 pt` / `19 px`. |
| Date / time / venue / fee labels | **Inter** Bold (700) | **Noto Sans SC** SemiBold (600) or Medium (500) | Pair with `#F4F7FB` cards and small `#2D308D` / `#00AAEA` icons. |
| Body copy / rules / details | **Inter** Regular (400) | **Noto Sans SC** Regular (400) | Use sentence case. Latin leading `1.35–1.45`; Chinese leading `1.45–1.55`. Minimum `9 pt` for print and `26–28 px` for social graphics. |
| Scientific Latin names / foreign terms / notes | **Inter** Italic (400) or Medium Italic (500) | **Noto Sans SC** Regular (400) | Examples: *Homo sapiens*, *Guru Penasihat*. Do not artificially slant Chinese text. |
| QR short URL / competition ID / formula | **JetBrains Mono** Regular (400) or Medium (500) | — | Monospaced alignment keeps `0`/`O` and `1`/`l` distinct. Check less common formula symbols in the target app before export. |

### C. Video production (`16:9` and `9:16`)

| Element | English / Malay | Simplified Chinese | Production notes |
| :--- | :--- | :--- | :--- |
| Tier 1 opening (`4–4.5s`) | Approved pre-rendered master | Approved pre-rendered master | Use `04_Video_Asset_Kit/01_Intros_PreRendered/`; do not retype master artwork. |
| Tier 2 short-video hook (`9:16`, first `2.5s`) | **Montserrat** ExtraBold (800) | **Noto Sans SC** ExtraBold (800) or Bold (700) | White `#FFFFFF` text inside a dark `#070A20` rounded pill. |
| Tier 2 small society tag (`PSM SMJK Heng Ee`) | **Montserrat** SemiBold (600) or **Inter** SemiBold (600) | — | Place with the V3 emblem in the upper-left safe area (`y ≈ 280 px`). |
| Tier 3 formal event title card (`6–8s`) | **Montserrat** Bold (700) for title + **Inter** Medium (500) for theme/year | **Noto Sans SC** Bold (700) for title + Medium (500) for subtitle | For Science and Mathematics Week openings, assembly recaps, and award ceremonies. |
| Lower third, line 1 (name) | **Montserrat** Bold (700) | **Noto Sans SC** Bold (700) | `32–36 px`; use `#070A20` on white or `#FFFFFF` on dark. |
| Lower third, line 2 (role/class) | **Inter** Medium (500) | **Noto Sans SC** Medium (500) | `22–24 px`; use `#2D308D` on white or `#00AAEA` on dark (e.g. `Pengerusi / 5S1`). |
| Bilingual captions | **Inter** SemiBold (600); use SemiBold Italic for emphasis | **Noto Sans SC** Medium (500) | `44–52 px` for `16:9`, `54–64 px` for `9:16`; at most two lines (`≤38` Latin or `≤18` Chinese characters). |
| Tier 1 outro (`16:9` CTA and social account) | **Montserrat** SemiBold (600) + **Inter** Medium (500) + **JetBrains Mono** Regular (400) for URLs | **Noto Sans SC** Medium (500) for Chinese text | Example: `Terima Kasih / Thank You`, `@psm_hengee`. |
| Tier 2 credits (`8–12s`) | Roles: **JetBrains Mono** Bold (700)/Medium (500) or **Montserrat** SemiBold (600); names: **Inter** Regular (400)/Medium (500) | **Noto Sans SC** Regular (400)/Medium (500) | Use static paged cards rather than fast scrolling credits. Set copyright text in Inter Regular. |
| Tier 3 vertical CTA (`9:16`) | **Montserrat** Bold (700) | **Noto Sans SC** Bold (700) or SemiBold (600) | White text on `#EC1A24`; keep clear of the bottom `440 px` UI overlay zone. |
| Timecode / countdown / data marker | **JetBrains Mono** Bold (700) or Medium (500) | — | Monospaced figures prevent digits from shifting. |

### D. Certificates and plaques

| Element | English / Malay | Simplified Chinese | Notes |
| :--- | :--- | :--- | :--- |
| Certificate heading (`SIJIL PENGHARGAAN` / `CERTIFICATE OF ACHIEVEMENT`) | **Cinzel** SemiBold (600) | **Noto Sans SC** Bold (700) | Cinzel is restricted to formal certificate and plaque headings; do not use it for everyday posters or social body copy. |
| Award level (`JOHAN` / `CHAMPION`) | **Cinzel** Bold (700) | **Noto Sans SC** Bold (700) | — |
| Formal lead-in (`DENGAN INI DISAHKAN` / `PRESENTED TO`) | **Cinzel** Regular (400) | **Noto Sans SC** Medium (500) | — |
| Recipient name | **Montserrat** Bold (700) or **Cinzel** Bold (700) | **Noto Sans SC** Bold (700) | Check Chinese names for complete, clear glyphs. |
| Award description / date / signatory role | **Inter** Regular (400) or Medium (500) | **Noto Sans SC** Regular (400) | — |

### E. Slides, minutes, and STEM worksheets

| Element | English / Malay | Simplified Chinese | Notes |
| :--- | :--- | :--- | :--- |
| Slide cover / section heading | **Montserrat** Bold (700) | **Noto Sans SC** Bold (700) | — |
| Slide body / official letter / minutes | **Inter** Regular (400), Bold (700), or Italic (400) | **Noto Sans SC** Regular (400) or Medium (500) | Embed fonts when exporting PDFs for external distribution. |
| Formulas / table values / code | **JetBrains Mono** Regular (400) or Medium (500); Inter may be used for symbols it contains | **Noto Sans SC** Regular (400) | Use monospaced faces for aligned numbers. Confirm symbol coverage in the target app before exporting. |

## 3. Trilingual typography and accessibility

1. **Optical size:** Set Noto Sans SC about `6–8%` smaller than Montserrat/Inter when Chinese appears beside or above/below Latin text (e.g. Latin `24 pt` with Chinese `22 pt`; Latin `48 pt` with Chinese `44–45 pt`).
2. **Chinese italics:** Noto Sans SC has no italic style. Do not use faux italic or shear transformations on Chinese text.
3. **Color contrast:**
   - Never use small `#00AAEA` text on white `#FFFFFF` (`2.65:1`). Use `#0076A8` or `#2D308D` for small text on white. Cyan text is reserved for `#070A20` or `#25215F` backgrounds.
   - Do not use `#EC1A24` for small paragraphs on white or dark blue. White on red is reserved for bold CTA labels at `≥14 pt` (`19 px`).

## 4. Installation and tool notes

1. **Windows 10/11:** In each family folder, select the `.ttf` files, right-click, then choose **Install for all users** (use **Show more options** if needed). Remove older variable-font copies of the same families first to avoid duplicate entries.
2. **macOS:** Select the `.ttf` files in a family folder, open them with **Font Book**, and choose **Install Font**.
3. **Canva:** Select the approved family name if it is available in the account's font picker. If Brand Kit font uploads are supported, upload the static `.ttf` files from this directory.
4. **Premiere Pro / After Effects / DaVinci Resolve / CapCut:** Install the fonts at system level and restart the editor. Source files such as `.prproj` or `.fig` should reference the approved families in this library.
5. **Print delivery (`_PRINT.pdf`):** Convert text to outlines before sending final A3/A4/bunting PDFs to an external printer to avoid missing-font or reflow problems.

## 5. Emergency replacements for locked computers

If a locked school computer cannot install this library, use these temporary replacements. They are **not included in this directory** and are not the everyday design standard.

| Approved family | Temporary replacement |
| :--- | :--- |
| **Montserrat** | `Poppins` / `Outfit` |
| **Inter** | `Plus Jakarta Sans` / `Arial` |
| **Noto Sans SC** | `Microsoft YaHei` (Windows) / `PingFang SC` (macOS) |
| **JetBrains Mono** | `Roboto Mono` / `Consolas` |
| **Cinzel** | `Copperplate` |

These are system or web-service alternatives only; do not copy their font files into this shared folder.

## 6. Package sources and static instances

Only static TTF files are distributed here. The source versions and processing are:

| Family | Source | Processing in this directory |
| :--- | :--- | :--- |
| Montserrat | [Google Fonts, pinned commit `97b86ff6f36da243cc5de16185f9e82eebec2970`](https://github.com/google/fonts/tree/97b86ff6f36da243cc5de16185f9e82eebec2970/ofl/montserrat) | The upstream directory contains variable masters rather than a `static/` folder. The official upright and italic masters were instanced at the specified weights and given consistent static style names. |
| Inter | [rsms/inter v4.1](https://github.com/rsms/inter/releases/tag/v4.1) | Eight standard static TTFs were extracted from `extras/ttf/`. `InterVariable` and `InterDisplay` are excluded. |
| Noto Sans SC | [Google Fonts, pinned commit `97b86ff6f36da243cc5de16185f9e82eebec2970`](https://github.com/google/fonts/tree/97b86ff6f36da243cc5de16185f9e82eebec2970/ofl/notosanssc) | The upstream directory contains a variable master rather than a `static/` folder. The official master was instanced at weights 400–800 and given consistent static style names. |
| JetBrains Mono | [JetBrains/JetBrainsMono v2.304](https://github.com/JetBrains/JetBrainsMono/releases/tag/v2.304) | Seven standard static TTFs were extracted from `fonts/ttf/`. Variable and `JetBrainsMonoNL` files are excluded. |
| Cinzel | [Google Fonts, pinned commit `97b86ff6f36da243cc5de16185f9e82eebec2970`](https://github.com/google/fonts/tree/97b86ff6f36da243cc5de16185f9e82eebec2970/ofl/cinzel) | The upstream directory contains a variable master rather than a `static/` folder. The official master was instanced at weights 400, 600, and 700, then given consistent static style names. |

The Google Fonts instances were generated with FontTools `4.69.1`. Each family folder retains its `OFL.txt` or `LICENSE.txt`; font metadata and license text are preserved. Use and redistribution remain subject to each family's OFL-1.1 terms.
