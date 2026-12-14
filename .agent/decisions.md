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

### 2026-12-11 — Churn detail page reports DAGsHub validation metrics only
- **Decision:** `projects/churn-detection.html` shows validation metrics pulled from the DAGsHub MLflow experiment (dataset v4, 248 runs): best run per model family, and the served champion at its three logged thresholds. Test-set cells read "not run". The page states that the champion is not the grid's best run (val F1 0.547, rank 222/248, vs logistic regression 0.638).
- **Why:** the champion has no `test_*` metrics logged, and the index card's numbers (0.62/0.75, 0.82/0.72) could not be traced to any logged run. Only verified numbers go on the page (honest-results constraint).
- **Follow-up (same day):** the index card now uses the same verified validation numbers (served champion at 0.50 and 0.34, best grid run), drops the untraceable "Peers' best · Kaggle" row, and no longer claims a SageMaker route or a Champion / Latest fallback.

### 2026-12-11 — Full-width diagrams on index cards
- **Decision:** project cards put the copy in a 2-column row and the architecture PNG in a full-width row beneath it, instead of copy and figure side by side. Copy collapses to one column at ≤1080px.
- **Why:** the 16:9 diagrams in a half-width column rendered as a small unreadable strip inside a tall empty panel. Full width shows them at about 0.87× of their 1280 source, close to the detail pages.

### 2026-12-11 — Key-numbers strip under the hero
- **Decision:** replace the "Independent engineering projects / End-to-end engineering" strip with three headline results, each linking to its project's evaluation section: AI service Hit@5 0.731 → 0.862 (mean of 5 runs), tellme ≤ 1.013 mean attempts over 625 calls, churn 248 MLflow runs.
- **Why:** shows evidence in the first screen. Every figure is copied from a detail page's evaluation, so the honest-results constraint holds; update the strip when those numbers change.

### 2026-12-11 — Favicon and link previews
- **Decision:** add `favicon.svg` ("y" with the lime dot on `--ink`) and Open Graph / Twitter tags on every page, with one shared `assets/og-card.png` made from the hero.
- **Why:** the live site returned a 404 for the favicon, and shared links showed no preview.

### 2026-12-11 — CSS-only scroll reveal
- **Decision:** cards, the key-numbers strip and toolkit cells fade up on scroll using `animation-timeline:view()`, only when the user allows motion and the browser supports it.
- **Why:** adds a little life without JS (hard constraint 2); unsupported browsers and reduced-motion users see the page unchanged.

### 2026-12-11 — One fill per card, alternating between cards
- **Decision:** a card's figure inherits the card background (no hairline between text and diagram), and neighbouring cards alternate `#fafaf7` / `#edf1e9`.
- **Why:** the separate tinted figure panel made the intro and diagram look like two blocks; alternating fills separates projects instead of splitting each one.

### 2026-12-12 — Churn card leads with test recall against public peers
- **Decision:** the churn card's table shows held-out test scores (champion at 0.33 and 0.50, plus the best public Kaggle peer), and its first highlight compares test recall with peers instead of counting the 248-run grid; the key-numbers strip tile changes the same way (248 runs → test recall 0.556 → 0.746, best peer → tuned champion). The detail page adds validation-vs-test and peer tables; a peer that applied SMOTE to its test set is listed but excluded.
- **Why:** after the champion moved from KNN to logistic regression, test recall at the F1-tuned threshold went from not measured to 0.746, against 0.52–0.556 for three comparable peers; a run count says less to a reader than a recall comparison. Peer figures are self-reported on their own splits, so both pages say the comparison is indicative.

### 2026-12-13 — Churn peer figures corrected from the published notebooks
- **Decision:** the churn tile, card and detail-page peer table use the figures each Kaggle notebook actually publishes, read from the notebooks rather than from `peers.json`. Tile: 0.556 → 0.746 becomes 0.746 vs 0.758. The card shows the best tuned peer (0.758 recall, 0.756 accuracy, cutoff 0.32) and the best default-threshold peer (0.58, 0.820). The detail-page table adds what each notebook also used its holdout for.
- **Why:** the earlier claims did not hold. Faraz Rahman also tunes his threshold (0.32 → recall 0.758, not only 0.556 at 0.50); Bharti Prasad's voting ensemble and logistic regression reach 0.58 (not 0.52); atindrabandi publishes recall only for its SVC, 0.551 from its confusion matrix, and the 0.54 / 0.20 values had no source in the notebook. So "matches the best peer at 0.50" (0.551 vs 0.556) became 0.551 vs 0.58, and "the threshold beats them" (0.746 vs 0.556) became on par (0.746 vs 0.758). What still separates the champion is method: no peer keeps a separate validation set, and Faraz picks his cutoff on the data he reports. The comparison is now framed that way. Not rerun: published figures only.

### 2026-12-14 — AI service figures are 5-run Langfuse means on both pages
- **Decision:** every LLM setup in the detail-page retrieval tables is now the mean of 5 Langfuse runs (48 extra paid runs); deterministic setups (baseline, hybrid) keep their single runs. The key-numbers tile and index card quote the same means: hit@5 0.731 → 0.892 (was 0.862), false fallback 0.062 (was 0.085). Multi-turn hit@5 in the reading is 0.273 → 0.727 (was 0.909).
- **Why:** the detail tables showed single runs while the index quoted the 0.862 mean from a separate D-022 repeat run that never reached Langfuse, so the two pages disagreed. The old multi-turn 0.909 was the best of five runs (range 0.636–0.909). The 0.862 figure stays in the detail-page footnote as the decision-time measurement.
