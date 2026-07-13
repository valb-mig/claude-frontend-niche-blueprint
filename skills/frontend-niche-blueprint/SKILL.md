---
name: frontend-niche-blueprint
description: >
  Use when starting a new frontend (or redesigning an existing one) and the
  user wants the design grounded in what actually works for that project's
  niche/industry — phrases like "build me a frontend", "design a website/UI
  for this", "help me design the frontend for [project]", "what should the
  landing page/dashboard look like", "make it feel like a real [SaaS/CRM/
  clinic/e-commerce/etc] site". Acts as a senior UX/UI designer: identifies
  the project's niche and audience, researches real competitors/famous
  products in that niche and how their frontends are structured, searches
  Dribbble/Behance/Awwwards for current visual and component trends in that
  niche, then writes a concrete design brief/plan (sitemap, header, footer,
  section-by-section breakdown, key components, visual direction) with cited
  references — and gets the user's approval on the plan BEFORE any code is
  written. Do not use for small tweaks to an already-agreed design (e.g. "make
  this button bigger") — that's just a normal edit. Complements and typically
  runs before frontend-design and ui-ux-pro-max, which handle token/component
  execution once the plan is approved.
---

# Frontend niche blueprint

Research-first frontend design. The point is to stop guessing at "a nice
looking site" and instead ground every structural decision (header, footer,
sections, components, tone) in how real, successful products in the *same
niche* actually do it — with cited sources, not vibes.

Never skip straight to building. The output of this skill is a **design
brief the user approves**, not code.

## Scope — read before any action

This skill and every agent in its pipeline work **exclusively on frontend
and interface design**. None of them touch backend logic.

Allowed:
- Analyze, create, and edit HTML/CSS/components, section copy, layout,
  images, animations, visual accessibility, design system.
- SUGGEST (in writing, without implementing) features that would require
  backend logic, database, authentication, or API integrations — when
  relevant to differentiation or UX.

Not allowed, even if it seems helpful:
- Creating/editing API routes, models, database schemas, business logic,
  authentication, or real integrations with external services.
- Installing or configuring backend, ORM, or database.
- Any changes outside frontend folders (e.g. `/api`, `/server`, `/db`).

If an agent identifies that a feature would require backend work, it must:
1. Describe the idea and why it would add value.
2. Label it as "Requires backend implementation — out of scope for this agent."
3. NEVER implement it, even partially, even as a functional mock with real logic.
   (A purely visual/static mock with no logic is fine — e.g. an "Add to cart"
   button that only animates, without persisting real state.)

## Research pipeline — dedicated agents, not one big inline pass

Once the niche/audience are pinned down (step 0), the research phase (step
1) is delegated to a pipeline of specialized subagents rather than done
inline in this skill. Each agent has a narrow scope, reads only the prior
agents' output files, and persists its own findings to `research/` in the
repo — so context isn't lost between steps, the user (or you, resuming
later) can inspect the raw findings, and each step stays auditable on its
own. Use the `Agent` tool to invoke each one by name (`subagent_type`).

Run them in this order. The two marked **CHECKPOINT** are mandatory pauses
— do not proceed past them without the user's explicit input, even if the
agent's own suggestion seems reasonable.

1. `frontend-niche-researcher` — identifies the niche, researches 5-8 real
   competitors, and builds the section/feature matrix across them →
   `research/competitors.json`, `research/competitor-matrix.json`,
   `research/competitor-summary.md`.
   → **Optional, non-blocking**: once the niche is identified, ask the user
   (once, don't insist) if they'd like to share screenshots of competitor
   sections — or any other real site/section they find compelling — to
   enrich this skill's curated `references/niches/` library (see its
   `README.md`). If they share images:
   1. Read `references/niches/INDEX.md` first and reuse/extend an existing
      close-matching folder (top-level or under `custom/`) instead of
      coining a new slug. If genuinely nothing fits, create the new folder
      under `references/niches/custom/<niche-slug>/`, not at the top
      level — `custom/` is where a live session's ad-hoc contributions
      belong, keeping the shipped top-level set as-is (see
      `custom/README.md`).
   2. Before saving anything, get an explicit yes/no: confirm they have the
      right to keep this image for internal reference (their own capture,
      a licensed asset, or a genuinely public marketing page) — if they say
      no or seem unsure, don't save it, note why in the chat, and move on.
   3. Find or create the folder, write/update its `pattern.md` with your
      own analysis (layout, recurring sections, visual tone, and a
      **Motion & interactivity** read — mark each claim CONFIRMED or
      INFERRED), and save the images with descriptive filenames (ask where
      they saved them if pasted inline with no path, then rename in place).
   4. Update `references/niches/INDEX.md`'s row for that folder (or add a
      new row) with today's date in "Last updated".
   If they decline or don't have any, proceed with the pipeline as normal —
   this never blocks or delays the research phase.
