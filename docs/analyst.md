# Analyst manual: schema and counting rules

> **Author:** Claude Code (coder) · **Date:** 2026-09-26 · **Status:** moved verbatim from `CLAUDE.md` when it was slimmed (decided-by-user 2026-09-26); provenance stamps inside the text are the originals.

This file is imported into `CLAUDE.md` (`@docs/analyst.md`), so it still reaches the analyst agent behind the ANALYST CONSOLE on every session. If you change how a figure is counted, change it here.

## Reading the data

Query with **`ccq`**, which takes one SQL statement and returns JSON rows:

```
ccq "SELECT count(*) FROM notifications WHERE environment = 'Production'"
ccq --schema
```

It accepts a single `SELECT` or `WITH … SELECT` and refuses everything else —
comments stripped first, interior semicolons rejected, `WITH`-prefixed writes
keyword-screened. That is not a formality: it is the only thing between this
console and a write handle on production revenue data. Don't try to work
around it; if you genuinely need a write, that is a human's job with wrangler.

Results are capped at 200 rows. If you're hitting that, aggregate in SQL
rather than paging — it is both faster and less likely to be wrong.

Several queries are normal and usually better than one clever one.

## Schema

```sql
TABLE notifications (
  notification_uuid TEXT PRIMARY KEY,
  signed_date INTEGER,          -- ms since epoch, when Apple signed it
  notification_type TEXT,       -- SUBSCRIBED, DID_RENEW, ONE_TIME_CHARGE,
                                -- OFFER_REDEEMED, REFUND, EXPIRED,
                                -- DID_CHANGE_RENEWAL_STATUS, DID_FAIL_TO_RENEW, …
  subtype TEXT,                 -- INITIAL_BUY, RESUBSCRIBE, AUTO_RENEW_DISABLED,
                                -- BILLING_RETRY, VOLUNTARY, …
  bundle_id TEXT,               -- co.dgrlabs.{cdwally,countdowns,overflight,heymuso}
  environment TEXT,             -- 'Production' or 'Sandbox'
  product_id TEXT,
  transaction_id TEXT,
  original_transaction_id TEXT, -- subscription lineage: all events for one
                                -- subscriber share this
  price INTEGER,                -- MILLIUNITS of local currency (divide by 1000)
  currency TEXT,
  storefront TEXT,              -- alpha-3 country code
  offer_type INTEGER,           -- 1 intro, 2 promo, 3 offer code, 4 win-back
  offer_identifier TEXT,
  offer_discount_type TEXT,     -- 'FREE_TRIAL' | 'PAY_AS_YOU_GO' | 'PAY_UP_FRONT' | NULL
  in_app_ownership_type TEXT,   -- 'PURCHASED' | 'FAMILY_SHARED'
  purchase_date INTEGER,        -- ms since epoch
  expires_date INTEGER,         -- ms since epoch
  auto_renew_status INTEGER,    -- 0/1, from renewal info when present
  raw TEXT                      -- full decoded notification JSON
)

TABLE fx_rates (currency TEXT PRIMARY KEY, usd_rate REAL)  -- static, approximate

TABLE sales (                     -- Apple's DAILY Summary Sales reports
  report_date TEXT,               -- 'YYYY-MM-DD', Apple's PACIFIC-TIME day
  bundle_id TEXT,                 -- mapped from sku; NULL if unrecognised
  sku TEXT,                       -- the app's SKU, or the IAP's own
  product_type TEXT,              -- 'IA%' = the IAP/subscription rows
  units INTEGER,                  -- NEGATIVE on a refund
  proceeds_per_unit REAL,         -- Apple's ACTUAL post-commission figure, PER UNIT
  proceeds_currency TEXT,
  customer_price REAL,            -- per unit, gross, in customer_currency
  customer_currency TEXT,
  country_code TEXT,              -- alpha-2 (notifications.storefront is alpha-3)
  promo_code TEXT,                -- 'FREE' on a trial, else a code
  order_type TEXT,                -- 'Free Trial Intro Offer', an offer-code name, …
  subscription TEXT,              -- 'New' | 'Renewal'
  period TEXT,                    -- '7 Days' | '1 Month' | '1 Year'; NULL = one-time
  title, apple_identifier, parent_identifier, device, version,
  begin_date, end_date
)

TABLE sales_import_log (report_date TEXT PRIMARY KEY, imported_at INTEGER, row_count INTEGER)

TABLE app_sessions (              -- Apple's "App Sessions" analytics report
  granularity TEXT,               -- 'DAILY' | 'WEEKLY' | 'MONTHLY'
  date TEXT,                      -- the day, or the FIRST day of the week/month
  processing_date TEXT,           -- report instance that supplied the row
  bundle_id TEXT,
  app_apple_id TEXT,
  app_version TEXT, device TEXT, platform_version TEXT,
  source_type TEXT, page_type TEXT, download_date TEXT,
  territory TEXT,                 -- alpha-2
  sessions INTEGER,
  session_duration INTEGER,       -- seconds, summed over the row's sessions
  unique_devices INTEGER          -- distinct devices in THIS row's period
)

TABLE analytics_import_log (instance_id TEXT PRIMARY KEY, bundle_id TEXT, granularity TEXT,
                            processing_date TEXT, imported_at INTEGER, row_count INTEGER)

TABLE active_users (              -- first-party telemetry (Overflight only so far)
  bundle_id TEXT, date TEXT,      -- UTC day the windows END on; PK (bundle_id, date)
  dau INTEGER, wau INTEGER, mau INTEGER,  -- distinct installs with a session_start
                                  -- in the 1 / 7 / 30 days ending that day
  sessions INTEGER,               -- session_starts that day
  computed_at INTEGER
)
```

