# MVGR App — 70-20-10 Redesign Interactive Preview

Private interactive browser preview of the redesigned **MVGR College of Engineering (Autonomous)** native Android Jetpack Compose app (`com.aswin.mvgr`, `v1.0.16`).

> Access is restricted to repository collaborators only. GitHub does not render `.html` files inline or keep GitHub Pages private on GitHub Free/Pro—follow the steps below to open the preview locally in any browser.

---

## How to View the Preview (Collaborators)

1. Click **`<> Code`** (green button above) → **`Download ZIP`**.
2. Extract/unzip the folder.
3. Double-click **`index.html`** to open the interactive preview directly in Chrome, Edge, or Safari.
   *(Or run `python -m http.server 4173` inside the extracted folder and open `http://127.0.0.1:4173/`.)*

> Keep `ic_splash_logo.png` in the same folder as `index.html` so the MVGR crest loads properly.

*(Want a private clickable link that opens on a phone without downloading? Connect this private repo to **Cloudflare Pages** and protect it with **Cloudflare Access** free tier—allowlisting only your and your collaborator's email addresses.)*

---

## Highlights

- **70-20-10 Design System**
  - **70% Neutral Canvas:** Light (`#F8F9FB` / `#FFFFFF`) and pure OLED Black Dark Mode (`#000000` / `#0F0F10` / `#1C1C1E` / `#2C2C2E`).
  - **20% Ink & Structure:** High-contrast typography, 1px hairline borders, tabular numerals (`tabular-nums`), and anchor summary cards.
  - **10% Accent & Semantics:** Cobalt accent (`#1D4ED8` light / `#60A5FA` dark) plus semantic success, warning, and danger tokens.
- **Floating Sliding-Pill Bottom Navigation**
  - Frosted glass capsule bottom bar across 5 tabs (`Home`, `Academics`, `CampX`, `Campus`, `Transit`).
  - Supports both **tapping** and **horizontal drag/scrubbing** with a continuous spring-sliding active pill indicator.
- **R24 (R24M) Academic Regulations & Curriculum Integration**
  - **SGPA Calculator (`R24 | R23 | R20`):** R24M 10-point absolute grading (`A+`–`E`, `F`, `Ab`) and R20/R23 (`O`, `A+`–`C`, `F`) with automatic grade translation, live `CGPA × 10` percentage conversion, Award of Class readout, `localStorage` persistence, and one-tap **CSE R24M Sem I–VIII** course presets.
  - **R24M Explorer (`Rules | Syllabus | Tracks`):** Regular (160 cr) & Lateral Entry (120 cr) rules, Honors eligibility, attendance/condonation/promotion rules, CA/SA evaluation patterns, NEP 2020 Multiple Entry/Exit table, 11 malpractice clauses, 24×7 Anti-Ragging Helpline (`1800-425-1288`), full CSE Sem I–VIII syllabus, 6 Elective/Honor threads (`CS-AI&ML`, `BI`, `DS`, `Enterprise`, `ICB`, `Networks`), and 3 EOEC clusters (`BMC`, `IAC`, `CSC`).
- **Campus Features**
  - **Home:** Unified instant search (including `R24` jump), institutional KPI strip, swipeable notice banner, 4×2 quick actions grid, expandable 12 placements list, campus bulletins, and Card/List events toggle.
  - **CampX:** Portal launcher guide and 8 step-by-step ERP modules.
  - **Campus:** 9 departments (including ECE & MBA filters), faculty/labs/highlights/curriculum detail tabs (with CSE R24M breakdown), contacts directory, theme switcher, and beta testers sheet.
  - **Transit:** 24 college bus routes (A–X) with stop-level search, route pinning, and stop timeline overlay.

---

## Files

| File | Purpose |
| :--- | :--- |
| `index.html` | Self-contained interactive preview (HTML, CSS, JS, and embedded sanitized data) |
| `ic_splash_logo.png` | MVGR institutional crest used in the header and splash preview |
| `.nojekyll` | Static-site marker (kept in case Pages/static hosting is used later) |
| `README.md` | Viewing instructions, features, and R24M notes |

---

## Source Discrepancy Notes (Official R24M PDF)

- **Honors extra credits:** PDF p.3 & p.27 cite **18 extra credits (178 total)**, while p.5, p.13 & p.18 cite **16 extra credits (176 total)**.
- **Year III exit:** Table on p.18 lists **B.Voc (136 cr)** while prose on p.19 mentions **B.Sc. Engg (120 cr)**.
- **IAC course code prefixes:** PDF tables mix `R24MIACT` and `R24MAICT` prefixes for certain IAC cluster electives.

---

## Privacy & Limitations

- All 19 personal `@gmail.com` student beta tester emails were stripped before pushing; only public institutional `@mvgrce.edu.in` directory contacts remain.
- This repository contains only the interactive web preview, not the native Android source code or APK.
- Remote campus news/event images load live when reachable and fall back gracefully offline.
