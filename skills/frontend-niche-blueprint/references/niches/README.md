# Curated niche reference library

Optional, local, hand-curated visual reference for `frontend-design-researcher`.
Complements live web search — `WebSearch`/`WebFetch` only return page text,
they can't actually "see" a layout — with real images the agent can `Read`
and genuinely view.

Starts empty. It's only as good as what you curate into it. A stale or
wrong entry is worse than no entry — keep it small and real, not exhaustive.

**What this is, and isn't.** These entries reflect the curator's own taste
— sites *they* found interesting enough to save — not an exhaustive or
objective "best practice" survey of a niche. Captured from live layouts in
2026, and often deliberately hold multiple distinct approaches side by side
within the same niche folder rather than converging on one canonical
pattern — the point is a set of real, concrete options to reason from and
contrast, not a single "correct" template to copy.

## `custom/` — your own additions

`references/niches/custom/` ships empty (see its own `README.md`) so that
cloning this repo never mixes someone else's curated screenshots into your
project. Put niches specific to your own work there instead of at the top
level — same process, same `INDEX.md` registration, just kept visibly
separate from what shipped with the skill.

## Adding a niche

0. Check `INDEX.md` first — reuse or extend an existing close-matching
   folder instead of coining a new slug. Ask the user if you're genuinely
   unsure whether a niche is a close enough match; fragmented
   near-duplicate folders dilute the little curation this library has.
1. Create `references/niches/<niche-slug>/` (or
   `references/niches/custom/<niche-slug>/` for your own project-specific
   additions) — slug = lowercase, dash-separated, matching how
   `research/competitors.json` names the niche (e.g. `b2b-recurring-billing`,
   `healthcare-clinic-booking`, `d2c-ecommerce`).
2. Before saving any image, get an explicit yes/no that whoever's providing
   it has the right to keep it for internal reference (their own capture, a
   licensed asset, or a genuinely public marketing page). Don't save on a
   "probably fine" — if it's unclear, don't keep it.
3. Copy `_template/pattern.md` into the folder and fill it in: the
   structural pattern (hero, nav, footer, recurring sections, visual tone),
   a **Motion & interactivity** read (mark every claim CONFIRMED or
   INFERRED — screenshots are static, don't state a guess as fact), and
   which image(s) in the folder each point comes from.
4. Add or update the folder's row in `INDEX.md`, including today's date in
   "Last updated".

## How it's used

`frontend-design-researcher` is given this directory's path by the
orchestrator. It reads `INDEX.md`, looks for a folder matching (or closest
to) the current niche, reads `pattern.md` and the images inside if found,
and always still runs live web search for current trends/citations on top
of that.

A curated entry is treated as a **hypothesis to corroborate, not ground
truth** — it was hand-analyzed once, with no second review, so
`frontend-design-researcher` cross-checks it against fresh web search where
it can, and flags it as possibly stale if its capture date is more than
~12 months old. If no curated folder matches at all, it says so explicitly
rather than guessing — same anti-fabrication rule as the rest of this
skill.

## How it grows

Two ways entries get added:

- **Manually**, any time — follow "Adding a niche" above yourself.
- **Opportunistically during the research phase**: right after
  `frontend-niche-researcher` identifies the niche (pipeline step 1), the
  orchestrator makes one optional, non-blocking offer asking if you want to
  share competitor screenshots (or any real site/section you find
  compelling) to seed or extend that niche's folder. Decline or ignore it
  and the pipeline just continues on live web search alone — this is
  enrichment, never a requirement.