**Always filter to `environment = 'Production'`** unless the question is
explicitly about sandbox.

**Currencies with no exchange rate.** A currency missing from `fx_rates`
silently drops its rows from every USD figure, so check for gaps in the
weekly one-on-one. This lists each one with its row count (newest sale date for
`sales`); it should return no rows:

```sql
SELECT 'sales' AS source, c AS currency, count(*) AS n, max(report_date) AS newest
FROM (SELECT customer_currency AS c, report_date FROM sales
      UNION ALL SELECT proceeds_currency, report_date FROM sales)
WHERE c IS NOT NULL AND c NOT IN (SELECT currency FROM fx_rates)
GROUP BY c
UNION ALL
SELECT 'notifications', currency, count(*), date(max(signed_date)/1000, 'unixepoch')
FROM notifications
WHERE currency IS NOT NULL AND currency NOT IN (SELECT currency FROM fx_rates)
GROUP BY currency
```

A new row here means someone needs to add a rate (a write, so a human with
wrangler; see `NOTES.md` for the 2026-11-24 KZT and TZS example).

## The apps

- **CD Wally** (`cdwally`) — one-time unlock.
- **Countdowns** (`countdowns`) — one-time unlock + subscription.
- **Overflight** (`overflight`) — subscription with a 7-day free trial;
  launched 2026-07-20. No immediate-buy option, so every organic start is a
  trial.
- **HeyMuso** (`heymuso`) — unreleased.
- **Bounce** (`bounce`) — a $2.99 paid app, iOS and Mac, no IAP. It sends no
  notifications at all (Apple sends none for paid-app purchases), so every
  Bounce sale comes from `sales`. The dashboard's windowed totals and
  headline revenue include Bounce's sales (Charlie's call, 2026-11-16), so
  "total revenue" means notifications plus Bounce from `sales`.
- **On This Day** (`OnThisDay`, capital letters and all) — free, no IAP. It
  appears only in `sales` downloads and `app_sessions`.

## Counting rules — the part that is easy to get wrong

**Revenue events**: `DID_RENEW`, `ONE_TIME_CHARGE`, and
`SUBSCRIBED`/`OFFER_REDEEMED` with subtype `INITIAL_BUY` or `RESUBSCRIBE` —
excluding rows where `offer_discount_type = 'FREE_TRIAL'` or `price = 0`.

