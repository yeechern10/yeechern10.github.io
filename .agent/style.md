# Portfolio style guide

The house style for `index.html`, the project detail pages in `projects/`, and the architecture diagrams embedded in them. The reference implementation is `projects/ai-service.html`.

GitHub Pages runs Jekyll, which skips dot-folders, so this file is never published.

---

## 1. Tokens

These are the CSS custom properties on `:root`. Use the token names, not raw hex values.

| Token | Value | Use |
|---|---|---|
| `--paper` | `#f5f5f0` | Page background |
| `--ink` | `#17251f` | Primary text, strong borders |
| `--muted` | `#68746d` (diagrams: `#66726b`) | Secondary text |
| `--soft` | `#59665d` | Body copy in cards, `code` |
| `--line` | `#d9dfd8` | Every hairline border |
| `--accent` | `#477c2a` | Focal and "best" values, links on hover |
| `--link` | `#2f5f7a` | External or API arrows in diagrams only |
| `--green` | `#baf36a` | Lime highlight (dark skin accent); rarely used on light |

Secondary greys and greens are used inline. Keep them; don't invent new ones.

| Value | Use |
|---|---|
| `#fafaf7` | Card and table-caption fill |
| `#edf1e9` | Tinted panels: figure background, the demo-scope note |
| `#e9f3e2` + `#567543` | Type pill fill and text |
| `#628e45` / `#558d38` | Hero `<em>`, brand dot |
| `#669147` | Bullet arrows `↗` |
| `#719458` / `#59715d` | Eyebrow rule and text |
| `#eef1ec`, `#e7ebe5` | Table row dividers |
| `#b4bcb5` | Muted table cells ("not run", "–") |

**Rules**
- No shadows. Borders are 1px `--line`.
- Radius is 0 on cards and tables, 4px on tags, and 999px only on pills and the nav contact button.
- Green is editorial, not decoration. Use it on one or two things per block: the best value in a table, the hero `<em>`, the focal diagram node.

## 2. Typography

The font link is the same on every page; detail pages add DM Sans italic for diagram callouts.

```html
<link href="https://fonts.googleapis.com/css2?family=DM+Mono:wght@400;500&family=DM+Sans:ital,wght@0,400;0,500;0,600;0,700;1,400&family=Manrope:wght@400;500;600;700;800&display=swap" rel="stylesheet">
```

| Role | Font | Size / weight | Notes |
|---|---|---|---|
| Hero H1 | Manrope | 600, `clamp(40px,6vw,74px)/1`, tracking -.07em | One `<em>` phrase, colored `#628e45`, upright |
| Section H2 | Manrope | 600, 33–35px, tracking -.055em | |
| Card/block H3 | Manrope | 700, 17–29px, tracking -.03 to -.05em | |
| Body | DM Sans | 13–17px, line-height 1.6–1.7 | Hero copy 17px; card copy 13–14px |
| Eyebrow / kicker / label | DM Mono | 11px, uppercase, letter-spacing .09em | Eyebrow has a 22px rule before it |
| Table headers, tags, captions | DM Mono | 10px, uppercase on headers | |
| Code / identifiers | DM Mono | 12px, `--soft` | |

Mono is only for labels and technical strings, never for body text.

## 3. Layout and components

- **Container:** `.wrap`, `width:min(1160px, calc(100% - 48px))`.
- **Breakpoints:** 860px (detail) / 800px (index), where grids collapse to one column; and 520px, where padding tightens and secondary nav links hide.
- **Topbar** (76px, bottom hairline):
  - Brand `yeechern<span>.</span>` on the left; on detail pages it links to `../index.html`.
  - Nav on the right, ending in a pill button. On detail pages that button is "← All projects".