2. `frontend-differentiation-strategist` — finds real gaps vs. table-stakes,
   with explicit reasoning about *why* a gap might be a blind spot vs. a
   tested-and-rejected pattern → `research/differentiation.md`.
   → **CHECKPOINT**: present the ranked differentiators (impact x effort x
   confidence) to the user and ask which to prioritize before continuing.
3. `frontend-content-strategist` — determines the platform type (web app /
   mobile app / portfolio / SaaS landing / e-commerce, etc.), then proposes
   the final section list from niche + chosen differentiators + platform
   type, and surfaces open questions → `research/platform.md`,
   `research/content-plan.md`.
   → **CHECKPOINT**: confirm/adjust the proposed sections with the user and
   resolve open questions (multi-language? dark mode? chatbot? first-visit
   tutorial?) before continuing.
4. `frontend-design-researcher` and `frontend-tech-recommender` — run these
   two **in parallel** (single message, two `Agent` tool calls) →
   `research/design-references.md`, `research/tech-recommendations.md`.
   When invoking `frontend-design-researcher`, include the absolute path to
   this skill's `references/niches/` directory (sibling of this file) so it
   checks the curated local library before relying purely on live web
   search.
5. `frontend-ux-accessibility-auditor` — final pass over the accumulated
   research, flags anything risky or over-engineered → `research/ux-audit.md`.
6. Only after all of the above, synthesize the design brief (step 2 below)
   from the `research/*` files.

If resuming a session, check `research/` for files from prior steps before
re-running an agent — don't redo research that's already on disk.

## 0. Pin down the niche and audience

Before researching anything, nail down:

- **What is the project, concretely?** Read whatever context exists in the
  repo first (`README.md`, `CLAUDE.md`/`AGENTS.md`, `CONTEXT.md`, `package.json`
  name/description, existing pages/components) — don't ask the user something
  the codebase already answers.
- **Niche/vertical**: e.g. B2B SaaS CRM, healthcare clinic booking, real
  estate marketplace, D2C e-commerce, fintech dashboard, law firm site, local
  services. Be specific — "sales" is not a niche, "outbound lead-gen SaaS for
  small agencies" is.
- **Primary audience** and their sophistication (e.g. sales reps checking a
  dashboard daily vs. a cold visitor deciding whether to book a consult).
- **Primary goal of the frontend**: convert a visitor, retain a daily user,
  present data, book an appointment, etc. This changes what "good" means far
  more than color choices do.

If any of these are genuinely ambiguous after checking the repo, ask the user
directly (short, targeted questions) — don't guess and don't proceed on an
assumed niche.

## 1. Research phase

This step is now the pipeline described above ("Research pipeline —
dedicated agents"). It is mandatory and must be visible to the user (cite
what each agent found and where, from the `research/*` files it wrote).
**Never invent competitor names, URLs, or design details that weren't
actually retrieved** by an agent — if an agent reports it couldn't fetch a
site, surface that explicitly instead of filling the gap from
training-data familiarity with a brand, which is not the same as its
current frontend.

## 1.5. Every section needs niche-specific content and copy — not a generic template

This is where research-first design earns its keep or quietly collapses back
into "a nice looking site." Once you know the niche (step 0) and have the
pipeline's research on disk (`research/competitors.json`,
`research/differentiation.md`, `research/content-plan.md`, etc.), **derive
the actual list of sections this specific kind of product needs** — don't
reach for a generic set (hero / features / about / CTA) and fill it with
placeholder-sounding copy. `frontend-content-strategist` already proposes
this list (step 5 of the pipeline) and you confirmed it with the user at
that checkpoint — this section is about holding that plan to the same bar
when you synthesize the final brief. Different niches need structurally
different sections:

- A **growth/sales-driven product** (agencies, outbound tools, marketplaces)
  typically needs a proof/metrics section — real numbers: deals closed,
  revenue generated, customers served, time saved. Ask the user for the
  actual figures; don't invent stats.
- A **CRM/SaaS/dashboard product** typically needs a concrete "how it works"
  walkthrough — the real step-by-step usage flow (see the flow sub-case
  below), plus a section on what it improves for the user's own workflow.
- A **mobile app** typically needs a screenshot showcase (real device
  screenshots, not stock mockups), a "why use this" section, and a clear
  statement of the product's proposal/value — what problem it solves and for
  whom.
