# cha-ching — notes

## No reply to refund consumption requests

> **Author:** Claude Code (coder)
> **Date:** 2026-12-15
> **Status:** decided-by-user ("forget it... I'm not gonna punish the rest of my customers just to serve their consent requirements")

`CONSUMPTION_REQUEST` (Slack: "Consumption Info Requested") means a customer
asked Apple for a refund. Apple decides; developers can't refund. Charlie wanted
to answer with `refundPreference: GRANT_FULL`, but Send Consumption Information
rejects any call without `customerConsented: true`, and valid consent means an
opt-in prompt in each app. Charlie turned that down because it puts a gate in
front of every customer to serve the few who ask. So we send nothing, and Apple
decides alone. Through 2026-12-15 there were 6 requests: 3 refunded and 3
declined. Apple asks about three times, 8 hours apart, then rules. Customers who
write to support go to reportaproblem.apple.com.

## YTD window

> **Author:** Claude Code (coder)
> **Date:** 2026-11-24
> **Status:** decided-by-user (the tab, issue #2; milestones ring for YTD even while it equals all-time: "don't skip when they match"); the year boundary is proposed-by-agent

The window selector now reads 24H, 7D, 30D, YTD, and ALL. I chose midnight
Pacific on January 1 as YTD's start, because Apple cuts sales reports on
Pacific days, so Bounce's sales splice starts on exactly `<year>-01-01`. Charlie
is on Mountain time, so YTD opens at 01:00 MT; not confirmed. `WINDOWS` now
maps each key to a function giving the instant the window opens, and each
window in `/api/stats` carries that instant as `since`, which the horizon line
reads. The $1,000 milestone check covers YTD too. Until 2027 every YTD
crossing coincides with an all-time one, and both lines post.

## Imports moved to dgrhub

> **Author:** Claude Code (coder)
> **Date:** 2026-11-23
> **Status:** decided-by-user (the move, from leo's inbox: "move the cha-ching import to dgrhub and run it first"; the Finance key copy: "6a"); the schedule details are proposed-by-agent

The sales import now runs on dgrhub on Mondays at 03:00 MT, an hour before
leo's weekly cycle, so leo's report sees last week's sales. I moved the
analytics import too, since it uses the same key and the Mac may be asleep. It
keeps its 10:15 and 18:15 runs, and I added 03:15 so Monday's cycle has fresh
active-device data. A failure posts to #leo. Apple publishes each day's sales
report around 8 a.m. PT, so the Monday run reaches only Saturday. Details and
paths are in `docs/operations.md` under "Scheduled imports". I deleted the Mac
LaunchAgent plists from `scripts/`; git history has them.

## Bounce counts in the totals

> **Author:** Claude Code (coder)
> **Date:** 2026-11-16
> **Status:** decided-by-user (Charlie: "include in the totals", reversing the 2026-10-28 call); the details below are proposed-by-agent

Each window's `total` now adds Bounce from `sales_apps`: gross to
`revenue_usd`, Apple's actual net to `proceeds_usd`, units sold to
`one_time`, and refunds to `refunds`/`refunds_usd`. To match how the
notifications side counts, I changed Bounce's gross and net to cover sales
only, with refunds kept separate, where earlier today they were netted. The
$1,000 milestone check adds Bounce's sales gross to its window sums so it
tracks the hero figure. Bounce sales arrive by import, so they shift the
baseline but never ring the bell on their own.

## Bounce in the PER-PRODUCT BREAKDOWN

> **Author:** Claude Code (coder)
> **Date:** 2026-11-16
> **Status:** decided-by-user (Charlie: "add bounce sales to the per-product breakdown section"); the details below are proposed-by-agent

Bounce sends no notifications, so the breakdown (built from `notifications`)
never showed it. Each window in `/api/stats` now carries `sales_apps`, from
`sales` for the apps in `SALES_ONLY_APPS` (just Bounce), plus `sales_through`
(the sales watermark). I chose to keep these beside `apps` rather than inside
it, so `total` and the hero revenue stay notifications-only per the
2026-10-28 call. A window starts on the Pacific day its start falls in and
ends at the watermark, so 24h usually shows no Bounce row. The row shows
gross (as the other rows do), units sold, refunds, and a dim "via sales ·
thru MM-DD · not in total" note.

## Demo mode for screenshots (issue #1)

> **Author:** Claude Code (coder)
> **Date:** 2026-11-15
> **Status:** decided-by-user (issue #1: a DEMO button beside SALE and REFUND that swaps real data for fake but plausible data, "multiplying the real data by 10x or so (11.2x?)", toggled back by a second tap); the details below are proposed-by-agent

The footer's ◆ DEMO button scales every count and money figure by 11.2,
entirely in the browser (`fakeStats` in `public/app.js`); the Worker and
`/api/stats` are untouched. I chose to leave list prices, feed amounts, rates,
period lengths, and dates real, because a $19.99 plan shown as $223.89 would
give the game away, and scaling both halves of every ratio keeps the
effective rate and trial conversion self-consistent. The feed's timestamps
are pulled toward now by the same factor so its cadence matches the totals.
The analyst console goes offline in demo mode (log hidden, not cleared),
since it answers from the real tables. Demo mode is not persisted, so a
reload always shows real data.

## Refunds were adding to gross in the sales-backed figures

> **Author:** Claude Code (coder)
> **Date:** 2026-09-15
> **Status:** decided-by-user (Charlie: "just fix the bug you found"); the fix itself is proposed-by-agent

Apple writes a refund into the Summary Sales Report as negative `units` AND a
negative `customer_price`, with `proceeds_per_unit` left positive (confirmed
against Apple's Summary Sales Report reference, 2026-09-15). Both gross sums in
`/api/stats` (the per-app `rates` query and the `unlocks` query) multiplied
`units * customer_price`, so a refund came out positive and was added to gross.
Net was always right, since `units * proceeds_per_unit` goes negative on its own.

Only one refund row exists: a CD Wally wallet48, A$29.99, on 2026-04-11. It
put CD Wally's gross $39.59 high ($711.96 against a true $672.38 today), which
dragged its measured proceeds rate down to 77.4% from a true 82.0%, and the
CUSTOMER BASE panel showed the wallet48 row's gross high by the same amount.
Overflight and Countdowns have no refunds in `sales` and didn't move.

Fixed with `ABS(customer_price)` in both queries, and the unknown-FX check now
flags any non-zero price rather than only positive ones. I also corrected the
2026-08-10 rates quoted in CLAUDE.md and the code comment, which were measured
with the bug: through 2026-08-10, CD Wally was **82.4%** (not 77.5%) and blended
**82.0%** (not 81.2%), and the 85% assumption invented about **$122**, not $155.
The historical entries below keep their original figures, each marked where it
was wrong.

## Active users: Overflight's telemetry for MAU, Apple's reports for the rest

> **Author:** Claude Code (coder)
> **Date:** 2026-08-25
> **Status:** decided-by-user (Charlie asked for per-app MAU "as available", recalculated daily, with a 30-day trend graph, and pointed out mid-build that Overflight carries its own telemetry); the source split, table shapes and panel design below are proposed-by-agent

The dashboard's new ACTIVE DEVICES panel draws on two sources, and each row
says which:

**Overflight — telemetry.** Its app posts `session_start` per foreground with
a per-install random UUID to the Overflight Worker (Analytics Engine dataset
`overflight_app`). A daily cron in this Worker (`[triggers]`, 01:20 UTC;
`snapshotActiveUsers`) queries the AE SQL API and writes one row per UTC day
into `active_users`: distinct installs active in the 1 / 7 / 30 days ending
that day. That is a true rolling MAU over every install, recalculated daily,
and the panel's curve for Overflight is the rolling MAU itself. I snapshot
rather than query live because AE retains only three months and because the
dashboard must not spend AE queries per refresh. `*-debug` clients (dev
devices) are excluded; the series starts at the 2026-07-20 launch. First
snapshot: MAU 6,062 for the 30 days to 2026-08-24.

**Everything else — Apple's App Sessions report.** `scripts/analytics-import.mjs`
(daily launchd job, 10:15 and 18:15 local; same Finance-role key as the
sales import) pulls every instance of "App Sessions Standard" for each app
into `app_sessions`. ONGOING report requests already existed for all five App
Store apps when I looked (a Finance key can read them but not create them —
a new app needs an Admin key once). Apple gives distinct devices per day, per
Monday–Sunday week and per calendar month, so for these apps MAU is the
latest calendar month's figure, WAU the latest complete week's, DAU the
latest day's, and the curve is daily actives. I deliberately show no rolling
30-day number for them: Apple doesn't expose one (App Store Connect's "Active
in Last 30 Days" is UI-only) and summing daily uniques counts a daily user
thirty times — Overflight's week of 2026-08-10 summed to ~1,050 against
Apple's weekly distinct count of 506. Opt-in only, and Apple publishes a day
only with ≥5 contributing users, so thin apps have gaps rather than zeros.
Apple's daily count for Overflight runs at roughly a third of telemetry's on
ordinary days (0.31–0.37), which matches the 30–45% opt-in Apple's own "App
Opt In" report shows; the 2026-08-19 Telegram wave opted in at 17%, so that
day read as a fifth. Dug into on 2026-08-25 and handed to marketroid
(`products/overflight/OVERFLIGHT_TELEGRAM_WAVE_2026-08-19.md`).

Mechanics worth knowing: both tables are created by the Worker on first use
because `wrangler d1 execute --remote` 403s from the laptop (NOTES below,
2026-08-22); the Apple import honours "latest instance wins" per date so
re-runs and out-of-order instances are safe; the last five days of Apple
data are marked provisional (dimmed) per Apple's completeness window. The
analytics-read token in the `CF_ANALYTICS_TOKEN` secret is currently
itdept's `CF_READ_TOKEN` — the account pattern since 2026-08-07 is a
dedicated Account-Analytics-Read token per Worker, so a `cha-ching-analytics`
token should replace it when Charlie says so (needs `ITDEPT_CF_TOKENS_ADMIN`).


## Grace-period subscribers count as "retrying"

> **Author:** Claude Code (coder)
> **Date:** 2026-08-22
> **Status:** decided-by-user (Charlie asked that grace-period subscribers be counted as retrying rather than vanishing; the derivation below is proposed-by-agent)

Background: Charlie asked us to confirm that `DID_RENEW`/`BILLING_RECOVERY`
is treated like any renewal and that `DID_FAIL_TO_RENEW` /
`GRACE_PERIOD_EXPIRED` leave no stale "lapsed" flag. There is no flag to
leave: the Worker is append-only telemetry and subscriber standing is derived
at query time from the row with the furthest-out `expires_date`, so a
recovery (later expiry, real price) outranks the failure on its own. No
`DID_RENEW` query filters on subtype, so `BILLING_RECOVERY` already counted as
revenue, renewal, MRR and trial conversion. Verified against the six
Overflight trials that have hit billing retry (3 recovered, 2 grace-expired,
1 expired in retry).

The one gap was that a subscriber inside Apple's billing grace period —
period ended, charge failed, Apple still granting access while it retries —
dropped out of the CUSTOMER BASE headcount entirely. They now show as
`retrying`: the standing row is `DID_FAIL_TO_RENEW`/`GRACE_PERIOD` and
`renewalInfo.gracePeriodExpiresDate` (only in `raw`, read via
`json_extract`) is still in the future. Neither paying nor trialing, no MRR.
A `DID_FAIL_TO_RENEW` without the `GRACE_PERIOD` subtype grants no access and
stays expired. Counting rule recorded in `CLAUDE.md`; shipped as `b795f18`.

Gotcha when testing "as of" a past date: pinning `now` alone isn't enough,
because later recovery rows still win the ranking — also restrict
`signed_date <= then`. Done that way, 2026-08-20 shows the two subscribers
who were mid-grace that day.

## Slack celebrations when a window's gross crosses a whole $1,000

> **Author:** Claude Code (coder)
> **Date:** 2026-08-20
> **Status:** decided-by-user (Charlie asked for a celebratory notification any time we pass a whole-thousands-of-dollars gross threshold on any dashboard window; the detection design below is proposed-by-agent)

Whenever a Production revenue event pushes any of the dashboard's four
windows — 24h, 7d, 30d, all-time — past a whole-$1,000 line, the Worker posts
a gold "🎉 CHA-CHING — REVENUE MILESTONE" message to the same Slack webhook the
per-sale messages use, right after the sale's own message. The figure watched
is exactly the dashboard hero (`windows[key].total.revenue_usd`): estimated
gross from notifications, static FX, family-shared and free-trial rows
excluded.

Detection is stateless: at ingest we recompute each window's gross the way
`/api/stats` does, subtract the new event's own USD contribution to get the
before-value, and celebrate any $1,000 boundary between the two. I chose this
over a high-water-mark table because it handles rolling-window decay for free
— if the 7-day figure sags below a line and later re-crosses it, that
celebrates again, which is the literal reading of "any time we pass". A big
sale that jumps two lines celebrates once, at the higher line. Redelivered
notifications can't re-ring the bell: the check only runs when `INSERT OR
IGNORE` actually stored a new row. Backfill and sales-import paths never
trigger it.

At deploy time the windows stood at 24h $71 / 7d $233 / 30d $4,293 /
all-time $4,738 — so the first bells to ring will likely be all-time $5,000
(~$262 away) and 30d $5,000 (~$707 away).

## Dashboard renamed to rev-9000.dgrlabs.co

> **Author:** Claude Code (coder)
> **Date:** 2026-08-10
> **Status:** decided-by-user (Charlie asked for the rename; he also chose to have me make the Access change with netbot's token)

The console has been called REV-9000 on screen for a while; the URL now matches.
**Only the human-facing hostname moved** — the repo, the Worker, the D1
database and the workers.dev hostname all keep the cha-ching name, so Apple's
notification endpoint and the backfill/import scripts needed no changes.

The hazard here was ordering, not the rename. This Worker's entire auth model is
"serve the dashboard on exactly one hostname and trust that Cloudflare Access
sits in front of it" — there is no login of its own. The Access application
(`8031fe54-…`, "Cha-Ching Dashboard") listed **only** cha-ching.dgrlabs.co, with
no wildcard, so pointing `DASHBOARD_HOSTNAME` at a hostname Access didn't cover
would have published live revenue data to the internet.

Sequenced so no such window ever existed:

1. Attached rev-9000.dgrlabs.co as a Worker custom domain while
   `DASHBOARD_HOSTNAME` still said cha-ching. Verified the new name returned
   **404 on both `/` and `/api/stats`** — DNS and cert live, nothing served.
2. Added rev-9000.dgrlabs.co to the Access app's `self_hosted_domains` and
   `destinations`, keeping the old one. Verified both names then 302'd to
   Access unauthenticated, `/api/stats` included.
3. Only then flipped `DASHBOARD_HOSTNAME` and deployed.

Step 1 was belt-and-braces: even if step 2 had failed, the Worker would still
have refused to serve anything on the new name.

The Access edit went through `PUT`, not `PATCH` — Cloudflare answers PATCH on
that endpoint with `10405 Method not allowed for this authentication scheme`.
PUT replaces the whole object, so the body was built programmatically from a
fresh `GET` (saved at the time as a rollback) with the policy passed by id
reference rather than redefined. Confirmed afterwards that the allow policy,
the 730h session and the one-time-PIN IdP were all unchanged.

cha-ching.dgrlabs.co stays attached and inside the same Access app, redirecting
to the new name. **302, not 301**, deliberately: a permanent redirect sticks in
browser caches long after it stops being true and there is no SEO to protect on
a private dashboard.

Note for whoever reads this next: a stale browser cache made the old hostname
appear to still serve the dashboard after the flip, and a not-yet-propagated
deploy made the new one 404 once. Both were transient. Hard-reload before
believing either symptom.

The historical entries below still name cha-ching.dgrlabs.co. That is left
alone on purpose — they record what was true when written.

## The 85% proceeds assumption was wrong; the hero now uses measured rates

> **Author:** Claude Code (coder)
> **Date:** 2026-08-10
> **Status:** decided-by-user (Charlie asked what the sales import was buying, then chose this fix)

Charlie asked what the daily sales import was actually helping with. Checking
rather than answering from memory turned up a real error: **nothing is at 85%.**

| | gross | Apple's actual net | our 85% estimate | real rate |
|---|---|---|---|---|
| CD Wally | $664.73 | $514.96 | $565.02 | **77.5%** |
| Overflight | $3,417.41 | $2,799.49 | $2,904.79 | **81.9%** |

*(Corrected 2026-09-15: CD Wally's gross here counted a refund as a sale. True
figures were $625.15 gross, 82.4%, and ~$122 invented in total. See the
refund-sign entry at the top.)*

The small-business rate is the commission alone. Foreign storefronts also have
tax deducted before proceeds, so the true fraction is lower and varies with
where an app sells — CD Wally sells heavily outside the US and lands 7.5 points
under the assumption. Blended, we were inventing about **$155** of proceeds.

`/api/stats` now derives each app's effective rate from `sales`
(`SUM(units*proceeds_per_unit*fx) / SUM(units*customer_price*fx)`) and applies
it to that app's windowed gross, summing per app rather than putting one
blended rate on the total — the apps keep different fractions, so a blended
figure would drift as the mix between them shifts. An app with no sales history
(HeyMuso) falls back to the blended rate; the flat 85% survives only as a
constant used when `sales` is empty entirely.

The hero caption shows the rate beside the figure so the number explains itself
and a future drift is visible rather than buried. It shows the rate for the
**selected window's** actual mix — `proceeds_usd / revenue_usd` from the two
figures on screen — not `meta.proceeds_rate`, which is blended across all time.
I shipped the blended one first and caught it on the live page: the 7D window
is carried entirely by Overflight, so the caption claimed 81.2% next to an
81.9% division. An annotation that doesn't divide into the number beside it is
worse than no annotation.

This is still an estimate — a historical rate applied to a statically-FX'd
gross — but it is grounded in what Apple actually paid instead of a flat guess.
CLAUDE.md's revenue rules were updated too; they told the analyst agent to
assume 85%, which would have kept reproducing the error in chat answers.

## Sales reports imported; lifetime totals now come from Apple, not from us

> **Author:** Claude Code (coder)
> **Date:** 2026-08-10
> **Status:** decided-by-user (Charlie asked for pre-notification sales history and chose "authoritative for units + revenue" over gap-fill)

Charlie asked for the sales data older than the 180-day notification window so
lifetime totals would be accurate, and supplied a new App Store Connect **Team
key** (Finance role) for it. The existing `.p8` could not do this job: Apple
restricts In-App Purchase keys to the App Store Server API, and the Sales and
Finance endpoints additionally reject Individual keys.

**The history is shallower than expected, which made this easier.** Apple
returns NOT_FOUND for the 2024 and 2025 yearly reports: DGR Labs' first revenue
of any kind was **2026-02**. All of it therefore sits inside the one-year daily
retention window (verified: `2026-02-15` returns data, `2025-08-09` returns
`410 GONE`), so no yearly/monthly stitching was needed — 183 days of daily
Summary Sales reports, 4,973 rows, cover the entire business.

**What the gap actually was**, once imported:

| | notifications | sales reports |
|---|---|---|
| CD Wally unlocks | 23 / $465.56 gross | **31 / $664.73** (true $625.15; a refund was added to gross, corrected 2026-09-15) |
| Countdowns unlocks | 0 | **4 / $24.14** |
| Overflight lifetime | 31 / $2,237.41 | 30 / $2,167.42 |

The Overflight row is the reassuring one: the single-unit difference is a
$69.99 purchase made *today*, and Apple's newest daily report is yesterday.
Where both sources are complete they agree to the cent, which is what made it
safe to treat the reports as authoritative.

**Design.** New `sales` table, one row per report line, plus `sales_import_log`
as the watermark. `/api/stats`'s lifetime-unlocks query now reads from `sales`
through the watermark and from `notifications` only after it — disjoint
stretches of time, so the union cannot double-count, and a sale made today
still reaches the dashboard immediately. The boundary is computed with `Intl`
against `America/Los_Angeles` rather than a hardcoded offset, because Apple
cuts its reports on Pacific time and that offset moves twice a year.

I kept rolling-window flow stats on `notifications`: they are about recent
activity, where notifications are complete and live, and the reports' one-day
lag would only blur them. `sales` owns units and revenue; `notifications` still
owns subscriber state, MRR and trial conversion, which aggregates cannot
answer at all — there are no transaction ids in a sales report.

The panel now shows Apple's real post-commission proceeds beside gross, so for
unlocks the 85% small-business estimate is gone. I also relabelled the unlock
rows' "codes" to "free": the reports lump offer codes together with press
copies, Friends-and-Family and other comps, and "codes" would have been too
narrow a word for what the number counts.

**Finding, closed as won't-fix: Countdowns sends us no notifications at all.**
It has real paid sales in the reports — including two in June 2026, well inside
the backfill window — and zero rows in `notifications`, so its App Store Server
Notifications V2 URL is almost certainly unset. Charlie's call: the revenue is
trivial (4 lifetime unlocks, $24.14) and not worth wiring up, and Countdowns
should come off the CUSTOMER BASE panel entirely. Done via
`CUSTOMER_BASE_EXCLUDE` in `src/index.js` — the sales rows stay in the table
and remain queryable, they just don't get a tile. **This is an accepted state,
not an open bug**; CLAUDE.md says so too, so a future session doesn't rediscover
it and file it as breakage.

**Scheduling** (Charlie asked for it, same session): a launchd agent runs the
importer **weekly**, Mondays at 10:00 local — 09:00 Pacific, after Apple's
"generally available by 8 a.m. PT". Verified end to end via `launchctl
kickstart`: exit 0, correctly found all 190 days already imported and fetched
nothing.

It started as a daily job until Charlie asked what the daily cadence was
actually buying, which was a fair challenge and mostly it wasn't. The panel
does not degrade between runs — the splice reads `notifications` for anything
newer than the last report we hold — so a week's gap costs a slightly-estimated
proceeds figure for those days and nothing else. Weekly it is.

I deliberately did **not** put this on a Cloudflare cron trigger. That would
mean moving the App Store Connect Finance-role key — which can read every sales
and financial report for the account — into Worker secrets, reversing this
project's standing choice to keep the `.p8` on Charlie's machine. The importer
skips days it already has and Apple retains daily reports for a year, so a run
missed while the Mac is asleep costs nothing. Robustness we don't need wasn't
worth the credential exposure.

Sales reports also cover **Flip Flap** and **Bezelbub**, which cha-ching has
never tracked, and carry free-download counts for everything — install volume
we have never had. Both left alone as out of scope.

## RESOLVED: Family Sharing copies were counted as revenue

> **Author:** Claude Code (coder)
> **Date:** 2026-08-03
> **Status:** decided-by-user (Charlie caught it and chose full exclusion; applied and deployed same day)

Charlie asked whether the revenue totals were counting Family Sharing
notifications. They were.

When a customer buys a Family Sharing–enabled product, Apple sends one extra
notification per family member with `inAppOwnershipType = FAMILY_SHARED` and the
**full product price** populated, even though that family member paid nothing —
Apple's own definition is "the transaction belongs to a family member who
benefits from service." The stats layer never looked at the column, so each
shared copy was added as a fresh sale.

Confirmed as duplication, not extra sales: grouping CD Wally's `ONE_TIME_CHARGE`
rows by `purchase_date` gives clean clusters of exactly 1 `PURCHASED` + N
`FAMILY_SHARED` sharing one purchase timestamp (1+4 three separate times, plus
smaller clusters). Each shared copy has its own `transaction_id` and no
`original_transaction_id` overlap with the purchaser, so no ID-based dedupe would
have caught it.

Impact, CD Wally lifetime: revenue $1,024.68 → **$465.56** (55% of it was
phantom), one-time purchases 56 → 25. Last 30 days: 11 events / $219.89 removed.
Overflight was unaffected — zero family-shared rows — so its figures and the
whole trial funnel (193 resolved / 23 converted) are unchanged, verified before
and after.

Fix: `in_app_ownership_type` added to the agg query's SELECT/GROUP BY, then
family-shared rows counted toward `events` only and skipped for revenue, refunds
and every purchase counter; the same exclusion added to both trial-conversion
subqueries and the three trial-start predicates (defensive — no family-shared
subscriptions exist yet, but Pro could become shareable); and a CRITICAL bullet
added to `CHAT_SYSTEM` so ad-hoc chat queries don't reintroduce it.

Worth carrying into the v2 Sales Reports work below: Apple's sales reports count
units the same way, so the fusion layer needs the same rule or it will disagree
with the notification layer.

## v2: fuse Sales Reports with notification estimates

> **Author:** Claude Code (planner)
> **Date:** 2026-08-03
> **Status:** decided-by-user (do this in v2) / proposed-by-agent (everything about *how*)

### The idea

Charlie's, in his words: pull data from Sales Reports too, and go back and replace
the App Store Server Notification versions of that data as it comes in, so the view
is always a fusion of realtime-but-estimated numbers and older-but-verified ones.

This retires three compromises v1 ships with, all currently disclosed in the UI as
estimates: the flat 85% proceeds assumption, the static `fx_rates` table, and the
"gross customer price, not accounting truth" caveat on every revenue figure.

### Verified before writing this (2026-08-03)

- **The existing API key works for the App Store Connect API.** `GET /v1/apps`
  returned 200 using `AuthKey_UPDLUA6UPB.p8` with the issuer/key IDs already in
  `.backfill.env` — signed the same way as `scripts/backfill.mjs` but with the
  `bid` claim omitted and `api.appstoreconnect.apple.com` as the host. No new
  credential needed. (I had expected this to be an In-App Purchase key, which
  would NOT have worked; Charlie was right that it's a team key with admin
  access. Tested, not assumed.)
- **`/v1/salesReports` is not yet proven to work.** A probe with a deliberately
  bogus `vendorNumber` returned 500 UNEXPECTED_ERROR rather than 401/403, which
  suggests auth passed and the failure was downstream — but that is inference,
  not confirmation. First build step is a real call with the real vendor number.

### Open input needed

- **Vendor number** — required by `/v1/salesReports`, and I could not find an
  endpoint that returns it. It lives in App Store Connect under the payments and
  financial reports area. Do NOT write click-steps for this from memory; verify
  the current path against Apple's own help docs at build time.

### Design constraints worth knowing up front

**1. Fusion belongs to the revenue layer only.** Notifications are an event stream
keyed by `original_transaction_id`. Sales reports are Apple's own aggregates, and
even the row-level ones (SUBSCRIBER / DETAILED) carry Apple's anonymized subscriber
IDs, which don't join to our transaction IDs. So verified data can overwrite money
totals, but the trial funnel we built in v1 — cohorts, resolution-anchored
conversion, the survival projection — has to stay notification-derived permanently.
Don't attempt fusion on the trial panel.

**2. It's three tiers, not two.** Instant estimate (notifications) → next-day
actuals (sales reports) → settled truth (finance reports, `/v1/financeReports`,
which lag roughly a month after period close). That argues for storing a
confidence level per period rather than a verified/unverified boolean.

**3. Separate table; never mutate `notifications`.** Add `sales_daily` (and later
`financials`). Revenue queries prefer the most-verified source that has rows for a
period and fall back to notification estimates. The raw Apple payloads stay
immutable as the audit trail.

**4. Show the seam.** A marker for "verified through <date>, estimated after" fits
the existing FUI vocabulary and keeps the mixed provenance honest rather than
hidden.

### Bonuses beyond verification

- **Recovers pre-horizon history.** Our notification data starts 2026-04-02, when
  the apps first pointed at cha-ching. Sales reports reach further back, so CD
  Wally's and Countdowns' earlier revenue becomes recoverable rather than lost.
- **Independent coverage check.** Sales data arrives regardless of whether an app's
  notification URL is configured — which would have caught the Countdowns gap below
  immediately, instead of it showing up as a suspicious zero.

### Report types available (from Apple's `/v1/salesReports` docs, 2026-08-03)

| reportType | subType | frequency | version |
| --- | --- | --- | --- |
| SALES | SUMMARY | DAILY, WEEKLY, MONTHLY, YEARLY | 1_0 |
| SUBSCRIPTION | SUMMARY | DAILY | 1_3 |
| SUBSCRIPTION_EVENT | SUMMARY | DAILY | 1_3 |
| SUBSCRIBER | DETAILED | DAILY | 1_3 |
| SUBSCRIPTION_OFFER_CODE_REDEMPTION | SUMMARY | DAILY | 1_0 |

Reports come back gzipped TSV. The offer-code report is directly relevant given
v1 now tracks code redemptions separately.

---

## RESOLVED: Countdowns sent no notifications

> **Author:** Claude Code (coder)
> **Date:** 2026-08-03
> **Status:** decided-by-user (Charlie authorized the fix; applied and verified same day)

The 180-day backfill returned zero Countdowns events. Confirmed the cause via
`GET /v1/apps` — `subscriptionStatusUrl` per app:

| App | notification URL |
| --- | --- |
| Overflight: Sky Radar | https://cha-ching.charlie-wood.workers.dev |
| CD Wally: Album Player | https://cha-ching.charlie-wood.workers.dev |
| Countdowns by DGR Labs | **(none)** |
| Bezelbub | (none) |
| Flip Flap by DGR Labs | (none) |
| HeyMuso | (none) |

Countdowns sells a paid upgrade, so its purchases and refunds were reaching
neither Slack nor D1.

**Fixed 2026-08-03** via `PATCH /v1/apps/6758349780`, mirroring CD Wally's exact
configuration — production and sandbox URLs both set to
`https://cha-ching.charlie-wood.workers.dev`, both at V2. Confirmed by re-reading
`GET /v1/apps` afterwards, not just by trusting the PATCH response.

**This is forward-only.** Apple's notification history contains only notifications
it actually attempted to send, so no amount of re-running `scripts/backfill.mjs`
will recover Countdowns' past activity — it was never sent anywhere. Historical
Countdowns revenue can only come from Sales Reports, which is one more argument
for the v2 work above. Nothing will appear in D1 until the next real Countdowns
purchase or refund.

Bezelbub, Flip Flap and HeyMuso remain unset. That may be correct — Flip Flap is
free and HeyMuso is unreleased — but it was not verified per app, so treat it as
an open question rather than a decision.

---

## 2026-08-07 — Dashboard moved behind Cloudflare Access

> **Author:** Claude Code (coder)
> **Date:** 2026-08-07
> **Status:** decided-by-user (moving the dashboard behind Access was Charlie's
> standing todo; hostname choice `cha-ching.dgrlabs.co` and implementation are
> mine, mirroring the house.dgrlabs.co pattern)

The dashboard now lives at **https://cha-ching.dgrlabs.co**, behind the DGR
Labs Zero Trust org (`dgrlabs.cloudflareaccess.com`, one-time PIN to
charlie.wood@gmail.com). Access app "Cha-Ching Dashboard"
(8031fe54-c1f6-4a0d-8166-f933a9a43a9d), policy de0a3cc1…, created via the
`CF_ACCESS_TOKEN` API token that lives in the house repo's `.env`.

Worker-side: dashboard assets and `/api/login|stats|pulse|chat` are refused
(404) off the custom hostname, and the custom hostname fails closed (503)
unless `ACCESS_ENABLED = "1"`. `POST /` (Apple ingest) and `POST /api/backfill`
(bearer) are untouched on workers.dev — App Store Connect still points at the
workers.dev URL for all apps; nothing to change there. The passphrase cookie
auth remains in force behind Access (belt and suspenders; first visit to the
new hostname asks for the passphrase once since the old cookie was scoped to
workers.dev). *(Superseded later the same day — see the entry below; the
passphrase layer was removed and Access is now the only gate.)*

Verified after ungating: unauth custom-domain request 302s to the Access
login; workers.dev serves 404 for `/` and `/api/stats`, 200 for an empty
ingest POST (no D1/Slack side effects), 401 for a bad backfill bearer.

Rollback: set `ACCESS_ENABLED = "0"` + redeploy (dashboard fails closed);
`DELETE access/apps/8031fe54…` removes the Access app; deleting the
`routes` block + redeploy drops the custom domain entirely.

---

## 2026-08-07 — Passphrase gate removed; Access is the only auth

> **Author:** Claude Code (coder)
> **Date:** 2026-08-07
> **Status:** decided-by-user (Charlie asked for option (a): strip the
> passphrase layer so cha-ching matches the netbot house dashboard, where
> Cloudflare Access is the sole gate)

Follow-up to the entry above, which left the old passphrase → cookie auth
stacked on top of Access — two logins for one dashboard. Now gone:

- `src/index.js`: dropped `POST /api/login`, `authCookie()`, `sha256Hex()`,
  the `cc_auth` cookie check, and the per-`/api/stats` cookie re-issue.
  `isAuthorized()` shrank to a bearer-token compare and is called from
  exactly one place — `POST /api/backfill`.
- `public/`: removed the auth-gate markup, its CSS, the login form handler,
  and the 401 → `showAuth()` branches. The page boots straight into the reel.

`DASHBOARD_SECRET` stays, now purely as the backfill bearer token — backfill
runs from a script against workers.dev, where Access can't sit in front of it.
`scripts/backfill.mjs` and `.backfill.env` are unchanged.

The dashboard's security now rests entirely on two worker-side checks that
were already there and are unchanged: hostname must be `cha-ching.dgrlabs.co`
(404 otherwise, so workers.dev can't serve data), and `ACCESS_ENABLED` must be
`"1"` (503 otherwise, so removing the Access app fails closed rather than open).

Rollback: `git revert` this commit — the passphrase path comes back intact and
`DASHBOARD_SECRET` still holds the same value.

**Global session, same day:** the DGR Labs Zero Trust org had no
`session_duration` set, so the global (SSO/identity) session was running on
Cloudflare's 24h default while both apps carried 730h app tokens. At Charlie's
request I set the org to `730h` to match, via
`PUT /accounts/85d08ef7…/access/organizations`. Read back and confirmed; no
other org field changed. Practical effect: one PIN now covers both
cha-ching.dgrlabs.co and house.dgrlabs.co for ~30 days, and a PIN prompt on
either one is a genuine 30-day lapse rather than a routine daily re-auth.

## The Analyst Console moved off the Anthropic API onto the Claude subscription

> **Author:** Claude Code (coder)
> **Date:** 2026-08-09
> **Status:** decided-by-user — Charlie, building the equivalent panel for the
> house dashboard: "I'd strongly prefer to use my subscription billing rather
> than API billing if that's possible." Then: "we should update cha-ching to
> use this design."

The console used to call the Anthropic API from inside the Worker — the SDK,
an `ANTHROPIC_API_KEY` secret, a `CHAT_SYSTEM` prompt and a `query_db` tool
bound to D1. That bills the API per token. A Claude subscription can only be
spent through Claude Code's OAuth credential, which is a file on a machine, so
the model call cannot happen at the edge.

It now proxies to **`agent-bridge`** on bigiron (the always-on Debian box at
the ranch — see `house/bin/agent-bridge`), which runs Claude Code headless on
Charlie's Max subscription. Reached over a Cloudflare tunnel; `/api/chat` is a
thin passthrough that adds a bearer token and streams the SSE back untouched.
The same daemon serves the house dashboard's chat panel on a separate profile.

Three consequences that matter for anyone editing this repo:

- **The counting rules moved into `CLAUDE.md` at the repo root**, because that
  is what Claude Code loads as context. They used to be the `CHAT_SYSTEM`
  string in `src/index.js`. If you change how a figure is counted, change it
  *there* — losing those rules is how Family Sharing inflates CD Wally's
  revenue from $466 to $1,025 again (see the first entry in this file).
- **The agent reads D1 through `POST /api/query`**, bearer-authenticated and
  reachable on workers.dev because a script on bigiron cannot clear Access.
  Going direct to Cloudflare's D1 API was rejected: there is no read-only D1
  scope, so that would have put a `D1:Edit` token — a write handle on
  production revenue data — in a file on the box. `scripts/ccq.mjs` is the
  client, and `agent-bridge` grants that profile exactly one Bash rule,
  `Bash(ccq *)`, so the SELECT-only guard in front of `/api/query` is the
  entire surface the analyst has.
- **`QUERY_TOKEN` is deliberately separate from `DASHBOARD_SECRET`** — reading
  the database and writing rows into it via backfill are different privileges.

The client now sends one message plus a session id instead of replaying the
whole transcript; continuity lives in Claude Code's session, which also keeps
the CLAUDE.md prefix warm in the prompt cache.

Verified live before shipping: per-app all-time revenue with Family Sharing
correctly excluded (CD Wally $465.56, matching the figure above), and the
SELECT-only guard refused all of DROP, comment-hidden DELETE, block-comment
hidden UPDATE, stacked statements and `WITH`-prefixed DELETE.

Rollback: `git revert` + `wrangler deploy`. The Worker would then need
`ANTHROPIC_API_KEY` back — which silently returns billing to the API, so do it
deliberately rather than as a reflex.

## 2026-09-02 — Plan-change Slack messages name the actual switch

> **Author:** Claude Code (coder)
> **Date:** 2026-09-02
> **Status:** decided-by-user

A `DID_CHANGE_RENEWAL_PREF` for an Overflight subscriber arrived with subtype
`DOWNGRADE` and the message showed only the current monthly transaction, so it
read as bad news. It was the opposite: a monthly subscriber who had turned
auto-renew off on 2026-08-15 switched to yearly (auto-renew back on, billing
at the 2026-09-12 renewal). Apple files *any* change of duration as
`DOWNGRADE` because it applies at the next renewal; `UPGRADE` means "same
duration, applies immediately". The subtype is about timing, not value.

Charlie called the DOWNGRADE line misleading, so `buildSlackMessage` now
describes the switch itself for this notification type: title
`Plan Changed: Monthly → Yearly` (names derived from the product ids via
`planName`), a `Next plan:` line from renewal info's `autoRenewProductId`,
and a `Takes effect at next renewal` / `Takes effect immediately` line from
the subtype. The `Subtype:` line is suppressed for plan changes only; the
subtype is still stored in the `subtype` column and `raw`. Commits `60604e8`
(first cut, Next plan line) and `f5b7479` (final form). Every other
notification type renders exactly as before.

## 2026-10-28: bigiron → dgrhub

> **Author:** Claude Code (coder) · **Date:** 2026-10-28 · **Status:** decided-by-user (Charlie: "bigiron has been decomissioned. dgrhub replaced it.")

bigiron is gone. `agent-bridge` and `ccq` now live on dgrhub (I checked: `/usr/local/bin/agent-bridge`, and `ccq` answers there). The current docs and comments, plus the console's BUSY message, now say dgrhub. Older entries above still say bigiron because that is where things ran at the time. The bridge URL (`bridge.dgrlabs.co`) never named the host, so nothing in config changed.

Same day: On This Day (`co.dgrlabs.OnThisDay`) and Bounce (`co.dgrlabs.bounce`) got display names and codes (OTD, BNC). The analytics import pulls every app in App Store Connect, so both were already in `app_sessions`, and On This Day was showing its raw bundle ID on ACTIVE DEVICES. Revenue wiring for them is still shelved (Charlie, 2026-09-15).

## 2026-10-28: Bounce on ACTIVE DEVICES and CUSTOMER BASE

> **Author:** Claude Code (coder) · **Date:** 2026-10-28 · **Status:** decided-by-user (Charlie chose "1a 2a" from the options I offered; this reopens the 2026-09-15 "forget about bounce")

- **ACTIVE DEVICES rule loosened for every app (1a).** An app now shows if it has telemetry, a daily row in the last 30 days, *or* the newest weekly or monthly row Apple could have published yet (month before last until the 5th, then last month; a week whose Monday is within 21 days). Bounce has only a September MONTHLY row (6 devices) because it's under Apple's five-user daily floor, and the old daily-only rule hid it. Stale months still stay off, which was the point of the 2026-08-25 rule.
- **Bounce revenue from `sales` (2a).** `PAID_APP_TYPES` (`'1','1F','1T','F1'`) joins the `rates` and `unlocks` queries, so Bounce gets a CUSTOMER BASE card as owners (22 through 2026-10-27's report: $69.42 gross, $55.43 net) and its rows count toward the proceeds rate. The list price comes from the newest USD sale. It is still not in the headline revenue figure or the per-app bars, which read only notifications, and Apple sends none for paid apps.
- **SKU map.** `co.dgrlabs.bounce` and `co.dgrlabs.onthisday` now map to bundle ids. I reran the import with `--force` from 2026-09-09 so the old NULL rows got them; no NULL `bundle_id` remains in `sales`.

## 2026-10-28: Countdowns and Flip Flap off ACTIVE DEVICES

> **Author:** Claude Code (coder) · **Date:** 2026-10-28 · **Status:** decided-by-user (Charlie: "I'd rather not have Countdowns and Flip Flap on ACTIVE DEVICES")

The widened rule above brought Bezelbub, Countdowns, and Flip Flap onto the panel via their September monthly rows. Charlie kept Bezelbub and dropped the other two. `USAGE_EXCLUDE` in `public/app.js` holds them off the panel; their `app_sessions` rows are untouched.

## 2026-11-23: sales import retries unpublished recent days

> **Author:** Claude Code (coder) · **Date:** 2026-11-23 · **Status:** proposed-by-agent (leo directive)

I changed `scripts/sales-import.mjs` so a 404 for a day within 3 days of yesterday is not recorded as an empty day; the next run fetches it again. Older 404s still record as empty. The November 14 and 15 gap itself was a network "fetch failed", not this bug; the November 23 10:00 run filled both, and the log shows data through November 22.

## 2026-11-24: missing KZT and TZS exchange rates (applied; confirmed 2026-11-25)

> **Author:** Claude Code (cha-ching, leo dispatch) · **Date:** 2026-11-24 · **Status:** proposed-by-agent (leo directive; Charlie chose to have it prepared, "a"). The rates are my pick and the write is unrun; Charlie runs it.

`fx_rates` has no row for Kazakhstani tenge (KZT) or Tanzanian shilling (TZS), so a 2026-11-15 Overflight monthly sale in Kazakhstan (2,190.95 KZT) and an older TZS sale drop out of every USD figure (the queries join `fx_rates`).

Source and date: open.er-api.com (ExchangeRate-API's free daily mid-market feed), snapshot of 2026-11-24 00:02 UTC: 1 USD = 454.80 KZT and 2,666.58 TZS. I checked that the same feed matches the existing static rows closely (EUR 1.092 against our 1.09, JPY 0.00629 against 0.0064, KES 0.00769 against 0.0077), so it is on the same basis as the mid-2026 table. Two significant figures, like the other rows: KZT 0.0022, TZS 0.000375. Together these move the one KZT sale by about $4.82.

Charlie runs this from the repo directory (a write, so not mine to run; `schema.sql` is also updated so a fresh database gets the rows):

```
npx wrangler d1 execute cha-ching --remote --command "INSERT OR REPLACE INTO fx_rates (currency, usd_rate) VALUES ('KZT', 0.0022), ('TZS', 0.000375)"
```

Afterwards, `ccq "SELECT * FROM fx_rates WHERE currency IN ('KZT','TZS')"` should return both rows, and the missing-rate query in `docs/analyst.md` should come back empty.

2026-11-25: confirmed in production. `fx_rates` holds KZT 0.0022 and TZS 0.000375, and the missing-rate query returns no rows. The write was run sometime after this entry; this session did not run it.
> **Author:** Claude Code (cha-ching) · **Date:** 2026-11-25 · **Status:** proposed-by-agent (verified via ccq)

## 2026-11-26: import failures retry before they post

The 10:15 MT analytics run posted a failure to #leo for a one-off DNS error that cleared within minutes. Charlie's rule: "don't report transient errors". `scripts/dgrhub-import.sh` now reruns a failed importer after 2 minutes and again after 10, logs each failed attempt, and posts to #leo only if all three fail. I checked that both importers skip what they already hold unless `--force` is passed, so a rerun is safe. I checked the script with `bash -n` only; the retry loop itself was not run (the unattended guard blocked a stubbed test), so the next scheduled run is its first real test.
> **Author:** Claude Code (cha-ching) · **Date:** 2026-11-26 · **Status:** decided-by-user (the rule); proposed-by-agent (2 and 10 minute delays)

## 2026-11-30: Bezelbub sessions, fiscal November proceeds, Overflight paying count

**Bezelbub `app_sessions`.** Not ours. The importer asks for every granularity and the import log shows Bezelbub's newest instances (weekly processed 2026-10-30, monthly 2026-11-05) were imported in full. Bezelbub's whole audience is 5 to 10 devices (monthly 8, 9, 10 for Aug, Sep, Oct; weekly rows exist only for the weeks it reached 5). Apple publishes a period only at 5 or more contributing users, so no weekly row after 2026-10-19 means under threshold. The November monthly row arrives around 2026-12-05. No code change.

**Fiscal November proceeds (2026-11-01 to 11-28, all days imported).** Method: `SUM(units * proceeds_per_unit * usd_rate)` over money rows (`IA%` rows plus paid-app purchases), joining `fx_rates` on `proceeds_currency`; no row lacked a rate. Overflight $1,127.38 (116 units), CD Wally $73.06 (5), Bounce $64.88 (26); total $1,265.32. Estimate: FX rates are static and approximate. The same method over 11-01 to 11-22 gives $990.04, close to cyclops's $985.22.

**Overflight paying count.** Applying the manual's standing rule now gives 190 paying (35 monthly, 155 yearly; 45 of them have auto-renew off), 6 trialing, and 57 lifetime owners. 190 is the same rule `/api/stats` uses (`src/index.js`, the subscriber base block), so the dashboard's paying figure is 190. The 177 of 2026-11-23 was the same count a week earlier; the 13-subscriber rise is new starts and renewals landing in the week, not a change of definition. I did not rebuild the 11-23 figure from history.
> **Author:** Claude Code (cha-ching) · **Date:** 2026-11-30 · **Status:** proposed-by-agent

## 2026-12-14: why the fiscal-November estimate ran $138 above Apple's report

> **Author:** Claude Code (cha-ching, leo-directed session) · **Date:** 2026-12-14 · **Status:** proposed-by-agent (findings from Apple's FINANCE_DETAIL 2027-02 report, pulled read-only with the cyclops script and the Finance-role key; nothing written to any database)

- Method was not wrong. `sales` counts a sale on its transaction day; Apple's Finance report counts it in the fiscal month it settles in. Overflight lifetime unlocks match to the cent ($475.92 both, 8 units). The gap is Overflight yearly renewals: `sales` has 31 paid units in 11-01 to 11-28, Apple's report has 23 (about $135 of the $140), plus about $5.50 of monthly. Yearly renewals sold in the last week settled after 11-28 and belong to fiscal December; the same method matched cyclops's total to within $5 through 11-22 ($990.04 against $985.22).
- Bounce is $2.34 to $2.50 apart for the same reason in both directions: Apple's report holds sales from 10-28 to 10-31 (settled in November) and lacks the last few days of November.
- No fix to the estimate. The deferred amount is not lost; fiscal December's payout will be higher by about the same. The earlier note's Overflight 116 units included free trials, so it is not comparable to Apple's 63 priced units.
- Lifetime owners: one definition now, in `docs/analyst.md`. 61 owners, 53 paid, 8 comped (`lifetime-free`). The 59 quoted last week is not reproducible from a clean definition; the dashboard has always counted owners as all grants.
