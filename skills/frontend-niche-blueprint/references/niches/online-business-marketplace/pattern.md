# Online business marketplace / M&A brokerage — layout patterns

Sources: flippa.com — screenshots pasted by the user in a Claude Code
session, 2026-07-13. Real, currently-live homepage, captured as a sequence
of scroll positions (some frames overlap the same section).

Contrast reference: opposite visual treatment from
[[dev-tooling-platform]] in this library — light bg vs. black, single blue
accent vs. zero accent, real human photography vs. abstract/UI-screenshot
imagery, data-table-as-proof vs. terminal-log-as-proof. Useful side-by-side
when a project needs to pick a tone.

## Hero
- Pattern: full-bleed photographic hero (a real person, confident pose,
  mid-speech), left-aligned text block over a dark gradient overlay on the
  photo — headline ("Great Founders Deserve Great Exits."), one-line
  subhead, two CTAs (outline "Get a Free Valuation" + filled white "Sell
  Now") and a plain text link for the other side of the marketplace
  ("Looking to buy? Search now."). A floating chat-assistant bubble sits
  bottom-right ("Discover BrokerAI, your AI deal assistant.").
- Real human photography for hero, not an abstract graphic or product
  screenshot — signals a people-mediated/trust niche (brokerage), not a
  pure self-serve product.
- Seen in: `hero-great-founders.png`, flippa.com.

## Navigation
- Persistent utility bar above the main nav: logo, "Browse" dropdown, a
  search input with an inline price-range dropdown filter and a search
  icon button, then "Log In", outline "Get a Free Valuation", filled blue
  "Sell Now" — present on every screenshot, i.e. likely sticky/global, not
  just hero-only.
- Main nav row below it: Sell/Buy, Meet Our Brokers, Pricing, Why Flippa,
  Services, Resources, AI Technology, Closed Deals — more items than a
  typical SaaS nav, reflecting a two-sided marketplace with a lot of
  distinct funnels (sellers, buyers, brokers, AI tooling all get their own
  entry).

## Footer
- Two-row, multi-column layout grouped by function rather than product
  area: row 1 = Sell, Buy, Flippa, Community, Features; row 2 = Services,
  Categories (Categories itself spans 3 sub-columns of listing types —
  Ecommerce/SaaS/Domains/etc.). Centered logo + copyright + legal links +
  social icon row at the very bottom.
- A persistent cookie-consent banner (bottom-left, dark card, Customize /
  Accept All) sits over the footer in every screenshot — expected for a
  consumer-facing marketplace with tracking/personalization.

## Key recurring sections
- **Live deals table** ("Live deals. Real brokers. Real multiples."): a
  real data table (Price, Name, Brokered By w/ avatar, Asset Type,
  Industry, Monthly Profit, Profit/Revenue Multiple, Age, Country, Action
  w/ eye + View buttons) — the platform's core inventory shown directly on
  the homepage as the primary proof mechanism, not an abstract feature
  list. Repeats twice on the page.
- **Testimonials with quantified outcome** ("Proven exits. Real results."):
  cards pairing a "SOLD FOR $X" badge, a real quote, reviewer name, a
  third-party verification badge (Trustpilot rating + link), and explicit
  seller-country → buyer-country + broker name/avatar. Heavier trust
  apparatus than a typical SaaS testimonial — each proof point is
  independently checkable.
- **Buyer-pool banner**: dark navy section with a world-map background and
  individual buyer profile cards (photo, name, country tag, a transaction
  stat chip like "34 transactions totalling $756K", verified-identity
  badges) — proves marketplace liquidity on the *demand* side specifically,
  separate from the seller-side deal table.
- **Market Insights chart**: an interactive-looking module (pill tabs:
  Search Intent / Trending / Time to Sell / Buyer Liquidity) rendering a
  real bar chart of keyword search volume, with a download/share affordance
  and a callout ("Youtube is the top search for this period"). Positions
  the platform as a data authority, not just a listing board.
- **BrokerAI sub-brand**: the AI tooling gets its own distinct visual
  identity (a glowing blue diamond mark on a dark blue panel) placed
  side-by-side with "Your Flippa Broker" (a real photo of two people) —
  explicitly pairing "human broker" and "AI assistant" as two halves of one
  offering, joined by a small "+" connector icon, rather than presenting AI
  as a replacement.
- **Business Valuation tool preview**: pill-tab selector (Business
  Valuation / P&L Builder / CIM Generator / Buyer Matching / Deal Room /
  Data Room) next to a live-looking product mockup — a real valuation
  result card next to a blurred/skeleton "Potential Buyers" preview,
  implying "there's more once you sign up" without faking real data.
- **Partner network + blog**: a grayscale row of partner/service-provider
  logos ("View Partner Hub" CTA) followed by a content-marketing "From the
  Blog" grid (gradient-thumbnail cards, category tag, headline, byline) —
  SEO/thought-leadership content embedded on the homepage itself, unlike
  [[dev-tooling-platform]] which used a "recently shipped" product-update
  grid in the equivalent slot.

## Visual tone
- Predominantly light/white background with navy/dark-blue text, a single
  deliberate blue accent color used consistently for the primary CTA
  ("Sell Now"), active tab pill, links, and chart bars — a real "brand
  color used with intent", the opposite of the zero-accent monochrome
  approach in [[dev-tooling-platform]].
- Real photography (hero, broker section) mixed with real data
  visualizations (chart, table) rather than abstract/illustrated graphics —
  the trust story here is "real people + real numbers", not "clean
  product UI".

## Motion & interactivity
- Testimonial carousel has visible prev/next arrows + dot indicators —
  CONFIRMED interactive carousel (arrows/dots only make sense if
  clickable).
- Market Insights pill tabs (Search Intent/Trending/Time to Sell/Buyer
  Liquidity) and Business Valuation pill tabs (Business Valuation/P&L
  Builder/etc.) — CONFIRMED tab-switch content swap (one tab shown active/
  filled per screenshot, implies the others are clickable alternate views).
- Floating "Discover BrokerAI" chat bubble — INFERRED opens a chat
  widget on click; not confirmed from a static screenshot.
- Data-table row action icons (eye / View) — INFERRED possible hover
  state change, but both are shown fully visible/static in the capture, so
  they may simply be always-visible buttons rather than hover-revealed.

## Images in this folder
- `hero-great-founders.png` — hero: "Great Founders Deserve Great Exits."
- `intro-broker-ai-split.png` — intro paragraph + "Your Flippa Broker" /
  "Powered by BrokerAI" split cards.
- `broker-ai-harness-panel.png` — "Harness the AI that powers every Flippa
  exit" + Business Valuation tool preview + start of the live deals table.
- `live-deals-testimonials-header.png` — full live deals table + start of
  "Proven exits. Real results."
- `testimonials-buyer-pool.png` — testimonial cards + buyer-pool world-map
  banner.
- `market-insights-chart.png` — Market Insights bar chart module.
- `partner-network-blog.png` — partner logos + "From the Blog" grid.
- `footer-full.png` — full footer + cookie-consent banner.
