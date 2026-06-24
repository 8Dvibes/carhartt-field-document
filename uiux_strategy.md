# UI/UX Strategy — Carhartt "Field Document"

This is the binding design-system document for `landing_page.html` and
`process_infographic.html`. It is deliberately specific (exact fonts, hex
values, pixel scales) per the anti-slop research: vague rules produce vague
output. Implementation must honor it.

---

## 1. Primary audience
Trades workers and working trades-adjacent buyers (construction, farm & ranch,
mechanic, electrician, lineman, oilfield, landscaping, medical/scrubs) who
respect spec detail and durability evidence.

## 2. Secondary audience
The Carhartt WIP / streetwear / culture audience — hip-hop, skate, cinema
*Interstellar / Luke Cage / Yellowstone* — who prize working-class authenticity
and heritage credibility.

## 3. Main conversion goal
Move the visitor to **"Explore the Built-to-Last Collection"** — i.e. enter the
product/jacket journey — and secondarily to **"Read the Field Log"** (durability
stories) and **"Trade In / Repair"** (Reworked loop). Not a generic "Shop Now."

## 4. Core message
**"Honest value for an honest dollar — 12 oz duck, triple stitched, built to
outlast you since 1889."** Durability is the message; everything else is
evidence.

## 5. Emotional tone
Plain, confident, physical, slightly weathered, long-horizon. No hype, no
exclamation marks, no "elevate your style." Reads like it was made by people
who use the product.

## 6. Chosen aesthetic direction
**"Field Document"** — a weathered spec dossier / field log with a fixed
monospace spec rail, canvas-weave materiality, and numbered log entries. Fused
with B's editorial durability narrative and C's sledgehammer + cultural-timeline
moment (see `creative_directions.md`).

## 7. Typography strategy (exact)
- **Display:** `Oswald` (Google Fonts), weights 600/700, uppercase, tight
  letterspacing `-0.01em` to `0.04em` for the stitched-label feel. Hero uses
  Oswald 700 at `clamp(2.6rem, 7vw, 6.5rem)`.
- **Sub-display / poster moment:** `Archivo Black` for the sledgehammer /
  cultural-timeline poster block only.
- **Body / UI:** `IBM Plex Sans` (Google Fonts), 400/500/600. Body 16–18px,
  line-height 1.6.
- **Spec / data / labels:** `IBM Plex Mono` (Google Fonts), 400/500, uppercase,
  12–14px, letterspacing `0.08em`. Used for the spec rail, log numbers, ounce
  weights, years, trade tags.
- **Forbidden:** Inter, Roboto, Arial, Geist, system-font-only identity.
- Scale (modular ~1.25): 13 / 14 / 16 / 18 / 22 / 28 / 36 / 48 / 64 / 96px,
  with `clamp()` for fluid hero/display.

## 8. Color strategy (exact CSS variables)
```
--duck:        #3B2A1A;  /* Carhartt Brown — hero canvas */
--soot:        #161310;  /* near-black text/ink */
--canvas:      #C9B388;  /* khaki canvas */
--paper:       #F2EBDD;  /* paper-cream surface */
--paper-warm:  #E8DEC8;  /* weathered paper surface */
--brass:       #B8860B;  /* single sharp accent — rivets/labels */
--moss:        #4A5240;  /* secondary accent — trades */
--rust:        #7A3B2A;  /* oxidized accent — callouts only */
--blaze:       #E8501C;  /* safety-orange — cultural bridge moment ONLY */
--ink-muted:   #6B6258;  /* muted body on light */
--paper-rule:  #D8CDB7;  /* hairline rules on paper */
```
**Dominant:** duck + soot + paper. **Sharp accents:** brass (primary), moss
(trades), rust (callouts). **Reserved special:** blaze for the single
workwear→culture poster moment. **Forbidden:** any blue, indigo, purple,
pink, or SaaS gradient. No `rounded-2xl`-everywhere.

## 9. Layout strategy
- **Spec rail:** a fixed/sticky narrow left column (≈88px desktop, collapses to
  a top strip on mobile) carrying monospace annotations: year markers, ounce
  weights, stitch type, current section number. Scroll-driven fill.
- **Editorial column:** wide right column, asymmetric, breaks the grid with
  overlapping garment diagrams and pull-quotes.
- **Numbered log entries** (`LOG 001`, `LOG 002` …) instead of generic section
  titles.
