# Anti-Slop / Frontend Quality Research → Application

Synthesizes live-fetched sources (SaaSCity, MindStudio) plus canonical design
knowledge into **specific application rules** for this Carhartt task.

---

## 1. Why AI-generated frontends look generic (the convergence problem)

LLMs predict the next token from probability distributions learned from training
data. In frontend, "safe" patterns that appear frequently in web training data
get sampled at **high probability**, so every AI-generated interface gravitates
toward the same **median** (SaaSCity, live). The signature of that median:

- **Inter / Geist / Roboto / system sans** as the default typeface.
- **Blue or indigo / purple→pink gradient** as the primary accent.
- **Large rounded corners** on every card and button.
- **Gradient hero** = headline + subheadline + centered CTA.
- **Three-column icon+label feature cards** everywhere.
- **50px+ padding** because "clean and spacious" is the safe default.
- **Flat white / light-gray backgrounds** with no atmosphere.
- **Scattered generic fade-in micro-interactions.**
- **"Get Started" / "Learn More"** button copy.

(MindStudio live; SaaSCity live.) The model isn't making aesthetic judgments —
it is pattern-matching on "looks like a good UI." Our job is to **override that
pattern with explicit, brand-specific constraints** and to **render + inspect +
iterate**, not to ship the first output.

## 2. The fix is a design system, not a better prompt

MindStudio's core argument (live): the fix is not a better prompt, it is a
**reusable design-system document** supplied before building. Minimum fields:
typography (exact font names + weights + scale), color palette (hex values with
named roles + "do not use" notes), spacing system (base unit + scale), component
style (radii, shadows, button shapes), layout rules, and **visual personality
with anti-examples**.

Vague rules produce vague output. "Use a dark theme" → Claude picks Inter +
gradient. "Background #0A0A0A, surface #141414, no border-radius above 6px, no
drop shadows" → a constraint the model can honor. **Explicit negative
constraints are underused** — telling the model what *not* to do removes the
default patterns it would otherwise fill in (MindStudio, live).

## 3. Anthropic's frontend-design skill (the anti-slop skill)

Anthropic ships a ~400-token "frontend-design" skill that steers Claude toward
distinctive aesthetics across four dimensions (SaaSCity, live):

- **Typography** — choose fonts that are beautiful, unique, interesting; avoid
  Arial/Inter; pair a distinctive display face with a refined body face.
- **Color & Theme** — commit to a cohesive aesthetic via CSS variables;
  **dominant colors with sharp accents outperform timid, evenly-distributed
  palettes.**
- **Motion** — focus on high-impact moments: one well-orchestrated page load
  with staggered reveals > scattered micro-interactions. CSS-first; libraries
  only when needed.
- **Spatial Composition** — unexpected layouts, asymmetry, overlap,
  grid-breaking, generous negative space; move beyond predictable grids.

## 4. The AI-slop vs guided-design comparison (SaaSCity, live)

| Dimension     | AI Slop                              | Guided Design                                |
|---------------|--------------------------------------|----------------------------------------------|
| Typography    | Inter, Roboto, system fonts          | Distinctive pairings (display + body)        |
| Colors        | Purple gradients, default palettes   | Cohesive CSS vars, cultural inspiration      |
| Layouts       | Centered heroes, 3-column cards      | Asymmetric grids, intentional breaks, overlap|
| Animations    | Scattered micro-interactions         | Orchestrated entrances, high-impact moments  |
| Backgrounds   | Flat white / solid colors            | Layered gradients, noise textures, atmosphere|
| Spacing       | Default framework values             | Purposeful rhythm, generous negative space   |

## 5. The visual-QA loop is non-negotiable

SaaSCity and MindStudio both stress: **render, inspect, screenshot, score,
iterate**. Claude Code with native Chrome / Playwright can "open Chrome, inspect
the UI, resize the viewport, scroll, inspect diffs, and fix issues end-to-end in
one pass" (SaaSCity, live). Governance gates: flag outputs that match known
slop patterns (generic fonts, purple gradients, predictable layouts) and
**reject** them; mandate human/agent review for accessibility, contrast,
performance, and brand consistency. This is exactly the loop the OpenCode
harness enables via Playwright + system Chrome — we will use it in Phase 8/9.

## 6. Application rules for THIS Carhartt task

Translating the above into **hard constraints** for `landing_page.html` and
`process_infographic.html`:

### Negative constraints (what we will NOT do)
- No Inter, Roboto, Arial, Geist, or system-font-only identity.
- No purple/blue/indigo→pink gradients anywhere. No SaaS hero gradient.
- No centered SaaS hero (headline + subhead + centered CTA stack).
- No three generic icon+label feature cards.
- No flat white / light-gray backgrounds with no atmosphere.
- No `border-radius: 16px+` on every card. No `rounded-2xl`-on-everything.
- No generic "Get Started" / "Learn More" CTA copy.
- No scattered fade-in-up on every section.
- No placeholder image boxes. No copying Carhartt's current site.
- No Tailwind/Shadcn-default visual identity.

### Positive constraints (what we WILL do)
- **Type with character:** pair a heavy industrial display face
  (Oswald / Archivo Black / stencil-adjacent) with a workhorse text face and a
  monospace for spec data. Exact font names + weights, declared.
- **Earth-mineral palette via CSS variables:** Carhartt Brown (#3B2A1A duck),
  canvas khaki, brass (#B8860B), moss, soot black, paper cream. Named roles.
  No blue/purple accents.
- **Material atmosphere:** CSS canvas-weave texture, stitched-seam motifs,
  rivet/eyelet dots, a "12 oz" spec-tag language, weathered paper grain via
  SVG noise — not flat backgrounds.
- **Layout originality:** asymmetric editorial grid, overlap, a stitched
  "field log" ledger, a vertical spec-rail, grid-breaking hero composition.
  Generous negative space on one side, dense annotated density on the other.
- **Purposeful motion:** one orchestrated page-load with staggered reveals;
  a stitch-draw animation on the wordmark; marquee of trade names; scroll-driven
  spec-rail fill. All gated behind `prefers-reduced-motion`.
- **Brand-specific copy:** "Honest value for an honest dollar" (1889),
  "True to This," "12 oz duck. Triple stitched. Built to outlast you." Terse,
  physical, declarative — no marketing fluff.
- **Carhartt-specific evidence, not generic features:** the Alaska
  survival-stories ledger, the workwear→hip-hop→cinema bridge, the
  Reworked/repair loop, the union-made / domestic-supply-chain facts, the
  sledgehammer-store-opening ritual. Each is a structural section, not a card.
- **Accessibility as a hard gate:** semantic landmarks, focus-visible rings,
  WCAG-AA contrast on text, responsive type via `clamp()`, reduced-motion
  support, keyboard-reachable interactive elements.
- **A real QA loop:** render via Playwright + system Chrome at 1440 / 768 / 390,
  screenshot, console-check, contrast-check, then a mandatory improvement pass
  based on what the screenshots actually show — not self-praise.

## 7. How we will know we avoided slop (acceptance signals)

- A 5-second glance reads "workwear / field document," not "SaaS landing page."
- No Inter, no purple, no centered hero, no 3-icon cards visible anywhere.
- The page contains Carhartt-specific facts (1889, 12oz duck, Talkeetna,
  Tommy Boy 1990, Reworked, union-made) that a generic apparel template could
  not produce.
- Screenshots at 390px still feel deliberate (not a collapsed desktop).
- `qa_report.md` records real fixes from real inspection.

These rules drive `creative_directions.md`, `uiux_strategy.md`, and the build.