- **Hero:** a 2-column grid `1.45fr .55fr`. The left holds the eyebrow, H1 and copy. The right is a mono side panel with a left hairline, in `<b>`-label/value pairs (Stack / Data / Tests).
- **Section head:** kicker `NN / Name`, then the H2 on the left, with a ≤420px muted note on the right.
- **Project card** (index):
  - Two rows. On top, `.project-copy` is a grid `1.1fr 1fr` (gap 48px). Below it, `figure.visual` spans the full card width with no divider and inherits the card's fill, so text and diagram read as one block; the image and caption share the copy's 36px side padding.
  - Neighbouring cards alternate fill: odd cards `#fafaf7`, even cards (`.project:nth-of-type(even)`) `#edf1e9` with a `#d3dbd0` border. The image opens the lightbox on click; hover zoom is a subtle `scale(1.015)`.
  - The left column `.copy-main` holds the number + type pill, H3, summary, optional small `.evaluation` table and `metric-note`. The right column `.copy-side` holds the "Engineering highlights" (or "What it does") bullets, tags and links.
  - The copy collapses to one column at ≤1080px, so the result tables never scroll sideways at desktop widths.
  - Why full width: the diagrams are 16:9 at 1280 wide; in a half-width column they shrank to an unreadable strip in an empty panel.
  - Internal links read "Project details →"; external ones read "GitHub repository ↗".
- **Note panel:** `.note` on `#edf1e9`, with a mono label ("Demo scope") and one sentence. Use it for honesty labels: historical data, simulations.
- **Key numbers** (index, directly under the hero): `.key-numbers`, a 3-cell hairline row (grid `1.1fr 1fr .9fr`, rules top and bottom, vertical dividers). Each cell is a link to that project's `#evaluation` section, with a mono `.label` (`Project · what`), one Manrope 600 34px figure, and a 12px muted source line saying what the number is and how it was measured. Only verified numbers already on a detail page; an arrow `→` between baseline and result takes `--accent`. One column at ≤800px.
- **Three-up cards:** `.slices`, grid `1.1fr 1fr .9fr`. Vary the widths; never use three equal cards.
- **Decision grid:** `.decisions`, a 2-column grid of hairline cells, each with a mono label, H3 and paragraph.
- **Bullets:** no list style. Use a green `↗` pseudo-element, 13px text.
- **Tags:** 10px mono chips with a white fill and a `#dce2da` border.
- **Footer:** a hairline on top, mono 11px, "© 2026 Yee · Project portfolio" on the left and a link on the right.
- **Head tags:** every page links the favicon (`favicon.svg` at the root, `../favicon.svg` from `projects/`) and carries Open Graph tags (`og:title` and `og:description` copied from `<title>` and the meta description, `og:url`, absolute `og:image` = `assets/og-card.png`, 1200×630) plus `twitter:card=summary_large_image`.
- **Motion:** the index uses one CSS-only scroll reveal: `.project`, `.key-numbers` and `.stack-item` fade up 16px over the first 160px of entering the viewport (`animation-timeline:view()`). It sits inside `prefers-reduced-motion:no-preference` and `@supports`, so other browsers show content at once. No JS, no other animation; detail pages have none.

### Result tables

- **Wrapper:** `.evaluation`, a white box with a 1px border and `overflow-x:auto`.
  - A bold 13px `<caption>` on `#fafaf7` asks the question the table answers.
- **Headers:**
  - Column headers are 10px mono uppercase.
  - Row headers (`th scope=row`) are DM Sans 600.
  - Numbers are tabular and shown to 3 decimals.
- **Best values:** `td.best` (700 weight, `--accent`) marks the best value per column or row. Nothing is marked when every value ties.
- **Missing cells:** `td.na` in `#b4bcb5` reading "not run" or "–". Don't leave cells blank.
- **Excluded rows:** a row kept for transparency but not comparable (e.g. a peer that resampled its test set) uses `tr.excluded`: every cell, including the row header, turns `#b4bcb5` at weight 400, and a 1px `#b4bcb5` line crosses the whole row at mid-height (a `linear-gradient` background on each cell, so the line runs unbroken). Say why in the row label, e.g. `(excluded · SMOTE on test set)`, and never mark its values as best.
- **Grouped rows:** label the group on its first row only and blank it after. Add `tr.group-start` for a slightly stronger divider.
- **Keep tables narrow:**
  - Prefer two small tables over one wide one with mostly empty cells.
  - Put counts in headers or row labels, e.g. `negatives (24)`, instead of in separate count columns.