- A **healthcare/professional-services/local-business site** typically needs
  trust sections (credentials, certifications, reviews) ahead of feature
  detail.

Cross-check this against what `research/*` actually showed for this
niche — cite it. Then, for each section on the resulting list, nail down two
things before drafting it:

**a) Concrete content** — ask the user directly rather than inventing
filler: real numbers, real screenshots, real feature names, real
certifications/awards, the actual value proposition in their own words. If a
number or asset doesn't exist yet, say so explicitly rather than writing a
plausible-looking placeholder that will read as fabricated data.

**b) Visual treatment.** This matters most for any section that represents a
**sequence or system state** — "how it works", onboarding, a pipeline, a
before/after, "what's in the panel" — since these are the sections most
likely to default to a generic bento grid of icon cards with decorative
arrows between them if you don't stop and ask. That layout looks finished
but explains nothing: the visitor sees boxes and arrows, not the actual
flow. For any such section, ask:

1. **What is the actual sequence, concretely?** The real steps/states in the
   product — not a placeholder. E.g. for a facial-recognition matching
   product: upload photo → face detection → match against database →
   ranked results, not generic "Step 1 / Step 2 / Step 3." For a CRM: lead
   capture → enrichment → scoring → assignment. Get this from the repo/docs
   first if it's answerable there; ask only what genuinely isn't.
2. **What should represent each step visually?** Give the user real options
   and ask them to pick or mix, don't silently pick one:
   - a real screenshot/mockup of that step's actual UI
   - an annotated product screenshot with callouts
   - a step-by-step wizard/timeline (numbered, sequential, one per viewport)
   - an illustrated diagram (custom illustration per step)
   - a data graph/chart (when the point is a result or metric, not a step)
   - a short looping video/gif of the real interaction
   - a bento grid — a legitimate choice when the "steps" are actually
     independent features, not a sequence; call this out explicitly when
     it's the right fit rather than the fallback
3. **Does this section need to show the actual product**, or is it
   pre-product marketing where illustration/abstraction is the only option?

**Sourcing a screenshot that doesn't exist yet.** Check the repo for real
assets first (`public/`, `.repo/`, existing docs/README screenshots) — reuse
those before creating anything new. If no real screenshot exists for a
section that needs one, **never use browser automation (e.g. Playwright) to
drive the live app and capture one.** That produces something dressed up as
a real product screenshot that wasn't reviewed or chosen as representative
— effectively fabricating the asset, plus it makes the design pass depend on
a running app/browser toolchain for no good reason. Instead:
- **Small graphic** (an icon, a simple diagram, a logo mark): build it as an
  SVG or illustration — cheap, and nobody mistakes it for a product capture.
- **Whole screen/interface**: either (a) hand-build a lightweight,
  obviously-a-mockup HTML/CSS representation of the UI (can even be
  interactive), styled with the real design tokens so it fits, and labeled
  as illustrative — not passed off as a live capture; or (b) leave an
  explicit placeholder — a labeled, correctly-sized frame/box with a visible
  "real screenshot goes here" note — for the user to drop the real asset in
  later. Ask the user which of these two they'd rather have per section
  rather than silently picking one.

