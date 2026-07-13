# Your own niche references

This folder is yours. It ships empty (just this file + `.gitkeep`) so that
cloning this repo never dumps someone else's curated screenshots into your
project — add whatever niches actually matter to *your* work here, the same
way the shipped examples (`dev-tooling-platform`,
`online-business-marketplace`, `sales-prospecting-saas`,
`productivity-workspace-saas`) were built.

## How to add one

Same process as any other niche in this library — see the parent
`references/niches/README.md` for the full "Adding a niche" steps (check
`INDEX.md` first, confirm you have the right to keep each image, copy
`_template/pattern.md`, mark Motion & interactivity claims CONFIRMED or
INFERRED). The only difference is *where*: put your folders directly under
`references/niches/custom/`, e.g.:

```
references/niches/custom/<your-niche-slug>/
  pattern.md
  some-screenshot.png
```

Register each one in the shared `INDEX.md` too, same as any other entry —
`frontend-design-researcher` reads that index to find a match regardless of
whether it lives at the top level or under `custom/`.

Keeping your additions under `custom/` (rather than mixed in at the top
level) makes it easy to tell "shipped with the skill" apart from "things I
added for my own projects" — useful if you ever pull upstream updates to
this repo and want to avoid clutter or conflicts with your own work.