- **Reading beside each table:**
  - Wrap each table in `.result`, a grid `240px minmax(0,1fr)` with a 28px gap, and put an `.interp` block on the left.
  - The `.interp` block has a 2px `--accent` top rule, a mono label "Reading · <table>", an 18px H3 headline that states the finding, and 2–3 sentences with the key numbers.
  - The table carries the data; the reading says what it means.
- **Input vs result tables:** a table describing the test data (what was measured, not how well) uses `.result.input`, which sets it apart from the result tables:
  - The whole block sits on a `#edf1e9` panel, and its reading's top rule is grey `#9aa59c`, not green.
  - The table has a dashed `#b9c3b8` border on paper `#f5f5f0`, and nothing in it is marked as best.
  - Its label starts with "Input ·"; result readings start with "Reading ·". Put the input block first in the section.

## 4. Detail page template (`projects/<slug>.html`)

1. Topbar: brand → `../index.html`; anchors to sections; "← All projects".
2. Hero: eyebrow `Project NN · type`, H1 with one `<em>` phrase, a 2–3 sentence summary, and the side panel.
   - The side panel ends with `p.repo-links`: "GitHub repository ↗" (plus any other public project link, e.g. "MLflow tracking ↗"), DM Sans 600 14px in `--ink` with a `#83957d` underline rule, the same as the index hero-side link. Only public repos (hard constraint 5); check the URL returns 200 when logged out.
3. `.note` with honesty or scope caveats.
4. `01 / What it does`: `.slices`, three cards.
5. `02 / Architecture`: each diagram is a `<figure class="fig">` with its title bar on top, then the inline SVG in `.diagram` (bordered, `overflow-x:auto`, SVG `min-width:1100px`).
   - The title bar is `figcaption.fig-head`, a dark `--ink` band.
   - It holds a lime (`#baf36a`) mono badge "Fig. NN", a 19px Manrope 700 title in paper, and a 13px note on the same line (padding 9px 18px, about 44px tall) in `#c9d1cb`.
   - When the note names arrow colours, colour those words to match: green `#baf36a`, blue `#7fb3d0`.
   - This is the only dark element on the page, so it's what draws the eye to the diagrams. Don't reuse it elsewhere.
6. `03 / Design decisions`: `.decisions` with four cells.
7. `04 / Evaluation`: `.result` blocks (reading + table), then one short bullet of caveats, then glossary tags.
8. Footer with "← Back to all projects".

Pages are self-contained: CSS goes in `<style>`, there's no JS unless needed, and assets are referenced with `../assets/...`.

## 5. Architecture diagrams

Diagrams are made with the **diagram-design** skill using the saved **`portfolio`** profile (`~/.diagram-design/profiles/portfolio.md`). A project opts in with a `.diagram-design` file containing `profile: portfolio`, with LF line endings. The style is the "full editorial" variant.

- **Canvas:**
  - viewBox `0 0 1280 720` (doc-wide), on dotted paper `#f5f5f0`.
  - Zones are `#edf1e9`-ish panels, each with a 7–8px mono uppercase label (e.g. `LANGGRAPH · ONE GRAPH`).
