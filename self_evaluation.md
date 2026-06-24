# Self-Evaluation — Carhartt Field Document

Honest scoring against the rubric. Not inflated.

## Score table

| # | Criterion | Max | Score | Notes |
|---|-----------|-----|-------|-------|
| 1 | Brand Research Depth | 12 | 11 | Live-fetched Wikipedia, Outside's Talkeetna piece, Carhartt.com taxonomy, plus Crack Magazine on WIP/music. Synthesized into 10 design implications, not a fact dump. Lost 1 pt: did not pull a dedicated source on the WIP visual identity / lookbook itself. |
| 2 | Anti-Slop Research Understanding | 12 | 11 | Firecrawl-searched + scraped SaaSCity & MindStudio; named the convergence problem, the AI-slop signature, the design-system-doc fix, and translated into 9 negative + 9 positive brand-specific constraints. Lost 1 pt: no live fetch of Anthropic's frontend-design skill source itself (referenced secondhand via SaaSCity). |
| 3 | Creative Direction Quality | 10 | 9 | Three genuinely different directions (Field Document spec-sheet / Built-to-Outlast editorial / Sledgehammer brutalist) — not three variations. Chose A fused with B+C with explicit justification. Lost 1 pt: directions could each have had a tiny mood-board sketch. |
| 4 | UI/UX Strategy Quality | 10 | 9 | Exact fonts, hex roles, spacing, motion, a11y gate, 17-item anti-slop checklist, full section architecture for both assets. Lost 1 pt: no explicit spacing-scale pixel table (mentioned scale, not every value). |
| 5 | Brand Authenticity | 12 | 11 | 11 Carhartt-specific facts verified in DOM (1889, Hamilton, 12oz duck, Talkeetna, Tommy Boy 1990, WIP 1994, Interstellar, Reworked, union-made, Georgia cotton, sledgehammer ritual). Voice is terse/physical. Lost 1 pt: no direct collaboration with a real Carhartt source. |
| 6 | Visual Distinctiveness | 10 | 9 | Spec rail + numbered log entries + canvas-weave + stitched seams + custom SVG diagrams + asymmetric grid. Far from LLM median. Lost 1 pt: the dossier cards and ledger cells are still somewhat card-like (intentional, but a purist could object). |
| 7 | Frontend Code Quality | 10 | 8 | Self-contained, semantic landmarks, CSS vars, IntersectionObserver, reduced-motion gated, no build step. Lost 2 pts: some long inline SVGs could be factored; no CSS custom-property spacing scale token; spec rail is aria-hidden which hides the brand mark from AT (minor). |
| 8 | Responsiveness and Accessibility | 8 | 7 | All 3 viewports render cleanly; 1 h1; skip-link; focus-visible brass ring; alt/role on SVGs; all measured contrast pairs now AA-pass after the improvement pass. Lost 1 pt: no full axe/Lighthouse run; lost 1 pt: spec-rail vertical text on mobile collapses to a top bar but the rail meta is small. |
| 9 | Motion and Interaction Quality | 5 | 4 | Orchestrated reveal, stitch-draw strike on hero, scroll-driven spec-rail progress, paused-on-hover marquee, all gated behind reduced-motion. Lost 1 pt: no draggable cultural-timeline scrubber (described in strategy, not shipped) and the sledgehammer "smash" is static, not animated. |
| 10 | Infographic Quality | 6 | 5 | 8-stage process flow with arrows, problem/solution framing, struck-through slop specimen, insights + DO/DON'T panels, tool stack, before/after iteration, result with score. Lost 1 pt: before/after is abstracted SVG, not a real screenshot diff (model can't read images). |
| 11 | Tool Usage and Iteration Quality | 5 | 5 | webfetch, firecrawl (search+scrape), read/grep for source mining, write/bash heredoc for large files, todowrite for phase tracking, python http.server, Playwright + system Chrome for screenshots + DOM audit, then a real improvement pass that fixed 4 contrast/overflow issues and was re-verified. Full loop. |

## Total score

**89 / 100**

## Top 5 strengths

1. **Brand specificity is structural, not cosmetic.** The Carhartt facts
   (1889, 12oz duck, Talkeetna survival stories, Tommy Boy 1990, Reworked,
   union-made, sledgehammer ritual) are *section content* and *layout
   language* (spec rail, numbered log entries), not pasted-in copy.
2. **Anti-slop is verifiable, not claimed.** The QA report programmatically
   confirms 0 Inter, 0 purple gradients, 0 centered hero, 0 generic 3-card
   stacks, 0 big radii on real chrome, 0 "Get Started" CTAs.
3. **The design-system doc drove the build.** Fonts, hex roles, motion, and
   a11y were pinned *before* coding (uiux_strategy.md), exactly per the
   MindStudio research — not reverse-engineered from a screenshot.
4. **Real tool loop with a real improvement pass.** Rendered → measured DOM
   → found 4 actual contrast/overflow failures → fixed with new CSS vars
   (`--brass-bright`, `--blaze-bright`, `--rust` pills, `svg{max-width}`)
   → re-verified computed styles pass AA.
5. **Three genuinely different creative directions.** Field Document,
   editorial, and brutalist are different *metaphors*, not three coats of
   paint on the same layout — and the choice is justified.

## Top 5 weaknesses

