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

## 1. Research phase — do this for real, don't fabricate it

Use `WebSearch`/`WebFetch` (via `ToolSearch` if not already loaded). This step
is mandatory and must be visible to the user (cite what you found and where).
**Never invent competitor names, URLs, or design details that weren't
actually retrieved.** If web access fails or a site can't be fetched, say so
explicitly instead of describing a plausible-sounding site from memory —
training-data familiarity with a brand is not the same as its current
frontend.

Do three passes:

**a) Direct competitors / famous products in the same niche.** Find 3-5 real,
currently-live examples (market leaders and 1-2 well-regarded smaller/newer
players). For each, capture:
- URL and one line on what they do
- Header/nav pattern (what's in the nav, CTA placement, sticky or not)
- Hero structure (what it leads with — headline formula, media, proof)
- The section order down the page (skim the DOM/screenshot structure)
- Footer structure (link groups, trust badges, legal, newsletter, etc.)
- Anything niche-specific and non-obvious (e.g. clinics lead with
  credentials/insurance logos; dev tools lead with a code snippet; CRMs lead
  with a product screenshot over a headline)

**b) Visual/component trend search.** Search things like
`site:dribbble.com <niche> landing page`, `site:dribbble.com <niche>
dashboard`, `<niche> website awwwards`, `best <niche> website design 2025/2026`.
Note recurring patterns: color/typography vibes, layout conventions (bento
grids, split-hero, sidebar nav, card-based dashboards), illustration vs. photo
vs. 3D, motion/microinteraction trends. You're looking for *what's converging
across many examples*, not one designer's one-off flourish.

**c) Niche-specific UX conventions.** What do users in this niche expect and
distrust? (e.g. B2B buyers expect a pricing page and logos of known
customers; healthcare visitors need visible credentials/privacy assurances;
marketplaces need trust signals like reviews front and center.) Call these
out explicitly — they're often the highest-leverage, least obvious decisions.

## 1.5. Every section needs niche-specific content and copy — not a generic template

This is where research-first design earns its keep or quietly collapses back
into "a nice looking site." Once you know the niche (step 0) and have real
references (step 1), **derive the actual list of sections this specific kind
of product needs** — don't reach for a generic set (hero / features / about
/ CTA) and fill it with placeholder-sounding copy. Different niches need
structurally different sections:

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

Cross-check this against what the step 1 research actually showed for this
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
awards/certifications, concrete outcomes) from what step 1 actually turned
up for this niche's leaders — imitate the *specificity*, not the exact
wording. Reject generic filler ("innovative solutions", "seamless
experience", "empowering your business") in favor of claims that are
specific enough to be checked (e.g. "used by 40 agencies to close 12,000
deals last year" beats "helping businesses grow").

Record the answers (section list, content, visual treatment, copy
direction) in the design brief (step 2, item 6) instead of asserting a
layout and generic copy. If the user has no strong opinion on a given
question, give your own recommendation tied to what you saw work in the
niche research (step 1) — but ask before assuming, since this is exactly the
kind of structural choice this skill exists to ground in the niche instead
of a generic default.

## 2. Synthesize into a design brief

Write this as an actual document the user reads (chat response is fine for a
small project; write a `DESIGN_BRIEF.md` in the repo for anything with
multiple pages/sections worth keeping around). Structure:

1. **Niche & audience summary** — one paragraph, what "good" means here.
2. **References** — table/list of the competitors and inspiration sources
   found in step 1, each with URL and the one or two takeaways it contributed
   to this plan. This is what makes the brief falsifiable, not vibes.
3. **Sitemap** — the pages/views this frontend needs (don't build pages the
   niche doesn't call for).
4. **Header** — concrete nav structure, CTA, sticky behavior, mobile
   behavior — with rationale tied to a reference.
5. **Footer** — concrete link groups/sections — with rationale.
6. **Section-by-section breakdown** per key page (esp. landing/home): what
   each section is, why it's there, what it needs to contain. This is where
   the answers from step 1.5 go — the concrete content (real numbers,
   screenshots, features, credentials), the visual treatment for any
   sequence/flow/panel section, and the copy direction, not a generic
   section list filled with placeholder text.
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

**Optional parallel build path.** Once the brief is approved and the design
tokens/component conventions exist (from `frontend-design` or
`ui-ux-pro-max:design-system`), header/footer/body are independent enough to
build concurrently. Use the `Agent` tool to run `frontend-header-builder`,
`frontend-footer-builder`, and `frontend-body-builder` in parallel (single
message, multiple tool calls), each given: the approved brief (or its
relevant section), the shared design tokens file, and the target repo. Each
builder owns only its own component files and reports back an export
name/path rather than editing the shared layout/page file itself — you (the
orchestrator) do the final import/assembly afterward, once all three
finish, to avoid the parallel agents racing on the same file. This trades a
small amount of coordination overhead for wall-clock parallelism and keeps
each builder's context scoped to its own zone; it doesn't replace the
single, coherent brief step above — all three still need to be working from
the *same* brief and tokens or the sections will drift apart visually.

## Out of scope

- Not for small, already-agreed tweaks — that's a normal edit, no research
  needed.
- Never fabricate competitor examples, Dribbble shots, or design details that
  weren't actually fetched — say "couldn't verify" rather than guess.
- Doesn't pick final color hex/token values itself — that's the execution
  skills' job once direction is set.
- Doesn't start coding before the brief is explicitly approved.