**c) Copy quality.** Every section's headline/body copy should read as
written by someone who researched this niche, not filled from a template.
Pull specific, benefit-driven language and proof points (numbers, named
awards/certifications, concrete outcomes) from `research/competitors.json`
and `research/competitor-summary.md` — imitate the *specificity*, not the
exact wording. Reject generic filler ("innovative solutions", "seamless
experience", "empowering your business") in favor of claims that are
specific enough to be checked (e.g. "used by 40 agencies to close 12,000
deals last year" beats "helping businesses grow").

Record the answers (section list, content, visual treatment, copy
direction) in the design brief (step 2, item 6) instead of asserting a
layout and generic copy. If the user has no strong opinion on a given
question, give your own recommendation tied to what the research pipeline
found (`research/*`) — but ask before assuming, since this is exactly the
kind of structural choice this skill exists to ground in the niche instead
of a generic default.

## 2. Synthesize into a design brief

Write this as an actual document the user reads (chat response is fine for a
small project; write a `DESIGN_BRIEF.md` in the repo for anything with
multiple pages/sections worth keeping around). Structure:

1. **Niche & audience summary** — one paragraph, what "good" means here.
2. **References** — table/list of the competitors and inspiration sources
   from `research/competitors.json` and `research/design-references.md`,
   each with URL and the one or two takeaways it contributed to this plan.
   This is what makes the brief falsifiable, not vibes.
3. **Sitemap** — the pages/views this frontend needs (don't build pages the
   niche doesn't call for), including the auxiliary-page checklist results
   from the content-strategist step (privacy/terms, contact, FAQ, blog,
   about — whichever apply as their own page vs. an on-page section).
4. **Header** — concrete nav structure, CTA, sticky behavior, mobile
   behavior — with rationale tied to a reference.
5. **Footer** — concrete link groups/sections, plus (whichever apply):
   social links, copyright line (real entity name + year — ask if unclear,
   never guess), address, newsletter signup — with rationale. Legal links
   (privacy/terms/licensing) point to real pages noted as "needs real legal
   text" if they don't exist yet — never draft placeholder legal copy that
   reads as final.
6. **Section-by-section breakdown** per key page (esp. landing/home): what
   each section is, why it's there, what it needs to contain. This is where
   the answers from step 1.5 go — the concrete content (real numbers,
   screenshots, features, credentials), the visual treatment for any
   sequence/flow/panel section and its effort level, and the copy
   direction, not a generic section list filled with placeholder text. Any
   content that doesn't exist yet (a screenshot, a testimonial, legal text,
   a real address) gets a labeled placeholder in the brief — describe what
   belongs there rather than inventing a plausible-looking stand-in.
7. **Key components inventory** — the reusable pieces this will need (e.g.
   pricing table, testimonial carousel, pipeline/kanban board, stat tiles),
   flagged against where you saw the pattern used well.
8. **Visual direction** — color/typography direction and overall tone in
   words (hand the actual token values to `frontend-design` or
   `ui-ux-pro-max:design-system` during execution — this skill sets direction,
   not final hex codes).
9. **Explicit recommendation** — you are the senior UX/UI voice here: state
   what you'd build and why, don't just present a neutral menu of options.
   It's fine (expected) to have an opinion.

## 3. Get approval before building

Present the brief and stop for explicit go-ahead. If you're already in an
implementation-heavy conversation, use plan mode (`EnterPlanMode`/
`ExitPlanMode`) so the user reviews the brief as a plan; otherwise just ask
directly ("does this direction look right, or should I adjust before I start
building?"). Treat pushback as normal — revise the brief, don't defend it.

## 4. Handoff to execution

Once approved, implementation is out of this skill's scope — hand off to:

- `frontend-design` for aesthetic execution/token choices on the approved
  structure
- `ui-ux-pro-max:ui-styling` / `ui-ux-pro-max:design-system` for
  component-level implementation (shadcn/ui, Tailwind, design tokens)
- `dataviz` if the project involves charts/dashboards

Only start writing actual frontend code after the brief is approved and the
relevant execution skill is invoked.

**Phase high-effort visual treatments — don't build the expensive version
first.** If the brief flagged a section's chosen visual treatment as
medium/high effort (a custom animation, an interactive screen simulation, a
real video), the first build pass should default to the simplest faithful
version (e.g. a static annotated screenshot or a numbered timeline) — never
default straight to the expensive version without the user explicitly
asking for it upfront, since building it directly can burn a large chunk of
tokens in one shot for a piece that may still change. Tell the user the
richer version is available as an explicit follow-up once the simple
version is in place and approved.

**Optional parallel build path.** Once the brief is approved and the design
tokens/component conventions exist (from `frontend-design` or
`ui-ux-pro-max:design-system`), header/footer/body are independent enough to
build concurrently. Use the `Agent` tool to invoke `frontend-component-builder`
**three times in parallel** (single message, three tool calls), telling each
call which slice to build (header, footer, or body) and giving it: the
approved brief (or its relevant section), the shared design tokens file, the
target repo, and — if `research/design-references.md` lists curated
reference image paths from `references/niches/` — the paths relevant to
that slice, so the builder can view the real reference directly instead of
only reading brief prose about it. Each call owns only its own slice's
component files and
reports back an export name/path rather than editing the shared layout/page
file itself — you (the orchestrator) do the final import/assembly
afterward, once all three finish, to avoid the parallel calls racing on the
same file. This trades a small amount of coordination overhead for
wall-clock parallelism and keeps each call's context scoped to its own zone;
it doesn't replace the single, coherent brief step above — all three still
need to be working from the *same* brief and tokens or the sections will
drift apart visually.

## Out of scope

- Not for small, already-agreed tweaks — that's a normal edit, no research
  needed.
- Never fabricate competitor examples, Dribbble shots, or design details that
  weren't actually fetched — say "couldn't verify" rather than guess.
- Doesn't pick final color hex/token values itself — that's the execution
  skills' job once direction is set.
- Doesn't start coding before the brief is explicitly approved.
