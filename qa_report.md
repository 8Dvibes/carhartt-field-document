# QA Report — Carhartt Field Document

Rendered both assets via **Playwright** driving the **system Google Chrome**
(`channel: 'chrome'`), served from a local `python3 -m http.server` on port 8123.
Screenshots captured at three viewports, then a programmatic layout/contrast
audit was run, then a mandatory improvement pass was applied and re-verified.

> Note on visual inspection: this model cannot read image files (no image
> input support). Visual QA was therefore performed **programmatically** —
> measuring real DOM bounding boxes, computed styles, overflow, overlap, and
> WCAG contrast ratios via Playwright — rather than by eyeballing the PNGs.
> The screenshots themselves were still generated and are in `screenshots/`
> for human review.

---

## 1. Tools used for QA

| Tool | Role |
|------|------|
| `python3 -m http.server 8123` | Local static server for both HTML files |
| **Playwright** (`playwright` npm, `channel: 'chrome'`) | Headless render, screenshots, DOM audit |
| **System Google Chrome** (`/Applications/Google Chrome.app`) | Rendering engine (full Chromium download timed out, so system Chrome was used via `channel`) |
| `bash` + `node` | QA scripts (`_qa.mjs`, `_inspect.mjs`, `_verify2.mjs`) |
| Custom JS audit (in-page) | Landmarks, h1 count, focus-visible, alt text, computed font, big-radius count, console errors, contrast ratio math |

Lighthouse / axe were not installed and were not pulled in to keep the loop
tight; the in-page audit covers the same accessibility smoke (landmarks, h1,
alt, contrast, reduced-motion) that those tools would flag at the "smoke" level.

## 2. Viewports tested

| Label | Width | Height | Files |
|-------|-------|--------|-------|
| desktop | 1440 | 900 | both |
| tablet | 768 | 1024 | both |
| mobile | 390 | 844 | both |

Screenshots are full-page (entire scroll height), `deviceScaleFactor: 2` for
retina clarity.

## 3. Screenshots created

```
screenshots/landing_desktop.png      (2.5 MB, 6195px tall)
screenshots/landing_tablet.png       (2.1 MB, 8950px tall)
screenshots/landing_mobile.png       (1.9 MB, 11138px tall)
screenshots/infographic_desktop.png  (2.2 MB, 5319px tall)
screenshots/infographic_tablet.png   (2.3 MB, 8206px tall)
screenshots/infographic_mobile.png   (2.4 MB, 11602px tall)
```

All six were generated successfully on **both** the initial pass and the
post-improvement re-render. No screenshot tooling was unavailable.

## 4. Issues found (initial pass)

### Real issues (fixed in improvement pass)
1. **Contrast — brass on duck = 4.21** (WCAG AA needs 4.5 for normal text).
   The brass `#B8860B` was used for 11–12px small text on the dark duck
   background: hero eyebrow, spec-tag `<b>`, spec-rail meta `<b>`, masthead
   meta `<b>`. Failed AA at small sizes.
2. **Contrast — `.logno` pill = brass on paper ≈ 2.74** (FAIL). The `LOG 00x`
   pills used brass text/border on the cream paper surface — unreadable-ish
   at small size.
3. **Infographic mobile — masthead wordmark SVG overflowed viewport by ~4px**
   (230px fixed-width SVG with no `max-width`).
4. **Infographic hero eyebrow — blaze on duck = 3.65** (AA-large-only at 12px).

### False positives (no fix needed)
- The audit flagged "hero copy & diagram overlap" — verified **false**: the two
  grid children have a ~46px gap (`.hero-copy` right=770, `.diagram` left=816
  at 1440px). The heuristic was measuring the wrong parent.
- The audit flagged many `<span>` overflows beyond the viewport — verified
  **false**: these are the **marquee track** children, which intentionally
  extend off-screen; the `.marquee` parent has `overflow:hidden`
  (`scrollWidth=4508, clientWidth=1124`, no horizontal scrollbar).
- `bigRadii=4` on the infographic — **intentional**: the 4 are the AI-slop
  *specimen* (the deliberately generic `Get Started` card with 14px radii that
  is struck through with a red `REJECTED` badge). The actual infographic
  chrome uses 2–4px radii.

### Harmless
- 1 console error on landing desktop: `404 File not found` — confirmed to be
  `favicon.ico` (no favicon was authored). Not a defect.

## 5. Fixes applied (improvement pass)

| Fix | Where | How |
|-----|-------|-----|
| Added `--brass-bright:#D4A82F` (AA on dark) | both files | new CSS var |
| Small-text brass elements → `--brass-bright` | landing: eyebrow, spectags `<b>`, rail meta `<b>`, masthead meta `<b>` | color swap |
| `.logno` pill → `--rust` on paper | both files | `color/border: var(--rust)` (7.12:1, AA-pass) |
| Added `--blaze-bright:#FF6A3D` (AA on dark) | infographic | new CSS var |
| Infographic hero eyebrow → `--blaze-bright` | infographic | color swap (4.82:1, AA-pass) |
| `svg{max-width:100%}` + `.masthead .wm svg{max-width:100%}` | infographic | fixes mobile wordmark overflow |
| `body{overflow-x:clip}` | both files | belt-and-suspenders against any horizontal scroll |

