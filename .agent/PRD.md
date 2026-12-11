# Product requirements

Starter draft based on the current site (2026-12-11). Edit freely: goals and audience are inferred from the page copy.

## Purpose

A personal portfolio that shows end-to-end machine learning engineering: data pipelines, model workflows, APIs, cloud deployment and monitoring (hero copy: "Building ML systems from data to delivery").

## Audience

People assessing ML / MLOps / LLM-systems engineering skill, such as recruiters and hiring engineers, who skim the index and open a project for depth.

## Requirements

### Index page (`index.html`)
- Hero stating the focus (machine learning · MLOps · LLM systems).
- One card per project, in the order set by the style guide: number + type pill, title, summary, optional small result table, engineering highlights, tags, links, and an architecture figure that opens full-size in a lightbox.
- A toolkit section listing tools used across the projects.
- Links: "Project details →" for internal pages, "GitHub repository ↗" for public repos.

### Project detail pages (`projects/<slug>.html`)
- Follow the template in `.agent/style.md` §4: hero with side panel, scope note, "What it does", architecture diagrams, design decisions, evaluation with a reading beside each table.
- Results are reported honestly: 3-decimal numbers, comparisons against a baseline, caveats and "not run" cells shown.

### Quality
- Readable on desktop and phone widths.
- Accessible images: descriptive `alt` text; lightbox works with the keyboard (Enter/Space to open, Escape to close).
- One visual language across pages and diagrams (`.agent/style.md`).

## Current projects

| # | Project | Type | Detail page |
|---|---|---|---|
| 01 | tellme — News-to-Event Intelligence | LLM application, agent pipeline | no (GitHub link) |
| 02 | Customer Churn Prediction System | Model serving & observability | no (GitHub + MLflow links) |
| 03 | AI Customer Service Agent | LLM agent: RAG, tool calling, HITL | `projects/ai-service.html` |

## Open questions

- Should projects 01 and 02 get detail pages?
- What should happen to the unreferenced `assets/customer-churn-architecture.html` and `assets/stock-mlops.png` (link, redraw in house style, or delete)?