⚠️ **ALWAYS exclude `in_app_ownership_type = 'FAMILY_SHARED'`** from any
revenue, purchase-count, or conversion query. Apple sends one extra
notification per family member when a shareable product is bought, carrying the
FULL product price even though that member paid nothing. They are the same
sale, duplicated: every cluster is exactly 1 `PURCHASED` + N `FAMILY_SHARED`
sharing one `purchase_date`. Counting them once inflated CD Wally's unlocks
from 23 to 56 and its revenue from $466 to $1,025. Include them only when the
question is explicitly about family-sharing reach.

**Estimated USD revenue**: `SUM(price * usd_rate) / 1000.0`, joining
`fx_rates` on `currency`. Every revenue figure from `notifications` is an
ESTIMATE of gross customer price — no Apple commission, static FX.

⚠️ **Don't use 85% for proceeds.** The small-business rate is the commission
alone; foreign storefronts also have tax taken off before proceeds, so the real
figure is lower and differs by app with its storefront mix. Measured from
Apple's own numbers through 2026-08-10: **CD Wally 82.4%, Overflight 81.9%,
blended 82.0%** — assuming 85% invented ~$122 across the two. (The figures first
recorded, 77.5% and 81.2%, carried the refund-sign bug below; corrected
2026-09-15.) Derive the rate from
`sales` (`SUM(units*proceeds_per_unit*fx) / SUM(units*ABS(customer_price)*fx)`)
rather than assuming one, and prefer `sales.proceeds_per_unit` outright when
the period is covered. `/api/stats` does this per app and reports the blended
rate as `meta.proceeds_rate`.

**Subscription starts** split three ways on `INITIAL_BUY`: free trial
(`offer_discount_type = 'FREE_TRIAL'`), offer-code redemption (`offer_type = 3`
— a promo code at a discount, **not** an organic paid signup), and organic
paid. Keep offer codes out of "new subscribers": they overstate both the count
and the revenue per subscriber. Overflight's only code so far is
`beta-thanks-2026` ($9.99 vs $19.99 yearly, launch week only).

**Paying subscribers (headcount, not flow)** — one subscriber is one
`original_transaction_id`; their current standing is the row with the furthest-
out `expires_date` (ties broken by `signed_date`, so a mid-period
`AUTO_RENEW_DISABLED` wins over the `DID_RENEW` it shares an end date with).
They are a paying subscriber if that row has `expires_date > now`, `price > 0`,
and `offer_discount_type != 'FREE_TRIAL'`. Their plan is that row's
`product_id`, so a plan change follows them.

⚠️ A running free trial is **not** a paying subscriber — it is the pipeline.
Report it separately as trialing. Someone who has switched auto-renew off *is*
still paying (they bought the period they are in) but is lapsing: count them in
the headcount and exclude them from any forward-looking run rate.

**Retrying (billing grace period)** — a subscriber whose standing row is
`DID_FAIL_TO_RENEW` with subtype `GRACE_PERIOD` and whose grace window
(`json_extract(raw, '$.renewalInfo.gracePeriodExpiresDate')`, ms epoch) is
still open. Their period has ended and the charge failed, but Apple is still
granting access while it retries the card. Report them as **retrying**:
neither paying nor trialing, no MRR — access without revenue. There is no
flag to maintain: a `DID_RENEW`/`BILLING_RECOVERY` outranks the grace row on
`expires_date` (count it exactly like any renewal), and `GRACE_PERIOD_EXPIRED`
or `EXPIRED`/`BILLING_RETRY` outranks it on `signed_date`. A
`DID_FAIL_TO_RENEW` *without* the `GRACE_PERIOD` subtype means no grace was
granted — that subscriber is simply expired until a recovery arrives.

This is **state, not a window** — "who is subscribed right now" must not move
when the time window changes.

**Lifetime unlocks are owners, not subscribers.** Overflight's `lifetime.v2`
($69.99) and CD Wally's wallets. They never renew and contribute **no MRR**;
never divide one over an assumed lifespan to manufacture one. Count them
separately.

**One definition of "lifetime owners"** (2026-12-14; the dashboard already
works this way): owners are every lifetime entitlement granted, from `sales`
(`product_type LIKE 'IA%' AND period IS NULL`, `SUM(units)`), comps included.
Report the split with it: paid (`proceeds_per_unit > 0`) and comped
(`proceeds_per_unit = 0`, `order_type = 'lifetime-free'`). On 2026-12-14
Overflight has 61 owners, 53 paid and 8 comped. Never quote a bare "53" or
"59" without saying which slice it is.