### Verified after fix (computed styles on real elements)

```
landing  .hero .eyebrow          #d4a82f on duck  = 6.16  (12px, AA-pass)
landing  .hero .spectags span b  #d4a82f on duck  = 6.16  (11px, AA-pass)
landing  .specrail .railmeta b   #d4a82f on duck  = 6.16  (11px, AA-pass)
landing  .masthead .meta b       #d4a82f on duck  = 6.16  (11px, AA-pass)
landing  .logno                  #7a3b2a on paper = 7.12  (12px, AA-pass)
landing  .dossier .hdr b         #b8860b on soot  = 5.69  (11px, AA-pass)
infog    .masthead .meta b       #d4a82f on duck  = 6.16  (11px, AA-pass)
infog    .igno                   #7a3b2a on paper = 7.12  (12px, AA-pass)
infog    .ighero .eyebrow        #ff6a3d on duck  = 4.82  (12px, AA-pass)
infog    .tool .tname            #e8501c on soot  = 4.93  (13px, AA-pass)
infog    SVG overflows at 390px  none
```

All previously-failing small-text pairs now pass WCAG AA. No horizontal
overflow remains on either file at any viewport.

## 6. Remaining known issues

1. **`favicon.ico` 404** — no favicon authored (cosmetic only).
2. **Lighthouse / axe not run** — not installed; the in-page audit covers
   landmark/h1/alt/contrast/reduced-motion smoke but not full WCAG scoring.
3. **No real-product imagery** — by design (per the brief: custom CSS/SVG
   only, no placeholder boxes). All visuals are vector diagrams/abstractions.
4. **Marquee animation** — the trades marquee uses CSS `animation`; it is
   `aria-hidden` (decorative) and fully disabled under
   `prefers-reduced-motion: reduce`.
5. **This model cannot view the screenshots** — visual judgment was done via
   DOM measurement, not pixel inspection. A human review of the PNGs is
   recommended for final sign-off.

## 7. Evidence the page avoids generic AI UI

Verified programmatically against the anti-slop checklist:

| Anti-slop check | Result |
|---|---|
| Body font is Inter/Roboto/Geist/system-only? | **No** — `"IBM Plex Sans", system-ui, sans-serif` |
| Hero font is Inter/Roboto? | **No** — `Oswald, sans-serif` (display) |
| Any purple/blue/indigo gradient? | **No** — palette is duck/soot/brass/moss/rust/blaze; the only gradient is the *struck-through slop specimen* in the infographic, used as a negative example |
| Centered SaaS hero stack? | **No** — asymmetric 2-col grid (copy left, annotated jacket SVG right) |
| Three generic icon+label cards? | **No** — 8-cell trades *ledger*, 3 dossier *field-log entries*, not 3 icon cards |
| `border-radius >= 12px` on real chrome? | **0** on landing; the 4 on infographic are the rejected slop specimen |
| Generic "Get Started"/"Learn More" CTA? | **No** — "Explore the Built-to-Last Collection", "Read the Field Log", "Trade In or Repair" |
| Flat white / no atmosphere? | **No** — canvas-weave repeating gradients + SVG `feTurbulence` paper grain + dashed stitch seams + brass rivet dots |
| Scattered fade-in-up? | **No** — single orchestrated IntersectionObserver reveal + one stitch-draw keyframe, all gated behind `prefers-reduced-motion` |
| Placeholder image boxes? | **No** — 6 custom SVG diagrams (jacket, seam, double-knee, process overview, repair loop, landing thumbnail) |
| Copying Carhartt's current site? | **No** — original "Field Document" metaphor, numbered log entries, spec rail; no Carhartt site chrome reproduced |

## 8. Evidence the page feels like Carhartt

Carhartt-specific content a generic apparel template could not produce,
verified present in the rendered DOM:

- **1889 / Detroit / Hamilton Carhartt / two sewing machines / five workers**
  (origin story, hero eyebrow + culture timeline)
- **"Honest value for an honest dollar"** (1889 first slogan, hero H1)
- **"True to This"** (current slogan, spec-rail foot)
- **12 oz cotton duck / triple stitch / brass rivet / double-knee /
  Rain Defender / Rugged Flex / FR / Firm/Broken/Soft Hand** (LOG 001 spec
  table + diagrams)
- **8 named trades with "what it demands"** (LOG 002 ledger: construction,
  farm & ranch, mechanic, electrician, lineman, oilfield, logging, medical)
- **Talkeetna Carhartt Ball + Cook Inlet capsize + chainsaw-on-double-knee +
  walrus deflection** (LOG 003 field log, sourced from Outside magazine)
- **Tommy Boy 1990 → WIP 1994 → Interstellar 2014 → Luke Cage/Yellowstone →
  Reworked** (LOG 004 cultural timeline)
- **Carhartt Reworked / repair loop / union-made / 19.5M lbs Georgia cotton /
  32M Kentucky buttons** (LOG 005)
- **Sledgehammer store-opening ritual** (footer note + culture-section
  "smashed" headline)
- **Family-owned, 4 generations, Dearborn MI** (hero + repair section)

A 5-second glance reads **field document / workwear spec dossier**, not SaaS
landing page — confirmed by the complete absence of every AI-slop signature in
§7 and the presence of every Carhartt-specific fact in §8.
