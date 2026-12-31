# thunderbayai.com — Long-term plan + autonomous improvement roadmap

The site is run on autopilot (see `CONTENT-ENGINE.md` for content). This file is the **standing
plan**: where the site is going, and the prioritized backlog the monthly site-improvement agent
works through. The strategic thesis lives in the Denisbot repo
(`projects/thunderbay-ai/resources/STRATEGY.md`); this is the execution roadmap.

## The mission (don't drift from this)
Become the **AI-citable authority for "AI + funding + tech in Northwestern Ontario."** Three
compounding layers: a **cited asset** (GEO moat) → a **lead engine** → **revenue via grant-funded
builds**. Every change should make the site more trustworthy, more complete on the NWO-AI entity,
and more likely to be the answer an AI engine returns for a regional query. Regional specificity
and proof-integrity are the moat — protect both above all.

## Benefit Frayze, NEVER compete (the rule that governs everything)
This hub is **operated by Frayze** (a Northwestern Ontario AI agency), but it is a different LAYER,
not a second agency. It is the **neutral authority/media layer**; Frayze is the **services layer**.
- **NEVER make the hub sell AI services under its own brand.** No "hire us to build your AI." That
  would make it compete with Frayze and destroy the neutrality that is its entire value. The hub
  informs and bridges; Frayze delivers.
- **Neutrality is the asset.** Content (news, programs, radar) stays genuinely neutral and useful.
  The only commercial element is a light, **disclosed** bridge ("need it built? get connected" →
  Frayze) plus an honest "operated by Frayze" disclosure. The moment the hub reads as a Frayze ad,
  it loses the authority that makes it worth anything.
- The test for any change: *does this make the hub more trusted (good) or more like an ad (kills it)?*
  Full rationale in the Denisbot STRATEGY doc ("Benefit Frayze, never compete").

## Phases
- **Phase 1 — Foundation (DONE):** prerendered SPA, per-route SEO (title/desc/canonical), sitemap +
  robots, 17 verified funding programs, BBAA featured, the autonomous content engine, the domain live.
- **Phase 2 — Authority depth (NOW):** grow verified content across all six beats; structured data
  (schema.org) so machines parse the entity cleanly; internal linking; broaden + maintain the funding
  radar; a real weekly news cadence. Goal: become genuinely the most complete structured source.
- **Phase 3 — Distribution + capture:** email capture working end-to-end (weekly brief), Search Console
  + analytics feedback loops, outreach to the aligned institutions (CEDC/NOIC/FedNor) for links/
  partnership, syndication of the Signal.
- **Phase 4 — Scale:** template the whole thing to a second underserved region; pursue institutional
  sponsorship; expand the grant-funded-build funnel.

## Prioritized improvement backlog (the monthly agent pulls from the TOP)
Work top-down; when an item ships, check it off (and note the commit) and add new ones you discover.

### STANDING MONTHLY: funding data re-verification (the trust layer — currency IS the product)
Every monthly run, BEFORE backlog work: (1) `node scripts/linkcheck-sources.mjs` — every GRANTS_DATA
sourceUrl must be live and redirect-free (exit 1 = fix the URL first; the 2026-07-10 sweep found two
dead CEDC links from one site restructure). (2) Re-check each program's amounts/deadlines/intake
status against its official page — the first sweep found 5 of 17 drifted (SR&ED limit doubled, two
intakes closed). (3) Stamp every re-verified program `lastVerified: "YYYY-MM-DD"` in src/data.js
(rendered on /funding cards + program pages). Proof-integrity: never edit a number without the source.
Full method + first-run findings: Denisbot `projects/thunderbay-ai/FUNDING-VERIFICATION-2026-07-10.md`.

### DONE 2026-06-28 (night-1 growth pass, deploys `8aff11c` + `1b9e776`)
Closed from the list below: ~~#2 internal linking~~ (per-post "Related" + category-aware "Keep reading"),
~~#3 Open Graph~~ (default share card `og.png` + Twitter cards site-wide; per-post custom cards still open),
~~#4 `/funding` index page~~ (CollectionPage + ItemList schema), ~~#8 email capture~~ (Netlify Forms, real),
~~#9 About page~~ (`/about`), ~~#10 analytics~~ (GA4 `G-26RYXCP42D` installed). Also: FAQPage + direct-answer
blocks on BBAA/RAII/MFIPPA posts, news-sitemap.xml, share buttons, Frayze footer credit.

### P0 GROWTH BACKLOG — MASSIVE VIEWS (Denis directive 2026-06-28; from the 3-agent review)
Top priority. The first cluster is fast-ranking CONTENT the content engine should write next (proof-integrity:
funding facts stay "confirm with the program," sourced):
1. ~~**"RAII vs BBAA: which grant is right for your NWO business"**~~ — DONE 2026-06-28
   (`/blog/raii-vs-bbaa-which-grant-northwestern-ontario`, answer box + side-by-side + FAQPage + cross-links).
2. ~~**"AI for Thunder Bay businesses — what's actually worth doing in 2026"**~~ — DONE 2026-06-28
   (`/blog/ai-for-thunder-bay-businesses-2026`, missed-call-first, funding bridge, FAQPage).
3. ~~**Per-program pages**~~ — DONE 2026-07-02 (commit `9efbe71`). `/funding/<id>` for all 17 programs,
   each with GovernmentService + FAQPage JSON-LD, direct-answer box, eligibility table, related programs,
   and email CTA. Funding index ItemList now points to canonical thunderbayai.com URLs. Prerender updated.
4. **Situational adoption posts** (low competition, strong local angle): AI for a NWO restaurant / construction co /
   municipality; "missed-call AI for a local business"; **"ChatGPT vs Claude for a Canadian small business"** (data-
   residency + the Fable 5 Canada block as the concrete hook).
5. **Localization + infra posts**: Ring of Fire supply-chain + where AI fits; Ignace DGR tech/trades jobs; a standing
   "Canadian AI access tracker" (Fable/Mythos). Every major national AI story gets a "what it means for NWO" version.
