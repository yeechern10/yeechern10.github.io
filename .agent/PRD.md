# Product requirements

Starter draft based on the current site (last updated 2026-12-12). Edit freely: goals and audience are inferred from the page copy.

## Purpose

A personal portfolio that shows end-to-end machine learning engineering: data pipelines, model workflows, APIs, cloud deployment and monitoring (hero copy: "Building ML systems from data to delivery").

## Audience

People assessing ML / MLOps / LLM-systems engineering skill, such as recruiters and hiring engineers, who skim the index and open a project for depth.

## Requirements

### Index page (`index.html`)
- Hero stating the focus (machine learning · MLOps · LLM systems).
- A key-numbers strip under the hero: three verified headline results, each linking to its project's evaluation section and kept in sync with it.
- One card per project, laid out as the style guide sets: number + type pill, title, summary, optional small result table, engineering highlights, tags and links, then a full-width architecture figure that opens full-size in a lightbox.
- A toolkit section listing tools used across the projects.
- Links: "Project details →" for internal pages, "GitHub repository ↗" for public repos.

### Project detail pages (`projects/<slug>.html`)
- Follow the template in `.agent/style.md` §4: hero with side panel, scope note, "What it does", architecture diagrams, design decisions, evaluation with a reading beside each table.
- Results are reported honestly: 3-decimal numbers, comparisons against a baseline, caveats and "not run" cells shown.

### Quality
- Readable on desktop and phone widths.
- Accessible images: descriptive `alt` text; lightbox works with the keyboard (Enter/Space to open, Escape to close).
- One visual language across pages and diagrams (`.agent/style.md`).
- Every page has a favicon and link-preview (Open Graph) tags.

## Current projects

| # | Project | Type | Detail page |
|---|---|---|---|
| 01 | tellme — News-to-Event Intelligence | LLM application, agent pipeline | `projects/tellme.html` |
| 02 | Customer Churn Prediction System | Model serving & observability | `projects/churn-detection.html` |
| 03 | AI Customer Service Agent | LLM agent: RAG, tool calling, HITL | `projects/ai-service.html` |

## Open questions

- What should happen to the unreferenced assets: `assets/customer-churn-architecture.html`, `assets/churn-mlops.png`, `assets/stock-mlops.png` and `assets/news-event-pipeline.png` (link, redraw in house style, or delete)?
- tellme's evaluation still shows judger scores as "not run". When will a summarized judger baseline exist to fill them in?