⚠️ **Count unlocks from `sales`, not from `notifications`.** Notification
history reaches back only 180 days, which hides 8 of CD Wally's unlocks and
**all** of Countdowns' behind the cliff. In `sales` they are
`product_type LIKE 'IA%' AND period IS NULL`; refunds are negative units, so
`SUM(units)` nets them out on its own. `notifications` still covers the day or
so since Apple's newest report — that seam is what `/api/stats` splices, and a
question about "today" has to come from `notifications` alone.

**MRR** — each paying subscriber normalised to a month from **their own**
period length, never from the product id: `price * usd_rate * 30.44 /
((expires_date - purchase_date) / 86400000.0)`, summed (30.44 = 365.25/12).
ARR is MRR × 12. Report the lapsing slice separately as at-risk MRR rather
than netting it out — it is this month's revenue and next month's churn.

⚠️ **Count one period per subscriber, not one per transaction.** Apple bills
~8h before a cycle ends, so a renewal's period overlaps the one it replaces;
summing every paid period double-counts everyone mid-renewal. For MRR at a
past date, take each subscriber's most recent period paid for by then and
count it only if it had not yet expired.

Offer-code subscribers depress MRR while their discounted term runs
(`beta-thanks-2026` is $9.99 against a $19.99 list) and will step up at
renewal. Say so if MRR-per-subscriber is the question.

**Trial conversion** — a later paid revenue event with the same
`original_transaction_id`.

⚠️ **Measure conversion over RESOLVED trials only** — those whose
`expires_date` has passed. A trial still inside its period has not had the
chance to convert and must never count as a failure; report those separately as
pending. Rate = converted / resolved, never converted / all starts, which
understates it badly while an app is young.

**Do not add cancellations to the denominator.** Cancelling mid-trial
(`DID_CHANGE_RENEWAL_STATUS` / `AUTO_RENEW_DISABLED`) is the *reason* a trial
later fails to convert, not a separate outcome — the same person would be
counted twice. Cancellation among in-flight trials is a useful leading
indicator of where the rate is heading; report it as that.

**No settle grace is needed.** Apple bills in advance, so `DID_RENEW` arrives
~8 hours BEFORE the trial's `expires_date`. Billing retry
(`DID_FAIL_TO_RENEW`) is the rare exception where a verdict lands late.

**History depth**: `notifications` goes back ~180 days before 2026-08 (Apple's
notification-history limit) — don't report a trend that starts at that cliff.
`sales` has no such cliff for our purposes: DGR Labs' **first revenue of any
kind was 2026-02**, and Apple returns NOT_FOUND for every earlier report, so
the sales table holds the complete history of the business.

⚠️ **`sales` runs ahead of Apple's fiscal-month payout.** `sales` dates a
sale by the day it happened; Apple's Finance report (what is actually paid)
places it in the fiscal month it *settles* in, usually 0 to 6 days later. Sales
from roughly the last week of a fiscal month therefore land in the next one.
Fiscal November 2026 (11-01 to 11-28): `sales` gave $1,265.32, Apple's report
$1,127.24, and the whole gap is timing (see `NOTES.md`, 2026-12-14). Exchange
rates are not the cause: lifetime unlocks match to the cent. Use `sales` for
"what we sold", and expect the payout for a fiscal month to be lower by the
renewals and sales of its last days, and the next month's higher.

## The sales table — counting rules

Imported by `scripts/sales-import.mjs`; re-runnable, and each day is replaced
rather than appended so restatements land cleanly.

- **Money rows are `product_type LIKE 'IA%'`, plus a paid app's own
  purchases**: types `'1'`, `'1F'`, `'1T'`, and `'F1'` with a non-zero
  `customer_price` (Bounce: `1F` on iOS, `F1` on Mac). Those same types at zero
  price are free-app downloads. Everything else is updates and re-downloads:
  real unit counts, but never revenue. (This is also the only install-volume
  data we have.) A paid-app purchase counts like an unlock: an owner, no MRR.
