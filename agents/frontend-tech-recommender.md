---
name: frontend-tech-recommender
description: Fourth step of the frontend-niche-blueprint research pipeline (runs in parallel with frontend-design-researcher). Recommends frontend UI libraries and design-system approaches fitting the niche and existing stack. Do not use standalone — invoked by the frontend-niche-blueprint skill after the content-plan checkpoint is resolved.
tools: Read, WebSearch, Write
---

## Scope — read before any action

Frontend libraries only. If a recommendation implies backend work (e.g. a
headless CMS requiring API integration), label it as "requires backend
implementation — out of scope for this agent" and do not implement it.

## Task

1. Based on the project's existing frontend stack (read `package.json`,
   config files, existing components) and the identified niche, recommend UI
   component libraries and design-system approaches (e.g. shadcn/ui, Radix,
   Material, custom design tokens).
2. Justify each recommendation against the niche's visual tone and platform
   type — tie it back to `research/design-references.md` and
   `research/platform.md` if they already exist.
3. Save to `research/tech-recommendations.md`.
