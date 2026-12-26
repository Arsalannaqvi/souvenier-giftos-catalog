# Codex briefing — livepriceupdate

Ongoing log for the weekly Saturday 🔴 pricey-tier scheduled run (and any
ad hoc session doing the same kind of work mid-week): what's already
been covered recently, so it isn't re-investigated from scratch. Newest
entries first. Terse and factual — full reasoning for anything below
lives in `SKILL.md`'s "Domain reachability"/"Known gaps" sections and
in `check_live_prices_tier_b_jsonld.py`'s own `DOMAIN_MRP_PATTERNS`
comment blocks; this file is the index of what happened, not the
reasoning itself.

## 2026-12-26 — weekly scheduled run, branch `price-fix/weekly-flagged-2026-12-26`

Both pending branches from the last two weeks were merged to `main` since
last report (owner approved). Started fresh from current `main`.

**Red (priority, cleared to 0)**: the 3 tamtaware.co.in items held last
week (drinkware-41/47/48) — did the actual re-discovery work this time
instead of leaving them. Key finding: the stored images for this catalog's
Tamta products are the ORIGINAL WHOLESALE SUPPLIER'S OWN MARKETING SLIDES
(hosted on `d39bd3o2tztcvw.cloudfront.net`, not Shopify) — each slide has
the SKU code, finish and **capacity printed directly on the image itself**
("CAPACITY-300ml", "MOQ 100", "MRP: X/- MONOCARTON"). Downloaded and
visually compared all 3 stored slides against live tamtaware.co.in product
photos (distinctive design elements: embossed floral band, beaded-band
half-hammered pattern, plain matte cylinder) rather than trusting name/
capacity text alone:
- **drinkware-48 (Tamra #P007)**: sourceUrl was already correct
  (`tamra-compact-copper-bottle-matte-finish`) — design matches exactly.
  The real bug was in OUR OWN catalog data: the product name said "950ml"
  but the wholesale slide itself says "CAPACITY-500ml", matching the live
  500ml listing. Fixed the name (950ml -> 500ml) and price (2798 -> 1323).
- **drinkware-41 (Surai #S007)**: sourceUrl was already correct
  (`surai-handcrafted-matka-s003`) — the antique-finish embossed floral
  band design matches exactly. Same pattern: our stored name said "300ml"
  but the live listing (and the design match) is 800ml. Fixed name (300ml
  -> 800ml) and price (3398 -> 1999).
- **drinkware-47 (Surai #S001)**: the OLD sourceUrl
  (`surai-handcrafted-matka`, 950ml) was genuinely wrong — re-pointed to
  `compact-hammered-copper-bottle-350-ml-s002` (350ml), whose beaded-band
  half-hammered design is a much closer visual match to the stored slide
  than the old 950ml listing's taller/different-proportioned version.
  Fixed name (300ml -> 350ml) and price (3198 -> 1099).

Lesson for future Tamta/tamtaware.co.in work: don't trust this catalog's
own stated capacity at face value when it disagrees with a live listing —
check the stored wholesale slide image's own printed capacity first, it's
sometimes the catalog's OWN data-entry error, not a wrong sourceUrl.

**Yellow**: 322 items (down from 346 two weeks ago). This week's fresh
Tier A report had no new flagged items beyond the 3 red ones already
handled above. Didn't attempt the full 105-item "flagged (exceeds
threshold)" bucket this session (too large) — kicked off
`check_live_prices_tier_b_jsonld.py` in the background against the known-
good domains (decathlon.in x27, wayona.in x16, havells.com x16,
luxury.tatacliq.com x9, powerpl.us x5, skullcandy.in x4, offikraft.in x2,
pricebefore.com x2, dealsmagnet.com x2, pricee.com x2 — all already in
`DOMAIN_MRP_PATTERNS`) to re-verify and apply/reflag with real current
data; see next entry or a future session for its results if it didn't
finish in this session's window. `in.puma.com` (4 items) still needs its
`priceSpecification`/`StrikethroughPrice` shape added to
`DOMAIN_MRP_PATTERNS` (confirmed 2026-12-19, not yet scripted).

**Tier B background run finished after the above was written** — folded
in before this branch's push. 425 candidates: 107 unchanged, 13 auto-
applied (small deltas, already-known-good domains — flipkart.com/
myntra.com's 10% marketplace markup included, nothing new to verify by
hand), 94 flagged (real deltas on already-verified domains: decathlon.in
x28, wayona.in x16, havells.com x14, luxury.tatacliq.com x9, powerpl.us
x5, in.puma.com x4, skullcandy.in x4, samsonite.in x3, + a handful of
singles — **not triaged this session**, left as the single biggest
ready-to-go chunk for next time since the extraction itself is already
trustworthy, just needs the same per-item "real move vs bad read" human
call used every other week), 211 unreachable.

**New finding in the unreachable bucket**: `offikraft.in` jumped to 76
unreachable (previously a confirmed-working, hand-verified microdata
domain) — checked by hand, it's NOT a structural change or dead product:
a plain `urllib` fetch now gets a Cloudflare-style "One moment, please…"
JS challenge/interstitial page instead of the real product page. Same
"plain fetch vs browser-rendered fetch disagree" pattern already known
for nykaa.com/nykaafashion.com — would need Apify's browser fetch to get
through, which is the same 🟡/🔴 cost-profile decision already flagged
for nykaa and not made yet. Not escalated to Apify this session (owner
cost call, per policy) — flagging so a future session doesn't mistake
this for a one-off network blip or assume offikraft.in still works
server-side the way SKILL.md's existing notes describe.

**11 Notty Nuts items resolved** (edible-58/60/61/63/64/65/66/67/68/69/79)
— these get flagged every run as Tier A `multiVariant` ambiguity because
nottynuts.in has no MRP/compare_at_price concept at all and several real
weight-based variants at different prices. Disambiguated by matching the
catalog's own stated weight in the product name (e.g. "250gms") to the
live variant title with that exact weight — every single one's stored
price already exactly equals its specific live variant's price, no
changes needed. Resolved in the escalation queue. Worth scripting this
weight-match disambiguation for nottynuts.in specifically in a future
session instead of it staying permanently flagged.

**Stale list** (`list-stale --days 60`): 82 entries (most from an
2026-10-24 Tier C batch aging out together, plus the carryover dozen from
2026-10-20). 56 had a `sourceUrl` and were clean of the current escalation
queue — touched as confirmed-via-passing-automation. The 11 Notty Nuts
ones above were also in this list; touched with the weight-disambiguation
note instead of the generic one. 3 remain genuine no-`sourceUrl` dead
ends (`apparel-121`, `apparel-115`, `bagsLuggageTravel-169` — all Puma via
the JoyTree Global reseller, quoted in USD wholesale, not a verified
retail price) — left alone rather than falsely bumping their freshness;
still need an owner call on whether/how to price these at all.

Committed and pushed to `price-fix/weekly-flagged-2026-12-26` — not
`main`, same branch-discipline reason as every prior week.

## 2026-12-19 — weekly scheduled run, continued on branch `price-fix/weekly-flagged-2026-12-12`

**Important context carried over**: neither this branch nor
`followups/645-tie-and-staged-updates` (the 2026-12-05 electronics-645 fix)
has been merged to `main` yet — still pending the owner's merge decision
from last week. That means `main`'s escalation queue/products.json this
week still showed the exact same 13+3 items from last week's report as
unresolved, since none of last week's fixes ever reached `main`. Rather
than open a third branch, merged latest `origin/main` into this existing
branch first (clean, no conflicts — picks up a week of daily-cron-only
price updates) and continued the work here, so one branch now holds both
weeks' fixes.

Red: still just `electronics-645` (unchanged, on the other pending branch).
Yellow: this week's fresh Tier A report repeated the same 13+3 flagged
items from last week (expected, since `main` never got last week's fix)
plus **8 new ones** — worked only the 8 new ones to avoid redoing already-
verified work:

- **7 applied** (each re-fetched live and verified): healthPersonalCare
  -514 (Lifelong blender, another MRP-policy straggler like last week's
  two), electronics-411 (NoiseFit Halo 2), electronics-535 (boAt Airdopes
  Ace Gen 2, uniform MRP across all 3 colours), electronics-780 (Tempt
  MagMount), coconut-27 (C32 cable — MRP is flat 999 regardless of which
  length variant, so no real ambiguity despite 3 variants), coconut-55
  (Gold gaming mouse), coconut-194 (HDMI-to-VGA cable), homeKitchenAppliances
  -85 (Sunflame chimney — compare_at_price was a literal 0.00, correctly
  treated as "no MRP" per the existing Fix 2 from 2026-11-07, fell back to
  live price).
- 0 held this week (no title/capacity mismatches found in this batch,
  unlike last week's 3 Tamtaware ones).

`list-stale --days 60`: 49 entries, all dated exactly 2026-10-20 (the
original Tier C pilot batch aging out together). 47 of 49 now have a
`sourceUrl` — they graduated from Tier C to Tier A/B at the time and have
been riding the free daily cron since; **touched 37 of those 47 with a
"confirmed via passing Tier A/B automation" note** instead of re-running
the original Tier C search by hand, since daily Tier A/B re-verification
is strictly a better check than a one-off manual repeat would be. Of the
remaining 11 that are also still sitting in the current escalation queue
(meaning Tier A/B's own daily check is failing on them, so "confirmed
passing" would be false): fixed the 3 that were `flagged`-type (apparel
-114 Puma polo and personalLifestyle-1/2 Decathlon towels — all 3 fetched
live directly; Puma's `in.puma.com` turned out to use a schema.org
`priceSpecification`/`StrikethroughPrice` shape for MRP, different from
every pattern already in `DOMAIN_MRP_PATTERNS` — not added to the script
this session, just hand-verified and applied, flagging it here as a
candidate worth scripting). Left the other 8 (403/404/no-JSON-LD — Tier
A/B re-discovery work) untouched this week.

**Own mistake, caught and corrected in the same session**: the one
remaining true Tier-C stale entry, `comboSets-1` (Offikraft Eco Combo, no
`sourceUrl` — a previously-confirmed genuine no-match case), got
mistakenly swept into the same batch `touch` as the 37 Tier-A/B-covered
ones, which falsely claimed it was "now covered by Tier A/B automation."
It is not — it still has no `sourceUrl` and was never re-researched this
session. Immediately re-touched with a corrective note; `lastUpdated` is
bumped to avoid an immediate re-flag next week, but a real Tier C
re-search is still owed on this one, not done.

Not pushed to `main` — same branch-discipline reason as last week, now
compounding: **two separate branches are sitting unmerged** (this one and
`followups/645-tie-and-staged-updates`), and every week that continues,
`main`'s own price data drifts further from what's actually been verified.
Flagged explicitly to the owner this session; worth resolving before a
third week of this pattern.

## 2026-12-12 — weekly scheduled run, 13 flagged Tier A items resolved + 3 held, branch `price-fix/weekly-flagged-2026-12-12`

Ran the standard red/yellow/stale triage first. Red: just `electronics-645`
(the 2-vs-2 boAt tie from 2026-12-05) — **not re-researched**, it's already
fixed on an unmerged branch `followups/645-tie-and-staged-updates` pending
owner merge approval (separate open question this session, see chat).
Yellow: 346 items — too large to hand-process in full this session; worked
the "flagged (exceeds threshold, not applied)" bucket from this week's fresh
Tier A report (24 items) instead, since that's exactly the bucket SKILL.md
calls a per-item human call. `list-stale --days 60` on `product-price-log.json`:
nothing stale, no action.

For each of the 24 flagged items, re-fetched the supplier's own live
`/products/<handle>.json` directly (never trusted the report's numbers alone):

- **13 applied** (verified correct product match, live compare_at_price
  trustworthy): healthPersonalCare-51/57 (Lifelong — these two look like
  they missed the 2026-10-20 "store MRP not sale price" fix entirely, hence
  the huge 400%/376% deltas; live MRP re-confirmed by direct fetch, not a
  parsing fluke), electronics-209 (Lifelong fan), drinkware-124/125
  (TintBox), homeKitchenAppliances-46/78 (Sunflame), drinkware-24/61/63/65/
  72/108 (Tamtaware, no active discount so live price itself is the target).
- **3 held, bumped yellow->red instead**: drinkware-41/47/48 (Tamtaware
  "Surai"/"Tamra" bottles) — live page capacity at the stored `sourceUrl`
  doesn't match the catalog's stated capacity (300ml vs 800ml, 300ml vs
  950ml, 950ml vs 500ml) — likely the wrong SKU on tamtaware.co.in. Needs
  re-discovery of the right listing, not a price apply on a possibly-wrong
  product.

Remaining 346-13-3=330 yellow items are mostly: large accumulated backlog
of `tier_b_jsonld` "no JSON-LD offers.price found" (64, the known
~190-unverified-domain gap) and `tier_a_shopify` 404/403 (90 combined,
broken-sourceUrl re-discovery, 🔴 territory) and genuine
multiVariant/no-MRP-concept ambiguity that's correctly staying flagged (54,
not a bug). Left for a future session — did not attempt a full sweep this
week given the 🔴 batch budget below.

Did not get to a full Tier C/B 🔴 batch this week — spent the session's 🔴
budget on the flagged-item triage above (which is itself 🟡, per the cost
ladder) plus the still-unresolved branch-merge question from earlier in
this session (`followups/645-tie-and-staged-updates`). Next session: either
continue the yellow backlog (404 re-discovery is probably the next highest-
value chunk) or pick up a Tier B domain-verification batch from the ~190
unchecked domains list in SKILL.md's "Known gaps (Tier B)".

Not pushed to `main` — all of the above is customer-visible price data;
committed to `price-fix/weekly-flagged-2026-12-12` only, owner needs to
merge.

## 2026-12-05 (follow-up) — electronics-645 tie resolved via image verification, not forced

The one item left unresolved from the batch below (2-vs-2 compare_at tie,
8999 x2 vs 9499 x2 across colours). Re-checked rather than averaging or
picking arbitrarily: this product's live Shopify data (unlike the other
28 in the same batch) binds each variant to its own `image_id`, and our
catalog's own stored hero `image` URL for electronics-645 is an *exact*
match (including the version query string) to the "Midnight Black"
variant's image. Midnight Black's live compare_at_price is 8999, not
9499 — so the tie wasn't actually unresolvable, just needed the
per-variant image binding the earlier majority-rule pass didn't have
available for this product. Corrected 9499 -> 8999, resolved in the
escalation queue, regenerated pages. Branch
`followups/645-tie-and-staged-updates`.

Note for next time: worth checking whether any of the 28 already-applied
majority-rule corrections in the batch below also had a usable
`image_id`-to-colour binding that could confirm or override the
majority pick — not re-checked here (out of scope for this follow-up),
flagging in case a future session wants to verify.

## 2026-12-05 — 30 flagged/multiVariant boAt items, resolved on branch `price-fix/30-flagged-multivariant`

Owner handed over a specific 30-product worklist (1 `flagged` +
29 `multiVariant`, all boat-lifestyle.com) from that day's Tier A
report. Note: the handover's own numbers for electronics-404 were
slightly off (said live sale price ₹1099; the actual report/live fetch
says ₹999 — MRP ₹3990 was correct) — always re-pull the report rather
than trust a summary of it.

- **electronics-404 (boAt Rockerz 255 Pro+, flagged)** — unanimous
  across all 5 colour variants (Black/Cosmic Grey/Teal Green/Moon
  White/Blue): sale 999, compare_at 3990 on every one. No ambiguity at
  all; applied 2999→3990.
- **29 multiVariant items** — fetched each handle's live
  `/products/<handle>.json` directly (not just the aggregated report)
  to see compare_at_price per colour, since the report only gives the
  distinct value set, not which colours hold which value. This
  catalog's data model has **no per-colour price field** — one scalar
  `price` for the whole product — so "pick the right variant" really
  means "pick the one number that best represents the product now."
  Used the majority/mode compare_at_price across that product's live
  colour variants as the representative value (same principle the
  script already applies when variants agree — trust the group, not a
  single outlier colour). Checked webColours[0]-matches-stored as an
  alternative hypothesis first; it didn't hold consistently, so
  rejected it.
  - 22 corrected (stored value matched a stale/outlier colour, usually
    1-2 "Metal"/premium-finish SKUs that haven't had their MRP cut
    while the regular colours' MRP already dropped):
    electronics-440, 466, 489, 501, 503, 623, 624, 625, 626, 629, 632,
    634, 636, 639, 640, 644, 646, 647, 648, 656, 660 (21 listed — see
    git diff for exact old→new values, all on branch above).
  - 7 confirmed already correct, no change needed: electronics-432,
    476, 496, 628, 637, 638, 652.
  - 1 genuinely ambiguous, **not forced**: electronics-645 — exact 2-vs-2
    tie (two colours at 8999, two at 9499, no majority). Bumped to
    `red` in the escalation queue with the specific colour/price
    breakdown; needs an owner call (or a decision to just average/pick
    one) since the report alone can't resolve a true tie.
  - electronics-629 is a weaker signal than the others — 3-way split
    (2/1/1), applied the 2-count value since it's still the unique
    mode, but flagging here in case anyone wants to double-check.
- All 29 yellow-queue entries except electronics-645 resolved via
  `escalation_queue.py resolve`; electronics-645 bumped to red with
  reason.
- Regenerated product/brand pages (`generate_product_pages.py` /
  `generate_brand_pages.py`) — the diff touches ~350 files total
  because each price change ripples into every neighbouring product's
  embedded "related products" JSON and the boAt brand page, not a bug.
- **Did NOT push to `main`.** Work is committed on branch
  `price-fix/30-flagged-multivariant` and pushed there — this session's
  attempt to push straight to `main` (for both this and the separately
  requested `fix/gold-accent-color` merge) was blocked by the harness's
  own permission layer, consistent with this repo's documented branch-
  discipline rule for customer-visible changes. Owner needs to merge
  both branches manually.
- Did not get to the weekly Tier A/B/C routine this session — the
  30-item worklist was flagged as priority and took the full session.

## 2026-11-07 — Tier A multiVariant false-positive fix (reconciled branch, 3 fixes in one script)

Branch `tier-b-offikraft-mrp-fix` (merged `origin/main` and
`add-brand-catalog-audit-skill` into it first — see below). Picked Tier A
"re-discovery work" this week: 163 of 195 yellow `tier_a_shopify` items
were generic `"unresolved"`, all really `multiVariant` entries. Root
cause: `check_live_prices.py` flagged a product as ambiguous whenever its
variants' **selling** price disagreed (colour/engraving options), even
when every variant agreed on the exact same `compare_at_price` (the real
MRP this script stores). 121 of 178 multiVariant flags were
`boat-lifestyle.com` alone — e.g. "Airdopes 141" sells at 4 different
colour/engraving prices but all 4 share one `compare_at_price` (4490),
so there was never a real MRP ambiguity.

**Fix 1** — check `compare_at_price` agreement instead of selling-price
agreement. Still correctly flags genuine ambiguity: `compare_at_price`
itself disagreeing across variants (e.g. `storm-call-3-smartwatch`, 2
variants, MRP 8499 vs 8999), or no `compare_at_price` anywhere AND
selling price varies (e.g. `nottynuts.in`'s weight-based variants, no
MRP concept at all, 200g/400g/600g/800g at 4 real prices — stays
flagged, correctly, needs a human to match the catalog's stated weight
to the right variant).
**Fix 2** — a store can report `compare_at_price: "0.00"` instead of
leaving it null (`sunflame.com`); that string is truthy in Python, so a
naive filter treated "no MRP set" as "MRP is ₹0." Excluded non-positive
values explicitly.
**Fix 3** — an MRP can't legitimately be *below* the current selling
price. When it is anyway (`coconutlife.in`'s "Type C Dock 8 in 1 A",
"X650 Premium Power Supply", "MP03 Mouse Pad" — all three already
resolved once manually on the Notion Catalog Staging side 2026-10-31 for
this exact reason), fall back to the live selling price instead of
re-flagging the same known-bad `compare_at_price` every week.

**Result**: multiVariant 178 → 83 (95 were false positives, now resolved
— the vast majority landed on "unchanged" since the stored price was
already correct, confirming these were flagging noise, not a real price
problem). 3 applied (electronics-569, electronics-614, coconut-263 —
all ≤25% deltas), 9 genuinely flagged for human review (real deltas,
mostly >100% jumps worth an actual look — TintBox, Xech Mini Chef,
Sunflame Chimney, boAt Rockerz 255 Pro+, NoiseFit Halo 2, temptindia Mag
Mount, coconut-27 C32 cable). 83 still correctly held as genuine
multi-variant ambiguity, unchanged behavior for those.

**Branch reconciliation, same session**: `tier-b-offikraft-mrp-fix` had
drifted from `main` for 2+ weeks while the daily Tier A cron kept
committing directly to `main` on its own schedule. Merged
`origin/main` and `origin/add-brand-catalog-audit-skill` into this
branch (both clean, no conflicts) before starting this week's work, to
stop the two from diverging further. Not yet merged back into `main` —
flagged to the owner as a separate decision (this branch's price-data
fixes are customer-visible, so didn't push straight to `main` without
asking first, per this repo's branch discipline).

## 2026-10-31 — Tier B domain-discovery sweep (yellow-queue "no JSON-LD offers.price found")

Branch `tier-b-offikraft-mrp-fix`. Worked the priority-ordered list of
domains still failing Tier B extraction with "no JSON-LD offers.price
found" (10 domains/domain-groups, ~43 affected products combined).

**Verified MRP patterns added to `DOMAIN_MRP_PATTERNS`** (all
hand-verified against live pages, not just "a price field parsed"):
- `www.skullcandy.in` (12 products) — `<div class="sp-price">` block;
  prefers the `<s>` strikethrough MRP over the plain span when a
  discount is active, falls back to the plain span when it isn't.
- `powerpl.us` / `www.powerpl.us` (7 products) — JSON-LD
  `offers.priceSpecification[0].price` (the generic walker only checks
  `offers.price`/`offers.lowPrice`, missing this shape entirely).
- `www.dealsmagnet.com` (2 products) — plain-English "MRP: 845" in the
  page's own deal-description prose (no JSON-LD Product block exists).
- `www.dailyobjects.com` (1 product) — embedded page-state `"mrp"` key,
  verified it's the FIRST occurrence on the page (a recommendation
  carousel's other products' "mrp" fields render later) — only checked
  on one product/page, re-verify the ordering assumption if a second
  dailyobjects.com product ever needs this.
- `www.amazon.ae` (1 product, apparel-37) — Amazon's own embedded
  `"priceAmount":86.00` JSON; NOT blocked on this one product (contrast
  with amazon.in below). Stored price (604) doesn't reconcile to any
  plausible AED→INR rate against 86, but that's NOT a new bug —
  `product-price-log.json`'s existing Tier C entry already explains it:
  604 came from a same-SKU-family amazon.in listing in a different
  size, logged back on 2026-10-20 because this exact amazon.ae listing
  was "Currently unavailable" at the time. Logged a recheck-online
  event rather than re-raising it as new.

**Confirmed genuine dead ends** (comment blocks added, no
`DOMAIN_MRP_PATTERNS` entry — don't re-investigate without new
information):
- `www.mi.com` + `store.mi.com` (8 products combined) — identical,
  item-ID-agnostic client-rendered SPA shell regardless of URL; real
  data needs a client-side API call this script can't make. Not
  escalated to Apify (cost control: only Amazon gets that per this
  task's instructions).
- `www.ferrerorocher.com` (6 products) — brand marketing site, not a
  retailer; zero price data of any kind on the page (not even a sale
  price to confuse with MRP) — genuinely nothing to extract.
- `www.hunarsetu.com` (3 products) — pure client-rendered Vue SPA,
  empty `<div id="body"></div>` server response.
- `www.gopaisa.com` (1 product, apparel-80) — has a real preloaded
  state object, but it's the generic homepage shell for this deal URL,
  not deal-specific data.
- `www.tatacliq.com` (non-luxury, 1 product) — re-confirmed an existing
  note already in the script's top-of-file docstring; no new finding.
- `www.amazon.in` (4 products) — blocked by BOTH a plain fetch AND one
  Apify `rag-web-browser` attempt (both got the same
  "click to continue shopping" interstitial). Same disposition as
  myntra.com. Notably the opposite outcome from amazon.ae on the same
  product family in this same sweep — Amazon's bot-defense isn't a
  blanket per-domain rule, it's inconsistent per-request/per-URL.

**Script change (not domain-specific):** `main()`'s pattern-match logic
now picks the LAST non-`None` capturing group out of a domain pattern's
match, instead of always `group(1)` — needed so `www.skullcandy.in`'s
pattern can carry an optional second group (the strikethrough MRP) that
only exists on a discounted page. Every pre-existing single-group
pattern is unaffected (with one group, "last non-None" and `group(1)`
are the same value).

**Before/after this sweep** (full catalog run,
`data/price_check_report_tier_b_jsonld.json`):
- Before: candidates 425, unchanged 175, applied 37, flagged 93,
  unreachable 120.
- After: unchanged 224, applied 5, flagged 104, unreachable 92 (applied
  dropped from 37 because most of the previous run's applied deltas are
  now baked into `products.json` and read back as `unchanged` this
  time, not a regression).

**Not done, left for a future session:** the ~190 remaining
catalog-wide Tier B candidates across the rest of its domains
(ttkprestige, marshall, samsonite, puma, etc.) are still unverified for
the MRP-vs-sale split — this sweep only covered the specific
"no JSON-LD offers.price found" domains named in this task, not a full
audit. mi.com/store.mi.com and gopaisa.com are plausible Apify
candidates for a future session that wants to spend 🟡-tier cost on
them specifically.
