# Dev tooling / cloud infra platform — layout patterns

Sources: vercel.com — screenshots pasted by the user in a Claude Code
session, 2026-07-13. Real, currently-live homepage at time of capture.

## Hero
- Pattern: oversized two-line left-aligned headline ("Agentic
  Infrastructure"), two CTAs below it (filled pill "Deploy Now" + outline
  "Talk to Sales"), a large glowing triangle mark centered-right with a
  radial dark-to-black gradient behind it, and a small right-aligned stack
  of three uppercase monospace caption lines ("FOR CODING AGENTS", "TO SHIP
  APPS AND AGENTS", "AUTOMATED BY AGENTS"). Generous negative space — hero
  is mostly empty black with the glow as the only strong focal point.
- Directly below the hero: a flat, grayscale row of partner/customer logos
  (Blackbox.ai, Charles Schwab, DoorDash, OpenAI, Supreme, The Weather
  Company, Polymarket) — logos are desaturated to match the monochrome
  palette even when their real brand marks are colored.
- Seen in: `hero-agentic-infrastructure.png`, vercel.com.

## Navigation
- Logo mark (triangle) far left, primary nav items (Products, Resources,
  Enterprise, Pricing — first two are dropdown triggers) left-of-center,
  right-aligned cluster: outline "Get a Demo" button, plain-text "Log In",
  filled "Sign Up" button. Single row, no secondary/mobile state visible in
  the screenshots — sticky behavior not confirmed from a static capture.

## Footer
- Very dense, 10+ columns wrapped into rows (Agent Stack, Core Platform,
  Security, Tools, Frameworks, SDKs, Build, Learn, Explore, Company, Legal
  & Trust, Social), each a plain header + plain-text link list. Several
  links carry a small "NEW" chip badge (e.g. Vercel Drop, Passport, Chat
  SDK, Workflow SDK) — the footer itself communicates recent shipping.
  Bottom bar: small logo mark + "ALL SYSTEMS NORMAL" status line with a
  green dot on the left, a small icon cluster on the right. Deliberate
  contrast with the hero: hero is sparse/spacious, footer is
  information-dense — this is a reference/utility zone, not a marketing one.

## Key recurring sections
- **Customer proof rows** (repeats 3x): alternating image-left/text-right
  and text-left/image-right blocks. Each pairs a bold narrative headline
  that embeds the proof number directly in a sentence ("Zapier serves over
  100 million monthly website visits on Vercel", "Mintlify powers
  documentation for 20,000+ companies on Vercel") with an uppercase
  monospace feature-tag list (e.g. GLOBAL DELIVERY, DEPLOYMENT
  ENVIRONMENTS, SERVERLESS FUNCTIONS, WEB APPLICATION FIREWALL) and a real
  screenshot of the customer's actual product UI in a soft-bordered,
  chrome-less frame. Proof numbers live inside the story, not in isolated
  stat tiles.
- **"Recently shipped" grid**: short product-update items (name + one-line
  description), one of them illustrated with a whimsical dashed diagonal
  line connecting a small UI fragment to the feature name (e.g. "Passport")
  — a distinctive decorative-annotation motif, not a generic icon. Another
  item embeds an actual small terminal/log card as the illustration
  (literal CLI output: `vercel deploy`, "Building image from
  Dockerfile.vercel", "Deployed to Fluid Compute", a real-looking
  production URL) — the "how it works" proof is a real command log, not an
  abstract step diagram.
- **CTA banner** ("Built by you, or your agents"): centered headline, one
  primary "Deploy" button plus a secondary chip-style button that shows the
  literal install command (`npx plugins add vercel/vercel-plugin`) with a
  copy icon — showing the actual command instead of a generic "Get
  Started" label.

## Visual tone
- Near-pure black background, off-white/gray text, effectively zero accent
  color anywhere except a single small green "systems normal" status dot.
  Genuinely monochrome, including desaturating third-party logos to match.
- Two-typeface system: a humanist sans for headlines/narrative copy, a
  monospace face for tags, statuses, and terminal/log content — monospace
  reads as "system-level/technical", sans reads as "story-level".

## Motion & interactivity
- Radial glow behind the hero triangle — INFERRED animated pulse/glow from
  the soft gradient falloff visible in the screenshot; not confirmed static
  vs. animated from the image alone.
- Terminal/log card styled as sequential deploy steps — INFERRED a
  typing/streaming reveal animation (each log line appearing in sequence);
  the screenshot only shows a settled end-state.
- Dashed diagonal connector lines near "Passport"/"Containers" — INFERRED a
  draw-in-on-scroll animation, based on the hand-drawn, incomplete-looking
  line style; could equally be static decoration.
- Copy-command chip button — INFERRED a copy-to-clipboard micro-interaction
  from the copy-icon affordance shown.
- "NEW" badges on footer links — INFERRED these reflect real recent ships
  and may be time-limited/rotating, not necessarily animated on the page
  itself.
- None of the above is confirmed by video/live interaction — only
  hypothesized from static-screenshot visual cues. Verify against the live
  site (or a screen recording) before an implementation depends on exact
  timing/easing.

## Images in this folder
- `hero-agentic-infrastructure.png` — hero + logo bar + first customer-proof
  row (Notion "Build agents on infrastructure that thinks like them").
- `case-studies-zapier-mintlify.png` — two customer-proof rows (Zapier,
  Mintlify) + start of "Recently shipped".
- `recently-shipped-footer.png` — full "Recently shipped" grid, "Built by
  you, or your agents" CTA banner, and the full footer.
