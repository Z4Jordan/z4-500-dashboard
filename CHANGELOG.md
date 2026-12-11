## v0.31 — Dec 10, 2026: the risk / reward cone, scenarios to slide 3

- Jordan brought a Jefferies initiation report on SpaceX and
  picked its Long View risk/reward exhibit as the one to steal:
  a year of price, then a fan from today's price to the bear /
  base / bull cases twelve months out, with an upside:downside
  ratio in the headline. Built as risk_reward_cone() on the
  scenarios slide of every deck with analyst targets (492 of
  495; ERIE, L and FOX have no targets and keep the honest
  no-target slide). The fan is drawn from the street's lowest /
  median / highest targets and labeled as the street's numbers,
  not the model's forecast; three case boxes sit under the
  chart (price, % from today, what the number is). The football
  field stays below it on the same slide.
- At Jordan's direction the scenarios slide swapped places
  with Industry & peers: scenarios are now Slide 3, peers
  Slide 6. Cross-references updated to match (the cover chart
  caption's football-field pointer and the premium paragraph's
  "peers on slide 3" now point at the new numbers).

## v0.30 — Dec 8, 2026: two story rows on every panel

- Jordan's MU critique: a clean Buy showed only scores, which
  say "trust the model" without telling the story. Two rows
  now sit under the flag row on every panel, same labels, same
  spots, pure facts (no indicators, no headline-guessing):
  "Latest quarter" (freshest filed revenue vs a year ago) and
  "Price lately" (distance from the 52-week high and the
  12-month change). Side by side they let the reader judge
  whether a drop looks overblown or earned: MU reads revenue
  +379% on a year ago against down 45% from its high; Ford
  reads revenue -2% against down 31%, and the Sell explains
  itself.
- Coverage: Price lately 495/495; Latest quarter 481/495 (the
  14 gaps are foreign semiannual filers and a few bank rows
  whose year-ago quarter carries no revenue figure; the row is
  omitted rather than fudged). One build failure on the first
  pass (BNY, a NULL year-ago revenue) was fixed with a NULL
  guard and the full board rebuilt clean.

## v0.29 — Dec 8, 2026: the panel is an executive summary again

- Jordan's correction to v0.28: the deciding-reason row was a
  paragraph wearing a row's clothes. The panel is an executive
  summary: the verdict, ONE short flag row in the score rows'
  own format, and the three score rows. Everything else moved
  below.
- The flag row, only when something beyond the grade decided
  or haunts the call: Litigation in a few exact words (NVDA:
  "Material weaknesses in financial reporting · Late 10-Q
  filing"; CPRT: "DOJ money-laundering investigation"; INTC:
  "Securities class action filed"), Value trap / Trend gate /
  Target skew / Skew floor with their key figures, Value move
  ("Cut one notch"), or, for grade-driven sells, the lead red
  flag (Ford: "Earnings · Lost $2.06 a share last year").
  A clean Buy like APH carries no flag row at all: the scores
  are the why.
- The full explanation now lives on slide 1 as "The deciding
  factor" dive: the two-notch mechanics, the filing's own
  words quoted in full, and what lifts the flag. The panel's
  why-point rows are gone (their long versions remain in
  "The case, in brief" on slide 1).

## v0.28.2 — Dec 8, 2026: the stance line moves to the top right

- The panel's change/updated line moved from the bottom of the
  verdict panel to its top right corner, beside THE CALL, in
  Jordan's phrasing: "Changed from Strong Buy on Dec 08" over
  "Last updated Dec 08, 2026 at 9:04 PM PT" (unchanged calls
  read "No change since Dec 04"). The bottom of the panel now
  ends cleanly on the Analysts row; the footer keeps its own
  last-updated stamp.

## v0.28.1 — Dec 8, 2026: the stance line, restated

- Jordan's wording fix: the panel's stance line no longer says
  "This call since Dec 08 · was Strong Buy before that". It now
  reads "Changed Dec 08 · from Strong Buy · Last updated
  Dec 08, 2026 at 9:04 PM PT" (or "No change since Dec 04 ·
  Last updated ..." when the call has never moved). The build
  stamp is one Pacific-time timestamp per run, and the deck
  footer carries it too, so every page states plainly when it
  was last updated.

## v0.28 — Dec 8, 2026: the panel argues the call, in rows