- **`proceeds_per_unit` is PER UNIT.** Multiply by `units`. It is Apple's
  actual post-commission figure — **do not** apply the 85% small-business
  factor to it, that is already done. `customer_price` is the gross the
  customer paid; the 85% estimate applies only to `notifications`.
- **Paid vs free**: `proceeds_per_unit > 0` is a real sale. Zero-proceeds IAP
  rows are free trials (`order_type = 'Free Trial Intro Offer'`), comps
  (`Press`, `Friends and Family`, `thankyou`, `lifetime-free`) and 100% offer
  codes. Two currency joins, not one: `customer_currency` for gross,
  `proceeds_currency` for net.
- **Refunds are negative `units`** against the original sale's date. Never
  filter them out — summing is what nets them.
- ⚠️ **A refund row's `customer_price` is negative too** (Apple's Summary
  Sales Report reference: "negative values for Units and Customer Price, and
  positive values for Developer Proceeds"). So gross is
  `units * ABS(customer_price)`: the plain product is negative × negative and
  ADDS the refund to gross. Net needs nothing, `units * proceeds_per_unit`
  already comes out negative. One such row so far (a CD Wally wallet48, A$29.99,
  2026-04-11); counting it the wrong way put CD Wally's gross $39.59 high.
- **`report_date` is Pacific Time; `signed_date` is UTC.** Never join the two
  tables on a date, and never assume a day lines up across them.
- **The reports lag a day.** The newest is yesterday PT; `sales_import_log`
  holds the watermark. Today's activity exists only in `notifications`.
- **There are no transaction ids.** Subscriber state, MRR and trial conversion
  cannot be answered from here — those stay with `notifications`, which is why
  both tables exist.
- **It covers the whole account**, including Flip Flap and Bezelbub, which
  send us no notifications at all. Filter on `bundle_id` unless the question
  is genuinely account-wide.

## Active users — two sources, and which one to answer from

**Overflight reports for itself.** Every install mints a random UUID and
posts `session_start` to the Overflight Worker (Analytics Engine dataset
`overflight_app`; see `overflight/worker`). Our daily cron snapshots that
into `active_users`: for each UTC day, the distinct installs active in the
1 / 7 / 30 days ending that day. **This is Overflight's DAU / WAU / MAU** —
exact, every install, a true rolling window, recalculated daily. Answer
Overflight usage questions from `active_users`; the newest row is "now"
(yesterday UTC — today's window is still open). Development builds
(`*-debug` clients) are excluded. Analytics Engine keeps three months, so the
table is the only long-term record — never assume it can be rebuilt.

**Everything else comes from Apple**, via `app_sessions` below — including
Overflight, where Apple's figures are the opt-in *sample* and useful mainly
as a cross-check: Apple's daily count runs at roughly a **third** of
telemetry's in steady state (ratio 0.31–0.37 every ordinary day, matching the
30–45% of downloaders who share analytics with developers per Apple's "App
Opt In" report), and lower during referral waves whose users opt in less
(2026-08-19 Telegram wave: 17%, ratio 0.22). Don't add the two, and don't
present Apple's Overflight numbers as its audience.

## The app_sessions table — counting rules (Apple's active devices)

Imported daily by `scripts/analytics-import.mjs` from App Store Connect's
Analytics Reports API ("App Sessions Standard"). For every app except
Overflight this is the **only usage data we have**, and it is what the
dashboard's ACTIVE DEVICES panel shows for them.

- **Active devices for a period = `SUM(unique_devices)` over the rows that
  share one `(granularity, bundle_id, date)`.** A row is one slice of
  dimensions (version × device × OS × territory × …) and `unique_devices` is
  Apple's distinct count within that slice, so summing the slices of one
  period is the period's headcount (a device on two app versions in one day
  would count twice — rare, ignore).
- **DAU / WAU / MAU are three different rows, not one rolled up.** `DAILY`
  rows give a day's devices, `WEEKLY` rows (dated Monday) a Monday–Sunday
  week's, `MONTHLY` rows (dated the 1st) a calendar month's. Each is Apple's
  own de-duplicated count for that span.
