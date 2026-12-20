# Staged Updates

Workflow: when a preview is approved ("I like it"), it's logged under **Pending**
below instead of shipping right away. Pending updates sit here, implemented but
not live — work keeps moving to the next idea. Saying "make it live" (or similar)
implements and pushes everything in **Pending** in one batch; each item then
moves down into **Shipped** with its commit hash and ship date.

Ask "how many pending" any time for a quick count.

## Pending (0)

Nothing waiting right now — everything approved so far is live.

## Shipped

_(2026-12-05 note: the four entries below were built and merged directly
on a separate `gifting-workflow` branch on 2026-10-30, not through the
Pending preview flow above, and were never logged here until now —
CLAUDE.md flagged this as an unreconciled gap between this file and the
branch's own git history. `gifting-workflow` is already merged into
`main`, so these are backfilled as Shipped, not Pending.)_

- **2026-10-30** — 8 auto-generated "Shop by Kit" bundles added alongside
  the 3 hand-curated ones. Picked algorithmically from catalog categories
  and price bands (8 occasion/budget themes: Desk Essentials, Work From
  Home, Wellness, Travel Ready, Tech Starter, Festive Sweets Hamper,
  Budget Starter, Recognition Plus), excluding hidden/imageless/priceless
  products and anything already used in another kit. Every algorithmic
  pick was reviewed by hand before shipping — 3 were swapped out where
  the pure price-nearest heuristic picked a poor category fit (a shaver
  instead of a wellness gift, a bare "Elevate" laptop stand with no
  description to disambiguate it). `data/kits.json` schema unchanged, so
  the existing kit-card renderer needed no code changes — `35002a94`
- **2026-10-30** — 2 real mobile bugs fixed from a Playwright screenshot
  pass (iPhone 13 viewport): the filter sheet's "Max" price input was
  rendering 120px past the right edge of the viewport (flexbox
  `min-width: 0` missing), and the quote form's six "(optional)" field
  labels were sharing the required-field asterisk's red/danger color,
  undermining the required/optional distinction. Two other suspected
  issues (blank-image flash, a floating shape mid-animation) were
  investigated and confirmed as deliberate existing behavior, not bugs
  — `e5120ebf`
- **2026-10-30** — Enquiry source tagging — share a link like
  `/?src=instagram-bio` or `/brand/coconut/?src=email-newsletter` and
  that label rides along into the eventual WhatsApp enquiry message, so
  replies can be traced back to the channel that drove them. Captured
  independently in all three page types (`index.html`/`product/*`/
  `brand/*`), 7-day freshness window, last-tagged-click wins — `26a18c07`
- **2026-10-30** — `hideFromCatalog` flag added and applied to 83 products
  — bare PC-building/IT-ops hardware (gaming cases, CPU fans, PSUs,
  barcode scanners, bulk cable packs) with no business being in a
  corporate-gifting catalog. Data-only flag, nothing deleted; filtered in
  both `js/app.js` (client-side state) and `generate_brand_pages.py`
  (since brand pages are static and bypass the client-side JS) — missing
  either one would've left products visible somewhere. Individual
  product pages still generate for hidden products on purpose (harmless,
  no risk of indexing) — `0a1148f5`
- **2026-10-10** — Desktop gets a real home page — no sidebar at all while
  on it. Desktop used to skip straight to a flat "All Products" grid on
  landing (and whenever you clicked back/home), with no equivalent of the
  mobile home screen. Now both breakpoints land on the same curated home
  experience: Search, Brand, Budget, Shop by Kit, and Continue Browsing
  (once the visitor has viewed a product) as full-width sections stacked
  above the "Browse Categories" tile grid (4 columns on desktop) — the
  same single-column shape as mobile, just at desktop width, with no
  sidebar reserved. Categories list is skipped on the home page since the
  tile grid already covers that job. Browsing a specific category (or "All
  Products") keeps the original two-column layout unchanged: sidebar
  (Search, Categories, Budget, Shop by Kit, Brand) + product grid; "All
  Products" is still one click away there via the sidebar. A `home-active`
  class on `<body>` swaps the desktop grid between the two layouts,
  set/cleared by `goHome()` / `openCategory()` / `browseAllProducts()` /
  `enterBrowseAll()` — `2b375192`, `72790235`, `36688721`, `9fc735b8`
- **2026-10-10** — Dedicated per-brand pages — a real static page per brand
  (not just a client-side filter), `brand/<slug>/index.html`, for every brand
  with 3+ products (46 of 59). Monogram hero, real computed stats, category
  chip rail, price/sort filters, all off a `window.__BRAND__` JSON payload
  per page. "View full brand page →" link appears next to the results
  summary once a brand filter is active; brand pages deep-link back via
  `?brand=` — `07f9e6d2`
- **2026-10-10** — Floating budget/cart widget — replaces the sticky cart bar
  with a draggable circular badge. No budget set shows item count; a
  per-recipient budget shows a blue→violet ring filling clockwise from
  12 o'clock, with a red overflow arc if the shortlist goes over. Clicking
  (not dragging) opens the shortlist sheet — `decdc421`
  _(tracks the sum of **distinct** product prices in the shortlist against
  the per-recipient budget, not ×quantity — flagging this assumption since
  it's never been explicitly confirmed)_
- **2026-10-10** — "Continue Browsing" (recently viewed) on the homepage —
  compact name+price sliding row; hovering/focusing an item reveals a full
  preview tile (image, brand, name, price) positioned by JS with
  edge-clamping, since a horizontal-scroll row clips a nested CSS popup.
  Items are real links, so clicking navigates normally. Product pages record
  views into `wa-catalog:recently-viewed` (localStorage, capped at 12) —
  `b4ffdfeb`, `fdcb8ffd`
  _(not included: a "Recently Added" companion section — no real date-added
  field exists to source it from, so it was flagged rather than faked)_
  _(open question: hover doesn't exist on touch devices — mobile currently
  only gets the preview via keyboard focus, not tap; worth revisiting)_
- **2026-10-10** — "Shop by Kit" — merged into the old Occasion row, same
  slot, zero net height added. Horizontally-scrolling row of curated kits
  (`data/kits.json`) with real thumbnails/contents/price and a "+ Add kit"
  button that drops all of a kit's products into the shortlist in one tap —
  `fdcb8ffd`
- **2026-10-09** — Bulk quotation builder — adds Branding (logo engraving /
  screen print / embroidery / no branding), delivery city, needed-by date,
  recipient count, and budget-per-recipient (indicative, labelled as such) to
  the shortlist form; sending now goes through a Review screen first
  (Edit / Confirm) before opening WhatsApp with a fully itemized, structured
  message instead of the old loose list — `bed33740`
- **2026-10-09** — Brand slider on the homepage, fixed — the "Brand" quick-row's
  flat text chips are now compact tiles (monogram badge + name), sized so 5
  are visible at once on a phone screen with a 6th peeking at the edge; a
  follow-up fix made every brand name render in full (no ellipsis, no
  mid-word breaks). Same underlying `selectBrand()`/filter logic, just
  restyled — `fc6284d9`, `30c65709`
- **2026-10-09** — Dark navy / electric-blue / violet "futuristic luxury" rebrand
  (hero/welcome-screen glow, gradient CTAs and price text, Space Grotesk +
  Inter typography, gradient size-picker pills) — `8116747a`
  _(shipped immediately, before this staging workflow was set up)_