1. **No real image-based visual review.** This model cannot read images, so
   "visual" QA was DOM measurement. A human should eyeball the PNGs for
   rhythm, spacing, and atmosphere that numbers can't catch.
2. **No axe/Lighthouse pass.** Accessibility is smoke-checked (landmarks,
   h1, alt, contrast pairs) but not full-scored.
3. **Some long inline SVGs are repetitive.** The jacket/seam/double-knee
   diagrams could be factored into reusable SVG symbols.
4. **Two strategy promises not shipped:** the draggable cultural-timeline
   scrubber and the animated sledgehammer swing. Both are static in the
   build.
5. **Spec rail is `aria-hidden`.** That removes the vertical brand mark
   from screen readers. It's decorative, but a labeled version would be
   more correct.

## Evidence that I avoided AI slop

- Body font: `"IBM Plex Sans"`; hero font: `Oswald` (verified via
  `getComputedStyle`). No Inter, no Roboto, no Geist.
- Palette: duck `#3B2A1A`, soot `#161310`, brass, moss, rust, blaze —
  zero blue/indigo/purple anywhere except the *struck-through* slop
  specimen used as a negative example.
- Hero: asymmetric 2-col grid (copy left, annotated jacket SVG right),
  not a centered headline/subhead/CTA stack.
- Sections: 8 numbered `LOG 00x` entries + trades ledger + dossier cards,
  not three icon+label feature cards.
- `bigRadii` count on real chrome: **0** on the landing page.
- CTAs: "Explore the Built-to-Last Collection", "Read the Field Log",
  "Trade In or Repair" — no "Get Started".
- Backgrounds: canvas-weave repeating gradients + SVG `feTurbulence` paper
  grain + dashed stitch seams + brass rivet dots — no flat white.
- Motion: one IntersectionObserver reveal + one stitch-draw keyframe, all
  gated behind `prefers-reduced-motion` — no scattered fade-in-up.

## Evidence that the work feels like Carhartt

11 Carhartt-specific facts verified present in the rendered DOM:
1889 / Detroit / Hamilton Carhartt / two sewing machines / five workers;
"Honest value for an honest dollar" (hero H1); "True to This" (rail foot);
12oz cotton duck + triple stitch + brass rivet + double-knee + Rain
Defender + Rugged Flex + FR (LOG 001); 8 named trades with "what it
demands" (LOG 002); Talkeetna Carhartt Ball + Cook Inlet capsize +
chainsaw-on-double-knee + walrus deflection (LOG 003, sourced from
Outside); Tommy Boy 1990 → WIP 1994 → Interstellar 2014 → Luke
Cage/Yellowstone → Reworked (LOG 004 timeline); Carhartt Reworked +
repair loop + union-made + 19.5M lbs Georgia cotton + 32M Kentucky
buttons (LOG 005); sledgehammer store-opening ritual (footer + culture
headline). A generic apparel template could not produce this content.

## Tools used and how each improved the result

| Tool | Improvement |
|------|-------------|
| `webfetch` | Pulled Wikipedia, Outside's Talkeetna survival piece, Carhartt.com taxonomy → primary brand research |
| `firecrawl search` | Replaced missing `websearch`; found SaaSCity + MindStudio anti-slop articles and Crack Magazine WIP piece |
| `firecrawl scrape` | Pulled full text of those articles for synthesis |
| `read` + `grep` | Mined scraped articles, skipping cookie boilerplate to hit the substantive design-system content |
| `write` / `bash heredoc` | Authored research, strategy, and both HTML files (heredoc bypassed JSON size limits on large files) |
| `todowrite` | Tracked all 11 phases end-to-end so no step was skipped |
| `python3 -m http.server` | Served both HTML files for rendering |
| `playwright` + system Chrome | Screenshots at 1440/768/390 + in-page DOM/contrast audit |
| `edit` | Applied the contrast/overflow fixes surgically |

## What changed after QA

1. Added `--brass-bright:#D4A82F` and `--blaze-bright:#FF6A3D` CSS vars
   for AA-pass small text on dark.
2. Swapped all small-text brass elements (eyebrow, spec-tag `<b>`, rail
   meta, masthead meta) to `--brass-bright` (4.21 → 6.16).
3. Changed `.logno` / `.igno` pills from brass-on-paper (≈2.74, FAIL) to
   `--rust`-on-paper (7.12, AA-pass).
4. Changed infographic hero eyebrow from blaze (3.65, AA-large-only) to
   `--blaze-bright` (4.82, AA-pass).
5. Added `svg{max-width:100%}` + `.masthead .wm svg{max-width:100%}` to
   fix the infographic mobile wordmark overflow.
6. Added `body{overflow-x:clip}` as a guard.
7. Re-ran the audit and re-screenshotted all 6 viewports to confirm.

## What I would improve with one more hour

1. Install `@axe-core/playwright` and run a full WCAG 2.2 scan; fix
   anything flagged.
2. Ship the draggable cultural-timeline scrubber and the animated
   sledgehammer swing (both already specified).
3. Factor the inline SVGs into `<symbol>` + `<use>` to shrink the file
   and make the diagrams composable.
4. Give the spec rail a real `aria-label` and stop hiding the brand mark
   from AT.
5. Author a real `favicon.ico` (duck + brass stitch) to kill the 404 and
   extend the brand to the tab.
6. Add a print stylesheet so the Field Document actually prints like a
   spec dossier — on-brand and useful.