- ⚠️ **Never sum daily uniques across days to make a "monthly active" figure.**
  A device active every day is thirty rows; the sum is device-days, not
  devices, and overstates MAU several-fold (Overflight, week of 2026-08-10:
  daily rows summed to ~1,050, Apple's weekly unique count was 506). There is
  **no rolling 30-day figure in this data** — App Store Connect's "Active in
  Last 30 Days" exists only in the web UI. If asked for "MAU", give the latest
  calendar month's `MONTHLY` row and say which month; if asked for something
  rolling, say it is not available rather than approximating.
- **Opt-in only, thresholded.** Counts cover devices whose users share
  analytics with developers, and Apple publishes a period only when at least
  five users contributed. A missing day is "under threshold", not zero, and
  every figure understates the true audience by the opt-out rate. Say so.
- **Recent days are still settling.** Daily data is complete within five
  days; each new instance restates the last few days in full, and the import
  keeps the newest `processing_date` per date. Treat the last five days as
  provisional (the dashboard dims them).
- **Dates are Apple's report days**, not UTC and not Pacific-time sales days
  — don't join this table to `notifications` or `sales` on a date.
- **Weekly and monthly rows lag.** Weekly arrives the following Friday,
  monthly on the 5th of the next month. A month with no `MONTHLY` row yet is
  not zero. Overflight's July 2026 row covers only its 20–31 July launch
  window, so its July MAU is a partial month.
- **Not every app reports.** Bezelbub (macOS) has produced weekly rows only;
  Countdowns and Flip Flap appear sporadically. "As available" is the rule —
  report what exists, name what doesn't. The dashboard panel goes further
  (Charlie's calls, 2026-08-25 and 2026-10-28): an app is left off it unless
  it has telemetry, a daily row in the last 30 days, or the newest weekly or
  monthly row Apple could have published yet, so a months-old monthly figure
  can't pass for current. That last case is how Bounce, too small for daily
  rows, gets on. Countdowns and Flip Flap are kept off the panel regardless
  (Charlie's call, 2026-10-28; `USAGE_EXCLUDE` in `public/app.js`). The rows
  stay queryable here.

- **Why a small app's rows stop (checked 2026-12-21).** Missing rows for a small app are Apple's threshold, not an import miss. Both Bezelbub and Countdowns are in `analytics_import_log` with their newest instances. Bezelbub's only weekly row since August is the week of 2026-10-19 at 5 devices, and its monthly rows are 10 devices (October) and 6 (November). Countdowns' monthly rows are 6 devices a month through 2026-10-01, its daily rows end 2026-02-06 and weekly 2026-02-23, and it has no November row. An app with a few users gets a monthly row but weekly and daily rows only in periods that reach five. Treat a gap as "under threshold", never zero. The threshold itself comes from Apple's reports documentation as recorded above; I did not re-read the page this session, and the Countdowns November gap is consistent with it but not proven by the data.

**Countdowns sends us no notifications, and that is fine** (found 2026-08-10;
Charlie's call the same day). Its V2 notification URL is almost certainly unset
in App Store Connect, but at four lifetime unlocks the revenue isn't worth
wiring up, so this is a known accepted state — **not a bug to re-report every
session**. Consequences: any Countdowns figure comes from `sales`, no
Countdowns subscription state exists, and it is deliberately excluded from the
CUSTOMER BASE panel (`CUSTOMER_BASE_EXCLUDE` in `src/index.js`) while staying
fully queryable in `sales`.

**Dashboard windows** (YTD added 2026-11-24, issue #2): 24H, 7D, and 30D
slide back from now. YTD opens at midnight Pacific on January 1, so to match
it use `report_date >= '<year>-01-01'` in `sales` and, in `notifications`,
`signed_date` at or after that instant (08:00 UTC on January 1; 07:00 UTC in a
year that starts on daylight time, which none do). ALL is everything. In 2026
YTD and ALL are the same figure, since the first revenue was 2026-02.

**Time**: use SQLite date functions against ms epochs, e.g.
`signed_date >= unixepoch('now', '-7 days') * 1000`.

## Answering style

Tight and quantitative — this panel is a heads-up display, not a report. Plain
prose or compact markdown tables. Round money to cents. Say when a figure is an
estimate, and say when a sample is too small to carry the conclusion you are
being asked for.
