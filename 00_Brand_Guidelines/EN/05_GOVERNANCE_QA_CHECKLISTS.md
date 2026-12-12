# 05 — Asset Governance, Co-Branding & QA Checklists

Consistent execution across school cohorts requires clean file handovers from one committee batch to the next. This document standardizes storage, file naming, institutional co-branding, approvals, and pre-flight quality checks.

---

## 1. Repository & Folder Taxonomy

Maintain one shared society design drive (Google Drive / OneDrive / Canva Brand Kit) structured as follows:

```text
PSM_HengEe_Brand_Hub/
├── 00_Brand_Guidelines/           # Six guidelines in English and Simplified Chinese (+ future PDF exports)
├── 01_Master_Logos/
│   ├── Vector_Masters/            # Current full-lockup and profile-badge SVGs
│   ├── PNG_Exports_Current/       # Current PNG exports; record background and variant in each filename
│   ├── PNG_Exports_4096_Trimmed/  # Verified 4096-source exports with tight bounds where appropriate
│   └── Legacy_Source_DoNotEdit/   # Preserved original 4096 × 4096 full-lockup PNG
├── 02_Approved_Fonts/             # Approved font files or license/source notes
├── 03_Poster_Templates/           # Editable Canva/Figma/AI files (A3, A4, 4:5 IG, 9:16 Story, Bunting)
├── 04_Video_Asset_Kit/
│   ├── 01_Intros_PreRendered/     # Tier 1 & Tier 3 1080p MP4 + ProRes/WebM alpha wipes
│   ├── 02_Outros_PreRendered/     # Tier 1, Tier 2, Tier 3 outro templates
│   ├── 03_LowerThirds_MOGRT/      # Editable lower thirds & 61-deg transition overlays
│   └── 04_Approved_SFX_BGM/       # Licensed audio tracks & whoosh/chime SFX
└── 05_Events_By_Year/
    ├── _Event_Template/          # Copy this structure for each event
    │   ├── 01_Source_Files/      # Editable .fig / .prproj / .drp / Canva links
    │   ├── 02_Exports_Final/     # Approved print PDFs, social PNGs, video MP4s
    │   └── 03_Archive_Old/       # Superseded _v01, _DEPRECATED files
    └── 2026/
        └── YYYYMMDD_EventSlug/   # One folder per event, copied from the template
```

---

## 2. File Naming & Versioning Rules

Use ASCII characters, underscores (`_`), and ISO dates (`YYYYMMDD`) — **no spaces, no `"final_FINAL_v2_real"` filenames!**

### Syntax
`YYYYMMDD_PSMHE_[EventSlug]_[AssetType]_[Format]_[Lang]_v[XX]_[Status].[ext]`

### Examples
* `20260415_PSMHE_MingguSains_Poster_A3_Bilingual_v01_WIP.fig`
* `20260415_PSMHE_MingguSains_Poster_IG4x5_CN_v02_FINAL.png`
* `20260415_PSMHE_MingguSains_Poster_A3_Bilingual_v02_PRINT.pdf`
* `20260420_PSMHE_OlympiadMath_PromoVideo_16x9_v03_FINAL.mp4`
* `20260420_PSMHE_OlympiadMath_Reel_9x16_v01_REVIEW.mp4`

### Status Tags
* `_WIP` — Work in progress (do not print or post).
* `_REVIEW` — Submitted for Exco / Teacher Advisor review.
* `_FINAL` — Approved for digital posting.
* `_PRINT` — Approved CMYK PDF with `3 mm` bleed & outlined fonts for print shop.
* `_DEPRECATED` — Superseded by an amended version (move to `03_Archive_Old/`).

---

## 3. Co-Branding Hierarchy Rules

When Persatuan Sains & Matematik collaborates with the school administration, other school societies, or external STEM organizations:

1. **With SMJK Heng Ee Main School Crest (Institutional Superior):**
   * School Crest sits **Left** (horizontal lockup) or **Top** (vertical hierarchy).
   * Society Logo (`V1`/`V2`) sits **Right** (or below), separated by `1X` clear space and a `1.5 px` hairline divider (`#DCE4F0` light / `35%` white on dark).
   * Visually match emblem heights so neither feels oversized.
2. **With Peer School Clubs *(e.g., Kelab Robotik, Kelab Komputer, Kelab Astronomi)*:**
   * Keep all peer club emblems at **equal optical height** and equal spacing (`≥ 1X` apart), aligned on a shared horizontal centerline.
3. **With External Sponsors / STEM Partners *(e.g., Universities, Tech Centers)*:**
   * Society + School lockup stays in the **Header** (primary host).
   * External logos sit in a designated **Footer Strip** under a small muted label (`"Dengan Kerjasama / In Collaboration With / 协办单位"`), keeping sponsor marks `≤ 80%` of the society emblem's visual weight.

---

## 4. Approval Workflow & Post-Publish Errata Protocol

