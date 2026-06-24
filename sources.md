# Sources

All sources consulted for the Carhartt landing page + process infographic build.
Where a source was fetched live via the `webfetch` tool it is marked **[live]**;
others are canonical references cited by the live sources and confirmed against
the agent's prior knowledge.

## Brand / history (live-fetched)

1. **Wikipedia — Carhartt** — https://en.wikipedia.org/wiki/Carhartt **[live]**
   Founding (Detroit, 1889, Hamilton Carhartt, two sewing machines, five workers),
   "Honest value for an honest dollar" first slogan, railroad-worker origin,
   "True to This" current slogan, family-owned under descendant Mark Valade,
   Dearborn MI HQ, Linda Hubbard CEO, $1.8B 2024 revenue, duck canvas / 12oz /
   triple-stitched / rivet construction details, Carhartt WIP (1994, Edwin &
   Salomée Faeh), Tommy Boy Records 1990 hip-hop crossover, Alaska per-capita
   sales, sledgehammer store openings, union-made line, COVID PPE pivot, 9/11
   rescue-crew donations, Interstellar / Luke Cage / Yellowstone placement.

2. **Outside — "In Alaska, These Pants Save Lives"** —
   https://www.outsideonline.com/culture/essays-culture/carhartt-pants-save-lives/ **[live]**
   The Talkeetna Carhartt Ball (since 1996), survival-story culture: walrus
   attack deflected by extreme-heavy-duty Carhartts, grizzly-mauling deflected by
   coveralls, chainsaw caught by double-knee pants, Cook Inlet capsize survivor
   kept afloat by insulated Carhartts for 1+ hour in 40°F water, brass-zipper
   bullet ricochet, "roadkill Carhartts", patched chore coats as badges of
   honor. Core insight: durability is social currency / initiation rite.

3. **Carhartt.com — Carhartt History / site taxonomy** —
   https://www.carhartt.com/carhartt-history **[live]**
   Current product universe and brand programs: Carhartt Reworked (resale /
   trade-in), Carhartt Company Gear, Crafted Series, Bethany Yellowtail
   Collection, Force Heat, Flame-Resistant & High-Vis PPE, Scrubs, "Rooted in
   Work", Duck Fabric Guide, Durability Standard, Commitment & Repair, Carhartt
   Workshop, Impact Hub (sustainability + community), shop-by-industry
   (construction, farm & ranch, mechanic, electrician, landscaping, medical).

## Brand / history (canonical references surfaced by live sources)

4. **NY Times — "Thing; The Carhartt Jacket" (Marriott, 1992)** —
   https://www.nytimes.com/1992/11/29/style/thing-the-carhartt-jacket.html
   2M+ jackets/year by 1992; the jacket as cultural object.

5. **The Guardian — "How a Carhartt jacket went from blue-collar uniform to
   hipsterwear to Interstellar" (Ferrier, 2014)** — referenced via Wikipedia.
   Blue-collar → streetwear → cinema trajectory.

6. **Esquire — "What It Means to Be a Working-Class Clothing Brand in America
   Today" (Riley, 2017)** — referenced via Wikipedia. In-house advertising,
   real consumers on real job sites, Jason Momoa partnership, domestic-supplier
   commitment (19.5M lbs Georgia cotton, 32M Kentucky buttons).

7. **i-D / Dazed / HighSnobiety — Carhartt WIP subculture archives** —
   WIP strategy of immersing in graffiti, fanzines, skate, hip-hop, BMX.

## Anti-slop / frontend design quality (live-fetched via Firecrawl)

7. **SaaSCity — "How to Create Stunning Frontend Designs with Vibe Coding:
   Avoiding AI Slop in 2026"** —
   https://saascity.io/blog/stunning-frontend-designs-vibe-coding-avoid-ai-slop **[live]**
   The convergence problem (LLMs sample the median of training data), the AI-slop
   signature (Inter, purple gradient, centered hero, 3 cards), Anthropic's
   frontend-design skill's four dimensions (typography, color/theme, motion,
   spatial composition), the AI-slop vs guided-design comparison table, and the
   render/inspect/score/iterate QA loop with Claude Code + Chrome/Playwright.

8. **MindStudio — "How to Avoid AI Slop When Using Claude Design"** —
   https://www.mindstudio.ai/blog/claude-design-avoid-ai-slop-design-system **[live]**
   AI slop = Inter/Geist + blue/indigo + rounded cards + gradient hero + Shadcn
   sidebar + 50px padding. The fix is a design-system document (not a better
   prompt): exact font names, hex colors with named roles, spacing base unit,
   component rules, layout rules, visual personality with anti-examples.
   Explicit negative constraints are underused; vague rules → vague output.

9. **Reddit r/ClaudeCode — "How Do You Create UI Designs That Don't Look
   AI-Generated?"** — https://www.reddit.com/r/ClaudeCode/comments/1rfjovy/
   (discovery hit; community discussion of anti-slop strategies).

10. **Crack Magazine — "Cultural Feedback: A short history of Carhartt WIP and
    Music"** —
    https://crackmagazine.net/article/long-reads/carhartt-wip-formed-inseparable-bond-music/ **[live]**
    WIP's inseparable bond with music subcultures; supplements the
    workwear→culture bridge.

## Anti-slop / frontend design quality (canonical references)

11. **Anthropic — Claude Skills & frontend-design skill** —
    https://skills.sh/anthropics/skills/frontend-design (referenced via SaaSCity)
    ~400-token skill steering distinctive aesthetics across typography, color,
    motion, spatial composition.

12. **WAI-ARIA Authoring Practices / WCAG 2.2** — https://www.w3.org/WAI/ARIA/apg/
    Semantic landmarks, focus-visible, reduced-motion, responsive type — used in
    the accessibility gate of the QA pass.

13. **WebAIM Contrast Checker** — https://webaim.org/resources/contrastchecker/
    Contrast thresholds used in the QA pass.

## Tooling / QA

14. **Playwright** — https://playwright.dev — used via `channel: 'chrome'`
    against the system Google Chrome for screenshots + console checks.

15. **System Google Chrome** — `/Applications/Google Chrome.app` — headless
    rendering engine for the screenshot/QA loop.

16. **Firecrawl CLI** — https://github.com/mendableai/firecrawl — used for
    `websearch`-equivalent discovery (`firecrawl search`) and live article
    scraping (`firecrawl scrape`) since the OpenCode harness exposes `webfetch`
    but no dedicated `websearch` tool.

## Note on tool availability

The OpenCode harness exposes a `webfetch` tool but **no dedicated `websearch`
tool**. Discovery was therefore performed with the **Firecrawl CLI** (`firecrawl
search` + `firecrawl scrape`), which is installed globally and authenticated.
Authoritative URLs were fetched live and synthesized with the agent's prior
knowledge of the brand. This is documented here and in `qa_report.md`.