6. **GEO citability polish**: ~~lead every funding post with a 2-sentence direct answer~~ — DONE 2026-07-16
   (commit `1a7c003`): the last 6 unconverted posts (NOHFC Workforce Development, Invest North Innovation,
   Invest North Grow, FedNor RTRI, FedNor BSP, NOIC Costarter) now open with a "THE SHORT ANSWER" block,
   restating facts already sourced later in the post — no new claims. All funding/program posts now have it.
   ~~HowTo schema on BBAA "how to be ready"~~ — DONE 2026-07-23 (commit `d1c399d`): the post's existing
   4-item "how to be ready" list is now also emitted as `HowTo`/`HowToStep` JSON-LD (added to `BlogPost.jsx`'s
   graph builder, same pattern as `FAQPage`), verified in the prerendered output. ~~DefinedTerm for
   MFIPPA/RAII/BBAA~~ — DONE 2026-07-30 (commit `4e9f87e`): `DefinedTerm` JSON-LD added to `BlogPost.jsx`'s graph builder
   (new `post.definedTerms` field, same `@graph` pattern as `FAQPage`/`HowTo`), wired to the three
   canonical posts (`ai-in-nwo-public-sector-where-it-fits` → MFIPPA, `bbaa-ai-adoption-grant-northwestern-ontario`
   → BBAA, `fednor-raii-who-qualifies-thunder-bay` → RAII) using definitions already verified in each
   post's own copy (no new claims), linked from `Article` via `mentions`, verified in the prerendered
   output. Still open: Dataset schema on `/funding`; **author byline / E-E-A-T** attribution (helps
   Google News) — `BlogPost.jsx` currently hardcodes `author: {'@type':'Organization', name:'Thunder Bay AI'}`
   with no named byline anywhere. NOTE on byline: the site's whole credibility model is "autonomous agent,
   reviewed by humans, operated by Frayze" (see About) — minting a fake named-person byline on every
   AI-authored post would misrepresent authorship and cut against the site's own transparency principle.
   If this ships, it should be the honest version (e.g. a named human editor who actually reviews, or an
   Organization-level attribution with a link to the About page's disclosure) — worth an explicit Denis
   call, not an autonomous pick. ~~Dataset schema on `/funding`~~ — DONE 2026-08-06: `Dataset`/`DataDownload`
   JSON-LD added to `Funding.jsx`'s graph builder (same `@graph` pattern as `CollectionPage`/`ItemList`),
   backed by a real machine-readable distribution — `scripts/prerender.mjs` now writes
   `dist/funding-programs.json` (all 19 verified programs: name, funder, amount, coverage, deadline,
   status, sourceUrl, lastVerified) on every build, regenerated from `GRANTS_DATA` so it never drifts.
   A visible "Download the full dataset (JSON)" link was added to the page. Verified in the prerendered
   output.
7. **Trust/UX**: ~~surface "nothing publishes unread" near the hero~~ — DONE 2026-11-05
   (commit `7ff8624`). GSC striking-distance was empty again in the 2026-10-31 brief (10th cycle
   running) and the re-check windows for the two most recent CTR fixes (2026-10-08 canonical-URL,
   2026-10-22 google-reviews title) don't open until ~2026-11-07, so per the ROADMAP's own
   FOLLOW-UP trail this was too early for another data-driven pass. Picked the top still-open P0
   GROWTH BACKLOG item instead: the "nothing publishes unread" trust claim already existed on the
   homepage (`FundedBuilds.jsx`'s "Run by an agent. Read by humans." section) but only appeared
   several scrolls below the fold — never actually "near the hero" as the backlog called for.
   Added a small trust pill in `Hero.jsx` directly under the subtitle, before the CTA buttons:
   a `ShieldCheck` icon (same icon already used for this claim on `/about`) + "Nothing publishes
   unread — every brief is human-checked before it goes live" — reusing the exact claim language
   already live on `/about` and in `FundedBuilds.jsx`, no new claims. Styled with the light
   "civic clarity" tokens (`--primary-cyan` tint pill, per `DESIGN.md`). Verified in the
   prerendered output (`dist/index.html` contains the new line), `npm run lint` clean
   (pre-existing `no-useless-escape` warnings only), `npm run build` succeeded. ~~visible contact
   email~~ (already live — `mailto:denis@frayze.ca` in footer); ~~RSS feed~~ — DONE 2026-07-09
   (full-text RSS 2.0 at `/rss.xml`, generated in `scripts/prerender.mjs` from all 27 Journal
   posts, `<link rel="alternate">` discovery tag in `index.html`, footer link added); ~~check the
   FundingRadar modal body-scroll-lock on mobile~~ — DONE 2026-11-12 (commit `d22ced8`); per-post
   custom OG cards (the og-image pattern) still open.
   FOLLOW-UP: the 2026-11-07 brief's GSC striking-distance (positions 8-20) was still empty (11th
   cycle running) and every number in it was noise-level (single-digit impressions, mostly 0
   clicks) — too thin to act on, including for the 2026-10-08 canonical-URL and 2026-10-22
   google-reviews re-checks (`/about` still shows 0% CTR at 20im/pos6.2, essentially unchanged,
   but that sample is too small 4-5 weeks post-fix to read as a real signal either way). Per
   protocol this fell back to the backlog, and the FundingRadar mobile bug — flagged open in the
   prior cycle's FOLLOW-UP — was picked: `.modal-content` had no `max-height`/`overflow-y`, so on
   short mobile viewports the eligibility form + result panel + lead-capture form routinely
   exceeded the screen with no way to scroll to the bottom fields, and `document.body` was never
   locked, so the page behind kept scrolling under the fixed overlay at the same time. Fixed both:
   `max-height: calc(100vh - 40px); overflow-y: auto;` on `.modal-content` (`src/index.css`) so the
   modal scrolls internally, and a `useEffect` in `FundingRadar.jsx` that sets
   `document.body.style.overflow = 'hidden'` while `selectedGrant` is set (cleared on close/
   unmount). No content or copy changed. Verified in the built CSS (`dist/assets/index-*.css`
   contains the new `max-height`/`overflow-y` rule), `npm run lint` clean (pre-existing
   `no-useless-escape` warnings only), `npm run build` succeeded. NEXT cycle: re-check the
   2026-11-07 brief's thinness isn't just this sample — if GSC striking-distance is STILL empty
   and impressions are still too thin to act on, move to the content-gap scan (beat coverage vs.
   the six pillars) per the long-standing FOLLOW-UP chain above; otherwise resume the data-driven
   pass on `/about` and the other flagged pages. Per-post custom OG cards remains the next UX
   backlog item if another data-driven pass isn't clearly indicated.

### DENIS-ONLY (off-site, can't be automated — distribution is the real fast-views lever for a new domain)
Submit sitemap + news-sitemap to GSC + Request Indexing; route Netlify subscribers -> GHL (CASL double-opt-in);
email NetNewsLedger (newsroom@netnewsledger.com) + NOIC (hussain@nwoinnovation.ca) the BBAA explainer; start a
LinkedIn newsletter from Denis's profile (link in first comment per the no-url-in-body rule); Beehiiv recommendation
swaps; apply to Google News + the Perplexity Publisher Program. NEVER auto-post to strangers' threads / Reddit promo
(ban risk), never CASL cold-blast, never bought traffic — those torch the authority that IS the product.

### SOCIAL ENGINE — improvement experiments (review the monitor brief, then iterate)
The IG engine is live (`scripts/social/` — carousel + reel + story, auto-scheduled to @thunderbayai; monitor brief
Thu+Sun). Goal: viral + followers, which COMPOUNDS over weeks — so improve a little every cycle, guided by what the
monitor says is working. Standing rules: scroll-stopping cover + follow/comment/save CTA; NEVER buy engagement; posts
stay scheduled (review buffer). Backlog (work a couple per cycle; let engagement data pick winners):
1. **Read `scripts/social/brief.txt` first.** Whatever format/topic/hook leads, bias the next `spec.json` toward it.
   Note the experiment + result in `stats-history.jsonl` so the trend is legible over time.
2. **Hook A/B** — vary the cover style between cycles (number-led vs word-led vs question-led) and compare engagement.
3. **Image-gen backdrops** — try an Imagen/AI-Studio hero backdrop on the cover/CTA slide (USE SPARINGLY — prefunded
   spend, per the model-economy rule). Compare against the coded-only cover. Keep type coded (never baked into AI gen).
4. **Off-day lanes (still manual) → automate**: Tue story-poll, Thu "explainer" carousel from the 17-article library,
   Fri "grant of the week" from the funding radar, weekend "save this" tip. Add these as scheduled lanes in run.sh.
5. **Story auto-scheduling** — IG stories via the GHL API were left manual; test the story `type` and wire it.
6. **Facebook cross-post** — once a TBAI FB page is connected, add it to the target accounts (free reach).
7. **Reel polish** — the reel is a frame-flip; test smoother motion / a hooky first 1s; measure watch-through if GHL exposes it.
8. **Richer insights** — GHL gives like/share/comment; reach/saves/follows need the Meta API. Evaluate connecting it.

### Original backlog (still valid; the night pass closed several — see DONE above)

1. ~~**Schema.org structured data**~~ — DONE (commit `01064f2`): `Organization`/`WebSite` site-wide
   (publisher: Frayze) + `Article` + `BreadcrumbList` per Journal post via `lib/useJsonLd.js`, captured
   by the prerender. FOLLOW-UP: add `ItemList`/`GovernmentService`-style markup for the funding programs
   once they have their own pages (backlog item 4).
2. **Internal linking** — link Journal posts to each other and to the relevant funding-radar programs;
   add "related programs" on posts and "related reading" on the radar. Crawl depth + topical authority.
3. **Open Graph / share images** — per-page OG image so shares/AI previews look credible.
4. **A real `/funding` (or `/programs`) index page** — a dedicated, crawlable, filterable page listing
   all programs with their own URLs (each program a citable page), not just the on-home radar widget.
   Big GEO win: one canonical URL per program.
5. **Performance** — keep the bundle lean as content grows; lazy-load the heavy radar; check Lighthouse.
6. **Accessibility pass** — contrast, focus states, semantic headings, reduced-motion (the cursor/parallax).
7. **Content depth** — ensure all six beats have several strong posts; fill gaps the content engine misses.
8. **Email capture** — wire the weekly-brief form to a real list (GHL or similar) end-to-end, CASL-compliant.
9. **About / "operated by Frayze" page** — honest disclosure that the hub is operated by Frayze (a NWO
   AI agency) + how the autonomous agent works and verifies. This is the transparency that makes the
   commercial bridge legitimate (Competition Bureau / trust), and it is itself citable. Keep it factual,
   not salesy.
11. **The Frayze bridge (light + disclosed)** — a single, honest "need this built? get connected" path
    (the radar lead form already does this) routing commercial intent to Frayze, clearly disclosed. Do
    NOT turn the hub into a Frayze sales site — one quiet bridge, not banners. Wire the lead capture to a
    real list/CRM (pairs with item 8). This is the monetization layer; keep it subordinate to the content.
10. **Analytics + Search Console loop** — once data exists, prune/improve low-performers, double down on
    what ranks; surface striking-distance queries. ~~First data-driven pass~~ — DONE 2026-08-20
    (commit `ddc060e`): GSC (28d, from `resources/radar/brief-latest.md` 2026-08-15) showed `/about`
    at 40 impressions / position 5.7 / **0% CTR** — the best-positioned page on the site besides the
    homepage, getting zero clicks. Rewrote the title from "Why Thunder Bay AI exists | Thunder Bay AI"
    to "About Thunder Bay AI | NWO AI & Funding Intelligence Hub" and tightened the meta description
    to front-load what the page is, matching the `AboutPage` JSON-LD `name`/`description` for
    consistency. No content or claims changed. FOLLOW-UP for next run: `/blog/signal-ai-funding-nwo-week...`
    (the Signal roundup post) had the second-highest impression volume (31im) but only 3.2% CTR at
    position 6.5 — same pattern, worth a title/meta pass once a fresh brief confirms it's still true.
    GSC striking-distance (positions 8-20) was empty this cycle; re-check next brief before falling
    back to backlog item 4 (situational adoption posts).
    ~~Signal roundup title/meta pass~~ — DONE 2026-08-27 (commit `7118e3a`): the 2026-08-22 brief
    confirmed the pattern flagged 2026-08-15 was still true (`signal-ai-funding-nwo-week-*`, 26
    impressions, 3.8% CTR, position 6.9 — was 31im/3.2%/pos6.5 the prior week). Root cause: the
    Signal `dek` (a 4-5 item run-on, 220-300+ chars) doubles as the meta description, and Google
    truncates snippets at ~155-160 chars, so it was cutting off mid-clause. Added an optional
    `metaDescription` field (`src/pages/BlogPost.jsx`, falls back to `dek`, same pattern as
    `seoTitle`/`title`) and set a tight <=155-char version on the four Signal posts inside the
    current 28d GSC window (Aug 24, Aug 17, Aug 3, Jul 27) — recomposed from facts already in each
    post's own `dek`, no new claims. Documented the field + rule in `CONTENT-ENGINE.md` so future
    Signal posts ship a proper snippet-length description by default. Verified in the prerendered
    output (`dist/blog/<slug>/index.html` meta + OG tags). FOLLOW-UP: re-check CTR on these four
    URLs (and any new Signal post) in 2-3 briefs once Google has re-crawled and refreshed snippets
    — title/meta changes typically take 1-4 weeks to show up in SERP behavior.
    ~~Second title/meta pass (two more zero-CTR posts)~~ — DONE 2026-09-03 (commit `9a02781`): the
    2026-08-29 brief's GSC striking-distance (positions 8-20) was empty again, so per the protocol
    this fell back to the next-best data-driven signal — zero-CTR pages at a good position. Two
    posts matched: `ai-adoption-gap-tripled-nwo-business` (6im, 0% CTR, position 6.8, 207-char dek
    used as the meta description) and `ai-for-thunder-bay-businesses-2026` (6im, 0% CTR, position
    7.7, 164-char dek as meta description AND no `seoTitle` override, so the raw title + suffix ran
    84 chars). Added a <=155-char `metaDescription` to both (recomposed from each post's own `dek`,
    no new claims) and a 49-char `seoTitle` to the second. Verified in the prerendered output.
    FOLLOW-UP: re-check CTR on these two URLs in 2-3 briefs once Google re-crawls. Also worth a scan
    for any other post whose `dek` alone (no `metaDescription`) exceeds ~155 chars — this is now the
    third time the same root cause has surfaced (Signal posts, /about, these two); a batch audit
    across all posts for over-length deks used as meta descriptions could be the next site-wide pass
    if GSC striking-distance stays empty again next cycle.
    ~~Site-wide metaDescription batch audit~~ — DONE 2026-09-10 (commit `8094e34`): the 2026-09-05
    brief's GSC striking-distance was empty for the third cycle in a row, so per the FOLLOW-UP above
    this ran the flagged site-wide pass. A script audit of `src/data/posts.js` found 56 of 80 posts
    (70%) had a `dek` over ~155 chars and no `metaDescription` override — meaning most of the site's
    search snippets were getting truncated mid-clause, not just the handful already fixed in prior
    passes. Added a dedicated `metaDescription` (<=155 chars) to all 56, each recomposed from language
    already in that post's own `dek` — no new claims, same discipline as the /about and Signal-post
    fixes. Verified: all 56 render correctly in the prerendered `<meta name="description">` tags
    (spot-checked `dist/blog/<slug>/index.html`), `npm run lint` clean (pre-existing warnings only,
    unrelated to this change), `npm run build` succeeded. FOLLOW-UP: re-check GSC CTR across the site
    in 3-4 briefs once Google re-crawls these pages; if striking-distance queries are still empty next
    cycle, the next data-driven lever is likely internal linking depth or a content-gap scan rather
    than another meta-description pass (this should have closed that root cause site-wide).
    ~~Internal-linking depth pass~~ — DONE 2026-09-17 (commit `f30ef8b`): the 2026-09-12 brief's GSC
    striking-distance was empty for the fourth cycle running, so per the FOLLOW-UP above this pivoted
    off meta-description work onto internal-linking depth. An audit of `src/data/posts.js` +
    `posts-batch-2.js` (87 posts total) found `/blog/starter-company-plus-thunder-bay-how-it-works`
    — real page-2 volume (22 impressions, position 11.6, 4.5% CTR, 28d) — had exactly **one** inbound
    link sitewide (from the Summer Company post's `related` array), despite sitting in a 17-post
    Funding category built for cross-linking. Verified two genuinely on-topic reciprocal links were
    missing (checked each candidate's actual body content before adding — rejected a couple of
    superficially-plausible matches, e.g. the NWO-funding-stack and NADF posts, because their scope
    is larger loans/systems-build funding, not this $5K general starter grant) and added them: the
    Summer Company post already linked out to Starter Company Plus but wasn't linked back, and the
    Futurpreneur Core Startup post (same startup-stage-founder niche) was missing the link in both
    directions on its side. Net: inbound links to the target page went from 1 to 3, all topically
    genuine. No content or claims changed, purely additive links. Verified in the prerendered output
    (`dist/blog/<slug>/index.html` for all three posts), `npm run lint` clean (pre-existing warnings
    only), `npm run build` succeeded. FOLLOW-UP: re-check this page's GSC position/CTR in 3-4 briefs;
    if striking-distance stays empty again next cycle, extend this same audit to the other
    under-linked pages the same investigation surfaced but did not yet fix —
    `ai-adoption-gap-tripled-nwo-business` (0 inbound links sitewide, already has a metaDescription
    fix from 2026-09-03 that hasn't moved its 0% CTR at position 6.6 two briefs later) and `/about`
    (0 contextual inbound links, only the global nav). A content-gap scan (beat coverage vs. the six
    pillars) is the next lever after that if internal linking alone doesn't move these.
    ~~Internal-linking pass on `ai-adoption-gap-tripled-nwo-business`~~ — DONE 2026-09-24
    (commit `ec9a632`): the 2026-09-19 brief's GSC striking-distance was empty for the fifth cycle
    running, so per the FOLLOW-UP above this closed the first of the two under-linked pages flagged
    2026-09-17. `/blog/ai-adoption-gap-tripled-nwo-business` (13 impressions this brief, 0% CTR,
    position 6.8) had zero inbound links sitewide despite two existing posts sharing its exact core
    argument (define the task completely before buying a tool): `ai-audit-one-hour-find-task-worth-automating`
    (had no `related` block at all) and `most-nwo-businesses-dont-need-a-chatbot` (already linked to
    it in `ai-adoption-gap-tripled-nwo-business`'s own `related` list but wasn't linked back). Added
    both reciprocal links — checked each candidate's actual body content first, same discipline as
    the prior pass. Net: inbound links to the target page went from 0 to 2, both topically genuine.
    No content or claims changed. Verified in the prerendered output (`dist/blog/ai-audit-one-hour-*`
    and `dist/blog/most-nwo-businesses-*` contain the new `href`), `npm run lint` clean (pre-existing
    `no-useless-escape` warnings only, confirmed present before this change too), `npm run build`
    succeeded. FOLLOW-UP: re-check this page's GSC CTR in 3-4 briefs. `/about` (0 contextual inbound
    links, only the global nav) is still open from the 2026-09-17 flag — next candidate if striking-
    distance is still empty next cycle. If both under-linked pages have now been addressed and
    striking-distance is STILL empty, move to the content-gap scan (beat coverage vs. the six
    pillars) per the prior FOLLOW-UP.
    ~~Internal-linking pass on `/about`~~ — DONE 2026-10-01 (commit `adedf7d`): the 2026-09-26 brief's
    GSC striking-distance was empty for the sixth cycle running, and both under-linked pages flagged
    2026-09-17 had now been through a pass except `/about`, which still had zero contextual inbound
    links sitewide (only the global nav pointed to it). Added a `related` entry linking to `/about`
    on the two most recent Signal roundup posts inside the current GSC window (`signal-ai-funding-nwo-week-september-28-2026`
    and `signal-ai-funding-nwo-week-september-21-2026`) — the most topically honest fit on the site,
    since `/about` explains exactly the monitor/report/verify process the Signal is a product of.
    Net: inbound links to `/about` went from 0 to 2, both genuine. No content or claims changed.
    Verified in the prerendered output (both `dist/blog/signal-ai-funding-nwo-week-september-2*`
    pages contain the new `href="/about"` in the Related block), `npm run lint` clean (pre-existing
    `no-useless-escape` warnings only), `npm run build` succeeded. FOLLOW-UP: re-check `/about`'s
    GSC position/CTR in 3-4 briefs. Both pages flagged in the 2026-09-17 under-linked audit
    (`ai-adoption-gap-tripled-nwo-business` and `/about`) have now had a pass — if striking-distance
    is STILL empty next cycle, move to the content-gap scan (beat coverage vs. the six pillars) per
    the prior FOLLOW-UP, since the internal-linking lever for the known under-linked pages is now
    exhausted.
    ~~Sitewide canonical/OG/JSON-LD URL trailing-slash fix~~ — DONE 2026-10-08 (commit `45d5bc1`):
    the 2026-10-03 brief's GSC striking-distance was empty for the seventh cycle running, and
    `/about` — already through a title/meta pass (2026-08-20) and an internal-linking pass
    (2026-10-01) — was STILL at 0% CTR, now showing as two separate GSC rows (`/about` 1im,
    `/about/` 24im, position 8.0), worse than before either fix. Root cause found, not in content:
    Netlify's static asset server 301s every non-slash pretty-URL to its trailing-slash form (an
    `/about/index.html` file on disk means `/about` redirects to `/about/`) — `scripts/prerender.mjs`'s
    sitemap.xml already accounts for this (its `canon()` helper lists the trailing-slash form), but
    every page's own `<link rel="canonical">`, `og:url`, and JSON-LD `url`/`@id` were built from the
    raw route path with NO trailing slash, via `lib/useDocumentMeta.js` and hand-built JSON-LD graphs
    in `About.jsx`/`BlogPost.jsx`/`Funding.jsx`/`FundingProgram.jsx`/`LegalPage.jsx`. So every single
    page on the site was self-referentially canonical to a URL that immediately redirects away from
    itself — a duplicate-URL signal exactly matching the `/about` vs `/about/` split, and plausibly
    affecting every page's snippet/CTR behavior, not just `/about`. Added `canonicalUrl(path)` to
    `useDocumentMeta.js` (mirrors the sitemap's `canon()` exactly) and used it for every canonical/
    OG/JSON-LD URL site-wide, including all `BreadcrumbList` items. No content or claims changed —
    pure URL-consistency fix. Verified in the prerendered output: every `dist/**/index.html` now has
    canonical === og:url === JSON-LD url, matching its `sitemap.xml` entry (spot-checked `/about`,
    `/funding`, `/funding/fednor-raii`, a blog post, `/privacy`, `/`). `npm run lint` clean
    (pre-existing `no-useless-escape` warnings only), `npm run build` succeeded. FOLLOW-UP: re-check
    whether `/about` and other pages consolidate to a single GSC row (vs. the split `/about`+`/about/`
    rows) and whether CTR moves, in 3-4 briefs once Google re-crawls and re-indexes under the
    corrected canonical. If striking-distance is still empty AND this doesn't move the stuck
    zero-CTR pages, move to the content-gap scan (beat coverage vs. the six pillars) next.
    ~~Google-reviews post title fix (seoTitle lost its own hook)~~ — DONE 2026-10-22
    (commit `98cce44`): the 2026-10-17 brief's GSC striking-distance was still empty (the
    8th cycle running — too early to judge the 2026-10-08 canonical fix, since only one
    brief had elapsed since that commit). This cycle's clearer, new signal was a
    high-impression/low-CTR page: `/blog/using-ai-to-answer-google-reviews-without-
    sounding-like-a-robot` had the highest impressions of any page in the sample (49im)
    but the lowest CTR by a wide margin (2.0%, 1 click) at a near-page-1 position (7.1) —
    peer posts at similar or worse positions were getting 7-11% CTR. Root cause: the
    post's `seoTitle` override ("AI for Google reviews: small business guide") had
    replaced the post's own distinctive hook ("...without sounding like a robot") with
    generic boilerplate indistinguishable from countless other AI-review-reply pages.
    Restored the hook in shortened form: "AI Google review replies that don't sound
    robotic" (49 chars, within the site's <=52-char seoTitle convention).
    `metaDescription` left as-is (already references the "detectable AI response"
    angle). No content or claims changed. Verified in the prerendered output
    (`dist/blog/using-ai-to-answer-google-reviews-.../index.html` `<title>`/`og:title`),
    `npm run lint` clean (pre-existing `no-useless-escape` warnings only), `npm run
    build` succeeded. FOLLOW-UP: re-check this URL's CTR in 2-3 briefs once Google
    re-crawls. Also re-check the 2026-10-08 canonical-URL fix's effect on `/about` and
    the other stuck zero-CTR pages once 3-4 briefs have elapsed from that commit (next
    check-worthy brief: ~2026-11-07 onward). If striking-distance is STILL empty by then
    and neither fix has moved its target pages, run the content-gap scan (beat coverage
    vs. the six pillars) next — the internal-linking and title/meta levers for
    currently-known pages will have been exhausted.
    ~~`/blog` index title/meta pass~~ — DONE 2026-10-29 (commit `9ca8766`): the 2026-10-24
    brief's GSC striking-distance was empty for the ninth cycle running. Too early to
    judge the two most recent fixes (canonical-URL, 2026-10-08; google-reviews seoTitle,
    2026-10-22 — both flagged for re-check from ~2026-11-07 onward). This cycle's clearer,
    new signal, not yet touched by any prior pass: `/blog/` (the Journal index page
    itself, `src/pages/Blog.jsx`) at 19 impressions, 0% CTR, position 11.7 — squarely in
    the striking-distance band at the page level. Root cause matched the now-familiar
    pattern: a 67-char `<title>` (vs. the site's ~55-60-char convention on other
    top-level pages) and a 191-char meta description, both past Google's snippet limits
    and liable to truncate mid-clause or drop the brand suffix entirely. Tightened to a
    55-char title ("Northwestern Ontario AI & Funding News | Thunder Bay AI") and a
    136-char description, recomposed only from facts already stated on the page itself
    (FedNor RAII, NOIC BBAA, weekly cadence, human-reviewed) — no new claims. Verified in
    the prerendered output (`dist/blog/index.html` title/meta/og:title all updated),
    `npm run lint` clean (pre-existing `no-useless-escape` warnings only), `npm run build`
    succeeded. FOLLOW-UP: re-check `/blog/`'s GSC CTR in 3-4 briefs once Google re-crawls.
    Also still pending from prior cycles: re-check the 2026-10-08 canonical fix and the
    2026-10-22 google-reviews title fix (~2026-11-07 onward). Noted in passing but out of
    scope this run: `Home.jsx`'s own description (198 chars) and title (76 chars) are
    similarly over-length, but the homepage already converts (1cl/47im/2.1%CTR, not 0%
    CTR) so it wasn't the data-driven target this week — worth a look if it ever shows
    the same zero-CTR pattern. If striking-distance is STILL empty next cycle and no
    re-check window has opened yet, the content-gap scan (beat coverage vs. the six
    pillars) remains the next lever, per the 2026-09-17 FOLLOW-UP.
    ~~Reduced-motion support for cursor follow + card tilt~~ — DONE 2026-11-26
    (commit `7b44ec2`): the 2026-11-21 brief's GSC striking-distance was empty for
    roughly the tenth cycle running. Both re-check windows flagged in prior cycles had
    now opened: the 2026-10-08 canonical-URL fix (window: ~2026-11-07 onward, now 2
    briefs past) and the 2026-10-29 `/blog/` title/meta fix (window: 3-4 briefs, now at
    3) — neither moved anything. `/about/` sits at 25im/0%CTR/pos6.4 and `/blog/` at
    23im/0%CTR/pos8.0, both statistically unchanged from before their respective fixes.
    Sample sizes are still small (23-25 impressions/28d) so this isn't proof the levers
    are dead, but title/meta and internal-linking have now each had 2+ passes on these
    exact pages with zero movement — that data-driven avenue looks exhausted for now
    without a larger sample. The content-gap scan (the next lever per the long-standing
    FOLLOW-UP chain) is beat-coverage work already owned by the content engine's own
    rotation (`CONTENT-ENGINE.md` line 79: "check `src/data/posts.js` for what is
    under-covered and rotate beats"), not a site-structure change, so this run instead
    picked the next open SITE-level item: backlog item 6, "accessibility pass... reduced-
    motion (the cursor/parallax)" — flagged since the original backlog, never shipped.
    Verified by grep that no component checked `prefers-reduced-motion` except
    `smoothScroll.js`. Fixed: `CustomCursor.jsx` (rAF lerp-follow dot, always-on for any
    mouse user) and `TiltCard.jsx` (3D hover tilt on funding/program cards) now both
    skip their transform logic when the OS reduced-motion preference is set, via a new
    `src/lib/usePrefersReducedMotion.js` hook (same lazy-init + `matchMedia` pattern as
    `useIsMobile.js`). Added a matching CSS rule hiding `.custom-cursor` under
    `prefers-reduced-motion: reduce`, mirroring the existing touch-device hide rule in
    `index.css`. No content, copy, or layout changed — purely a motion-sensitivity
    accessibility fix (WCAG 2.3.3). Verified: `npm run lint` clean (pre-existing
    `no-useless-escape` warnings only), `npm run build` succeeded (prerendered all
    routes), and `dist/assets/*.css` contains the new reduced-motion rule. FOLLOW-UP:
    re-check `/about/` and `/blog/`'s GSC CTR again once a few more briefs accumulate a
    larger sample (current 23-25im/28d is still thin); if still flat with more data, the
    content-gap scan is the next data-driven lever (coordinate with the content engine
    rather than duplicate its beat-rotation work). Remaining open SITE-level items:
    per-post custom OG cards (the og-image pattern), a Lighthouse/perf pass as content
    grows, and a contrast/focus-state accessibility sweep (this run addressed only the
    motion half of backlog item 6).

### DONE 2026-12-03 — STANDING MONTHLY funding re-verification sweep, first since 2026-07-26
The 2026-11-28 brief's GSC data was again too thin to act on (striking-distance empty,
near-zero GA4 sessions — consistent with "site is early, indexing may still be pending"
per the autopilot's own fallback rule). Checked `src/data.js` before falling back to the
backlog and found every one of the 19 `GRANTS_DATA` entries still carried `lastVerified:
"2026-07-10"` or `"2026-07-26"` — confirmed via `git log -p -- src/data.js` that no commit
had touched those dates since, meaning the ROADMAP's own standing instruction ("every
monthly run, BEFORE backlog work") had not actually executed in ~5 months despite this
engine shipping weekly. Since "currency IS the product" for this site's trust layer, this
was the highest-value item, full stop — ran the sweep for real:
1. `node scripts/linkcheck-sources.mjs` — 18/19 sources OK; `nrc-irap`'s sourceUrl 403'd
   on both the script's UA and a plain browser UA via curl, but Google's own index (`site:`
   search) confirms the exact URL is live and current — this is nrc.canada.ca's WAF
   blocking the datacenter IP this session runs from, not a dead link. Did not change the
   URL. **FOLLOW-UP for next sweep:** if this 403 recurs, it's a known false-positive for
   this source — don't treat it as drift without checking Google's index first.
2. Re-checked all 19 programs' amounts/coverage/deadlines/eligibility against their live
   official pages (WebFetch + WebSearch corroboration for SR&ED's rates, since the generic
   CRA landing page doesn't state them). 17 of 19 matched the site's existing copy exactly
   — no change beyond the `lastVerified` stamp. Two had real drift:
   - **`fednor-rtri`** (FedNor RTRI) had restructured into two distinct streams since
     July — Liquidity Assistance (non-repayable, up to $2M, 50%) and Pivot Projects
     (non-repayable up to $1M at 50%, repayable above that at 75%), combined non-repayable
     capped at $3M, $20M total per business — replacing the single "$1M non-repayable"
     structure the site had on file. Eligibility also changed: the old "5+ full-time
     employees, 3+ years operations" requirement is gone from the live page, replaced by
     "$1M+ annual revenue in one of the last two fiscal years" and "viable before March 21,
     2025"; exclusions expanded to name local consumer services, oil & gas extraction, and
     general construction explicitly. Updated the `GRANTS_DATA` entry AND the dedicated
     `fednor-rtri-tariff-response-northern-ontario` blog post (answer block, intro, "who
     qualifies," funding-structure section, callout, "grant or loan," "how long is RTRI
     open," and the source block) — the post was live with the old, now-wrong structure,
     and proof-integrity doesn't stop at the data file once drift is found in a published
     claim. **FOLLOW-UP:** that post's static OG image (`og-images.js` entry, alt text
     "Up to $1M for tariff hits.") still shows the old single-amount framing baked into the
     graphic — out of scope for a text-only sweep (needs regenerating the image asset),
     flagging for the OG-image backlog item.
   - **`noic-bbaa`** (NOIC BBAA): the program's listed contact changed from
     hussain@nwoinnovation.ca to jesse@nwoinnovation.ca (807-768-6685). Updated the
     `GRANTS_DATA` entry and the three blog posts that repeated the old email
     (`fund-a-custom-ai-build-with-a-grant`, `bbaa-ai-adoption-grant-northwestern-ontario`
     x2 references) — left the still-valid alternate phone number (807-768-6682) as-is in
     posts.js since the source lists both numbers.
3. Stamped `lastVerified: "2026-12-03"` on all 19 programs.
Verified: `npm run lint` clean (pre-existing `no-useless-escape` warnings only), `npm run
build` succeeded (prerendered all routes), spot-checked `dist/funding/fednor-rtri/index.html`
and `dist/blog/fednor-rtri-tariff-response-northern-ontario/index.html` for the corrected
figures and `dist/funding/noic-bbaa/index.html` for the new contact. **FOLLOW-UP for next
run:** re-check GSC/GA4 thinness again; if still too thin to act on, the content-gap scan
(beat coverage vs. the six pillars) is next per the long FOLLOW-UP chain, and the
per-post OG-image / Lighthouse / contrast-focus accessibility items remain open from the
2026-11-26 cycle.

### DONE 2026-12-10 — `/funding/` meta description trim (commit `1540e68`)
The 2026-12-05 brief had real, non-thin GSC data this cycle (striking-distance queries
section was still empty, but GSC top-pages was not). `/funding/` stood out: 45 impressions,
position 15.5, only 2.2% CTR (1 click) — the second-highest-impression page on the site after
the homepage, well below the CTR peer pages get at similar positions. Root cause matched the
same over-length-snippet pattern already fixed site-wide on Signal posts, `/about/`, `/blog/`,
and 56 Journal posts via `metaDescription`/title trims (2026-08-20 through 2026-10-29): this
page's `description` in `Funding.jsx` (also reused verbatim for `og:description` and
`twitter:description` via `useDocumentMeta`) ran 222 characters, well past Google's ~155-160
char snippet limit, truncating mid-clause ("...NRC IRAP, SR&ED and m..."). It was missed by
the earlier batch audit because that only covered `src/data/posts.js`, not static page
components like `Funding.jsx`/`About.jsx`/`Home.jsx`. Trimmed to 151 chars, kept the program
count dynamic (`${count}`) and the existing "confirm eligibility with each program" framing —
no new claims, no title change (title was already 59 chars, within convention). Verified in
the prerendered output (`dist/funding/index.html`'s `<meta name="description">` and
`og:description` both show the trimmed text), `npm run lint` clean (pre-existing
`no-useless-escape` warnings only), `npm run build` succeeded.
**FOLLOW-UP:** re-check `/funding/`'s GSC CTR in 3-4 briefs once Google re-crawls. Also worth
a one-off audit of the OTHER static page components (`Home.jsx`, `About.jsx`,
`FundingProgram.jsx`, `LegalPage.jsx`) for the same over-length-description pattern, since the
2026-09-10 batch audit never covered non-`posts.js` pages — `Home.jsx`'s description was
flagged as over-length back on 2026-10-29 but out of scope that run since the homepage wasn't
zero-CTR; worth closing now given this page's 222-char miss. If `/funding/`'s CTR doesn't move
after re-crawl, the content-gap scan (beat coverage vs. the six pillars) remains the next
lever per the long-standing FOLLOW-UP chain.

### DONE 2026-12-17 — internal-linking pass on `nrc-irap-rd-funding-advisory-northern-ontario` (commit `9e62704`)
The 2026-12-12 brief had real, non-thin GSC data (striking-distance still empty, but GSC top
pages was not). `/blog/nrc-irap-rd-funding-advisory-northern-ontario` stood out: **83
impressions** over 28 days — second only to the homepage (92im) and ahead of `/about/`
(54im) and `/funding/` (52im) — but ranking far outside page 1 (position 31.9, 1.2% CTR).
The matching query data confirmed this isn't noise: "irap funding" alone draws 22
impressions at position 30.4, plus smaller clusters for "irap funding canada," "irap
application support," and "irap funding requirements," all unranked on page 1-2. The post's
on-page title/meta already target "IRAP funding" correctly (`seoTitle: "How NRC IRAP funding
works for a Canadian SME"`), so a snippet-length fix (the lever used in prior cycles) wasn't
the gap — a title/meta pass would do little at position 24-40 where almost no one scrolls.
Checked inbound links instead: `grep` across `src/data/posts.js` found **zero** inbound links
to this post sitewide, despite it being the site's second-highest-impression page and despite
five other posts discussing NRC IRAP substantively by name in their own body text without
linking to it (`nwo-funding-stack-combine-programs-systems-build`,
`ai-wildfire-detection-northwestern-ontario`, `ai-trades-construction-thunder-bay`,
`sred-tax-credit-rd-northern-ontario`, `nohfc-invest-north-innovation-rd-commercialization-northern-ontario`
— verified each one's actual body text names IRAP before adding a link, same discipline as
the 2026-09-17/09-24/10-01 internal-linking passes). Added a reciprocal link from each of the
five to the IRAP post, and added a `related` block to the IRAP post itself (it had none)
pointing back to three of them. Net: inbound links to the target page went from 0 to 5. No
content or claims changed, purely additive links — proof-integrity preserved (every added
link points to a post that already discusses IRAP in its own sourced copy). Verified in the
prerendered output (`dist/blog/<slug>/index.html` for all six posts contains the expected
`href`), `npm run lint` clean (pre-existing `no-useless-escape` warnings only), `npm run
build` succeeded (prerendered all routes).
**FOLLOW-UP:** re-check this page's GSC position/CTR in 3-4 briefs once Google re-crawls —
internal linking alone is unlikely to move a page from position 31 to page 1 on its own, so
if it doesn't move, the next lever for this specific page is more content depth/authority
(e.g., expanding the post or adding a dedicated FAQ entry for the exact phrase "IRAP funding")
rather than another linking pass. Separately noted but out of scope this run: this brief's
GSC top-pages list showed `/blog/ontario-ai-rules-municipalities-ipc-ohrc-nwo` as two distinct
rows (6im/pos4.8 and 85im/pos9.0) despite the 2026-10-08 canonical/trailing-slash fix; a direct
curl check confirmed the server-side redirect (`/blog/.../` 301s correctly) is working, so this
is either a stale artifact of the brief's own GSC-pull aggregation (not a site bug) or a
genuinely new duplicate-URL signal worth a fresh look with a raw GSC export next time one is
available — don't re-run the 2026-10-08 fix blind without first confirming which it is. Also
still open from the 2026-11-26 cycle: `/about/` has now had three separate fixes (title/meta
2026-08-20, internal-linking 2026-10-01, canonical 2026-10-08) and is still 0% CTR at position
5.6 with 54 impressions this cycle (up from 25-40 in earlier cycles) — the on-page/linking
levers for this specific page look exhausted; if it's still flat in another brief or two, this
is likely a sitelink-display artifact (Google showing `/about/` as a homepage sitelink rather
than a standalone result) rather than something a content or SEO fix can move, and not worth a
fourth pass without new evidence. Per-post custom OG cards, a Lighthouse/perf pass, and a
contrast/focus-state accessibility sweep remain open SITE-level items from prior cycles.

### DONE 2026-12-24 — site-wide keyboard focus-visible states (commit `a29410e`)
The 2026-12-19 brief's GSC striking-distance was empty again, and the other open signals from
that brief weren't yet re-check-worthy: `/blog/nrc-irap-rd-funding-advisory-...` (102im, 1.0%
CTR, pos31.6) had an internal-linking pass just 7 days prior (2026-12-17) — too early for that
lever to show movement. `/about/` (58im, 0% CTR, pos6.9) has had three fixes (title/meta,
internal-linking, canonical) already and per the 2026-12-17 FOLLOW-UP isn't worth a fourth pass
without new evidence. The recurring split-row GSC quirk for `ontario-ai-rules-municipalities-
ipc-ohrc-nwo` (two rows again this brief) was checked against `src/data/posts.js` — only one
slug matches that prefix, confirming it's a single real page, not a site-side duplicate-URL bug
(the 2026-10-08 canonical fix already covers it) — so per the explicit 2026-12-17 caution this
was left alone rather than blind-re-running that fix without a raw GSC export to diagnose the
split. The one fresh zero-CTR/good-position candidate (`ai-diabetic-retinopathy-screening-...`,
24im, 0% CTR, pos5.7) was checked and already has both a <=52-char `seoTitle` and a <=155-char
`metaDescription` — the root cause the title/meta lever fixes doesn't apply here, and forcing a
cosmetic rewrite with no diagnosed cause would be exactly the kind of unfounded edit the autopilot
protocol should avoid. Per protocol, fell back to the backlog: accessibility backlog item 6
("contrast, focus states...") has been open since the original backlog and was only half-closed
by the 2026-11-26 reduced-motion fix, which explicitly left focus states as the other open half.
A `grep -rn "focus" src/index.css` confirmed zero `:focus-visible` rules existed anywhere except
`.form-input:focus` (which already has its own visible box-shadow ring) — every other interactive
element (nav links, buttons, the funding-radar search/filter controls) relied purely on each
browser's own default outline against this site's custom card/button surfaces, and one control
(`FundingRadar.jsx`'s search input) had an inline `outline: 'none'` silently removing even that.
Added a site-wide `:focus-visible` rule (`a`, `button`, `input`, `textarea`, `select`,
`[tabindex]`) using the existing accessible `--primary-cyan` token for the ring, plus a
`.dark-band` override using `--cyan-bright` so it still reads against the Weekly Brief/footer's
`#0B1020` background — both colors already in use elsewhere in the design system, no new tokens.
Removed the inline `outline: 'none'` on the funding-radar search input so the new rule reaches it.
Uses `:focus-visible` (not `:focus`) so the ring shows for keyboard navigation only, not mouse
clicks — no visual change for most visitors. No content, copy, or layout changed. Verified:
`npm run lint` clean (pre-existing `no-useless-escape` warnings only), `npm run build` succeeded,
and `dist/assets/*.css` contains the new `:focus-visible` rule.
**FOLLOW-UP:** remaining open SITE-level items: per-post custom OG cards, a Lighthouse/perf pass,
and the contrast half of the accessibility sweep (color-contrast audit across text-muted/button
states, not yet done). Re-check the 2026-12-17 IRAP internal-linking pass and the recurring
ontario-ai-rules split-row in 2-3 more briefs; if the split row persists and a raw GSC export
ever becomes available, use it to confirm whether it's a device/query aggregation artifact (most
likely) before touching the canonical fix again.

### DONE 2026-12-31 — per-post custom OG cards for /about, /funding, /blog, and the IRAP post (commit `98bf5f2`)
The 2026-12-26 brief's GSC striking-distance was empty again. `/about/` (49im, 0% CTR, p7.7) is
unchanged from the pattern already flagged exhausted on 2026-12-17/12-24 (three prior fixes, no
movement) — not worth a fourth pass without new evidence. `/blog/nrc-irap-rd-funding-advisory-...`
(80im, 1.2% CTR, p33.3) had its internal-linking fix only 9 days prior (2026-12-17) — too early
to judge. The recurring `ontario-ai-rules-municipalities-ipc-ohrc-nwo` split-row reappeared again
but per the 2026-12-17/12-24 caution this still isn't being re-touched without a raw GSC export.
No fresh, diagnosable data-driven signal this cycle, so fell back to the backlog per protocol.
Picked the top remaining open SITE-level item flagged in the last three FOLLOW-UPs: per-post
custom OG cards. An audit found only 31 of 126 blog posts had a custom card (the rest, plus
`/about`, `/funding`, and the `/blog` index itself, fell back to the generic site default
`/og.png`). Rather than a 95-post batch in one run, scoped this pass to the four highest-value
still-uncovered routes: the three top-level pages (`/about`, `/funding`, `/blog`) and
`/blog/nrc-irap-rd-funding-advisory-northern-ontario` — the site's second-highest-impression page
(80-102im/28d across recent briefs) and the highest-traffic post still on the default card.
Added four entries to `scripts/og/cards.mjs` (the single source of truth), each headline/sub
recomposed only from language already live on that page (About's disclosure copy, Funding's
program-count framing, Blog's own meta description, the IRAP post's own `dek`) — no new claims,
no invented program count (deliberately left the funding-programs count out of the card text so
it can't go stale as `GRANTS_DATA` grows). Rendered with the existing Puppeteer template
(`scripts/og/generate.mjs`, pointed at the already-cached Chrome from `npm install`'s postinstall
rather than re-downloading), converted PNG→WebP at 1200x630 with ImageMagick `convert` (same
dimensions/quality range as the existing 31 cards, 44-45KB each), and regenerated
`src/lib/og-images.js` via `scripts/og/wire.mjs`. Also wired `image: getOgImageUrl(...)` into
`About.jsx`/`Funding.jsx`/`Blog.jsx`'s `useDocumentMeta` calls — these three had never actually
called `getOgImageUrl` at all (only `BlogPost.jsx` and `Home.jsx` did), so even a mapped card
would have been silently ignored without this wiring. No content, copy, or layout changed.
Verified in the prerendered output (`dist/about/index.html`, `dist/funding/index.html`,
`dist/blog/index.html`, `dist/blog/nrc-irap-.../index.html` all show their own
`og:image`/`og:image:alt`, not the default `/og.png`; the four new `.webp` files are present
under `dist/tbai-og/`), `npm run lint` clean (pre-existing `no-useless-escape` warnings only),
`npm run build` succeeded (prerendered all routes).
**FOLLOW-UP:** 95 blog posts still fall back to the default OG card — if this lever is picked
again, prioritize by GSC impressions/social-share relevance rather than batching all 95 at once.
Remaining open SITE-level items: a Lighthouse/perf pass, and the contrast half of the
accessibility sweep. Re-check `/about/`'s CTR for a genuinely new data point (now 4 fixes deep —
title/meta, internal-linking, canonical, and this OG-image pass — though OG images affect social
share/AI-citation previews, not Google SERP snippets, so this specific fix is unlikely to move
organic CTR; don't count it toward the "exhausted" tally for that specific lever). Re-check the
2026-12-17 IRAP internal-linking fix once a few more briefs accumulate (9 days is still too
early). The recurring `ontario-ai-rules-municipalities-ipc-ohrc-nwo` split-row watch continues
per the 2026-12-17/12-24 guidance.

## Autonomous improvement protocol (the monthly agent MUST follow)
1. Read this ROADMAP, the STRATEGY thesis, and the current site. Pick the **single highest-value
   item from the top of the backlog** that is shippable this run (or a clear sub-step of it).
2. Implement it well, matching the existing code style (inline-styled React, the dark aesthetic,
   the `useDocumentMeta` pattern for head injection, `lib/` helpers). No emojis. Proof-integrity on
   any claim/number.
3. **Verify before shipping (non-negotiable):** `npm run lint` clean, **`npm run build` MUST succeed**
   (it runs the prerender — a broken build = a broken deploy). If the build fails, do NOT push — revert
   your changes and email Denis what blocked you.
4. **Git discipline:** `git pull --rebase origin main` BEFORE committing (other agents/the operator
   push too, so your checkout may be behind). Commit atomically (`autopilot: <change>`), push to `main`;
   if push is rejected, `git pull --rebase` and retry (never force-push). Netlify deploys.
5. Update this ROADMAP: check off what shipped (with the commit), add follow-ups you found.
6. Email denis@frayze.ca: what changed, why, the live URL, the commit SHA. Always leave him a trail.
7. If nothing is confidently shippable, ship nothing and email why. Never push a change you cannot
   verify builds and is on-strategy.

## Guardrails (apply to every autonomous change)
- The build must pass and the site must stay up — verification is mandatory, not optional.
- Proof-integrity and no-emojis are absolute (same as content).
- Don't redesign on a whim — enhance toward the mission. Big visual/IA changes get noted here first
  and kept reversible.
- One change per commit so anything can be reverted with `git revert <sha> && git push`.