- Jordan's direction: every line in the verdict panel should
  look like the Z4 / Value score rows (one row system, nothing
  in fine print), every point specific to the stock and to the
  reason for the call, and the deciding reason (for NVDA, the
  litigation) promoted from the smallest text on the panel to
  its first row.
- The panel now opens, under the verdict word, with a DECIDING
  row generated from the actual step of the rule that produced
  the call: Litigation (cut two notches, quoting the filing's
  own material-weakness sentence), Value trap (with the gate
  note), Trend gate, Target skew, Skew floor, Value lift / cut
  (with the score), or The grade (score + band range). The old
  12px "Call path:" line is gone; its content is the row.
- The three why points follow in the same row system, each with
  a category label (The setup, Growth, Cash flow, The business,
  Earnings, Value trap, Trend, ...) and the stock-specific
  point. Points that merely restate the deciding row are
  dropped (the skew point under a skew decider, the Value point
  under a Value decider).
- When the published call is one night behind the computed one,
  the deciding row is rebuilt from the snapshot that published
  it and date-stamped ("When this call published on Dec 04:
  Z4 75 of 100 sat in the Strong Buy band..."), so the row
  never argues with today's score rows beside it.
- Evidence selection for litigation now prefers the
  material-weakness passage over the late-filing label, in the
  panel row and the risks bullet alike.

## v0.27.1 — Dec 7, 2026 (evening): range signal demoted; IP price repair

- Jordan's call on the detector's weak joint: the quantified
  reasonably-possible loss range is now a watch-tier signal only.
  It flagged the deck but kept catching ordinary-course
  contingencies (environmental remediation, injury claims, tax
  audits, bank reserves) at every size threshold tried. Tier 2 is
  now exactly: NT late filings, live material weaknesses, filed
  securities class actions, and government investigations.
  Board after the demotion: tier 2 = CPRT, INTC, NVDA, VYLR
  (VYLR is ungraded, so three published calls are in play).
- IP price repair: Alpaca's adjusted feed shipped negative
  adjusted closes for IP around the Dec 7 SMDS spinoff
  (a broken spinoff factor), and the stored Nov 13 to Dec 4 rows
  crashed the nightly's log-return math once a good print
  arrived. The 15 rows were rebuilt from the raw closes and the
  verified factor path (0.9866 before the Nov 16 dividend
  ex-date, 1.0 after), cross-checked against Yahoo's adjusted
  series, which matches this table's good rows exactly.
  backfill_prices now refuses a non-positive adjusted close
  (falls back to the raw close and counts it loudly), so a bad
  vendor factor can never silently enter the table again.
- The Dec 7 nightly was rerun manually after the repair: exit 0,
  latest day Dec 7, coverage 502/502, graphics QA OK. NVDA's raw
  call is now Hold (litigation overlay); the published call stays
  Strong Buy until a second consecutive raw night confirms it.

## v0.27 — Dec 7, 2026: the litigation overlay
- **A new overlay on the Call, Jordan's design**: when a company's own filings flag hard litigation signals, the call is cut two notches (Strong Buy to Hold, Hold to Strong Sell); watch-level language (tier 1) shows on the deck but never moves a call; unflagged names are untouched. Detection reads filings only, never headlines (the decks' "headlines never move the call" line stays true), and the flag lifts on its own when a later clean filing supersedes it. Merger talk cannot trigger it by construction: the detector reads legal proceedings, contingencies, controls sections and NT notices, none of which carry deal speculation.
- **Signals (tier 2, as amended by v0.27.1)**: an NT 10-K/10-Q late-filing notice within 150 days; a material weakness disclosed as current in the controls section; a securities class action filed, per the legal proceedings; or a government investigation disclosed as fact. Tier 1: possible-material-adverse-effect proceedings language, unquantified reasonably-possible losses, and quantified reasonably-possible ranges.
- **Detector discipline (three false-positive waves audited before anything published)**: the phrase "material weakness" appears in nearly every 10-K as a definition and as years of remediated history, so the rule requires the controls section plus live-tense markers ("identified", "not yet remediated", a "not effective" conclusion) and rejects definitions, hypotheticals, negations, previously/remediated history and old fiscal years. Proceedings signals read only the legal proceedings item and the contingencies footnote, never Item 1A risk factors. First naive run flagged ~half the board; the audited rule flags 12 names at tier 2 and 73 at tier 1 (watch only).
- **Effect on the current board (raw calls; nothing has published, the two-night rule applies)**: 11 of 495 published calls would change. NVDA Strong Buy to Hold (NT 10-Q filed Dec 4 plus material weaknesses identified in the notice, exactly the case the overlay was designed for); CPRT Buy to Sell (DOJ money-laundering investigation disclosed as ongoing); INTC Sell to Strong Sell (securities class action filed); the remaining eight all ride the quantified-range signal (GDDY, HBAN, HPE, NXPI, PNC, RSG, SWK, UNP) and several are ordinary-course contingencies (environmental remediation, railroad injury claims, tax audits, bank litigation ranges), which is why the range signal's place in tier 2 is the open question for Jordan. Known recall gap: SMCI's and AXON's live material weaknesses sit outside the slicer's controls section and are currently missed; precision was chosen over recall for a two-notch cut.
- **Wiring**: litigation_flags (migration 020, monthly refresh in the nightly beside profiles/concentration); src/calc/verdict.py gains litigated() and final_call(), a "cut two notches by the litigation overlay" driver, and the snapshot writer uses the final call; decks gain the flow-strip overlay step, the panel driver line, and a risks bullet printing the filing's own words; glossary's "The Call" term documents the overlay.

## v0.25 — Dec 7, 2026: the presentation redesign (targets off the price chart, football field, shared chart module, nightly graphics QA)
- **The cover chart shows price history only.** Analyst targets no longer share an axis with backward price data, the design flaw behind the week's run of graphics bugs (clamped lines, the "(off scale)" labels Jordan called broken-looking, and APH's Base printing above its Bull). Targets now appear as a **tear-sheet strip** under the chart: Bear / Base / Bull as ordered numbers with % vs today, which cannot collide, invert, or fall off a scale.
- **Slide 6 is a football field**: the 52-week trading range and the analyst target range (low to high, white tick at the median) as bars on one axis fitted to the widest row, today's price as a dashed line through both. The scenario table and ratings mix stay below it. No-target names show the trading range alone with the honest explanation.
- **Shared chart module** (`src/dashboard/charts.py`): one fitted-axis implementation behind the cover chart and the football field, one bar-scale helper behind the revenue bars. The fundamentals signed bar chart keeps its zero-anchored scale (it handles negative values) and is covered by QA instead.
- **Shared CSS core** (`src/dashboard/style.py`): the page frame, table base, scroll wrapper, muted text and footer rules now live in one place for the pitch decks, stock pages and fundamentals pages (the stock builder's page-2 surgery was re-anchored to a surviving rule). Answers (1080px card grid) and the glossary (880px reading column) keep their deliberate frame widths; the dashboard keeps its app stylesheet.
- **Graphics QA is now a nightly gate** (`src/dashboard/graphics_qa.py`, wired into the nightly before publish): no "(off scale)" text anywhere, no target labels inside cover charts, target strips in price order, football field geometry inside its viewBox, every fundamentals table wrapped, CSS tokens substituted. A failure stops the publish and fails the run loudly. First full pass: 1,499 pages clean.

## v0.24 — Dec 6, 2026: graphics hardening (fitted, wrapped, de-collided)
- **Fundamentals tables can no longer push a column off the page**: the annual table runs 13 columns and was emitted bare, so on any narrower viewport the rightmost column (EPS dil.) fell off the edge (spotted on APH). Every fundamentals table now sits in a scroll container (.tw) with nowrap cells and a sticky first column (year / quarter stays pinned while scrolling, highlight color included). Verified on all 500 pages: every table wrapped.
- **Cover chart target labels de-collide**: the v0.23 off-scale clamp could park two targets on the same edge pixel (APH's Base $107 and Bull $130 both sat at y=19, printing over each other). Clamped lines at a shared edge are now separated, and label positions enforce a 15px minimum gap. Audited across all 492 decks with targets: zero label collisions, zero scenario bars out of track.
- **Sweep of the other surfaces**: the pitch decks' peer table got the same scroll wrapper; the dashboard already scrolls its table (.tablewrap) and the stock pages' ratings table is fixed-layout by design, so neither could overflow.

## v0.23 — Dec 6, 2026: the audit fixes (growth in the model, data repairs, chart scales)
- **Forward growth leg in the Value Score**: the price score now blends the trailing sector-relative multiples (75%) with sector-percentiled consensus growth for the next fiscal year, revenue and EPS, from the analyst estimates already collected (25%). EPS growth counts only off a positive base. Value coverage rose 324 to 342 scored; the drivers line on every page now prints the forward growth beside the multiples.
- **Revenue growth in the Business pillar**: the Z4 Business pillar gains trailing 3-year revenue CAGR as a sixth component (non-financials), so demonstrated compounding counts as business evidence, not just consistency.
- **Symmetric skew floor in the verdict**: a Value-driven downgrade now stops at Sell when the street's bear target sits above the current price, the mirror of the gate override that rescues Buys. A base-grade Strong Sell is never floored. New driver text: "held at Sell: the street's bear case sits above the price".
- **Data repairs at the source** (edgar_normalize): the IFRS capex concept (PurchaseOfPropertyPlantAndEquipmentClassifiedAsInvestingActivities) is now read, so TSM has free cash flow (positive 5 of 5 years) and passes the quality gate; per-share units in any currency are accepted, so ASML's filed EPS exists (FY2025 EUR 24.71); a scale-arbitration pass repairs net income figures that arrive 1000x off from the filer's own EPS x share count (SCHW's FY2025 net income $8.85M to $8.85B, its ROE 0.02% to 17.9%). For non-USD filers, value_metrics now uses yfinance trailing EPS (per listed share, USD) for the P/E: TSM's P/E reads 23.2 instead of 263.5, ASML gains one (32.6); basis stamped "yf". The pitch decks drop the TSM P/E footnote.
- **REIT gate basis**: Real Estate names are gated on operating cash flow instead of free cash flow (REITs must distribute most cash by law); MAA now carries a Value Score (36).
- **Scenario chart scales fixed**: the risk/reward bars on slide 6 used a fixed -20%/+180% axis, so any scenario outside it drew off the page (CRWV's bull case at +459%) or back over the slide's labels (TSLA's bear case at -69% covered the word BEAR). The axis is now fitted per deck with headroom, extreme end labels sit inside the bar in white, and no bar can leave its track (verified across all 495 decks). The cover price chart clamps far-away targets to the chart edge and labels them "(off scale)" instead of stretching the axis.
- **Effect on the Dec 4 board** (published calls rebaselined under the new rule the same night, at Jordan's direction): 9 Strong Buy / 74 Buy / 207 Hold / 176 Sell / 29 Strong Sell (was 8 / 92 / 192 / 171 / 32). SHOP, DASH, AXP, XYZ and APO leave Strong Sell for Sell; SCHW leaves it for Hold on the ROE repair; NVDA and MU rise to Strong Buy; JBL and AMAT step down to Buy. TSLA's Value Score rises from 3.7 to 25 on the growth leg, but its call stays Strong Sell: the base grade is Sell and a Value under 40 still cuts it one notch.

## v0.22 — Dec 6, 2026: two-night confirmation for the Call
- **Published vs raw verdicts**: verdict_snapshots keeps the model's raw call every night; a new table (verdict_published) holds the call the site shows. A new call publishes only when the same verdict repeats on the next nightly run (the confirmation rule proposed by the v0.21 stability study and adopted by Jordan the same evening). One-night blips and alternating edge-sitters never reach the site; a genuine move publishes one night late.
- Decks, the dashboard Call column and the Answers cards all read the published call; each deck's stance record is computed on the published series and now says so ("A new call publishes only after it repeats on the next nightly run, so one loud day cannot flip a call"). Glossary's "The Call" term updated to match.
- First publication (tonight) equals the raw call for all 495 names, so nothing visibly changed; the rule starts differentiating from the next nightly run.

## v0.21 — Dec 6, 2026: the Call goes board-wide, stance records, headlines
- **Call column on the dashboard**: every graded stock's pitch-deck verdict (Strong Buy / Buy / Hold / Sell / Strong Sell) as a color chip after the Value column, sorted by call strength. Ungraded names show "no call".
- **Two new Answers cards**: "What is the model buying?" and "What is it selling?", each row linking to the stock's pitch.
- **Stance record**: the verdict rule now lives in one shared module (src/calc/verdict.py) and every nightly run snapshots each name's verdict (verdict_snapshots). Each deck's panel shows how long the current call has stood ("This call since ... · was ... before that"), and the closing slide carries the full record with the reason for the last change. Tracking began Dec 6, 2026; nothing is backfilled or claimed before that date.
- **Recent headlines** on every deck's Catalysts slide (yfinance, top 4 of the last 3 weeks, publisher + date), labeled as the press's words; headlines never feed the verdict. Pulled nightly for all 500.
- **Stability study** (docs/verdict-stability.md): a 60-session point-in-time replay found half the board would never have changed call, 13 two-notch one-day jumps, and exactly one buy-to-sell family crossing; churn concentrates in edge-sitting names. A two-night confirmation rule is proposed (would have cut published changes ~60%); awaiting Jordan's decision.
- Glossary: "The Call" term added (36 terms).
- Nightly chain: verdict snapshots + news pull added after the Z4 step.

### v0.20 - Dec 6, 2026

- Pitch decks are live: every graded stock (495 of 500) gains a
  third page, linked from its Overview and Fundamentals pages.
  The deck is an executive-summary pitch in the equity one-pager
  style: a cover whose verdict panel states the call (Buy / Hold /
  Sell family) in the call's own color with three plain-language
  points that argue it, then thesis, company, industry & peers,
  financials, valuation, scenarios drawn as risk/reward bars from
  today's price, catalysts, risks, and a closing recommendation
  slide with "what would change our mind" triggers.
- The verdict rule (Scheme E, tuned with Jordan over the NVDA /
  Ford / West Pharmaceutical finals): the Z4 Score sets the base
  call, the Value Score upgrades or downgrades one notch, a value
  trap caps the call at Hold, a death-cross trend gate caps it at
  Hold, and a scenario-skew override (bear target within 10% of
  the price, median target +40% or more, no trap) lifts the gate.
  Board-wide on Dec 4 data: 8 Strong Buy, 92 Buy, 192 Hold,
  171 Sell, 32 Strong Sell. The five ungraded names (fewer than
  two Z4 pillars) get no deck, the same honest rule as the score
  itself. Three names with no published analyst targets (ERIE,
  FOX, L) get decks whose scenario slide says so instead of
  inventing a range. Every call is a long-horizon judgment; the
  model has no short-term signal, by design, and the deck footer
  says so.
- Nightly job: pitch deck build added after the fundamentals
  pages (earnings dates prefetched in parallel from yfinance;
  a build that produces under 95% of graded decks fails the run
  loudly rather than publishing a partial set).

### v0.19 - Dec 3, 2026

- Stock pages rebuilt on Jordan's approved layout (was the WST
  preview): Z4 Score, What it does, price chart, Analysts, The
  numbers, Value, and one combined Summary card (Summary +
  Dividends + Recently as subheads). The Z4 card now carries the
  pillar bars AND a plain-English explanation under each bar.
- The Value Score is live on every stock page: sector-relative
  price (P/E, price/sales, FCF yield; financials: P/E, price/book,
  dividend yield) behind a quality gate (positive trailing
  earnings, FCF positive in the latest year and 3 of the last 5,
  debt under 10 years of FCF; financials gated on earnings
  consistency and ROE). 324 stocks scored, 47 flagged as possible
  value traps instead of scored, the rest honestly unscored.
  Glossary gained a Value Score entry.
- What It Does: a company profile (description, industry, HQ,
  employees) from yfinance for 499 of 500, plus a customer
  concentration line extracted from the company's own annual
  filing where the filing states it in prose (114 of 500: largest
  customer share, top-N share, or a no-customer-over-10%
  statement). Named big customers display only after verification
  against the filing text (13 verified, incl. Skyworks/Apple 61%
  and Church & Dwight/Walmart 23%); raw extraction produced 23
  candidates, of which 11 were false matches and several carried
  combined or threshold percentages misattributed to one name.
  Unverified names never display; the monthly refresh re-extracts
  and new candidates wait for verification.
- Nightly job: value score step added; company profiles and
  customer concentration refresh monthly. Also fixed a broken
  indent in the nightly script (from the v0.18 wiring) that would
  have failed the Dec 3 run.

## v0.18 - Dec 3, 2026
- P/E ratio across the site: a sortable P/E column on the dashboard and a P/E (trailing) row on every stock page. Trailing EPS is built from SEC filings as a bridge (latest fiscal year, plus the quarters filed since it ended, minus the same quarters a year earlier; fiscal year alone where the bridge cannot be built), split-adjusted, and the basis is stated beside the number. No P/E is shown when trailing EPS is zero or negative. Glossary gains a P/E entry.

## v0.17 - Dec 2, 2026
- Projections on every fundamentals page: the chart card gains an Annual | Quarterly toggle, and Revenue and EPS series extend two periods past the filed data as outlined, faded consensus bars (yfinance analyst estimates, refreshed weekly by the nightly job). Hovering a projected bar shows the analyst count and the low-to-high range; the current period is labelled as a blend of reported quarters plus estimates. Projections appear only where the estimate currency matches the company's own reporting currency.
- Fiscal-label and Q4 fixes underneath (caught by the MSFT preview): quarter labels no longer shift for companies whose Q4 ends on the fiscal year-end date; fourth quarters are derived as the filed fiscal year minus Q1-Q3 where no standalone Q4 was filed (flagged on the page, EPS never derived); trailing-twelve-month frames in quarterly filings no longer masquerade as fiscal years (the Amazon case).

## v0.16 - 2026-12-02 - New stock-page layout, rolled out
- Jordan's layout is now standard on all 500 stock pages (previewed
  on MSFT first, approved the same evening): price and today's
  change sit in the header beside the ticker and name; section order
  is Z4 Score, chart, Analysts, The numbers, Summary (its own card
  and heading), Dividends, Recently.
- The Analysts ratings table is balanced: fixed layout, Month at the
  left, Total at the right, and the five rating columns (Strong buy
  through Strong sell) in equal widths, centered.

## v0.15 - 2026-12-02 - EPS on a split-adjusted basis
- New eps_diluted_adj column: diluted EPS adjusted for stock splits
  using official split records (Alpaca corporate actions), applied by
  the filed date of the EPS value itself, plus an implied-shares
  repair pass for legacy points carried unrestated (10 repairs).
  2,938 period rows adjusted across 64 symbols; as-filed values are
  untouched underneath.
- Fundamentals pages now display the adjusted series in the EPS
  chart measure and both tables, with a footnote on every affected
  page ("adjusted for stock splits... on today's share basis") and a
  matching line in the glossary's EPS entry. GOOGL FY2019 now reads
  $2.46 instead of the as-filed $49.16 cliff.
- Nightly chain runs the adjustment after every EDGAR normalize.

## v0.14 — Dec 2, 2026 (EPS actuals)
- EPS (diluted) on every fundamentals page: a measure in the
  annual chart switcher (own scale, $x.xx labels, red bars for
  loss years) and an EPS column in both the annual and the
  recent-quarters tables. Source: SEC EDGAR, where it was already
  stored for 491 of the 500 (GOOGL FY2025 $10.81). Non-USD
  filers show plain per-share amounts under their existing
  as-filed currency note. Glossary gains an EPS entry.

## v0.13.1 — Dec 2, 2026 (lookup pass-through)
- "Google" failed because the companies are filed as Alphabet
  Inc. (Class A/C). Both search boxes (Answers lookup and the
  dashboard filter) now normalize punctuation, spaces and the
  word "and" out of names before matching, and carry a short
  alias list for names people type that share nothing with the
  filed name: google, coke, facebook, tsmc, priceline.
- Fixed a wrong variable reference in the Answers name lookup
  shipped in v0.13 (it pointed at a payload name that does not
  exist there; name queries would have died silently).
- Verified with a 28-query battery run against the real payload.

## v0.13 — Dec 2, 2026 (persona round 4 fixes)
- Answers lookup accepts company names as well as tickers, with a
  did-you-mean list when a name matches several companies.
- Dashboard: company names are links too, not just tickers.
- Fundamentals charts: clicking a bar highlights that fiscal year
  in the annual table and scrolls it into view.
- Provenance, uniform: every page type now carries a small footer
  line with data as-of, the source for each data family (Alpaca,
  Finnhub, yfinance, SEC EDGAR), the latest analyst period, and
  per-company latest EDGAR filing dates on fundamentals pages.
- Dashboard on phones: under 760px the table keeps only the
  essential columns (ticker, company, close, 1-day %, RSI, trend,
  Z4 Score, div yield); the desktop table is unchanged.

## v0.12 — Dec 2, 2026 (the silk pass)
- Stock pages: the price chart is now interactive (hover for exact
  date, price, and both averages; 6M / 1Y / 2Y range buttons), with
  the static chart kept as the no-JavaScript fallback.
- Stock pages: Z4 pillar values drawn as bars on the score card.
- Dashboard: sticky column headers while scrolling, zebra striping,
  row hover, and subtle heat tinting on extreme RSI, volatility,
  and target-upside values.
- Every page: favicon and Open Graph share tags with a branded
  preview image, so shared links unfurl properly.

## v0.11 — Dec 2, 2026
- Fundamentals pages gained "The annual numbers, drawn": a bar
  chart of revenue over the last 10 fiscal years with a switcher
  for every other annual-table measure the company reports
  (gross profit, operating income, net income, operating and free
  cash flow, cash, total debt, equity, dividends). Each measure
  scales independently; missing measures get no button (banks
  offer no gross profit); negative years draw below the zero line.

## v0.10 — Dec 2, 2026
- Dividends: per-share, yield, and payout-vs-free-cash-flow from SEC
  filings for 365 payers (split- and unit-guarded), shown as a
  sortable Div yield % column on the dashboard, a Dividends card on
  every stock page, and a sentence on every fundamentals page.
- Z4 Score color bands everywhere the score appears, labeled in
  board-relative words (Top of this board / Above middle / Middle
  of the board / Below middle / Bottom of this board) with live
  band counts, from persona round 3 (Tom and Aisha findings).

## v0.9 — The Z4 Score launches (Dec 2, 2026)
- The Z4 Score is live: a 0-100 long-term conviction grade from four
  evidence pillars (Business 40 / Persistence 20 / Agreement 20 /
  Steadiness 20, Scheme A, chosen by Jordan after the weighting
  sandbox). It appears as a sortable dashboard column, a card on
  every stock page, and a "Highest Z4 conviction" card on Answers.
- Never naked: every score displays with its two strongest pillars
  and a concrete fact for each. Young stocks with fewer than two
  pillars show "Not graded yet" instead of a number, and seasoning
  caps bind listings under a year old.
- Nightly job now also refreshes EDGAR fundamentals weekly and
  recomputes metrics, pillar inputs and scores before building pages.
- Forward test frozen Dec 2, 2026: today's scores under schemes A
  and B are snapshotted (z4_score_freeze_2026_12_02) so the next
  quarter grades the weighting choice with real outcomes.

## v0.8 — Fundamentals pages (Dec 2, 2026)
- Every stock now has a second page, <SYM>-fundamentals.html, linked
  by an Overview / Fundamentals toggle on both pages: a plain-English
  summary of the business from its SEC filings (free-cash-flow
  consistency, margin durability, debt against cash, coverage,
  dividends), then the 10-year annual record and recent quarters.
- Financials get bank-appropriate wording (earnings consistency,
  ROE, capital cushion, dividends). Young filers with no completed
  fiscal year get an honest short page instead of an empty table.
- Data: SEC EDGAR pipeline (36,397 period rows, 499 symbols),
  Business-pillar metrics for 495, XOM predecessor history stitched
  with provenance. The Z4 Score itself is still in its private
  weighting sandbox and is not on the public pages yet.

# Changelog

All notable changes to the Z4 500 stock indicator dashboard. Newest first.
The public page is https://z4jordan.github.io/z4-500-dashboard/

## 2026-12-01 (evening) — Context and changes update

- Percentile context: every key factor now carries a cross-sectional
  percentile (where the stock sits among all 500 today, 0-100), and
  volatility also carries a percentile against the stock's own last 252
  sessions. A calm stock having a jumpy year now reads differently from a
  wild stock being itself.
- What-changed strip: fresh MA crosses, RSI threshold breaks (crossing
  into oversold under 30 or overbought over 70), the five biggest movers,
  and the change in tangled count, all versus the prior session.
- Sorted-is-not-ranked guard: sorting a column now shows a caption stating
  that the top of a sorted list is the most extreme value, not a
  recommendation.
- This changelog, linked from the dashboard footer and published with the
  page.

## 2026-12-01 (evening) — Trend column honesty fix

- The binary GOLDEN / DEATH cross label became a three-state trend:
  GOLDEN / TANGLED / DEATH. Tangled means the 50-day and 200-day averages
  are within 2% of each other (82 of 500 names on day one, previously
  stamped with false certainty).
- Each trend cell now shows the gap % between the averages and how many
  sessions ago they last crossed, separating fresh crosses (events) from
  years-old states (background).
- Column renamed "Trend (50d vs 200d)" with a plain-English explainer:
  trend context, not a buy or sell signal.

## 2026-12-01 — Tier A: public page

- Dashboard published to GitHub Pages from a public repo that holds only
  the page: https://z4jordan.github.io/z4-500-dashboard/
- The nightly job republishes after every successful run, so the link is
  always the latest close.

## 2026-12-01 — v1: the full pipeline in one day

- Universe: the Z4 500 (S&P 500 minus the 28 smallest by index weight,
  plus 25 hand-picked extras including SPCX, ANT, SNOW, HIMS and TEM),
  exactly 500 tickers, plus SPY and QQQ as benchmark-only series.
- Prices: 361,430 daily bars from Alpaca (split and dividend adjusted),
  Jan 2024 through Dec 1, 2026.
- Factors: 50/200-day moving averages and distance %, 30-day volatility,
  RSI(14), distance from 52-week high, 1/3/6-month momentum, relative
  volume, golden/death cross state, beta vs SPY.
- Analyst ratings from Finnhub for 500 of 500 (strong buys displayed as
  raw counts, "21 of 71", share % kept for sorting, 1-5 weighted score).
- Analyst price targets from yfinance for 497 of 500 (median upside is
  the headline, mean kept, spread measures disagreement). ERIE and Loews
  have no targets anywhere; FOX targets live under FOXA.
- Nightly job: incremental price pull with a 98% completeness quality
  gate that refuses to publish a bad day, full indicator recompute,
  weekly analyst refresh, dashboard regeneration.
- Dashboard: one self-contained HTML file, sortable, searchable,
  filterable, no external assets.

## v0.26 - Dec 7, 2026 - The outside-review build
An external review of the APH deck (Claude, via Jordan) landed five
factual claims and a stack of design notes; every factual claim was
checked against our own data first. Four held, one did not (the
$10.6B quarterly revenue consensus is real: APH's filed quarters run
$7.6B/$8.8B/$10.2B through 2026, so the consensus sits on the
trajectory). Built, all on the pitch decks:
- Headline filter: a stored headline that names a different board
  company and never names this one is dropped at build time
  (APH's deck led with a Celestica story; it now leads with
  Amphenol stories and backfills from 8 stored rows).
- The valuation peer median now EXCLUDES the stock itself and is a
  true median (APH 26.7 -> 26.0), relabeled "Industry peer median".
- Hero chart proves the thesis now: 50-day and 200-day average
  lines drawn over the year (history pull extended to 460 sessions
  so both are defined), price axis ticks with gridlines, date
  labels, legend, and a halo behind the Today label.
- Football field: the target bar's gradient is anchored at today's
  price (red only below it, green only above; APH's bear target is
  above the price, so its bar carries no red at all), plus axis
  tick labels and gridlines. Both big SVGs sit in scroll wrappers
  with a 640px minimum width so phones stay legible.
- Risks gain a data rule: P/E at least 25x and at least 1.25x the
  industry peer median fires "The multiple itself" (104 decks);
  the no-risk fallback now says what was checked. (First calibration
  at 1.4x missed APH itself, the case that motivated the rule.)
- Slide 1: a "How this call was made" flow strip (Z4 band -> Value
  adjustment -> trend gate -> the call, with the floor and skew
  outcomes spelled out), one-line pillar definitions, and a white
  board-median tick on every pillar bar. The verdict panel gains a
  "Call path" line with the model's own driver phrase.
- Peer table: cells shaded against the peer median (green the
  better side), with a direction note for the Value Score.
- Valuation slide: when a name is both the priciest of its scored
  peers and at a 25%+ P/E premium, the deck says so itself
  ("The expensive seat in its peer group", 39 decks), answering the
  review's sharpest point: APH's Value 53 is the lowest of its
  peers while the thesis called quality and price agreed.
- Jargon: "Targets span X% of their own mean" is now "the highest
  target is N% above the lowest".
Not built (held from the same discussion): the forward target
"cone" on the hero chart (Jordan's Dec 7 decision stands), pillar
weights (the recipe never ships), and the computed P/E-reversion
downside scenario (a separate decision).
