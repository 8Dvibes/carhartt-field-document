# Creative Directions — Carhartt Landing Page

Three genuinely different directions. They deliberately explore different
metaphors so they are not three variations of "industrial spec sheet."
The strongest is chosen and justified at the end.

---

## Direction A — "Field Document" (industrial spec-sheet, evolved)

**One-sentence concept:** The page is a weathered field log / spec dossier
annotating one garment's construction, with the brand's 137-year ledger running
down the margin.

**Why it fits Carhartt:** Carhartt's DNA is field-research-driven product
design (Hamilton Carhartt designing bibs *with* railroad workers). A field
document treats construction detail — 12oz duck, triple stitch, brass rivet,
double-knee — as primary content, not marketing. It mirrors the in-house,
plain, unpolished-in-a-good-way brand voice.

**Primary audience fit:** Trades workers (construction, farm & ranch, mechanic,
linemen) — they read spec sheets and respect ounce-weights and stitch counts.
**Secondary audience fit:** The WIP/streetwear audience — they prize
"authenticity" and will read a spec dossier as heritage credibility.

**Typography direction:** Heavy condensed industrial display (Oswald / Archivo
Black) for headings, set tight and uppercase with letterspacing; a sturdy
workhorse serif or sans (Source Serif 4 / IBM Plex Sans) for body; a monospace
(JetBrains Mono / IBM Plex Mono) for spec data, weights, years, measurements.
Spec-tag labels in monospace caps.

