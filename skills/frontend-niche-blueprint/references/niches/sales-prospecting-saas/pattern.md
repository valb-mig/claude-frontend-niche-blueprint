# B2B sales prospecting / email outreach SaaS — layout patterns

Sources: hunter.io — screenshots pasted by the user in a Claude Code
session, 2026-07-13. Real, currently-live homepage, captured as a sequence
of scroll positions (some frames overlap the same section) plus one nav
mega-menu open state.

Contrast reference: a third distinct visual treatment in this library,
alongside [[dev-tooling-platform]] (zero-accent monochrome) and
[[online-business-marketplace]] (single blue accent). This one uses
**multi-accent, per-chapter color-coding** — each numbered section gets its
own accent color. Good side-by-side when deciding how much color a project
should commit to.

## Hero
- Pattern: left-aligned headline with one word in the brand accent color
  ("**Connect** with any professional."), one-line subhead, two CTAs
  (filled orange "Get started for free" + plain text "See our plans →"),
  a micro-copy trust line ("No credit card required. Free plan."). Right
  side: a real product-UI mockup — a floating contact-result card (name,
  email, phone, role, verification %, "Save as lead") with a cursor icon
  rendered over the button (implies a hover state) — over a subtle
  diagonal dotted-line decorative background tint.
- Below the fold: a grayscale row of customer/trusted-by logos peeking in
  (Cursor, customer.io, Gartner, Vimeo, G2, etc.).
- Seen in: hero screenshot, hunter.io.

## Navigation
- Standard bar: logo left, Product / Pricing / Resources / Company items
  (first and last are dropdown triggers), right-aligned globe/language
  icon + "Create an account" + "Log in →" (arrow-suffixed link, not a
  button).
- "Product" opens a rich **mega-menu**: two columns, each grouped under a
  small caps label (PRODUCT, DATA PLATFORM, INTEGRATIONS), every item is a
  bold short label + a one-line gray description underneath (e.g.
  "Domain Search — Find email addresses of a company.") — richer than a
  flat link list, typical of a mature SaaS with many sub-products bundled
  under one nav trigger.

## Footer
- Dark navy background (the one dark element on an otherwise white page).
  Brand block (logo, copyright, trademark note) on the left, four link
  columns (Product, Add-ons, Company, Support). "All Systems Operational"
  status line (green dot) lives inside the Support column rather than as
  its own bar (contrast with [[dev-tooling-platform]], which gives status
  its own bottom bar).

## Key recurring sections
- **Numbered chapter sections** (the core structural pattern of this
  page): three sections, each introduced by a small colored pill badge
  ("01. Data" / "02. Sequences" / "03. Integrations") and a headline with
  exactly one word set in that chapter's accent color (teal / pink /
  green). Each chapter then breaks into 1-2 two-column feature-pair blocks
  (icon-free — real UI screenshots/mockups instead) and closes with a
  testimonial. This "chaptered scroll" structure is the main differentiator
  from a flat feature-grid landing page.
- **Feature-pair cards**: two-column blocks on a faint dotted/grid
  background, each column = a short headline + 1-2 sentence copy + a real
  product-UI mockup fragment (e.g. deliverability stats list, a step
  indicator for Email Sequences, an Email Finder result card, an Email
  Verifier list with match-confidence badges). No icons, no generic
  illustration — every visual is a real (or realistic) product screenshot.
- **Testimonial after every chapter**: photo + quote on a tinted
  background matching that chapter's accent color, with 1-2 phrases of the
  quote itself highlighted in a marker/highlighter style (colored text
  background, not just bold). Small company-logo badge overlapping the
  photo's corner.
- **Compliance + social-proof split**: two side-by-side tinted panels —
  left "Stay compliant" (GDPR/CCPA badges), right "7+ million users" (G2
  award badges + star ratings from Capterra/G2). Pairs a trust/compliance
  claim with a scale/adoption claim in one row, rather than two separate
  sections.
- **Persistent lead-magnet popup**: a fixed-position card ("Get your free
  12-month Outreach Planner", email input + CTA) appears bottom-left across
  many different scroll depths in the captures — a persistent/sticky lead
  capture widget, more aggressive than anything seen in
  [[dev-tooling-platform]] or [[online-business-marketplace]].
- **Browser-extension CTA**: "Bring Hunter with you" — headline, one CTA
  ("Add Hunter to Firefox"), star rating + review count + user count as
  inline trust signals, paired with a real extension-UI screenshot
  (a live-looking result set for a fictional example domain).

## Visual tone
- White base throughout, but unlike the other two niches in this library,
  the accent color **changes per chapter** (teal for Data, pink for
  Sequences, green for Integrations, orange for the primary brand CTA/logo)
  rather than committing to one brand color or none. Testimonial background
  tint always matches its chapter's accent.
- Every illustration is a real or realistic product-UI fragment — no
  abstract graphics, no stock photography except the two testimonial
  headshots.

## Motion & interactivity
- Mega-menu shown in its open state in one capture — CONFIRMED interactive
  dropdown (distinct closed vs. open states were both captured).
- Cursor icon rendered over the hero mockup's "Save as lead" button —
  INFERRED hover-state affordance; the icon itself doesn't confirm an
  actual hover-triggered visual change.
- Lead-magnet popup appears at the same position across multiple different
  scroll depths — INFERRED fixed/sticky positioning, not scroll-triggered
  entrance; can't confirm an entrance animation from stills.
- Numbered chapter badges (01/02/03) — INFERRED possible scroll-spy nav
  highlighting as the user scrolls through chapters; not confirmed, no nav
  element visibly tracks section in the captures.
- None of the above confirmed by video/live interaction — verify against
  the live site before an implementation depends on exact behavior.

## Images in this folder
- `hero-connect-professional.png` — hero: "Connect with any professional."
- `chapter-01-data-discover.png` — "01. Data" chapter + "Discover" feature
  (lead list with filters).
- `email-finder-verifier-testimonial.png` — Email Finder / Email Verifier
  feature pair + blue-tinted testimonial.
- `chapter-02-sequences.png` — "02. Sequences" chapter + email composer
  mockup.
- `nav-megamenu-open.png` — Product nav mega-menu, open state.
- `deliverability-sequences-testimonial.png` — "Reach inboxes"/"Powerful,
  yet simple" feature pair + pink-tinted testimonial.
- `chapter-03-integrations.png` — "03. Integrations" chapter + integration
  diagram.
- `data-platform-cta-testimonial.png` — "Data Platform" CTA block +
  green-tinted testimonial.
- `compliance-users-split.png` — "Stay compliant" / "7+ million users"
  split panel + lead-magnet popup.
- `extension-cta-footer.png` — "Bring Hunter with you" extension CTA +
  full footer.
