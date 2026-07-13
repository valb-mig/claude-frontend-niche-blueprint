# claude-frontend-niche-blueprint

A [Claude Code](https://claude.com/claude-code) skill + companion subagents for
research-first frontend design: instead of guessing at "a nice looking site,"
it grounds every structural decision (header, footer, sections, copy, visual
treatment) in how real, successful products in the *same niche* actually do
it — with cited sources, not vibes.

Every agent in this system is scoped to frontend/design only — none of them
touch backend logic, APIs, databases, or auth. A feature that would need
backend work gets written up and labeled "requires backend implementation
— out of scope for this agent," never implemented, not even as a functional
mock with real logic (a purely visual/static mock with no logic, like a
button that only animates, is fine).

## What's in here

- **`skills/frontend-niche-blueprint/SKILL.md`** — the orchestrator skill.
  Pins down the project's niche/audience, then delegates the research phase
  to a pipeline of 5 dedicated subagents (below) that each persist their
  findings to `research/` in the repo, pausing at two mandatory checkpoints
  for the user's input, before synthesizing a concrete design brief
  (sitemap, header, footer, section-by-section breakdown, copy direction,
  visual direction) that the user approves *before* any code is written.

  Notably: every section's content, visual treatment, and copy must be
  derived from the niche — no generic hero/features/about/CTA template
  filled with placeholder-sounding filler, and no defaulting a "how it
  works"/panel/pipeline section to a generic icon-grid-with-arrows layout
  without asking what the real flow and visual treatment should be. When a
  screenshot is needed but doesn't exist yet, it's built as an honest
  mockup/placeholder or SVG — never captured by driving a live app with
  browser automation (e.g. Playwright) and passed off as a real product
  screenshot.

- **Research pipeline agents** (`agents/frontend-*.md`), run in this order
  by the orchestrator skill:
  1. `frontend-niche-researcher` — identifies the niche, researches 5-8 real
     competitors, and builds the section/feature matrix across them →
     `research/competitors.json`, `research/competitor-matrix.json`.
  2. `frontend-differentiation-strategist` — finds real gaps vs.
     table-stakes, with explicit reasoning about blind-spot-vs-rejected-
     pattern and an explicit anti-bias warning → `research/differentiation.md`.
     **Checkpoint**: user picks which differentiators to prioritize.
  3. `frontend-content-strategist` — determines the platform type (web app /
     mobile app / portfolio / SaaS landing / e-commerce, etc.), then proposes
     the final section list + open questions → `research/platform.md`,
     `research/content-plan.md`. **Checkpoint**: user confirms sections and
     answers open questions (i18n? dark mode? chatbot? onboarding?).
  4. `frontend-design-researcher` + `frontend-tech-recommender` — run in
     parallel → `research/design-references.md`, `research/tech-recommendations.md`.
  5. `frontend-ux-accessibility-auditor` — final pass → `research/ux-audit.md`.

- **`skills/frontend-niche-blueprint/references/niches/`** — optional,
  hand-curated visual reference library (real screenshots + a `pattern.md`
  per niche). `frontend-design-researcher` checks it before falling back
  purely to live web search, since `WebSearch`/`WebFetch` only return page
  text — they can't actually "see" a layout the way `Read`-ing a real image
  can. Starts empty; see its `README.md` for how to add a niche.

- **`agents/frontend-component-builder.md`** — subagent for the execution
  phase. Once a design brief from the skill above is approved, this agent is
  invoked three times in parallel — once per slice (header, footer, body) —
  each call reading the same brief and shared design tokens, and each owning
  only its own slice's component files so the three calls don't race on a
  shared layout file.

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
it feel like a real [SaaS/CRM/clinic/e-commerce] site." It runs the 5-agent
research pipeline (pausing at two checkpoints for your input), synthesizes
an approval-gated design brief, and (optionally) hands off to the builder
agent, invoked three times in parallel, once approved.