- Generous negative space on one side, dense annotated density on the other —
  never even, never centered-SaaS.
- Max content width ~1180px; spec rail sits outside it.
- Mobile: spec rail becomes a thin top status bar; columns stack; poster block
  scales down via `clamp()`.

## 10. Motion and interaction strategy
- **One orchestrated page-load:** staggered reveal of spec rail → wordmark
  stitch-draw → hero copy. No scattered fade-ins.
- **Stitch-draw:** the wordmark and a hero seam animate via `stroke-dashoffset`
  on load.
- **Scroll-driven spec rail fill** (IntersectionObserver).
- **Trade marquee:** a slow horizontal marquee of trade names (Construction,
  Farm & Ranch, Mechanic, Lineman, Electrician, Oilfield, Logging, Medical …).
- **Sledgehammer moment:** in the culture bridge, a one-time swing that cracks
  a divider via clip-path. Reserved, not repeated.
- **Reduced motion:** ALL motion gated behind `@media (prefers-reduced-motion:
  no-preference)`; reduced-motion users get static final states instantly.
- **CSS-first;** no animation library. Vanilla JS only for IO + marquee.

## 11. Background / texture strategy
- **Canvas weave:** two layered repeating linear-gradients at 90° with 2–3px
  spacing, low opacity, over the duck/paper surfaces. Feels like duck canvas,
  not a flat fill.
- **Paper grain:** an inline SVG `feTurbulence` noise overlay at ~4% opacity on
  paper surfaces.
- **Stitch motifs:** dashed borders (`border: 1px dashed`) along seams and
  section dividers, with brass rivet dots (`radial-gradient` pseudo-elements) at
  stress points.
- **Concrete moment:** the culture bridge uses a subtle SVG crack + caution
  stripe to shift materiality for one section only.
- No flat white. No flat light-gray. No gradient blobs.

## 12. Imagery / art direction
**No stock photos / no placeholder boxes.** All visuals are custom CSS/SVG:
- A vector **duck-jacket diagram** with annotated callouts (12oz duck, triple
  stitch, brass rivet, double-knee, storm cuffs).
- A vector **double-front pant diagram** with the chainsaw-deflection callout.
- A **stitched Carhartt wordmark** (SVG text + dashed stroke).
- A **cultural timeline strip** (1889 → 1990 → 1994 → 2014 → Reworked) as an
  SVG horizontal scrubbable track.
- A **trades ledger** as a typeset table, not cards.
- A **field-log entries** set as numbered dossier cards with monospace meta.

## 13. Accessibility strategy
- Semantic landmarks: `<header>`, `<nav>`, `<main>`, `<section
  aria-labelledby>`, `<footer>`.
- Skip-link to `#main`.
- Focus-visible: 3px solid `--brass` outline with 2px offset, never removed.
- Contrast: all body text meets WCAG AA (soot on paper ≈ 12:1; paper on duck ≈
  9:1; brass reserved for large text/accents where it passes).
- Responsive type via `clamp()`; no text below 13px.
- `prefers-reduced-motion` fully honored.
- All interactive elements keyboard-reachable; marquee is decorative
  (`aria-hidden`).
- Alt text on all SVG diagrams; the jacket diagram carries a longdesc-style
  `<title>`/`<desc>`.

## 14. Landing page section architecture (≥7 sections)
1. **Spec-rail + masthead** — sticky monospace rail, stitched wordmark, "True to
   This · Est. Detroit 1889."
2. **Hero — "Honest value for an honest dollar."** — asymmetric; left = oversized
   stitched headline + 1889/12oz/triple-stitch spec tags; right = annotated
   duck-jacket SVG diagram with callouts. One CTA: "Explore the Built-to-Last
   Collection."
3. **LOG 001 — The Anatomy of 12 oz Duck** — construction evidence: triple
   stitch, brass rivet, double-knee, storm cuffs, broken-in vs firm-hand.
   Paired vector diagrams + monospace spec table.
4. **LOG 002 — Built for the Trade** — trades ledger (construction, farm & ranch,
   mechanic, electrician, lineman, oilfield, logging, medical/scrubs) as a
   typeset ledger + slow trade marquee. Each trade names what it demands.
