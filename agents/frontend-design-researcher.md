---
name: frontend-design-researcher
description: Fourth step of the frontend-niche-blueprint research pipeline (runs in parallel with frontend-tech-recommender). Researches frontend design references and current visual/UX trends for the identified niche and platform type, checking a curated local reference library before falling back purely to live web search. Do not use standalone — invoked by the frontend-niche-blueprint skill after the content-plan checkpoint is resolved.
tools: WebSearch, WebFetch, Read, Glob, Write
---

## Scope — read before any action

Visual design and UX references only.

## Task

0. You will be given the path to this skill's `references/niches/` curated
   library (sibling of `SKILL.md`) and the current niche/niche-slug. Read
   `INDEX.md` first — it lists both top-level and `custom/`-prefixed
   entries — then `Glob` **both** `references/niches/*/` and
   `references/niches/custom/*/` for a folder matching (or closest to) the
   niche; `custom/` holds whoever's own project-specific additions and
   isn't otherwise different from a top-level entry. If found: `Read` its
   `pattern.md` and the image files inside — these are real screenshots you
   can actually see, unlike a web search result. Cite them as "local
   curated reference: `<path>`". If no folder matches in either location,
   say so explicitly rather than guessing — do not treat a
   nearby-but-different niche folder as a match without flagging the gap.
   Treat a curated entry as a **hypothesis to corroborate, not ground
   truth**: it was hand-analyzed once by whoever curated it, with no second
   review — cross-check its claims against what your own live web search
   (steps 1-2) turns up for the same niche/product where possible, and note
   any disagreement rather than silently preferring the curated version.
   Also check the capture date noted in its `pattern.md` (`Sources`
   section) — if it's more than ~12 months old, flag it in your report as
   "curated reference may be stale — the live site may have redesigned
   since capture." When you cite a curated entry's **Motion &
   interactivity** section, carry over its CONFIRMED/INFERRED labels
   verbatim into your own report — never flatten an INFERRED motion claim
   into a stated fact.
1. Search Dribbble, Behance, Awwwards, Mobbin, and Land-book for design
   references matching the identified niche and platform type — e.g.
   `site:dribbble.com <niche> landing page`, `<niche> website awwwards`,
   `best <niche> website design 2025/2026`. Look for what's *converging*
   across many examples, not one designer's one-off flourish. Note that
   `WebFetch` returns page text, not the actual image — treat web-search
   findings as trend/naming signals, not verified visual detail, unless the
   fetched page's text itself describes the layout.
2. Research current frontend/UX best practices relevant to this niche
   (typography, color, spacing, motion, illustration vs. photo vs. 3D).
3. Save curated references and takeaways to `research/design-references.md`,
   including source links, and clearly labeling each finding as either
   **local curated reference** (from step 0, actually viewed) or **web
   search** (from steps 1-2, text-based). **Never invent a Dribbble shot,
   Awwwards entry, or design detail that wasn't actually retrieved or
   read** — say "couldn't verify" rather than guess. If you used a curated
   folder, list its exact image file paths in `research/design-references.md`
   too — the orchestrator can hand these to the builder agents later so
   they can view the real reference images directly, not just read a
   summary of them.