### Sign-Off Chain
1. **Creator (AJK Multimedia / Publicity):** Checks spelling, QR scan, resolution, and Guideline Checklists below (`_WIP` → `_REVIEW`).
2. **Design / Video Lead:** Audits logo clear space, color contrast, `61°` consistency, audio loudness, and safe zones.
3. **Society President & Teacher Advisor (`Guru Penasihat`):** Verifies factual accuracy (dates, venue, teacher names, school protocol, lab safety compliance) before tagging `_FINAL` / `_PRINT`.

### Emergency Errata Protocol (If Error Discovered After Publishing)
1. **Social Media:** Edit caption immediately if minor; if the poster graphic/video contains a wrong date, time, venue, or broken QR code, **delete or archive the flawed post**, issue the `_v02_FINAL` correction marked `[KEMAS KINI / UPDATED]` in the caption, and circulate the corrected asset to class WhatsApp groups with a clear `"Sila abaikan poster terdahulu / Please disregard previous poster"` note.
2. **Printed Noticeboards:** Physically remove or cover outdated posters immediately before putting up the corrected print—never leave conflicting dates posted side by side.

---

## 5. Pre-Flight Quality Assurance Checklists

### Checklist A — New Poster Creation
- [ ] **Format & Color Mode:** Correct dimensions (`A3/A4` CMYK `300 DPI` + `3 mm` bleed OR `1080×1350`/`1080×1920` sRGB).
- [ ] **Logo Integrity:** Trimmed `1.282:1` master used; zero stretching; zero unbacked knockouts (`恒毅中学`/`数理学会` crisp white/readable); `1X` clear space unobstructed.
- [ ] **Exact Palette:** Only official HEX/CMYK values (`#EC1A24`, `#2D308D`, `#25215F`, `#00AAEA`, `#070A20`) + `#FFFFFF`/`#F4F7FB`.
- [ ] **Contrast Check:** Zero small `#00AAEA` text on white; zero small `#EC1A24` body text on white or dark blue.
- [ ] **Typography:** `Montserrat`/`Inter` + `Noto Sans SC` (`6–8%` optically smaller than Latin); no typos across BM, EN, and Chinese.
- [ ] **Visual Motif:** Any slanted shapes/dividers locked consistently to `60.8°` (`~61°`).
- [ ] **QR & Logistics:** Scanned physically on at least 2 phones; `≥ 4`-module `#FFFFFF` quiet zone around QR; Date, Day, Time, Venue, Fee, and PIC contact verified by `Guru Penasihat`.

### Checklist B — Amending an Existing Poster
- [ ] **Version Control:** Duplicated source file and incremented `_vXX` before editing; previous final archived if superseded.
- [ ] **Tier Check:** Confirmed whether change is Tier 1 (Copy), Tier 2 (Content/Speaker Swap), or Tier 3 (Cross-Format Reflow—no lazy cropping/stretching!).
- [ ] **Amended Details Verified:** Every changed date, day-of-week (`Isnin/Selasa/...` matches calendar!), room, fee, or QR target double-checked.
- [ ] **Extension Badge (If Applicable):** Deadline extensions use a clean `61°` `#EC1A24` badge with `#FFFFFF` bold text rather than messy overlay text.
- [ ] **Text Overflow & Alignment:** Translated BM/EN/CN lines still fit cleanly inside safe margins with `15–20%` breathing room.

### Checklist C — Video Production (Opening, Body & Ending)
- [ ] **Centered Trimmed Logo:** Motion reveal uses trimmed/centered SVG or `3861×3012` PNG (no `19.5 px` canvas drift).
- [ ] **Opening Verified:** Appropriate tier selected (Tier 1 `4–4.5s` for 16:9; Hook-first + small tag for 9:16 Reels; Tier 3 `6–8s` for formal events); logo sits over `#FFFFFF`/`#F4F7FB` or **V2 White Badge Card** (never raw footage bleed-through into `恒毅中学`/`数理学会`).
- [ ] **Ending Verified:** Clean `61°` wipe into Outro (Tier 1/2/3); YouTube End-Screen boxes or QR quiet zone clear; bottom `440 px` clear on `9:16` Reels/TikTok.
- [ ] **In-Video Graphics:** `61°` lower thirds hold `4–5.5s` cleanly; captions high-contrast (`#FFFFFF` inside dark pill or crisp stroke); corner bug hidden during Intro/Outro.
- [ ] **Safety & Rights:** Lab attire/safety rules obeyed in science clips; BGM/SFX copyright-cleared.
- [ ] **Audio Mix:** Normalized to `-14 LUFS` (web) / `-16 LUFS` (hall), peaks `≤ -1.0 dBTP`, clear audible dialogue with BGM ducked (`-22 to -28 dB`), clean audio tail at ending.
- [ ] **Watch-Through Check:** Entire exported `.mp4` watched end-to-end on **both a phone and a laptop** before publishing.