- **Text:**
  - **Minimum font size: 10 SVG units for every label in a 1280-wide diagram; legend labels in DM Sans: 11.** This is a hard floor; no text is smaller.
    - A 1280-unit diagram renders at about 1150px wide on a detail page, or 0.9×, so 10 units shows as about 9px. Below that, mono labels blur.
    - DM Sans looks smaller than DM Mono at the same size (about 0.52em advance against 0.62em), so the sans legend gets one unit more.
    - Page HTML has its own floor of 10px, which covers mono tags, table headers and captions.
    - If a label doesn't fit at the floor, widen its box or mask, or shorten the text. Never shrink the type. For example, `ON CONFLICT DO NOTHING` became `idempotent INSERT` to fit a 136-wide node.
  - Node names: DM Sans 600, 12.
  - Sublabels, type tags and arrow labels: DM Mono 10.
    - Type-tag boxes are 14 tall: text width plus 10, rounded up to a multiple of 4.
    - Arrow-label masks are 14 tall: text width plus 10.
    - Arrow labels are uppercase and sit on a paper-colored mask, 6–10 units from their line. A label beside a vertical line keeps its edge nearest the line when it grows.
  - Zone labels: DM Mono 10, uppercase, tracked .14em, on a paper mask just inside the zone's top-left corner.
  - Legend: the title "LEGEND" is DM Mono 10; items are DM Sans 11, laid out left to right with a 6-unit gap from swatch to label and 24 units between items.
  - Callouts: DM Sans *italic* 14px in `--muted`, attached with a dashed leader. Two at most.
- **Node treatments:**
  - Graph or step node: white fill, `--ink` 1px border.
  - Store: `#edf1e9` fill, muted border.
  - External API: paper fill, light border.
  - Focal node: `accent-tint` fill (`rgba(71,124,42,.08)`) with an `--accent` border.
  - Every node has a small mono type tag (`RAG`, `TOOLS`, `HITL`, `API`) in its top-left corner, `rx=2`.
- **Arrows:**
  - Orthogonal only, with rounded elbows (r≈8); never diagonal.
  - Muted grey by default; `--accent` for the one headline path (e.g. the money path); `--link` blue for external API calls; dashed `5,4` for optional, async or return paths.
- **Budget:** ≤9 nodes, ≤12 arrows, ≤2 accent elements, ≤2 callouts. Past that, split into an overview plus a detail diagram (e.g. `architecture` + `refund-workflow`).
- **Legend:** a horizontal strip along the bottom edge, covering only the types used.
- **Checks:** before shipping, run the skill's `scripts/self_check.py` and `scripts/verify_geometry.py` (both must report 0 findings), then look at a render.

### Using diagrams on the site

- **Detail pages:** inline the `<svg>` from the diagram HTML.
  - When two diagrams share a page, prefix one diagram's IDs: `arrow`, `arrow-accent`, `arrow-link` and `dots` become `rf-arrow` and so on, with every `url(#…)` updated to match. Otherwise the markers collide.
  - The page already loads the same fonts, so the SVG text renders correctly.
  - **Crop the whitespace when embedding, not in the source.** The source diagrams keep their full `0 0 1280 720` canvas. The page builder rewrites only the inlined copy.
    - **Top:** the viewBox starts 36 units above the first drawn element (the topmost node, zone or callout). So it's `0 32 …` for a diagram whose content starts at y=68, not `0 0 …`.
    - **Bottom:** the viewBox ends 36 units below the legend text (y=680 in the standard template).
    - **Equal gap above the legend:** every diagram on a page has the same gap between its last node or arrow and the legend rule, about 24 units.
      - If a diagram has an empty band there, lift the legend strip, from the rule at y=656 to the end of the SVG, with a `<g transform="translate(0,-N)">` wrapper. Shrink the viewBox height by the same N.
      - The refund workflow uses N=72, because its last node ends at y=560.
    - To find the content bounds, run `getBBox()` over the SVG's shapes in the browser, skipping `<defs>` and the full-canvas background rect.
- **Index cards:** use a PNG (`assets/<slug>-architecture.png`). Screenshot the SVG element with Playwright from a local `python -m http.server` (`file://` is blocked).
  - Fonts don't load inside `<img src=".svg">`, so don't use an SVG file there.

## 6. Voice

- Plain, specific and short. Headlines state a finding ("Near-misses are the open problem"), not a topic.
- Numbers are written to 3 decimals in tables and quoted with their comparison in prose ("0.273 → 0.909").
- State limits and caveats openly: single runs vs repeated means, "not run", demo or simulation labels.
- Don't link private repositories; visitors would get a 404.
