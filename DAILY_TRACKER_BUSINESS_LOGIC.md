# Daily Tracker — Business Logic of the Visuals

For the commercial leadership presentation.

Report: **Daily Tracker** in Clickless.
Branch checked: `revenue-outlook`.
Written 2026-10-16 by reading the live code.

**Companion file:** `SALES_LEADERSHIP_KPI_CARDS_BUSINESS_LOGIC.md` in this folder
covers the Sales Leadership report. Several Daily Tracker columns are the **same
figures** as Sales Leadership cards, so that file is the reference for those.

**How to read this file.** Each visual has: what it is, the formula, a worked
example, the rules, the conditions, and whether the SQL matches the code.

**Visuals covered:**

1. Forecast tab — Actual Revenue, month columns and quarter subtotals
2. Forecast tab — Profit and Cost
3. Forecast and YoY tabs — region roll-up (emails to DSP user ids)
4. Big 6 tab — revenue by month per agency holding group

---

# Visual 1 — Forecast tab: Actual Revenue (months + quarter subtotals)

**What it is:** one row per team lead / region. Revenue split into month columns,
with a subtotal column at the end of each quarter.

**Formula:** gross RM per BDM per month. **Quarter subtotal = its months added up,
in the browser.**

## Example

| Row | Oct | Nov | Dec | **Q4** |
| --- | --- | --- | --- | --- |
| Rashid | 92,000 | 70,000 | 40,000 | **202,000** |
| Asmae | 50,000 | 45,000 | 30,000 | **125,000** |

**Q4 = 92,000 + 70,000 + 40,000 = 202,000.** Nothing new is queried — the months
are just added.

**Success % = Actual Revenue / Target**, worked out in the browser.

## The big difference from Sales Leadership

**This is NOT the same as Sales Leadership's Delivered Revenue.**

| | Daily Tracker · Actual Revenue | Sales Leadership · Delivered Revenue |
| --- | --- | --- |
| Discount (D1) | **left in** (gross) | **taken off** (net) |
| Today | **included** | **excluded** — stops at yesterday |

**So this number will always read HIGHER.** Both are correct.

## The 3 rules

**1. Quarter subtotals are summed client-side**, never re-queried. The code says
asking the API again "would introduce a second path".

**2. Blank means "could not resolve this person", not zero revenue.** A row with
**no** month in the quarter shows **blank**, not 0.

**3. Three columns are deliberately missing** — Pending, Attainment % and
Forecasted Revenue. The business has not defined them, so the API sends nothing
rather than guessing.

## What else this tab reads (all from Sales Leadership)

| Column | Source |
| --- | --- |
| Booked Revenue | Card 3, unchanged |
| WTGL | the Sales Leadership WTGL card, by period |
| Target | the targets CSV |
| Daily ledger | Daily Spend (Sales Leadership Visual 16) |
| Profit / Cost | `metric_p2`, DSP only — see Visual 2 |

## KNOWN ISSUE — the WFS column is wrong

**Confirmed with Saugata: the Sales Leadership definition is the correct one.**
This tab reads WFS from `getPipelineSummary`, which differs in five ways, all of
which make the number too big:

| | Sales Leadership WFS (correct) | Daily Tracker WFS |
| --- | --- | --- |
| Weight | **90%** | **100%** — no weight |
| Date window | close date → campaign length | **none at all** — whole open pipeline |
| Platform | DSP or blank only | **no filter** — DOOH, EMP, CTV, Meta all in |
| House accounts | 10217, 4754 removed | **not removed** |
| Deal already in Booked | excluded | **included** — double counted |

**Three consequences:**

1. The number is **inflated**.
2. It **ignores the period** — pick Q4 or pick October, WFS does not change.
3. It **double-counts against Booked** — a deal whose IO is already Live sits in
   both columns on the same row.

**The fix:** `DailyTrackerForecastService` already calls `getPipelineOutlook` for
WTGL. **WFS comes out of that same call.** Reading WFS from there instead of
`getPipelineSummary` would make the column period-aware and stop the double count.

**Status: not yet fixed. Decision pending.**

## Conditions

- Gross `sum(metric_rm)` per month — discount not taken off, today included
- **DSP only** (EMP and DOOH removed from revenue on 24 Sep 2026)
- Campaign must have a current owner; house accounts 10217 and 4754 removed
- Profit and Cost are **DSP only** too, so all three read the same measure

## SQL match: yes

Matches `CommercialRevenueService.getRevenueSummary`. Every figure on this tab is
**delegated** to the service that owns its definition — the code is explicit that
nothing is re-derived here, so the two boards cannot drift apart.

---

# Visual 2 — Forecast tab: Profit and Cost

**What it is:** two columns per row — how much we kept, and what it cost us.

**Formula:**

```
Profit = P2
Cost   = (RM - D1) - Profit
```

## Example

**One BDM, Q4 2026:**

| | Amount |
| --- | --- |
| RM (gross spend) | 100,000 |
| D1 (discount) | 8,000 |
| P2 (profit) | 30,000 |

```
Profit = 30,000
Cost   = (100,000 - 8,000) - 30,000 = 62,000
```

## Profit + Cost does NOT equal Actual Revenue

```
Profit + Cost     = 30,000 + 62,000 =  92,000
Actual Revenue    =                   100,000
                                      --------
The gap                            =    8,000   <- this is D1, the discount
```

**Why:** Actual Revenue is **gross** (RM). Profit and Cost are built on **net**
(RM - D1).

**The gap is always exactly the discount.**

