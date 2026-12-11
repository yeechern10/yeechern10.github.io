# Project context

## Tech stack

- Plain HTML and CSS, written by hand. No framework, bundler, package manager or build step.
- Fonts: Manrope, DM Sans and DM Mono from Google Fonts (link tag in `.agent/style.md` §2).
- JavaScript: one small inline script in `index.html` (image lightbox for the project-card figures). Detail pages have none.
- Diagrams: inline SVG made with the `diagram-design` skill (`portfolio` profile). Index cards use PNG screenshots of those diagrams.
- Hosting: GitHub Pages from `main` of `yeechern10/yeechern10.github.io`. Pages runs Jekyll (`_config.yml`: title and description only, no theme).

## Hard constraints

Changes must not regress these. If one would, stop and ask first.

1. **No build step.** The repo is served as-is; every page must work when its HTML file is served directly.
2. **Self-contained pages.** Each page keeps its CSS in its own `<style>` block. No JS unless a feature needs it.
3. **Relative links only.** Detail pages reference `../index.html` and `../assets/...`, so the site works both on GitHub Pages and on a local server.
4. **Private files stay in dot-folders.** Jekyll skips dot-folders, so `.agent/` and `.drawio/` are never published. Don't move notes, plans or sources out of them. `.drawio/` is also git-ignored.
5. **No links to private repositories.** Visitors would get a 404.
6. **Index cards use PNG, never SVG files**, because fonts don't load inside `<img src=".svg">`.
7. **Diagram text floor:** 10 SVG units (11 for DM Sans legend items) in a 1280-wide diagram; 10px in page HTML. Widen boxes or shorten labels instead of shrinking type.
8. **Honest results.** Caveats, single-run vs mean, "not run" and demo/simulation labels stay visible (`.note` panels, `td.na` cells).

## Runtime details

- Local preview: `python -m http.server 8000` from the repo root, then open `http://localhost:8000`. Use this, not `file://` (Playwright screenshots are blocked on `file://`).
- Deploy: push to `main`. The git remote is named `yeechern10.github.io`, not `origin`.

## Testing layout

There are no automated tests. Before shipping a change:

- **Pages:** open them on the local server and check desktop and narrow widths (breakpoints at 860px / 800px and 520px).
- **Diagrams:** run the `diagram-design` skill's `scripts/self_check.py` and `scripts/verify_geometry.py` (both must report 0 findings), then look at a render.
- **Index-card PNGs:** regenerate by screenshotting the SVG element with Playwright from the local server.

## Current baselines (2026-12-11)

- `index.html` lists 3 projects:
  1. tellme — News-to-Event Intelligence (detail page `projects/tellme.html`, GitHub link, PNG figure `assets/tellme-architecture.png`)
  2. Customer Churn Prediction System (detail page `projects/churn-detection.html`, GitHub and MLflow links, PNG figure `assets/churn-detection-architecture.png`)
  3. AI Customer Service Agent (detail page `projects/ai-service.html`)
- Detail pages: `projects/ai-service.html` (the reference implementation of the house style), `projects/tellme.html` and `projects/churn-detection.html`.
- The tellme diagram's source is `tellme-architecture.html` in the tellme repo, not in this repo.
- The churn diagram's source is `docs/diagrams/architecture.html` in the churn_detection repo.
- Site-wide head assets: `favicon.svg` (repo root) and `assets/og-card.png` (1200×630 link-preview image, rendered from the hero with Playwright).
- The index key-numbers strip repeats three figures from the detail pages' evaluation sections; keep them in sync.
- Unreferenced assets: `assets/customer-churn-architecture.html` (older standalone diagram in a different style), `assets/churn-mlops.png` (the old churn card image, shows a SageMaker route the repo doesn't have), `assets/stock-mlops.png` and `assets/news-event-pipeline.png` (the old tellme card image).
