# Productivity / knowledge-work workspace SaaS (AI-agent-native) — layout patterns

Sources: notion.so — screenshots pasted by the user in a Claude Code
session, 2026-07-13. Real, currently-live homepage, captured as a sequence
of scroll positions (some frames overlap the same section).

Contrast reference: a fourth distinct visual treatment in this library,
alongside [[dev-tooling-platform]] (zero-accent monochrome),
[[online-business-marketplace]] (single blue accent), and
[[sales-prospecting-saas]] (multi-accent per chapter). This one is the
most **playful/illustrative** (hand-drawn doodles, sticker-style agent
avatars) and the most **UI-mockup-dense** — nearly every section shows a
detailed real product screenshot, several of which are confirmed live
animated embeds, not static images (see Motion section).

## Hero
- Pattern: a dismissible top banner offering the page in the visitor's
  detected preferred language ("Ver esta página em seu idioma preferido →
  Mudar para Português (Brasil)") — a real, visible i18n/localization
  pattern, useful to note for any niche with a global audience.
- Row of small circular avatar/emoji-style icons above the headline.
  Headline itself: "Where teams and agents **Jam** together." — one word
  ("Jam") is set inside a colored pill/badge sitting inline within the H1
  text, not just colored text (contrast with [[sales-prospecting-saas]],
  which colors the accent word but doesn't badge it).
- One-line subhead, two CTAs (filled dark "Get Notion free" + outline
  "Request a demo"). Hand-drawn doodle arrows and small character/sticker
  icons scattered around the hero's edges — a distinctly whimsical tone
  vs. the other three niches in this library, all more corporate/technical.
- Large real product-screenshot mockup below the fold line: a live-looking
  Notion workspace (sidebar nav + a Kanban board "Ramp HQ" with columns
  To-do/In progress/In review/Complete), with small AI-agent avatar
  "stickers" attached to individual task rows — a specific recurring motif
  signaling "agents participate alongside humans" in the product itself.
- Trusted-by logo row peeking at the very bottom of the hero viewport.
- Seen in: hero screenshot, notion.so.

## Navigation
- Logo left, Product / Solutions / Resources dropdown triggers + plain
  Developers / Enterprise / Pricing / "Request a demo" links, right-aligned
  filled "Get Notion free" + plain "Log in" — standard structure, nothing
  as elaborate as [[sales-prospecting-saas]]'s mega-menu in these captures.

## Footer
- Brand block (logo + name) on the left, four link columns (Company,
  Download, Resources, "Notion for") plus a standalone "Explore more →"
  link. Below the brand block: a language selector dropdown and a
  standalone "Cookie settings" link (separate from the columns). Structure
  is closer to [[sales-prospecting-saas]]'s multi-column footer than
  [[dev-tooling-platform]]'s tech-category-grouped one.

## Key recurring sections
- **Bento/mosaic product-area grid** ("Bring all your work together."):
  cards of uneven size (not a uniform grid) — Docs, Knowledge Base,
  Projects — each with a small gray eyebrow label, one bold one-line
  headline, an arrow-link, and a distinctly colored background panel (teal,
  blue, tan) containing a real, detailed product-UI screenshot specific to
  that area. Unlike [[sales-prospecting-saas]]'s per-chapter sequential
  color-coding, here multiple accent colors appear **simultaneously** side
  by side — a "kit of parts" feel rather than a linear chaptered one.
- **AI-agent feature triplets** (repeats twice: "Ask your on-demand
  assistants" and the Custom Agents block in "Keep work moving 24/7"):
  same bento-card pattern applied specifically to AI-agent capabilities —
  Notion Agent, Enterprise Search, AI Meeting Notes, Custom Agents — each
  card again a colored panel with a real product-UI mockup (chat UI,
  search results with app icons, meeting notes with video-call thumbnails,
  an Office Q&A table). A row of small use-case chips ("Triage product
  feedback →", "Resolve support tickets in Slack →", etc.) sits below the
  Custom Agents card as concrete, specific use cases rather than abstract
  bullet points.
- **Massive trusted-by logo wall**: ~17 grayscale wordmarks (OpenAI,
  Figma, Ramp, Cursor, Vercel, NVIDIA, Volvo, L'Oréal, Discord, Lovable,
  1Password, Affirm, Riot Games, clay, remote, Faire, Toyota) in a dense
  wrapped row — noticeably longer than the trust-logo rows in the other
  three niches in this library.
- **Press-quote callout**: a short, large serif italic quote attributed to
  a publication ("Your AI everything app." — Forbes) on its own
  light-gray full-width band, used twice on the page as a rhythm break
  between bento sections.
- **Duotone customer testimonials**: real customer photos with a colored
  duotone overlay (red/blue/yellow, one per card) rather than a flat tint
  background — same "tint per testimonial" idea as
  [[sales-prospecting-saas]], but applied to the photo itself via duotone
  instead of a background panel behind a plain photo.
- **Infinite stat ticker**: an auto-scrolling marquee of trust stats
  (Fortune 100 usage %, "G2's #1 knowledge base for 3 consecutive years",
  100M users/50 countries, YC company %, community member count) — visibly
  cut off at both edges in the captures, confirming continuous scroll
  rather than a static row.
- **Closing CTA band**: plain light-gray section, centered "Get started
  today." + the same two hero CTAs repeated verbatim.

## Visual tone
- Light, mostly white/off-white backgrounds with warm accent colors
  (yellow, peach, teal, red, blue) used per-card rather than per-chapter or
  as a single brand color — most colorful/varied palette of the four
  niches in this library.
- Heavy use of real, richly detailed product-UI screenshots (kanban
  boards, chat panels, meeting notes, search results) — the highest
  UI-mockup density of the four niches here.
- Playful illustration layer (doodle arrows, sticker-style character
  icons, agent avatar stickers on task cards) layered on top of the
  product screenshots — distinctly more whimsical than
  [[dev-tooling-platform]], [[online-business-marketplace]], or
  [[sales-prospecting-saas]].

## Motion & interactivity
- The "Custom Agents" Office Q&A mockup shows a live chat bubble mid
  conversation with a notification badge and a visible pause/play
  control — CONFIRMED this is a looping animated/video demo embedded
  live on the page, not a static screenshot.
- The "AI Meeting Notes" card shows a video-call UI with pause/stop
  controls and a progress/waveform bar — CONFIRMED another live
  animated/video embed, same reasoning.
- The stat ticker is visibly cut off mid-item at both left and right
  edges of the viewport in the captures — CONFIRMED auto-scrolling
  marquee (a static row wouldn't be captured mid-cutoff this way).
- Hand-drawn doodle arrows/stickers around the hero — INFERRED possibly
  subtly animated/floating on load or hover; not confirmed from a still.
- The "Jam" pill badge inline in the headline — INFERRED it might cycle
  through different words (a common pattern for badge-in-headline
  treatments); not confirmed from the captures.
- Note: this is the first niche in the library with **confirmed** (not
  just inferred) animated/video embeds — the pause/stop controls visible
  in two separate cards are strong, unambiguous evidence, unlike the
  glow/log/dashed-line cues that were only inferred in the other niches.

## Images in this folder
- `hero-jam-together.png` — hero: "Where teams and agents Jam together."
- `custom-agents-24-7.png` — "Keep work moving 24/7" + trusted-by logo wall
  + Custom Agents card.
- `on-demand-assistants.png` — "Ask your on-demand assistants" triplet
  (Notion Agent, Enterprise Search, AI Meeting Notes).
- `bring-work-together-bento.png` — "Bring all your work together" bento
  grid (Docs, Knowledge Base, Projects).
- `trusted-by-teams-forbes.png` — Forbes quote + "Trusted by teams that
  ship." testimonial trio.
- `testimonials-stats-footer.png` — testimonial trio + stat ticker + "Get
  started today" CTA + full footer.