**What to say if asked:** *"Profit and Cost are measured after the discount. Actual
Revenue is before it. The difference is the discount."*

## The 2 rules

**1. DSP only.** The owner asked for EMP and DOOH profit to stay empty
(23 Sep 2026). Actual Revenue became DSP-only on 24 Sep 2026, so all three columns
now read the same measure.

**2. Cost is a leftover, not a measured number.** It is whatever is left after
taking profit out of net revenue. There is no cost column in the warehouse.

## Conditions

- Per BDM **per day**, then added up for the column
- Profit = `sum(metric_p2)`
- Cost = `(sum(metric_rm) - sum(metric_d1)) - Profit`
- DSP only; house accounts 10217 and 4754 removed; must have a current owner
- The maths is done in `costBasis.ts`, not in SQL — the query only returns the three
  raw numbers

## SQL match: yes

The query matches. It returns `dsp_revenue`, `discount` and `profit` per day, and
`costOf()` in `costBasis.ts` lines 139–141 does the subtraction:

```
return basis.dspRevenue - basis.discount - basis.profit;
```

This is the PowerBI DAX formula.

---

# Visual 3 — Region roll-up (Forecast and YoY tabs)

**What it is:** not a chart. It is the **bridge** that lets both tabs group numbers
by region.

**Formula:** take every leader and member **email** from the app, look each one up
in the DSP, get back a **DSP user id**.

## The problem it solves

Two systems, and they do not share a key:

| | Knows | Keyed by |
| --- | --- | --- |
| **App database** | Who is in which region | **email** |
| **ClickHouse (DSP)** | Who earned what revenue | **sales id** |

**Email is the only thing both have.** So the app collects the emails, and this
query turns them into ids.

```
App:         MENA region -> rashid@eskimi.com, asmae@eskimi.com
                               |  this query
DSP:                        id 4821,  id 5107
                               |
Revenue:                    50,000 + 30,000 = MENA 80,000
```

## Example

**MENA region** — 1 leader, 2 members:

| Email (from the app) | DSP id found |
| --- | --- |
| rashid@eskimi.com | 4821 |
| asmae@eskimi.com | 5107 |
| cyrus@eskimi.com | **not found** |

**MENA's revenue** = revenue of id 4821 + id 5107.

**Cyrus contributes nothing** — his email is not in the DSP, so he has no id, so his
revenue cannot be attached to the region.

## The 2 rules

**1. The match is on email, lowercased.** `Rashid@Eskimi.com` and
`rashid@eskimi.com` are the same person. A **typo** in either system breaks the link
silently.

**2. No DSP id = invisible in region views.** The person is in the region in the
app, but has no revenue attached. Not an error, just a gap.

## Conditions

- Emails come from the **app database**, not ClickHouse
- Matched on **lowercased email** against `dim_users`
- Covers **every leader and member** in scope
- An email with no DSP match is simply dropped
- **The YoY tab's revenue** is Sales Leadership's platform revenue query, run **once
  per quarter per year** shown, reading **gross** `dsp_revenue`

## SQL match: yes

Matches `CommercialIdentityService`. Same lookup, same `lower(email)` match — the
service does it one email at a time, this does a batch.

---

# Visual 4 — Big 6 tab: revenue by month per holding group

**What it is:** revenue split two ways at once — **by month** and **by which agency
group the client belongs to**.

**Formula:** gross RM per month per business model.

**The groups:** Publicis, WPP, OMG, IPG, Dentsu, Havas, Independent, Direct Client,
Other — plus **Unclassified** for anyone without a label.

## Example

| Month | WPP | Publicis | OMG | Independent | Direct Client | Unclassified |
| --- | --- | --- | --- | --- | --- | --- |
| Aug 2026 | 80,000 | 60,000 | 40,000 | 30,000 | 20,000 | 15,000 |
| Sep 2026 | 75,000 | 65,000 | 38,000 | 28,000 | 22,000 | 12,000 |
| Oct 2026 | 40,000 | 30,000 | 20,000 | 15,000 | 10,000 | 8,000 |

**What this shows:** WPP is slipping (80k -> 75k -> 40k), Publicis is holding.
October is low across the board because the month is not finished.

## The 2 rules

**1. One label per company, picked by MOST RECENT use** — not by biggest revenue. A
client that moved from WPP to Publicis is filed under **Publicis**.

Measured 31 Aug 2026: picking by revenue left **77 of 1,162 companies** under a
stale label — about **$6.1m**.

**2. The label is read over a 24-month lookback.** Blank and `Unknown` labels are
ignored. A company with nothing usable shows as **Unclassified**.

## How this differs from the Sales Leadership version

| | Sales Leadership · Visual 24 | **Daily Tracker · Big 6 tab** |
| --- | --- | --- |
| Split by | group only | group **and month** |
| Period | the page period | **2024-2026**, three years |
| Shows | share percentages | **raw revenue** per month |

Same grouping logic. This one adds the **time dimension**, so a group rising or
falling over three years is visible.

## Conditions

- Gross `sum(metric_rm)` — discount not taken off
- Grouped by **month** and **business model**
- House accounts 10217 and 4754 removed; must have an owner
- Label taken over a **24-month** lookback; blank and `Unknown` ignored
- No label -> **Unclassified**
- Sorted by month, then by revenue within the month

## SQL match: yes

Matches `DailyTrackerBig6Service`. It is the same per-company category query used by
the Sales Leadership holding-group card, with `toStartOfMonth(g.date)` added to
split it by month.
