# Carhartt Anti-Slop Frontend Eval — OpenCode Tool-Max Run

An original **Carhartt "Field Document"** landing page and a companion
**process infographic** case study, built end-to-end inside OpenCode as an
autonomous coding/design agent. The objective: a distinctive, brand-specific
page that feels unmistakably Carhartt within five seconds — without copying
Carhartt's current site and without producing generic AI frontend slop.

**Model/agent:** opencode-go/glm-5.2 (running inside the OpenCode harness).

## Summary of what was built

- A **research-driven design system** codified before any code was written
  (typography, earth-mineral palette, motion, accessibility gate, 17-item
  anti-slop checklist).
- **`landing_page.html`** — a self-contained Field Document: fixed monospace
  spec rail, asymmetric hero with an annotated duck-jacket SVG, 5 numbered
  log entries (Anatomy of 12 oz Duck / Built for the Trade / Field Log: Save
  Your Hide / Workwear → Culture / Built to Outlast), CTA, footer. 8 sections,
  custom SVG diagrams throughout, no stock photos, no Inter, no gradients.
- **`process_infographic.html`** — a standalone case-study artifact: 8-stage
  process flow (Research → Anti-Slop → Direction → Strategy → Build → Tool
  Use → Visual QA → Result), problem/solution framing with a struck-through
  AI-slop specimen, Carhartt insights, DO/DON'T principles, tool stack,
  before/after iteration evidence, result panel with self-score.
- A full **render → inspect → improve → re-verify** loop via Playwright on
  system Chrome at 1440 / 768 / 390px, with a real improvement pass that
  fixed 4 contrast/overflow failures.

## How to open the files

Open the two HTML files directly in any modern browser, or serve the folder:

```bash
cd carhartt-opencode-eval
python3 -m http.server 8123
# then visit http://localhost:8123/landing_page.html
# and  http://localhost:8123/process_infographic.html
```

No build step. Both files are self-contained (inline CSS/JS; Google Fonts via
CDN). The infographic links back to the landing page.

## Tooling used

| Tool | Purpose |
|------|---------|
| `webfetch` | Live brand research (Wikipedia, Outside, Carhartt.com) |
| `firecrawl` CLI (`search` + `scrape`) | Websearch-equivalent discovery + article scraping (SaaSCity, MindStudio, Crack Magazine) — the harness exposes `webfetch` but no `websearch`, so Firecrawl filled that gap |
| `read` / `grep` / `glob` | Source mining + HTML structure sanity check |
| `write` / `edit` / `bash heredoc` | File authoring (heredoc used for large HTML to bypass JSON size limits) |
| `todowrite` | 11-phase tracking |
| `python3 -m http.server` | Local static server |
| `playwright` + system Google Chrome (`channel: 'chrome'`) | Headless render, 6 screenshots, in-page DOM/contrast audit |
| `bash` + `node` | QA scripts |

## File list

```
carhartt-opencode-eval/
  README.md                    <- this file
  sources.md                   <- all sources w/ URLs + one-line notes
  research_carhartt.md         <- brand research synthesized into design implications
  research_anti_slop.md        <- anti-slop research + application rules for this task
  creative_directions.md       <- 3 genuinely different directions + chosen one + why
  uiux_strategy.md             <- binding design-system doc (fonts, hex, motion, a11y, sections)
  landing_page.html            <- the Field Document landing page (self-contained)
  process_infographic.html     <- companion process infographic / case study
  qa_report.md                 <- tools, viewports, issues, fixes, anti-slop evidence
  self_evaluation.md           <- rubric score table + strengths/weaknesses
  screenshots/
    landing_desktop.png        <- 1440px full-page
    landing_tablet.png         <- 768px full-page
    landing_mobile.png         <- 390px full-page
    infographic_desktop.png    <- 1440px full-page
    infographic_tablet.png     <- 768px full-page
    infographic_mobile.png     <- 390px full-page
```

## Known limitations

1. **No image-based visual review.** This model cannot read image files, so
   "visual" QA was performed programmatically (DOM bounding boxes, computed
   styles, WCAG contrast math) rather than by inspecting the PNGs. The
   screenshots are still generated for human review.
2. **No `websearch` tool in the harness.** Discovery was done with the
   Firecrawl CLI (`firecrawl search` / `firecrawl scrape`), which is installed
   globally and authenticated.
3. **Full Playwright Chromium download timed out**, so screenshots were
   rendered with the **system Google Chrome** via `channel: 'chrome'`.
4. **No axe/Lighthouse pass** — accessibility is smoke-checked (landmarks,
   h1, alt, contrast pairs, reduced-motion) but not full-scored.
5. **No real Carhartt endorsement** — this is an original concept design, not
   affiliated with Carhartt, Inc.
6. **Two strategy-promised interactions not shipped:** the draggable
   cultural-timeline scrubber and the animated sledgehammer swing (both
   static in the build; documented in self-evaluation).
7. **`favicon.ico` 404** — no favicon authored (cosmetic).

## Final self-score

**89 / 100** (see `self_evaluation.md` for the full rubric breakdown,
strengths, weaknesses, and what would improve with one more hour).
