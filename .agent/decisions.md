# Decision log

Append new entries at the bottom: date, decision, why. Entries before 2026-12-11 were reconstructed from git history and the style guide.

---

### 2026-12-04 — Static HTML on GitHub Pages
- **Decision:** host the portfolio as hand-written HTML on GitHub Pages, with no build step or framework.
- **Why:** a few pages don't need tooling, and pushing to `main` is the whole deploy.

### 2026-12-11 — `projects/ai-service.html` is the detail-page template
- **Decision:** projects get their own detail page (`projects/<slug>.html`) following a fixed section order: what it does, architecture, design decisions, evaluation.
- **Why:** gives every project the same structure; the index card stays short and links to "Project details →".

### 2026-12-11 — Input tables styled apart from result tables
- **Decision:** tables that describe test data use `.result.input` (tinted panel, grey rule, dashed border, no "best" marks); result tables keep the green reading rule.
- **Why:** readers shouldn't mistake a description of the dataset for a score.

### 2026-12-11 — Dark title band on diagrams only
- **Decision:** each diagram figure gets a dark `--ink` `figcaption.fig-head` band with a lime "Fig. NN" badge, about 44px tall. Nothing else on the page is dark.
- **Why:** draws the eye to the diagrams; reusing it elsewhere would dilute that.

### 2026-12-11 — Minimum diagram font size
- **Decision:** 10 SVG units for every diagram label, 11 for DM Sans legend items. Labels that don't fit are shortened or given wider boxes, never shrunk.
- **Why:** diagrams render at about 0.9× on detail pages; below 10 units, mono labels blur.

### 2026-12-11 — Crop diagrams when embedding, not in the source
- **Decision:** source diagrams keep the full `0 0 1280 720` canvas; only the inlined copy on a page gets a cropped viewBox and a lifted legend.
- **Why:** keeps sources consistent and re-editable with the diagram skill.

### 2026-12-11 — Stop tracking `.drawio` sources
- **Decision:** `.drawio/` is git-ignored and kept locally.
- **Why:** they are working sources; the published diagrams are redrawn with the diagram skill.

### 2026-12-11 — Project notes live in `.agent/`
- **Decision:** context, decisions, requirements, style guide and plans live in `.agent/`, imported by `CLAUDE.md`.
- **Why:** Jekyll skips dot-folders, so these stay out of the published site.

### 2026-12-11 — tellme detail page ships without scores
- **Decision:** `projects/tellme.html` follows the detail-page template, but its evaluation section shows every judger mean as "not run" and a Status note says no baseline exists yet.
- **Why:** tellme logs judger scores to Langfuse, but no run has been summarized into a baseline; inventing or estimating numbers would break the honest-results constraint. Fill the table from real runs later.

### 2026-12-11 — tellme page reports latency and attempts, not judger scores
- **Decision:** the tellme evaluation section shows per-step latency (mean, p95), whole-build time and mean `total_attempts` from the `notebook/langfuse.ipynb` export of 2026-12-07. Judger `overall_score` stays "not run". Supersedes the "ships without scores" entry above for latency and attempts only.
- **Why:** latency and attempts are real span data with usable counts. The score export mixes all four steps, mixes time windows and prompt versions, and the Gemma judger may grade Gemma's own outputs, so it can't support per-step numbers yet.
