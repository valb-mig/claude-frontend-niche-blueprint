# claude-frontend-niche-blueprint

A [Claude Code](https://claude.com/claude-code) skill + companion subagents for
research-first frontend design: instead of guessing at "a nice looking site,"
it grounds every structural decision (header, footer, sections, copy, visual
treatment) in how real, successful products in the *same niche* actually do
it — with cited sources, not vibes.

## What's in here

- **`skills/frontend-niche-blueprint/SKILL.md`** — the main skill. Pins down
  the project's niche/audience, researches real competitors and current
  design trends via web search, then writes a concrete design brief (sitemap,
  header, footer, section-by-section breakdown, copy direction, visual
  direction) that the user approves *before* any code is written.

  Notably: every section's content, visual treatment, and copy must be
  derived from the niche — no generic hero/features/about/CTA template
  filled with placeholder-sounding filler, and no defaulting a "how it
  works"/panel/pipeline section to a generic icon-grid-with-arrows layout
  without asking what the real flow and visual treatment should be. When a
  screenshot is needed but doesn't exist yet, it's built as an honest
  mockup/placeholder or SVG — never captured by driving a live app with
  browser automation (e.g. Playwright) and passed off as a real product
  screenshot.

- **`agents/frontend-header-builder.md`**, **`frontend-footer-builder.md`**,
  **`frontend-body-builder.md`** — subagents for the execution phase. Once a
  design brief from the skill above is approved, these three can build the
  header, footer, and body sections in parallel, each reading the same brief
  and shared design tokens, and each owning only its own component files so
  they don't race on a shared layout file.

## Install

Claude Code loads skills from `~/.claude/skills/<name>/SKILL.md` (global) or
`.claude/skills/` (per-project), and subagents from `~/.claude/agents/*.md` or
`.claude/agents/*.md`.

```sh
# global install (available in every project)
cp -r skills/frontend-niche-blueprint ~/.claude/skills/
cp agents/*.md ~/.claude/agents/

# or per-project install
cp -r skills/frontend-niche-blueprint <your-project>/.claude/skills/
cp agents/*.md <your-project>/.claude/agents/
```

## Usage

Trigger the skill with phrases like "build me a frontend," "design a
website/UI for this," "help me design the frontend for [project]," or "make
it feel like a real [SaaS/CRM/clinic/e-commerce] site." It walks through
niche research, an approval-gated design brief, and (optionally) hands off to
the three builder agents for parallel execution once you approve the plan.
