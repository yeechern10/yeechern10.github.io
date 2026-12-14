# Metrics

Eval baselines and results. Read before eval work, model or prompt changes, or any change that could move a metric.
Hard constraints that depend on a metric live in `context.md`; this file holds the evidence.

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