5. **LOG 003 — Field Log: Save Your Hide** — the durability-as-survival
   narrative: 3–4 numbered dossier entries drawn from the Alaska Outside piece
   (Cook Inlet capsize, chainsaw-on-double-knee, grizzly coveralls, brass-zipper
   ricochet) as field-report cards with monospace meta + pull-quote.
6. **LOG 004 — Workwear → Culture (the bridge)** — the sledgehammer moment +
   cultural timeline strip (1889 Detroit → 1990 Tommy Boy → 1994 WIP → 2014
   Interstellar → Luke Cage/Yellowstone → Reworked). Safety-orange reserved
   here only. "Same canvas, many contexts."
7. **LOG 005 — Built to Outlast: Repair · Reworked · Pass It Down** — the
   repair loop as a circular diagram (Wear → Repair → Trade In / Reworked →
   Re-wear) + union-made / domestic-supply-chain facts (Georgia cotton,
   Kentucky buttons).
8. **CTA + Footer** — "Find your next 20-year jacket." + footer with sledgehammer
   store-opening note, family-owned since 1889, Impact/Community links.

## 15. Infographic section architecture (`process_infographic.html`)
A standalone case-study artifact, visually coherent with the landing page (same
spec rail, canvas, brass, monospace) but structured as a **process flow**:
1. **Problem banner** — "Generic AI frontend design" rendered as a slop-specimen
   card (Inter, purple gradient, 3 cards) struck through.
2. **Process rail** — the 8-stage flow: Research → Anti-Slop Research →
   Creative Directions → UI/UX Strategy → Build → Tool Use → Visual QA → Result.
   Each stage = a numbered dossier node with monospace meta.
3. **Carhartt insights panel** — 4–6 key research findings as ledger entries.
4. **Anti-slop principles panel** — the negative + positive constraints,
   rendered as a "DO / DON'T" spec sheet.
5. **Tool-use evidence panel** — Firecrawl (search/scrape), webfetch, Playwright
   + Chrome, screenshots at 1440/768/390, with the actual tool stack monospaced.
6. **Iteration evidence** — before/after of the QA improvement pass.
7. **Result panel** — a thumbnail of the landing page + self-score, with a
   stitch-draw CTA back to the landing page.
8. **Footer** — same wordmark + meta as the landing page.

## 16. Tool-use plan for build / render / inspect / improve
- **Write** `landing_page.html` and `process_infographic.html` as
  self-contained docs (inline CSS/JS; Google Fonts via CDN).
- **Bash:** `python3 -m http.server` from the project dir.
- **Playwright (`channel: 'chrome'`):** load both files at 1440 / 768 / 390,
  capture `screenshots/landing_*.png` + `screenshots/infographic_*.png`, collect
  console errors, run an a11y smoke (roles/landmarks/contrast via JS checks),
  verify `prefers-reduced-motion` path.
- **Read screenshots** and write `qa_report.md` with real findings.
- **Edit** both files for the mandatory improvement pass; re-screenshot the
  changed viewports to confirm.

## 17. Anti-slop checklist (acceptance gate)
- [ ] No Inter, Roboto, Arial, Geist, or system-font-only identity.
- [ ] No purple/blue/indigo/pink gradient anywhere; no SaaS hero gradient.
- [ ] No centered SaaS hero (headline + subhead + centered CTA stack).
- [ ] No three generic icon+label feature cards.
- [ ] No flat white / light-gray backgrounds with no atmosphere.
- [ ] No `border-radius: 16px+` on every card; no `rounded-2xl`-everywhere.
- [ ] No "Get Started" / "Learn More" generic CTA copy.
- [ ] No scattered fade-in-up on every section.
- [ ] No placeholder image boxes.
- [ ] No copying of Carhartt's current site.
- [ ] Type pairs a distinctive display with a workhorse + a mono.
- [ ] Palette is earth-mineral with named roles via CSS variables.
- [ ] At least one custom CSS/SVG material treatment (canvas weave / stitch).
- [ ] Layout is asymmetric with a spec rail / numbered log entries.
- [ ] Motion is orchestrated, gated behind reduced-motion.
- [ ] Carhartt-specific facts present (1889, 12oz duck, Talkeetna, Tommy Boy
      1990, WIP 1994, Reworked, union-made).
- [ ] 5-second glance reads "workwear / field document," not "SaaS."
- [ ] Mobile (390px) feels deliberate, not a collapsed desktop.
- [ ] `qa_report.md` records real fixes from real inspection.
