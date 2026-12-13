# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Instructions for Claude Code

@.agent/context.md - tech stack, hard constraints, runtime details, testing layout and current baselines.
`.agent/decisions.md` - decision log. Read when needed: before changing or revisiting a design choice, or when asked why something is the way it is.
`.agent/PRD.md` - product requirements. Read when needed: before adding or changing a feature, or when scope is unclear.
`.agent/style.md` - webpages and diagrams style guide. Read when needed: before creating or changing a webpage or diagram.

- If I ask to save this plan, save it in a new file under `.agent/plans/`.
- When you make a design decision, append an entry to `.agent/decisions.md`.
- Update `.agent/context.md` if you make a change that affects the tech stack, runtime details, or testing layout.
- **Hard constraints must not be regressed.** If a change would violate one, stop and ask me before proceeding.
- Follow the style guide to keep the design unified.
- Update `.agent/style.md` if you make a change in style.

## Structure

A static portfolio on GitHub Pages; tech stack, preview command, deploy and hard constraints are in `.agent/context.md`.

- `index.html`: the landing page, with one project card per project. Its inline lightbox script is the only JS on the site.
- `projects/<slug>.html`: project detail pages. `projects/ai-service.html` is the reference implementation for new ones.
- `assets/`: index-card PNGs, plus two unreferenced leftovers (see the baselines in `context.md`).
- `.agent/`: project notes, never published. `.agent/plans/` holds saved plans.