**Color direction:** Carhartt Brown (#3B2A1A) as the duck canvas hero color;
soot black (#161310); canvas khaki (#C9B388); brass (#B8860B) as the single
sharp accent for rivets/labels; paper cream (#F2EBDD) for surfaces. No blue,
no purple, no gradient. Earthy, mineral.

**Layout direction:** Asymmetric two-column: a narrow fixed "spec rail" down the
left with monospace annotations (year, weight, stitch, trade), and a wide
editorial column on the right that breaks the grid with overlapping garment
diagrams. Numbered log entries (001, 002 …) instead of generic section titles.

**Motion direction:** A stitch-draw animation traces the wordmark and seam lines
on load; scroll-driven fill of the spec rail; a slow marquee of trade names.
One orchestrated entrance, not scattered fade-ins. Gated behind
`prefers-reduced-motion`.

**Texture/background direction:** CSS canvas-weave (two layered repeating
gradients at 90°), stitch dashes on seams, rivet dots at stress points, a faint
SVG paper-grain noise overlay. Feels like material, not pixels.

**Risk / weakness:** Can tip into "too masculine / too construction-only" and
under-serve the women's, scrubs, and culture-bridge stories. Must consciously
carve space for those.

**Why it avoids AI slop:** No centered hero, no gradient, no Inter, no 3 cards,
no rounded-2xl. The spec-rail + monospace + canvas-weave language is highly
specific to a workwear brand and could not be generated as a generic template.

---

## Direction B — "Built to Outlast" (durability as narrative, editorial)

**One-sentence concept:** A long-form editorial spread that reads like a
magazine feature on *things that refuse to die* — the Alaska survival stories,
the 1990 Tommy Boy jackets still in rotation, the Reworked repair loop — with
the garment as the quiet through-line.

**Why it fits Carhartt:** The brand's most distinctive, ownable modern story is
*durability as survival + repair + inheritance*, not product specs. The Outside
"Alaska lifesaving pants" piece and the Reworked program are stronger anchors
than any feature list.

**Primary audience fit:** The culture/heritage-curious buyer (WIP-adjacent,
Interstellar/Yellowstone-aware, sustainability-minded). **Secondary audience
fit:** Trades workers who will recognize their own gear in the stories.

**Typography direction:** A high-contrast editorial serif display (Fraunces /
Playfair Display) for the magazine-style headlines, paired with a tough
grotesque (Archivo / Space Grotesk) for subheads and a clean text serif for
long-form body. Pull-quotes in the serif at large size. This is the *opposite*
of Direction A's industrial-condensed look.

**Color direction:** Newspaper-print cream (#EDE6D6) and ink black (#111) as the
base; a single oxidized-rust / patina accent (#7A3B2A) for callouts; duck-brown
(#3B2A1A) reserved for the garment imagery. Feels like a printed feature, not a
web app.

**Layout direction:** Magazine grid — a tall hero with an oversized drop cap,
multi-column body text with rules between columns, pull-quotes that break the
column rule, side-margin folio numbers and dates like a printed issue. Long,
scroll-driven, narrative — not a stack of marketing sections.

**Motion direction:** Scroll-triggered column reveals, a "patching" animation
where a torn seam visually repairs as it enters view, an issue-number stamp
that rotates into place on load. Restrained, editorial.

**Texture/background direction:** Newsprint paper grain, faint column rules,
a subtle ink-bleed on headings, dog-eared page corners on section breaks.

**Risk / weakness:** Long-form editorial risks low conversion/scannability for
visitors who want to *buy* something. Needs a persistent, unobtrusive
conversion rail so it doesn't read as pure content marketing.

**Why it avoids AI slop:** Magazine-editorial grids with column rules, drop
caps, and pull-quotes are almost never the LLM default. The serif-display +
grotesque pairing and the newsprint materiality are deliberately off-median.

---

## Direction C — "Sledgehammer" (ritual + cultural bridge, bold brutalist)

**One-sentence concept:** A bold, near-brutalist page built around Carhartt's
real ritual of opening stores by **smashing a wall with a sledgehammer** —
framing the brand as the bridge from work site to culture (hip-hop, skate,
cinema) with the sledgehammer swing as the central motion metaphor.

**Why it fits Carhartt:** The sledgehammer store-opening is a real, ownable,
distinctive brand ritual no competitor has. It physically embodies
"True to This" and the workwear→culture crossover (the wall between job site
and street is the one being smashed).

**Primary audience fit:** The WIP / streetwear / culture audience — they
respond to bold, graphic, subculture-coded design. **Secondary audience fit:**
Trades workers who will read the sledgehammer as literal job-site truth.

**Typography direction:** A heavy brutalist display (Anton / Archivo Black /
a stencil-adjacent face) at huge sizes, often set in tight blocks that fill the
viewport; a clean utilitarian sans (Inter is banned — use Saira / Space
Grotesk) for UI; stencil numerals for years. Type as poster.

**Color direction:** High-contrast two-tone: blaze safety-orange (#E8501C) and
duck-brown (#3B2A1A) on concrete-gray (#8A8A82) and black. Safety-orange is a
real Carhartt high-vis color, so it is brand-true *and* graphically electric —
a rare combination. No purple, no SaaS blue.

**Layout direction:** Big broken grid, oversized blocks, a hero where the
wordmark is "smashed" with a crack SVG splitting it, poster-scale typography,
and a horizontal "cultural timeline" strip (1889 → 1990 Tommy Boy → 1994 WIP →
2014 Interstellar → Reworked) that breaks the vertical flow.

**Motion direction:** A sledgehammer-swing animation on load that cracks the
hero wordmark; blocks that "smash" into place (translate + clip) on scroll; a
draggable timeline scrubber for the cultural bridge. Bold, physical motion.

**Texture/background direction:** Concrete texture (SVG noise + subtle
cracks), caution-stripe borders (safety-orange/black diagonal), stencil
spray-paint edges on section dividers.

**Risk / weakness:** Boldest = riskiest. Can feel aggressive or "fashion" if
the sledgehammer metaphor is overplayed, potentially alienating the core
workwear buyer who wants to be respected, not shouted at. Safety-orange must be
used with restraint or it becomes a Halloween palette.

**Why it avoids AI slop:** Brutalist broken grids, stencil type, safety-orange +
concrete, and a sledgehammer-crack hero animation are the *opposite* of the
LLM median. The cultural-timeline strip is content no generic template ships.

---

## Choice & justification

**Chosen: Direction A — "Field Document" — as the primary spine, fused with the
strongest narrative anchors from B and the boldest motion motif from C.**

Reasoning:

1. **Brand fit is deepest.** Carhartt's actual DNA is field-research-driven
   product design and an in-house, plain, spec-respecting voice. The Field
   Document language (spec rail, monospace annotations, canvas weave, ounce
   weights, stitch counts) is the most *structurally* on-brand of the three —
   it makes the page read as Carhartt at the level of layout and material, not
   just copy.

2. **It serves both audiences without diluting either.** Trades workers read it
   as respect; the culture audience reads the same spec dossier as heritage
   credibility. Direction B risks under-serving trades; Direction C risks
   shouting at them. A is the safest *and* most distinctive middle.

3. **It is the most defensible against slop.** The spec-rail + monospace +
   canvas-weave + asymmetric-grid combination is highly specific and very far
   from the LLM median (no centered hero, no gradient, no 3 cards, no Inter).

4. **It absorbs the best of B and C.** We will pull B's editorial long-form
   durability narrative into a dedicated "Field Log" section (the Alaska
   survival stories + Reworked repair loop as numbered log entries), and pull
   C's sledgehammer + cultural-timeline into a "Workwear → Culture" bridge
   section (1889 → 1990 Tommy Boy → 1994 WIP → 2014 Interstellar → Reworked).
   This gives one coherent Field Document that carries narrative depth (B) and
   one bold graphic moment (C) without becoming three competing personalities.

The result is a single, coherent, brand-specific design system — codified in
`uiux_strategy.md` — rather than a generic apparel template with Carhartt words
pasted in.
