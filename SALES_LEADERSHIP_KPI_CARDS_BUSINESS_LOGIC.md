# Sales Leadership — Business Logic of the KPI Cards

For the commercial leadership presentation.

Report: **Sales Leadership** in Clickless.
Branch checked: `revenue-outlook`.
Written 2026-10-14 by reading the live code, not from memory.

**How to read this file.** Every card has three parts: the formula in plain words,
whether the SQL script matches the code, and the short list of conditions. Then a
worked example with real numbers.

**The example numbers in Cards 2 to 5 follow one story**, so you can see how the
cards join together. Today in that story is **14 October 2026** and the period is
**Q4 2026 (1 Oct 2026 – 31 Dec 2026)**.

**The 10 cards, in order:**

1. Sales $
2. Delivered Revenue
3. Booked Revenue
4. Total Revenue
5. Success Rate
6. WFS
7. WTGL
8. Pro-rated Pipeline
9. Potential Revenue
10. Pending

**Charts and visuals, numbered on from the cards:**

11. Total Revenue vs Target (the gauge)
12. M1 · Gross Margin
13. Budget Allocation
14. Target vs Revenue
15. Over/Under Achievement (waterfall)
16. Daily Spend
17. Revenue Year over Year (weekly)
18.–21. Activity cards: Meetings, First Meetings, Calls, Video Calls
22. Revenue by BDM
23. Revenue by Account
24. Revenue by Agency Holding Group

---

# Card 1 — Sales $

## Business formula

> **Sales = sum of ( Deal Value ÷ USD Rate )** for every deal marked **Won**,
> where the **Won Date** falls inside the period.
>
> The card also shows **Deals Won** = how many such deals there are.

| Term | Field | Table |
| --- | --- | --- |
| Deal Value | `d.value` | `bronze_pipedrive_deals` |
| USD Rate | `lr.rate` (latest rate for the deal's currency) | `fact_daily_currency_rates` + `dim_currencies` |
| Won Date | `d.won_time` | `bronze_pipedrive_deals` |
| Owner (BDM) | `bp.name`, `bp.dsp_user_id` | `dim_bi_pipedrive_users` |

**One line:** Sales = the full value of everything the team closed in this period.

## SQL match — yes, it matches

The script is the query the report runs. Checked against
`CommercialLeadershipRevenueService.ts` lines 565–585. The two shared pieces also
match exactly:

- `WITH latest_rates AS (...)` is the shared `USD_RATE_CTE`.
- `coalesce(d.is_archived, false) = false` is the shared `NOT_ARCHIVED_DEAL_SQL`.

The only thing missing from the script is the region/BDM filter, which the server
adds. The script was taken for all regions, so that is expected. This is true for
every card below, so it is not repeated.

## Conditions

- Deal status is **won**
- Won date is inside the period — start day counts, end day does not
- Deal is **not archived** and **not deleted**
- Value changed to USD using the **latest** rate; unknown currency uses rate 1
- Deal must have an owner found in the user table
- A BDM whose deals add up to exactly **0** is dropped
- **No platform filter** — DSP, DOOH, EMP, CTV, Reach Universe, Meta and blank all count
- **House/test accounts are NOT removed here** (10217 and 4754 are included)

## Example

**Period: Q4 2026 (1 Oct – 31 Dec 2026)**

Three deals belong to one BDM, Rashid:

| Deal | Status | Won date | Value | Currency | Rate |
| --- | --- | --- | --- | --- | --- |
| Alpha Bank | Won | 15 Nov 2026 | 5,500,000 BDT | BDT | 110 |
| Beta Telecom | Won | 2 Dec 2026 | 30,000 USD | USD | 1 |
| Gamma Foods | Open | — | 80,000 USD | USD | 1 |

**Step 1 — change each won deal to USD**

```
Alpha Bank  : 5,500,000 ÷ 110 = 50,000 USD
Beta Telecom:    30,000 ÷ 1   = 30,000 USD
```

**Step 2 — leave out the deal that is not won**

Gamma Foods is still open, so it does not count here.

**Step 3 — add them up**

```
Sales      = 50,000 + 30,000 = 80,000 USD
Deals Won  = 2
```

### The important twist

The Alpha Bank campaign does not run until **February 2027**. It does not matter.
The deal was **won** on 15 November, so **all 50,000 USD counts in Q4 2026**.

Campaign dates are ignored by this card. This is why Sales jumps up and down from
month to month.

## Be ready for these questions

**"Why does Sales move up and down so much?"**
Because a big deal lands fully in the month it was signed, even if the work runs
much later. This was decided by the business owner. It is not a mistake.

**"Why does Sales not match Revenue?"**
They measure two different things on purpose. Sales = what we **closed**.
Revenue = what we **delivered**. They are not meant to match.

---

# Card 2 — Delivered Revenue

## Business formula

> **Delivered Revenue = sum of Gross Spend (RM) − sum of Discount (D1)**
>
> counted only for days from the start of the period **up to the end of yesterday**.

| Term | Field | Table |
| --- | --- | --- |
| RM — gross delivered spend | `g.metric_rm` | `gold_general_data_summary` |
| D1 — discount | `g.metric_d1` | `gold_general_data_summary` |
| Delivery date | `g.date` | `gold_general_data_summary` |
| Owner (BDM) | `cdim.sales_id`, `cdim.sales_name` | worked out, see conditions |

**One line:** Delivered Revenue = the work that has already run, after taking the
discount off, up to the end of yesterday.

## SQL match — yes, it matches

Checked against `CommercialLeadershipRevenueService.ts` lines 104–118.

- The long `WITH ... current_campaign_dimensions` block is `CURRENT_CAMPAIGN_DIMENSIONS_CTES`.
- `(sumIf(g.metric_rm, g.date < today()) - sumIf(g.metric_d1, g.date < today()))`
  is the shared helper `deliveredRevenueSumIf`.
- `NOT IN (10217,4754)` is the shared list `EXCLUDED_SALES_IDS`.

**One detail worth saying out loud:** the rule `g.date < today()` is put on **both**
sides of the minus. If the discount for the whole period were taken off only part
of the spend, the number would come out too low. The code does this on purpose.

## Conditions

- Delivery date is inside the period **and before today** — it stops at end of yesterday
- Discount is taken off: **RM minus D1**
- The campaign must have a **current owner** — owner id is not 0 and the name is not blank
- House/test accounts **are removed**: 10217 ("Eskimi (sales)") and 4754 ("demo_awc_test")
- Owner is worked out in this order: **IO → IO aggregator → advertiser's dedicated sales manager → campaign owner**
- **DSP only** — no Pipedrive, no EMP, no DOOH
- Already in USD, so no currency change is needed

## Example

**Period: Q4 2026. Today is 14 October 2026.**

The DSP recorded this for one BDM:

| Days | Gross spend (RM) | Discount (D1) |
| --- | --- | --- |
| 1 Oct – 13 Oct (finished days) | 100,000 | 8,000 |
| 14 Oct (today, still running) | 6,000 | 400 |

**Step 1 — keep only the finished days**

Today is still running, so it is left out.

```
Use 1 Oct – 13 Oct only.
```

**Step 2 — take the discount off**

```
Delivered Revenue = 100,000 − 8,000 = 92,000 USD
```

**What is NOT in this number**

- Today's 6,000 — it is counted in the Booked Revenue card instead
- Any house/test account spend
- Any campaign with no owner

### A note you may be asked about

Another report may show **100,000** for the same days. That report shows **gross**
spend, without the discount. This card is the only one that takes the discount off.
Both numbers are correct. They answer different questions.

## Be ready for these questions

**"Why is today missing?"**
On purpose. Today is counted inside Booked Revenue. This keeps one day from being
counted twice when we add Delivered + Booked.

**"Why is this lower than the revenue on other boards?"**
This is the only card that takes the discount off. Other boards show gross.

---

# Card 3 — Booked Revenue

## Business formula

> For every **Live** or **Pending** IO:
>
> **Remaining Budget = IO Amount − Spent to Yesterday**
>
> **Booked = Remaining Budget ÷ Days Left in the IO × Days Left inside the period**
>
> Card total = all those amounts added together.

| Term | Field or rule | Table |
| --- | --- | --- |
| IO Amount | `fia.io_amount_usd` | `fact_io_aggregator` |
| Spent to Yesterday | `SUM(metric_rm)` for days before today, **gross** | `gold_general_data_summary` |
| Flight start | first line-item date, else earliest campaign start | `dim_io` / `fact_io_aggregator` |
| Flight end | the **later** of IO deadline and last campaign end | `fact_io_aggregator` |

**One line:** Booked = money on signed IOs that has not been spent yet, shared out
evenly over the days still left to run.

## SQL match — yes, it matches

Checked against `CommercialBookedRevenueService.ts` lines 88–108. Each shared piece
matches:

| In the script | Name in the code |
| --- | --- |
| `(fia.io_amount_usd - coalesce(gds.spent_to_yesterday, 0))` | `BOOKED_REMAINING_SQL` |
| the `dateDiff(...) + 1` divider | `BOOKED_DAYS_LEFT_SQL` |
| the `arrayMin(arrayFilter(... date_from_row ...))` block | `BOOKED_IO_START_SQL` |
| `GREATEST(coalesce(io_deadline, ...), ...)` | `BOOKED_IO_END_SQL` |
| the four WHERE lines after the status filter | `bookedIoInWindowSql` |
| the `gds` sub-query | `BOOKED_SPENT_TO_YESTERDAY_JOIN` |

**One wording fix:** "days left in the IO" means days from **the later of today and
the flight start** up to the flight end, counting both end days.

## Conditions

- IO status is **Live or Pending** only
- The IO still has money left — amount is more than spent to yesterday
- The flight **ends today or later**, starts before the period ends, and start is not after end
- IO number is **1000 or more** — test IOs are removed
- **Today counts as a full day** still to run
- Spent to yesterday is **gross** — the discount is **not** taken off here
- Owner is the **current** IO sales manager, falling back to the recorded sales person
- The money is shared out **evenly per day** — no delivery curve

## Example

**Period: Q4 2026. Today is 14 October 2026.**

One IO belonging to a BDM:

| Thing | Value |
| --- | --- |
| IO number | 48215 (so it is above 1000) |
| Status | Live |
| IO amount | 300,000 USD |
| Spent up to 13 Oct (gross) | 80,000 USD |
| Flight start | 1 Sep 2026 |
| Flight end | 31 Jan 2027 |

**Step 1 — how much money is left**

```
300,000 − 80,000 = 220,000 USD
```

**Step 2 — how many days are left in the flight**

The flight started in September, but we count from **today**.

```
14 Oct → 31 Jan = 110 days
```

**Step 3 — money per day**

```
220,000 ÷ 110 = 2,000 USD per day
```

**Step 4 — how many of those days fall inside Q4**

Q4 ends on 31 December, but the flight runs to 31 January.

```
14 Oct → 31 Dec = 79 days
```

**Step 5 — the answer**

```
Booked for Q4 = 2,000 × 79 = 158,000 USD
```

The other 31 days (1 Jan – 31 Jan) are worth 62,000 USD and will show in Q1 2027.

### When this IO would show nothing

- Status is **Not live**, **Paused**, **Rotten** or **Canceled** → not counted
- Already spent 300,000 or more → nothing left, so not counted
- Flight finished before today → not counted
- IO number below 1000 → treated as a test IO

## Be ready for these questions

**"Why spread it evenly? Real campaigns do not deliver flat."**
True. This is a simple forecast of money left, not a model of how delivery happens.

**"Why is the flight end the later of deadline and last campaign end?"**
Because deadlines are often not updated when a campaign is extended. On
23 Sep 2026, 13 IOs were past their deadline but had still spent 14,029 USD since
then. Using the deadline alone, they would have booked **nothing**.

---

# Card 4 — Total Revenue

## Business formula

> **Total Revenue = Delivered Revenue + Booked Revenue**

That is the whole formula. Two numbers added together.

| Part | What it means |
| --- | --- |
| Delivered Revenue | Money that already ran, to end of yesterday (Card 2) |
| Booked Revenue | Money still to run in this period (Card 3) |

**One line:** Total Revenue = money already earned + money we expect to earn this period.

## SQL match — there is no SQL, and one warning

**This card has no SQL of its own.** The adding is done in the browser, in
`frontend/src/features/commercial/sales-leadership/model.ts` line 130:

```
const totalRevenue = sumKnown(deliveredRevenue, totalBookedRevenue);
```

**Warning — the `revenue` script is not this card.** There is a script that returns
a `revenue` column (gross `sum(metric_rm)` for the whole period, today included).
That script does **not** feed this card.

| | That `revenue` script | The Total Revenue card |
| --- | --- | --- |
| Discount (D1) | not taken off | taken off the Delivered part |
| Today | counted | not in Delivered; today comes through Booked |

The two numbers will **not** be equal. Do not put that script on this slide. Point
back to Cards 2 and 3 instead.

## Conditions

- All conditions come from Card 2 and Card 3. This card adds none of its own.
- **No day is counted twice.** Delivered stops at yesterday. Booked starts today.
- If either part has not loaded, the card shows **—**. It never shows a fake zero.

## Example

**Carrying on the same story. Period: Q4 2026. Today is 14 October 2026.**

From Card 2:

```
Delivered Revenue = 92,000 USD   (1 Oct – 13 Oct, after discount)
```

From Card 3:

```
Booked Revenue    = 158,000 USD  (14 Oct – 31 Dec, money left on the IO)
```

**Add them:**

```
Total Revenue = 92,000 + 158,000 = 250,000 USD
```

### Why no day is counted twice

```
|-- Delivered --|-- Booked ----------------------|
1 Oct ....... 13 Oct | 14 Oct ............ 31 Dec
               (yesterday) (today)
```

Delivered stops at yesterday. Booked starts at today. They touch, but never overlap.

## Be ready for these questions

**"Why is Total Revenue slightly high?"**
Delivered takes the discount off. Booked does not. So the discount is missing on
work that has already run. The gap is small and it is known.

**"Does this match other reports?"**
No, and it should not. Other boards show gross revenue including today. This card
is built in a different way on purpose.

---

# Card 5 — Success Rate

## Business formula

> **Success Rate = Delivered Revenue ÷ Target × 100**

Shown as a percent.

| Part | Where it comes from |
| --- | --- |
| Delivered Revenue | Card 2 — money already run, after discount, to end of yesterday |
| Target | The file `backend/data/targets/targets.csv` |

**One line:** Success Rate = how much of our target we have already earned.

## SQL match — there is no SQL

Both points are correct:

- The sum is done in the browser, `model.ts` line 148:
  `const successRatePct = ofTarget(deliveredRevenue);`
- The target does **not** come from ClickHouse. It is read from a **CSV file** —
  `TARGETS_PATH` in `TargetsService.ts` line 62 points to
  `backend/data/targets/targets.csv`.

**One small correction.** The Achievement badge was taken off the card row, but the
same sum is still alive in the code, right next to Success Rate:

```
const achievementPct = ofTarget(totalRevenue);      // Total Revenue ÷ Target
const successRatePct = ofTarget(deliveredRevenue);  // Delivered     ÷ Target
```

`achievementPct` now feeds the **gauge**. So the gauge and this card use
**different** top numbers. That is why the gauge shows a higher percent.

## Conditions

- The top number is **Delivered Revenue only** — Booked is not counted here
- Target comes from the **targets CSV**, not from the warehouse
- If the target is **0 or missing**, the card shows **—**. It never divides by zero.
- If Delivered has not loaded, the card shows **—**
- Same scope rule as every card: a manager sees only their own region

## Example

**Carrying on the same story. Period: Q4 2026. Today is 14 October 2026.**

| Thing | Value |
| --- | --- |
| Delivered Revenue (Card 2) | 92,000 USD |
| Target for Q4, from the CSV | 500,000 USD |

**Work it out:**

```
Success Rate = 92,000 ÷ 500,000 × 100 = 18.4%
```

### The gauge on the same screen shows something different

```
Gauge = Total Revenue ÷ Target
      = 250,000 ÷ 500,000 × 100
      = 50%
```

So on one screen you will see **18.4%** on this card and **50%** on the gauge. Both
are right.

- **18.4%** = how much we have **already earned**
- **50%** = where we will **land** if everything booked delivers

## Be ready for these questions

**"Why is Success Rate so low?"**
Because on 14 October only 13 days of the quarter have run. The number grows every
day. A low number early in the quarter is normal.

**"Why is the gauge higher than this card?"**
The gauge adds Booked Revenue. This card does not. Two different questions.

---

# Card 6 — WFS (Waiting for Signature)

## Business formula

> For each **open** deal sitting in the **Waiting for Signature** stage:
>
> **Deal Amount = Deal Value ÷ USD Rate × 90%**
>
> Then share that amount evenly over the deal's window:
>
> **WFS for this period = Deal Amount ÷ Window Days × Days of the window inside the period**
>
> Card total = all those deals added together.

| Term | Field | Table |
| --- | --- | --- |
| Deal Value | `d.value` | `bronze_pipedrive_deals` |
| USD Rate | `lr.rate` | `fact_daily_currency_rates` |
| Stage | `d.stage_id` | `bronze_pipedrive_deals` |
| Window start | `d.expected_close_date` | `bronze_pipedrive_deals` |
| Window length | campaign length, else **40 days** | `campaign_launch_date`, `campaign_end_date` |

**One line:** WFS = deals waiting for the client to sign. We count 90% of them,
shared out over the days the campaign will run.

## SQL match — yes, it matches

Important: **the SQL only pulls the deals. It does no maths.** No 90%, no sharing
out, no dates. All of that is done in TypeScript, on the server, in
`backend/src/services/commercialLeadership/pipelineOutlook.ts`.

Every rule was checked:

| Rule | Where it lives in the code | Match |
| --- | --- | --- |
| 90% weight | `'Waiting Signature': 0.9` (line 71) | yes |
| Share from close date over campaign length, else 40 days | lines 135, 279–280 | yes |
| 0 once the close date has passed | treatment `close-date-passed` | yes |
| 0 if the IO is Live or Pending | `BOOKED_IO_STATUSES = ['Live', 'Pending']` (line 77) | yes |
| DSP or blank platform only | `IN ('','2195','2195.0')` in the SQL | yes |
| House accounts removed | `NOT IN (10217,4754)` in the SQL | yes |

## Conditions

- Deal is **open** — not won, not lost, not deleted, not archived
- Deal is in the **Waiting for Signature** stage
- Only **90%** of the value is counted
- Platform is **DSP or blank**. DOOH, EMP, CTV and Meta deals are out.
- House accounts **10217 and 4754** are out; the deal must have an owner
- Deal value changed to USD at the **latest** rate
- The window starts at the **expected close date** and runs for the campaign length,
  or **40 days** if the campaign dates are missing or wrong
- **0 if the close date has already passed** — the deal has slipped
- **0 if the deal's IO is Live or Pending** — that money is already in Booked, and
  counting it twice would be wrong

## Example

**Period: Q4 2026 (1 Oct – 31 Dec 2026)**

The deal:

| Thing | Value |
| --- | --- |
| Deal name | Acme Winter Push |
| Stage | Waiting for Signature |
| Status | Open |
| Platform | DSP |
| Deal value | 13,200,000 BDT |
| Latest BDT rate | 110 |
| Expected close date | 1 Dec 2026 |
| Campaign dates | 1 Dec 2026 → 29 Jan 2027 |
| Its IO status | No IO yet |

**Step 1 — change to USD**

```
13,200,000 ÷ 110 = 120,000 USD
```

**Step 2 — take 90%**

The client has not signed yet, so we hold back 10%.

```
120,000 × 0.90 = 108,000 USD
```

**Step 3 — find the window**

The campaign dates are filled in, so we use them.

```
1 Dec 2026 → 29 Jan 2027 = 60 days
```

If the campaign dates were missing, we would use 40 days instead.

**Step 4 — money per day**

```
108,000 ÷ 60 = 1,800 USD per day
```

**Step 5 — count only the days inside Q4**

```
Days in Q4    : 1 Dec → 31 Dec = 31 days
Days in Q1 27 : 1 Jan → 29 Jan = 29 days
```

**Step 6 — the answer**

```
1,800 × 31 = 55,800 USD  →  shows on the Q4 WFS card
1,800 × 29 = 52,200 USD  →  will show in Q1 2027
```

So one deal worth 120,000 USD adds only **55,800 USD** to the Q4 WFS card.

### The same deal in three other situations

**A) The campaign dates were left blank** — a 40-day window is used.

```
108,000 ÷ 40 = 2,700 per day
1 Dec → 31 Dec = 31 days
2,700 × 31 = 83,700 USD
```

**B) The close date was 1 September 2026 (already passed)** — the deal has slipped.

```
WFS = 0
```

The deal still shows in the list, with a zero next to it.

**C) The deal already has a Live IO** — that money is already in Booked Revenue.

```
WFS = 0
```

## Be ready for these questions

**"Why 90%?"**
Because the deal is not signed yet. 10% is held back as risk. This is a business
choice agreed with stakeholders, not a number from the data.

**"Why 40 days?"**
Many deals have no campaign dates filled in. 40 days is the agreed stand-in so the
money still lands somewhere sensible.

**"Why do some WFS deals show zero?"**
Two reasons, both on purpose. Either the close date has passed, or the deal already
has a Live/Pending IO and is counted in Booked instead.

---

# Card 7 — WTGL (Waiting To Go Live)

> **Read this section in order.** It starts with the plain-words explanation, then
> the examples, then the detail. The slide version is at the very end.

---

## Part 1 — WTGL in plain words

**WTGL = a deal the client has already signed, but the ads have not started running
yet.**

Think of it like this:

- The client said **yes**
- The contract is **signed**
- The money is **ours**
- But the ads are **not running yet**

So the card is **not** asking *"will we get this money?"* — we already know the
answer is yes.

The card is only asking **one question**:

> **How much of this money will run inside this quarter?**

That is all. Nothing else.

### Why we count 100%

| | WFS | WTGL |
| --- | --- | --- |
| Client has signed? | **No**, still deciding | **Yes**, already signed |
| Risk the deal dies | Yes | No |
| So we count | **90%** | **100%** |

For WFS we hold back 10%, because the client can still say no.
For WTGL the client **cannot** say no any more. So we count the **full** amount.

---

## Part 2 — Example 1: the simple case

**Today is 15 October 2026. Period is Q4 2026 (1 Oct – 31 Dec).**

A deal called **Star Electronics**:

| Thing | Value |
| --- | --- |
| Signed? | Yes |
| Deal value | **60,000 USD** |
| Started running? | No, not yet |

Now we need to know: **over which days will this run?**

The deal has a work order in our ad system. We call it the **IO**.

| The IO | Value |
| --- | --- |
| IO number | 49110 |
| How long it runs | **60 days** |
| Has it delivered anything yet? | **No, zero** |

So the ads will run for **60 days, starting from today**:

```
15 Oct 2026  →  13 Dec 2026   = 60 days
```

**Share the money over those days:**

```
60,000 USD ÷ 60 days = 1,000 USD per day
```

**How many of those days are inside Q4?**

Q4 ends on 31 December. Our window ends on 13 December. So **all 60 days** are
inside Q4.

```
1,000 × 60 days = 60,000 USD
```

**Answer: this deal adds 60,000 USD to the Q4 WTGL card.**

---

## Part 3 — Example 2: when part of it spills into next year

Same deal, same 60,000 USD. But this time the IO runs for **90 days**, not 60.

```
15 Oct 2026  →  12 Jan 2027   = 90 days
```

**Money per day:**

```
60,000 ÷ 90 = 666.67 USD per day
```

**Now count only the Q4 days:**

```
15 Oct → 31 Dec  =  78 days   (inside Q4)
 1 Jan → 12 Jan  =  12 days   (next year, not Q4)
```

**The answer:**

```
666.67 × 78 days = 52,000 USD   →  shows on the Q4 card
666.67 × 12 days =  8,000 USD   →  will show in Q1 2027
```

**So a 60,000 USD deal only adds 52,000 USD to the Q4 card.** The rest belongs to
next year.

**This is the whole idea of the card.** Everything else is just: *what dates do we
use?*

---

## Part 4 — The only tricky part: which dates?

The deal is signed. But **when will it run?**

We do not ask the deal. **We ask the IO.** The IO is the work order in the ad
system, and it tells us what is really happening.

There are only **three things** the IO can tell us:

### "It is already running"

Then this card shows **0**.

Why? Because running money is already counted in the **Booked Revenue** card. If we
counted it here too, we would count the same money **twice**.

### "It is dead"

The IO was cancelled, or marked as rotten. Then this card shows **0**.

Why? Because it will never run. There is no money coming.

### "It has not started yet"

**This is the real WTGL case.** The money is coming, just not yet. **We count it.**

That is it. Three answers: *running* → 0, *dead* → 0, *not started* → count it.

---

## Part 5 — The six situations, one by one

Deal value is **60,000 USD** in every example below.

### 1. IO is **Live** or **Pending** → **0**

The ads are running right now.

> Already in the Booked Revenue card. Counting it here would be double counting.

### 2. IO is **Rotten** or **Canceled** → **0**

The job is dead.

> It will never run, so there is no money.

### 3. IO is **Not live** or **Paused** → **count it**

This is Example 1 above. The normal case.

> Ready to go, has not started. Use the IO's own length, starting from today.

**A special note here.** Sometimes the IO says it should have started on
**1 October**, but today is **15 October** and it has delivered **nothing**.

We do **not** throw the money away. We move the window forward and run it from
**today**.

Why? Because the money did not disappear — the job just has not been switched on.
Switching it on (or closing it) is the BDM's job.

### 4. IO is **finished**, and the deal was signed **before or during** it → **0**

```
IO ran      : 1 Sep  →  30 Sep   (finished)
Deal signed : 20 Sep              (during the IO)
```

The IO ran and finished. The deal was signed **while that IO was alive**, so the
deal's money was part of **that IO's budget**.

- Whatever ran → already counted in **Delivered Revenue**
- Whatever did not run → leftover from a **closed** job

Either way, **nothing is waiting to go live**. So 0.

### 5. IO is **finished**, and the deal was signed **after** it ended → **count it**

```
IO ended    : 30 Sep
Deal signed : 20 Oct    (after the IO ended)
```

This is the **opposite** of case 4, and it is easy to mix the two up.

The deal was signed on 20 Oct. The IO closed on 30 Sep — **three weeks earlier**.

So this deal was **never part of that old IO**. It is **new business**. It only
shows that old IO number because someone typed it in, or it was copied over.

The real work order for this deal **has not been made yet**. That is exactly what
WTGL means: **signed, but not started**. So we count it.

The IO cannot tell us the dates, because it is over. So we use a simple rule:
**40 days from the signing date**.

```
20 Oct  →  28 Nov   = 40 days
60,000 ÷ 40 = 1,500 per day
All 40 days are inside Q4
1,500 × 40 = 60,000 USD
```

### The simple test for cases 4 and 5

> Was the deal signed **before** the IO closed? → the old IO already covered it → **0**
>
> Was the deal signed **after** the IO closed? → it is new money → **count it**

### 6. There is **no IO at all** → **count it**

Nobody has made the work order yet. So we use the deal's own campaign dates, or
**40 days** if those are empty.

---

## Part 6 — The cap

Sometimes **two or three deals** share **one** IO.

The rule is simple: **together they can never count more money than the IO actually
holds.**

### Example 3 — the cap

Two deals sit on the same IO:

| | Deal 1 | Deal 2 |
| --- | --- | --- |
| Value | 60,000 USD | 60,000 USD |

| The IO | Value |
| --- | --- |
| IO total amount | 100,000 USD |
| Already delivered | 20,000 USD |
| **Money left in the IO** | **80,000 USD** |

The two deals together want:

```
60,000 + 60,000 = 120,000 USD
```

But the IO only has **80,000 USD** left. **We cannot count money that is not
there.**

So we shrink both deals by the same amount:

```
80,000 ÷ 120,000 = 0.667   ← shrink everything to 66.7%
```

```
Deal 1 : 60,000 × 0.667 = 40,000 USD
Deal 2 : 60,000 × 0.667 = 40,000 USD
         Together        = 80,000 USD
```

Now the two deals match exactly what the IO has left. **No made-up money.**

---

## Part 7 — The slide version

**WTGL = deals the client already signed, but the ads have not started yet.**
**We count 100%, because the deal is already signed.**

**Ask the IO (the work order) one question: what is happening?**

| | |
| --- | --- |
| Ads are **running now** (Live / Pending) | → already in Booked → **0** |
| IO is **dead** (Rotten / Canceled) | → will never run → **0** |
| IO is **ready but not started** (Not live / Paused) | → **count it**, over the IO's days, from today |
| IO **already finished**, deal signed **before** it closed | → the old IO covered it → **0** |
| IO **already finished**, deal signed **after** it closed | → new money → **count it**, 40 days from signing |
| **No IO yet** | → **count it**, over the campaign dates, or 40 days |

**Then two final rules:**

| | |
| --- | --- |
| Only days **from today onward** count | yesterday is gone |
| Deals sharing one IO | together, never more than that IO has left |

**The one-line version:**

> **Running already → 0. Dead → 0. Not started → count it.**

---

## Part 8 — The whole card on one page

> **WTGL = signed deals that have not started running yet.**
>
> **1.** Take the full deal value in USD — **100%**, because it is signed.
> **2.** Ask the IO when it will run.
> **3.** Spread the money evenly over those days, **starting from today**.
> **4.** Keep only the days inside this quarter.
> **5.** If deals share an IO, never count more than that IO has left.

**And the three short answers to remember:**

| The IO says | We show |
| --- | --- |
| "Already running" | **0** — it is in Booked |
| "Dead / cancelled" | **0** — it will never run |
| "Not started yet" | **Count it** |

---

## Part 9 — The formula, written out

> For each **open** deal in the **Waiting To Go Live** stage:
>
> **Deal Amount = Deal Value ÷ USD Rate × 100%**
>
> Then share it over a window, but **only count days from today onward**:
>
> **WTGL = Deal Amount ÷ Window Days × Days of that window inside the period (from today)**
>
> Then apply the cap: **deals on the same IO can never add up to more than that IO
> has left.**

| Part | Where it comes from |
| --- | --- |
| Deal Value | `d.value` ÷ latest USD rate |
| Weight | **100%** — the deal is already signed |
| Window | decided by the IO status, see Part 5 |
| Cap | IO amount − what the IO has already delivered |

---

## Part 10 — SQL match: correct, there is no separate SQL

**This card uses the same deal query as WFS (Card 6).** There is no second script.

As with WFS, the SQL only pulls the deals. All the rules live in TypeScript, in
`backend/src/services/commercialLeadership/pipelineOutlook.ts` lines 363–379.

Every rule was checked:

| Rule | Where it lives in the code | Match |
| --- | --- | --- |
| 100% of USD deal value | no weight applied | yes |
| IO Live or Pending → 0 | `BOOKED_IO_STATUSES` | yes |
| IO Rotten or Canceled → 0 | `DEAD_IO_STATUSES` | yes |
| IO Not live or Paused → IO dates, from today | lines 368–371 | yes |
| Finished IO → 0 if close date is within or before it; else close date + 40 days | lines 372–374 | yes |
| No IO → same as WFS | line 375 | yes |
| Deals on one IO capped at what the IO has left | `capFactor`, lines 190–193 | yes |

**One detail worth adding.** For a **Not live / Paused** IO there are two sub-cases,
and they behave differently:

- The IO has delivered **nothing** → its **full length runs from today**, even if
  its dates are already in the past. The reason: closing a dead IO is the BDM's
  job, so the forecast is not punished for it.
- The IO has delivered **something** and its end is ahead → the window is
  **today → IO end**.

---

## Part 11 — Conditions, the full list

- Deal is **open** and in the **Waiting To Go Live** stage
- **100%** of the value counts — nothing is held back, because it is signed
- Only days **from today onward** count. Past days never count.
- It counts the **deal value**, never the IO amount
- Platform is **DSP or blank**; house accounts 10217 and 4754 are out; the deal
  must have an owner
- Deal value is changed to USD at the **latest** rate
- **The window depends on the IO status** — see the table in Part 7
- **The cap:** if several deals sit on one IO, together they can never count more
  than `IO amount − delivered`

---

## Part 12 — Be ready for these questions

**"Why 100% here, but only 90% for WFS?"**
WFS deals are **not signed** — the client can still walk away, so 10% is held back.
WTGL deals **are signed**. The only question left is when they start, not whether
they happen.

**"Why does an IO with past dates still count from today?"**
If an IO was supposed to start in October and has delivered nothing by mid-October,
the money has not gone away — it just has not started. Closing a dead IO is the
BDM's job. So the forecast moves the window forward instead of dropping the money.

**"Why does one deal show less than its value?"**
The cap. Other deals share the same IO, and together they wanted more than the IO
has left.

**"The IO is finished — so the campaign ran, so why is one case 0 and the other
counted?"**
Because of **when the deal was signed**. Signed before the IO closed → that old IO
already covered it → 0. Signed after the IO closed → it is new business that has no
work order yet → count it.

---

# Card 8 — Pro-rated Pipeline

## Part 1 — In plain words

**Pro-rated Pipeline = all the deals that are still being discussed.**

The client has **not** said yes. They have **not** signed. We are still talking.

So, unlike WTGL, this card **is** asking the risky question:

> **Will we even get this money?**

The answer is: *maybe*. So we do **not** count the full amount. We count **only a
part** of it — and how much depends on **how close the client is to saying yes**.

### The weights

| Stage | How close is the client? | We count |
| --- | --- | --- |
| **Opportunity** | Just a chat. Early days. | **20%** |
| **Proposal** | We sent them a price. | **50%** |
| **Negotiation** | They are haggling. Close. | **70%** |

Compare it to the other two cards:

```
Opportunity   20%  <- Pro-rated Pipeline
Proposal      50%  <- Pro-rated Pipeline
Negotiation   70%  <- Pro-rated Pipeline
WFS           90%  <- its own card (Card 6)
WTGL         100%  <- its own card (Card 7)
```

**The closer the client gets to yes, the more we count.** That is the whole idea.

---

## Part 2 — Example

**Today is 15 October 2026. Period is Q4 2026.**

Three deals, **all worth 100,000 USD each**:

| Deal | Stage | Close date | Campaign |
| --- | --- | --- | --- |
| Deal A | Opportunity | 1 Nov 2026 | 1 Nov → 30 Dec (60 days) |
| Deal B | Proposal | 1 Nov 2026 | 1 Nov → 30 Dec (60 days) |
| Deal C | Negotiation | 1 Nov 2026 | 1 Nov → 30 Dec (60 days) |

**Step 1 — apply the weight**

```
Deal A : 100,000 x 20% =  20,000 USD
Deal B : 100,000 x 50% =  50,000 USD
Deal C : 100,000 x 70% =  70,000 USD
```

**Step 2 — spread over the window**

All three have the same window: 60 days, all inside Q4.

```
Deal A :  20,000 / 60 =   333.33/day x 60 days =  20,000 USD
Deal B :  50,000 / 60 =   833.33/day x 60 days =  50,000 USD
Deal C :  70,000 / 60 = 1,166.67/day x 60 days =  70,000 USD
```

**Step 3 — add them up**

```
Pro-rated Pipeline = 20,000 + 50,000 + 70,000 = 140,000 USD
```

**Three deals worth 300,000 USD together contribute only 140,000 USD.** That is the
risk cut doing its job.

### The same three deals if the window spilled over

If the campaign ran **1 Dec → 29 Jan** instead (60 days, but only 31 inside Q4):

```
Deal A :   333.33 x 31 days = 10,333 USD
Deal B :   833.33 x 31 days = 25,833 USD
Deal C : 1,166.67 x 31 days = 36,167 USD
         Q4 total           = 72,333 USD
```

The rest lands in Q1 2027.

---

## Part 3 — When a deal shows zero

Exactly the same two rules as WFS:

| Situation | Result | Why |
| --- | --- | --- |
| The close date has **already passed** | **0** | The deal slipped. It should have closed and did not. |
| The deal's IO is **Live or Pending** | **0** | That money is already in Booked Revenue. |

The deal still shows in the list, with a zero next to it.

---

## Part 4 — SQL match: correct, there is no separate SQL

**This card uses the same deal query as WFS (Card 6).** All the maths is in
TypeScript, in `pipelineOutlook.ts`.

Every rule was checked:

| Rule | Where it lives in the code | Match |
| --- | --- | --- |
| Opportunity 20% | `Opportunity: 0.2` | yes |
| Proposal 50% | `Proposal: 0.5` | yes |
| Negotiation 70% | `Negotiation: 0.7` | yes |
| WFS and WTGL are their own cards | `outlookCardForStage()` sends them elsewhere | yes |
| Same window as WFS | shares `resolveProratingWindow` | yes |
| 0 once the close date has passed | `close-date-passed` | yes |
| 0 if the IO is Live or Pending | `BOOKED_IO_STATUSES` | yes |

**One thing to add.** There is a sixth stage called **`Other`** — the very early
funnel stages. Its weight is **0**, so those deals count **nothing** on any card.

So the full picture is:

```
Other          0%  ->  counted nowhere
Opportunity   20%  ->  Pro-rated Pipeline
Proposal      50%  ->  Pro-rated Pipeline
Negotiation   70%  ->  Pro-rated Pipeline
WFS           90%  ->  its own card
WTGL         100%  ->  its own card
```

---

## Part 5 — The slide version

**Pro-rated Pipeline = deals still being discussed, cut down by how likely they
are.**

| | |
| --- | --- |
| Opportunity | count **20%** |
| Proposal | count **50%** |
| Negotiation | count **70%** |
| Very early stages ("Other") | count **0%** |

**Then:**

| | |
| --- | --- |
| Spread over the campaign days, or **40 days** if no dates | |
| Keep only the days inside this quarter | |
| Close date already passed | → **0** |
| Deal's IO is already Live or Pending | → **0** (it is in Booked) |
| DSP or blank platform only; house accounts out | |

---

## Part 6 — The formula, written out

> For each **open** deal in the Opportunity, Proposal or Negotiation stage:
>
> **Deal Amount = Deal Value ÷ USD Rate × Stage Weight**
>
> **Pro-rated Pipeline = Deal Amount ÷ Window Days × Days of that window inside the period**

| Part | Where it comes from |
| --- | --- |
| Deal Value | `d.value` ÷ latest USD rate |
| Stage Weight | 20% / 50% / 70% by stage |
| Window | expected close date → + campaign length, else 40 days |

---

## Part 7 — Conditions, the full list

- Deal is **open** — not won, not lost, not deleted, not archived
- Deal is in the **Opportunity**, **Proposal** or **Negotiation** stage
- The weight is **20% / 50% / 70%** by stage; `Other` stages count **0**
- Platform is **DSP or blank**; house accounts 10217 and 4754 are out; the deal
  must have an owner
- Deal value is changed to USD at the **latest** rate
- The window starts at the **expected close date** and runs for the campaign
  length, or **40 days** if the campaign dates are missing or wrong
- **0 if the close date has already passed**
- **0 if the deal's IO is Live or Pending** — that money is already in Booked

---

## Part 8 — Be ready for these questions

**"Where do 20, 50 and 70 come from?"**
They are a business judgement about how likely each stage is to close, agreed with
stakeholders. They are not calculated from past win rates.

**"Why is this card so much smaller than the raw pipeline?"**
Because of the weights. A pipeline of 1,000,000 USD sitting mostly at Opportunity
stage contributes only about 200,000 USD here. That is on purpose — it is a
realistic forecast, not a wish list.

**"Why is WFS not in this card?"**
It used to be. WFS and WTGL were pulled out into their own cards, so leadership can
see the near-certain money separately from the uncertain money.

---

# Card 9 — Potential Revenue

## Part 1 — In plain words

**Potential Revenue = everything, added together.**

It is the answer to one question:

> **If everything goes our way, where do we land this quarter?**

It is the **biggest** number on the screen. It adds all five money cards:

```
        Delivered Revenue     <- already ran           (certain)
      + Booked Revenue        <- signed, running       (certain)
      + WTGL                  <- signed, not started   (certain)
      + WFS                   <- waiting for signature (90% counted)
      + Pro-rated Pipeline    <- still talking         (20/50/70% counted)
      ---------------------
      = Potential Revenue
```

**Two parts, very different in nature:**

| | Cards | How sure are we? |
| --- | --- | --- |
| **Money we have** | Delivered + Booked + WTGL | Very sure. Signed or already run. |
| **Money we hope for** | WFS + Pro-rated Pipeline | Not sure. Already cut down for risk. |

---

## Part 2 — Example

**Period: Q4 2026. Today is 15 October 2026. Whole team.**

| Card | Amount | What it is |
| --- | --- | --- |
| Delivered Revenue | **92,000** | already ran, to end of yesterday |
| Booked Revenue | **158,000** | signed IOs, still running |
| WFS | **56,000** | waiting for signature, at 90% |
| WTGL | **80,000** | signed, not started yet |
| Pro-rated Pipeline | **40,000** | still talking, at 20/50/70% |

**Add them all:**

```
  92,000   Delivered
+ 158,000  Booked
+  56,000  WFS
+  80,000  WTGL
+  40,000  Pro-rated Pipeline
---------
= 426,000  Potential Revenue
```

**See how it builds up:**

```
Total Revenue     = 92,000 + 158,000                     = 250,000   (Card 4)
Potential Revenue = 250,000 + 56,000 + 80,000 + 40,000   = 426,000   (Card 9)
```

**So Potential is just Total Revenue, plus the three pipeline cards.**

---

## Part 3 — SQL match: there is no SQL at all

**This card has no SQL.** It is five numbers added in the browser.

In `frontend/src/features/commercial/sales-leadership/model.ts` line 134:

```
const potentialRevenue = sumKnown(totalRevenue, wfs, wtgl, proratedPipeline);
```

And `totalRevenue` is already Delivered + Booked. So the full chain is:

```
Potential = (Delivered + Booked) + WFS + WTGL + Pro-rated Pipeline
```

---

## Part 4 — Conditions

- No conditions of its own. **Every condition comes from Cards 2, 3, 6, 7 and 8.**
- **No money is counted twice.** Each of the five cards already pushes a deal out
  if another card has it. That is why WFS, WTGL and Pipeline all show 0 when the
  deal's IO is Live or Pending — Booked already has it.
- If **any one** of the five has not loaded, the card shows **—**. It never shows a
  part-answer as if it were the whole.

---

## Part 5 — The slide version

> **Potential Revenue = where we land if everything goes our way.**
>
> Delivered + Booked + WFS + WTGL + Pro-rated Pipeline

| | |
| --- | --- |
| Money we **have** | Delivered + Booked + WTGL |
| Money we **hope for** | WFS + Pro-rated Pipeline (already cut for risk) |

---

## Part 6 — Be ready for these questions

**"Is this a promise?"**
No. It is the **best case**. The signed part is solid. The unsigned part is already
cut down — 90% for WFS, 20/50/70% for pipeline — but it is still not money in the
bank.

**"Are we counting the same deal twice?"**
No. If a deal's IO is already Live or Pending, Booked has it, and WFS/WTGL/Pipeline
all show zero for that deal on purpose.

**"Which number should I actually trust?"**
Three different questions, three different cards:

| Question | Card |
| --- | --- |
| What have we **earned so far**? | Delivered Revenue |
| Where will we **probably** land? | Total Revenue |
| Where could we land **at best**? | Potential Revenue |

---

# Card 10 — Pending

## Part 1 — In plain words

**Pending = the gap we still have to fill.**

It answers one question:

> **Even counting everything we have and everything we hope for — how much are we
> still short?**

```
Pending = Target - Potential Revenue
```

**And it never goes below zero.** If we are already above target, Pending shows
**0**, not a minus number.

This is the **last** card, and it is the most honest one. Every other card says
*what we have*. This one says *what is missing*.

---

## Part 2 — Example

**Period: Q4 2026. Today is 15 October 2026. Carrying on the same story.**

| | Amount |
| --- | --- |
| Target (from the targets file) | **500,000** |
| Potential Revenue (Card 9) | **426,000** |

**Work it out:**

```
500,000 - 426,000 = 74,000 USD
```

**Pending = 74,000 USD.**

**What this means in the room:**

> *"Even if every deal we are chasing comes in, we are still 74,000 USD short. We
> need to find new business."*

### The full picture, from the same story

```
Target                          500,000
                                -------
Delivered          92,000  |
Booked            158,000  +--- already have    330,000
WTGL               80,000  |
WFS                56,000  |
Pro-rated Pipeline 40,000  +--- hoping for       96,000
                                -------
Potential Revenue               426,000
Pending                          74,000   <- still to find
```

### When we are already above target

Say the team does better and Potential reaches **540,000**:

```
500,000 - 540,000 = -40,000
```

A minus number makes no sense here, so the card shows:

```
Pending = 0
```

**Zero means: nothing left to find. We are covered.**

---

## Part 3 — SQL match: there is no SQL

**No SQL.** It is worked out in the browser, in
`frontend/src/features/commercial/sales-leadership/model.ts` lines 151–154:

```
const pending = Math.max(0, totalTarget - potentialRevenue);
```

**The Target is not from ClickHouse.** It is read from the file
`backend/data/targets/targets.csv` — the same source as Card 5.

---

## Part 4 — Conditions

- **Never below zero.** Above target shows 0, not a minus.
- Target comes from the **targets CSV**, not the warehouse
- If the target is **0 or missing**, the card shows **—**
- If Potential Revenue has not loaded, the card shows **—**
- All of Potential's conditions apply, since Potential is one of the two inputs

---

## Part 5 — The slide version

> **Pending = Target − Potential Revenue**
>
> *How much is still to be found, even counting everything we hope for.*

| | |
| --- | --- |
| Pending is **big** | We need new business. Chasing current deals is not enough. |
| Pending is **small** | We are close. Push the deals we already have. |
| Pending is **0** | We are covered. |

---

## Part 6 — Be ready for these questions

**"Why is Pending so high early in the quarter?"**
Because the pipeline has not been built yet. Early in a quarter, most of the money
is still to be found. It should shrink week by week.

**"Pending is 0 — does that mean we hit target?"**
**No.** It means we *could* hit target if everything goes perfectly. The money we
**have** is only Delivered + Booked + WTGL. The rest still has to close.

**"Which card tells me if we are in trouble?"**
This one. It is the only card that compares us to the **target**. Everything else
just counts money.

---

# All 10 cards on one page

**The running example, Q4 2026, today 15 October 2026:**

| # | Card | Amount | In one line |
| --- | --- | --- | --- |
| 1 | Sales $ | 80,000 | What we **closed** this period (deal value, won date) |
| 2 | Delivered Revenue | 92,000 | What already **ran**, after discount, to end of yesterday |
| 3 | Booked Revenue | 158,000 | Unspent money on signed IOs, spread over days left |
| 4 | Total Revenue | 250,000 | Delivered + Booked |
| 5 | Success Rate | 18.4% | Delivered ÷ Target |
| 6 | WFS | 56,000 | Waiting for signature, at **90%** |
| 7 | WTGL | 80,000 | Signed but not started, at **100%** |
| 8 | Pro-rated Pipeline | 40,000 | Still talking, at **20 / 50 / 70%** |
| 9 | Potential Revenue | 426,000 | Delivered + Booked + WFS + WTGL + Pipeline |
| 10 | Pending | 74,000 | Target − Potential, never below zero |

**Target for the period: 500,000.**

## The confidence ladder

The three pipeline cards are one idea: **the closer the client is to saying yes,
the more we count.**

```
Other stages    0%  ->  counted nowhere
Opportunity    20%  |
Proposal       50%  +->  Card 8: Pro-rated Pipeline
Negotiation    70%  |
WFS            90%  ->  Card 6
WTGL          100%  ->  Card 7
```

## How the cards stack

```
Delivered  +  Booked                                   = Total Revenue     (Card 4)
Total Revenue  +  WFS  +  WTGL  +  Pro-rated Pipeline  = Potential Revenue (Card 9)
Target  -  Potential Revenue                           = Pending           (Card 10)
Delivered  /  Target                                   = Success Rate      (Card 5)
```

## Which cards have SQL, and which do not

| Card | Has its own SQL? |
| --- | --- |
| 1 Sales $ | Yes |
| 2 Delivered Revenue | Yes |
| 3 Booked Revenue | Yes |
| 4 Total Revenue | **No** — added in the browser |
| 5 Success Rate | **No** — browser, target from CSV |
| 6 WFS | Yes (one deal query) |
| 7 WTGL | **No** — same deal query as WFS |
| 8 Pro-rated Pipeline | **No** — same deal query as WFS |
| 9 Potential Revenue | **No** — added in the browser |
| 10 Pending | **No** — browser, target from CSV |

So there are really only **four** queries behind ten cards: Sales, Delivered,
Booked, and the one open-deal query that feeds Cards 6, 7 and 8.

## The three questions leadership actually asks

| Question | The card to look at |
| --- | --- |
| What have we **earned so far**? | Delivered Revenue |
| Where will we **probably** land? | Total Revenue |
| Where could we land **at best**? | Potential Revenue |
| Are we going to **miss**? | Pending |

---

# Charts and Visuals

Everything above this line is the **KPI card row** at the top of the report.

Everything below is the **charts and visuals** underneath it. They are numbered
from 11 onward, carrying on from the ten cards.

---

# Visual 11 — Total Revenue vs Target (the gauge)

## Part 1 — Where does the Target come from?

**It does not come from ClickHouse. It comes from a file.**

```
backend/data/targets/targets.csv
```

This is a plain CSV sitting inside the project. **2,093 rows.** Someone in the
business maintains it — the warehouse has nothing to do with it.

### What one row looks like

```
BDM,              ID,       Date,     $ Target, Year, Month number
Vita Pumputiene,  1284222,  1/1/2023, 187950,   2023, 1
Asmae,            14435692, 1/1/2023, 8950,     2023, 1
Cyrus Gichohi,    11084724, 1/1/2023, 56385,    2023, 1
```

**One row = one BDM, for one month.** That is the whole file. Every BDM, every
month, every year.

---

## Part 2 — How the Target number is built

Three steps.

### Step 1 — Pick the months

| Period you selected | What is taken |
| --- | --- |
| **A quarter** | The **three** monthly cells added together |
| **A month** | That **one** cell only |
| **A week** | **Nothing — there is no weekly target** |

**Important:** a month's target is its **own cell**. It is **never** a quarter
divided by three. Monthly targets are different sizes on purpose — Q4 may have a
big December and a small October.

### Step 2 — Keep only your BDMs

Each CSV row has an **ID** — the person's Pipedrive id. That id is matched to a
sales id, and only the BDMs **you are allowed to see** are counted.

- A manager sees only their region's BDMs
- An admin with no region picked sees everyone

### Step 3 — Add them up

```
Target = sum of the monthly cells, for the BDMs in your view
```

### Example

You pick **Q4 2026**, and your region has 3 BDMs:

| BDM | Oct | Nov | Dec | Their Q4 target |
| --- | --- | --- | --- | --- |
| Rashid | 50,000 | 60,000 | 70,000 | 180,000 |
| Asmae | 40,000 | 40,000 | 60,000 | 140,000 |
| Cyrus | 60,000 | 60,000 | 60,000 | 180,000 |
| | | | **Target** | **500,000** |

That 500,000 is the number used in the gauge, in Success Rate (Card 5) and in
Pending (Card 10).

---

## Part 3 — Three traps with the Target

**1. No weekly target exists.** If you pick a week, the gauge and Pending show
**—** with a reason. The system refuses to invent a number by splitting a month.

**2. A BDM with no row shows a blank target.** If someone earns revenue but is not
in the CSV, their target is blank — not zero. Their achievement is **undefined**,
not infinity.

**3. The company total may not equal the regions added up.** This is the one worth
knowing.

> An admin with **no region picked** gets **every** CSV row — including rows whose
> Pipedrive id does not match anyone.
> Any **region view** can only use rows that **do** match.
>
> So unmatched rows sit in the company total and in **no** region.

As of 15 Sep 2026 all 51 rows for 2026 match, so the two agree **for this year**.
For older years they may not.

---

## Part 4 — The gauge itself

### Formula

> **Gauge % = Total Revenue ÷ Target × 100**
>
> where **Total Revenue = Delivered + Booked** (Card 4)

### Example — from our running story

```
Total Revenue = 250,000     (92,000 Delivered + 158,000 Booked)
Target        = 500,000
```

```
250,000 / 500,000 x 100 = 50%
```

**The gauge shows 50%.**

### The colours

| Reading | Colour | Meaning |
| --- | --- | --- |
| **100% or more** | Good | Target reached |
| **75% to 99%** | Warning | Close, but not there |
| **Under 75%** | Bad | Behind |

### One detail about the arc

**The arc stops at 100%, but the number does not.**

If you reach 120%:

- the **arc** shows full — it cannot wrap around the circle
- the **number in the middle** still reads **120%**

So always read the number, not the arc, when you are above target.

---

## Part 5 — The gauge vs Success Rate (Card 5)

**These two sit on the same screen and show different percentages.** This is the
question most likely to come up.

| | Top number | Our example |
| --- | --- | --- |
| **Success Rate** (Card 5) | Delivered only | 92,000 / 500,000 = **18.4%** |
| **The gauge** | Delivered **+ Booked** | 250,000 / 500,000 = **50%** |

**Both are correct.** They answer different questions:

- **18.4%** = how much we have **already earned**
- **50%** = where we will land **if everything booked delivers**

A note on history: this used to be a badge at the top of the page called
"Achievement". The badge was removed on 29 Sep 2026. Success Rate is now the
headline number against target, and this maths lives on in the gauge.

---

## Part 6 — Conditions

- Top number is **Total Revenue** = Delivered + Booked
- Bottom number is the **Target from the CSV**, for the BDMs in your view
- **Quarter** = three monthly cells added; **Month** = one cell; **Week** = no
  target, shows **—**
- If the target is **0 or missing**, the gauge shows **—**. It never divides by
  zero.
- A CSV row that does not match a real person is **logged and dropped** from region
  views
- The **arc** is capped at 100%; the **number** is not

---

## Part 7 — The slide version

> **Gauge = Total Revenue ÷ Target**
>
> *Where will we land, against what we promised?*

| | |
| --- | --- |
| Target source | A business-maintained **CSV file**, one row per BDM per month |
| Quarter target | The three months added together |
| Week target | **Does not exist** |
| 100%+ | Good |
| 75–99% | Warning |
| Under 75% | Behind |

---

# Visual 12 — M1 · Gross Margin

## Part 1 — In plain words

**M1 shows what is left of our DSP revenue after we pay for the traffic.**

When we run an ad campaign, two things happen:

1. The client pays us → this is **RM** (gross delivered spend)
2. We pay the websites and apps that showed the ad → this is the **traffic cost**

What is left over is **P1**.

```
Client pays us          RM   (gross spend)
We pay for traffic      -    (traffic cost)
                        -----
What we keep            P1   (revenue after traffic cost)
```

**M1 is simply: what percent did we keep?**

```
M1 = P1 / RM x 100
```

---

## Part 2 — Example

**One BDM, Q4 2026:**

| | Amount |
| --- | --- |
| Client paid us (RM) | **100,000 USD** |
| We paid for traffic | **65,000 USD** |
| **What we kept (P1)** | **35,000 USD** |

```
M1 = 35,000 / 100,000 x 100 = 35%
```

**We kept 35 cents of every dollar.**

### Why a higher M1 is better

| BDM | RM | P1 | M1 |
| --- | --- | --- | --- |
| Rashid | 100,000 | 35,000 | **35%** |
| Asmae | 100,000 | 20,000 | **20%** |

Both brought in the same 100,000 USD. But **Rashid's business was more
profitable** — he kept 35,000 while Asmae kept 20,000.

**This is why the card matters.** Revenue alone does not tell you whether the
business was good business.

---

## Part 3 — The team number: a trap worth knowing

**The team M1 is NOT the average of each BDM's percentage.**

Say three BDMs:

| BDM | RM | P1 | Their M1 |
| --- | --- | --- | --- |
| Rashid | 900,000 | 270,000 | 30% |
| Asmae | 50,000 | 25,000 | 50% |
| Cyrus | 50,000 | 25,000 | 50% |

**The wrong way** — average the three percentages:

```
(30% + 50% + 50%) / 3 = 43.3%     <- WRONG
```

**The right way** — add the money first, then divide:

```
Total RM = 900,000 + 50,000 + 50,000 = 1,000,000
Total P1 = 270,000 + 25,000 + 25,000 =   320,000

Team M1  = 320,000 / 1,000,000 x 100 = 32%     <- CORRECT
```

**Why the big difference?** Rashid carries 90% of the money. The simple average
treats his 900,000 the same as Cyrus's 50,000, which is wrong. The report always
adds the money first.

The code calls this a **"ratio of sums, never the mean of the per-BDM
percentages"**.

---

## Part 4 — M1 can be negative

**Yes, really. And it is not hidden.**

If traffic cost more than the client paid:

| | Amount |
| --- | --- |
| Client paid us (RM) | 100,000 |
| We paid for traffic | 110,000 |
| **P1** | **−10,000** |

```
M1 = -10,000 / 100,000 x 100 = -10%
```

**The card will show −10%.** Nothing is forced to zero. A loss is shown as a loss.

---

## Part 5 — Not everyone can see this card

**M1 needs a special permission: `COMMERCIAL_VIEW_EBITDA`.**

If you do not have it:

- the card shows **—**
- the table column shows **—**
- the message reads *"Requires the EBITDA permission."*

This is on purpose. Margin is more sensitive than revenue. Many people can see how
much we **sold**; fewer can see how much we **kept**.

**Worth checking before a presentation:** does everyone in the room have this
permission? If not, their screen will look different from yours.

---

## Part 6 — SQL match: yes, it matches

Verified against `CommercialLeadershipRevenueService.ts` lines 215–230.

| In the script | In the code |
| --- | --- |
| The long `WITH ... current_campaign_dimensions` block | `CURRENT_CAMPAIGN_DIMENSIONS_CTES` |
| `round(sum(g.metric_p1) / nullIf(sum(g.metric_rm), 0) * 100, 1)` | identical |
| `NOT IN (10217,4754)` | `EXCLUDED_SALES_IDS` |
| `HAVING revenue_rm != 0` | identical |

**One thing to add.** The query returns `revenue_rm` and `net_revenue_p1`
**alongside** the percentage. That is deliberate — those two columns are what let
the team number be worked out correctly (Part 3). The percentage alone could not be
re-added.

**Note on the denominator.** M1 uses **gross RM** — the discount (D1) is **not**
taken off. This is different from Delivered Revenue (Card 2), which does take it
off. So the RM here will not match the Delivered Revenue card.

---

## Part 7 — Conditions

- **DSP only.** EMP and DOOH have no traffic-cost figure, so they cannot be
  included.
- Denominator is **gross RM** — the discount is **not** taken off
- Campaign must have a **current owner** — owner id not 0, name not blank
- House/test accounts **10217 and 4754** removed
- A BDM with **zero RM** is dropped from the list
- **Can be negative.** Never clamped to zero.
- **Team figure is a ratio of sums**, never an average of percentages
- Needs the **EBITDA permission**, or the card shows **—**

---

## Part 8 — The slide version

> **M1 = P1 ÷ RM × 100**
>
> *Of every dollar the client paid, how much did we keep after traffic cost?*

| | |
| --- | --- |
| RM | What the client paid (gross) |
| P1 | What is left after traffic cost |
| Higher M1 | Better quality business |
| Team number | Add the money first, **then** divide — never average the percentages |
| Can it be negative? | **Yes** — and it is shown, not hidden |
| Who can see it? | Only people with the **EBITDA permission** |

---

# Visual 13 — Budget Allocation

> **Note:** no SQL script was supplied for this chart. This section is read
> straight from the code and the metrics doc. If a script arrives later, it should
> be checked against this.

## Part 1 — In plain words

**Budget Allocation is one bar per month, built in four layers, with the target
drawn as a line across the top.**

It answers one question:

> **Month by month across the year, where is the money coming from — and does it
> reach the target?**

```
         +------+
         | WFS  |  <- least certain  (90% counted)
         +------+
         | WTGL |  <- signed, not started
         +------+
    -----|Booked|-----  <- the target line
         +------+
         |Actual|  <- most certain (already ran)
         +------+
           Nov
```

**The layers are stacked in order of certainty.** The most certain money sits at
the bottom, the least certain on top. So you can read a bar from the bottom up and
see how solid the month is.

---

## Part 2 — The four layers

| Layer | What it is | Past or future? |
| --- | --- | --- |
| **Actual Revenue** | DSP spend that already ran, put in its month | **Past only** |
| **Booked Revenue** | Money left on signed IOs, for that month (Card 3) | **Future only** |
| **Waiting To Go Live** | Card 7, with that month as the period | **Future only** |
| **Waiting for Signature** | Card 6, with that month as the period | **Future only** |
| **Target** (a line, not a layer) | That month's cell from the targets CSV | — |

### The key rule: no dollar is counted twice

**The four layers cannot overlap.** Each one already pushes a deal out if another
layer has it.

For example: a deal whose IO is already **Live** sits in the **Booked** layer. The
WFS and WTGL layers show **0** for that same deal, exactly as in Cards 6 and 7.

So the **height of the bar is a real total**, not an inflated one.

---

## Part 3 — Why past months look different from future months

This is the thing that confuses people when they first see the chart.

```
   Jan   Feb   Mar   Apr   May   Jun  |  Jul   Aug   Sep   Oct
   ###   ###   ###   ###   ###   ###  |  ===   ===   ===   ===
   all Actual, nothing above          |  thin Actual + layers on top
                                      ^
                                   today
```

**Months before this month show only the Actual layer.** The other three are
**structurally 0** — not missing, not broken. Booked, WTGL and WFS are all
**forward-only**. They are about money that has **not yet run**, so for a month
that is already over there is nothing to show.

The code even marks where the forward layers start to mean something — it is
called `bookedFromMonth`.

**What to say if asked:** *"Past months are history, so there is only one layer.
Future months are a forecast, so they have four."*

---

## Part 4 — Example

**Year 2026. Today is 15 October 2026.**

| Month | Actual | Booked | WTGL | WFS | **Bar height** | Target line |
| --- | --- | --- | --- | --- | --- | --- |
| Aug | 180,000 | 0 | 0 | 0 | **180,000** | 170,000 |
| Sep | 165,000 | 0 | 0 | 0 | **165,000** | 170,000 |
| **Oct** | 92,000 | 48,000 | 20,000 | 10,000 | **170,000** | 160,000 |
| Nov | 0 | 70,000 | 35,000 | 25,000 | **130,000** | 170,000 |
| Dec | 0 | 40,000 | 25,000 | 21,000 | **86,000** | 170,000 |

**How to read this:**

- **Aug and Sep** are finished. One layer each. August beat its target, September
  missed it slightly.
- **October is the mixed month.** 92,000 already ran (1–14 Oct), and 78,000 is
  forecast for the rest of the month. The bar just clears the target line.
- **November and December** are pure forecast. **Both are below the target line** —
  November by 40,000, December by 84,000.

**The story for leadership:** *"We are fine through October. November and December
are short by 124,000 together. That gap is what the team has to go and find."*

This matches Card 10 (Pending) — the chart shows **where** the gap sits; Pending
shows **how big** it is.

---

## Part 5 — Where each layer comes from

**There is no single SQL script for this chart.** It reuses what the cards already
compute, one month at a time.

| Layer | Source |
| --- | --- |
| Actual Revenue | the delivered-spend query, grouped by month |
| Booked Revenue | the Booked formula (Card 3), with **one month** as the window |
| WTGL | `getMonthlyCards` — Card 7, each month as the period |
| WFS | `getMonthlyCards` — Card 6, each month as the period |
| Target | the monthly cell from `targets.csv` |

**Why this matters:** because the layers come from the cards themselves, **a
quarter's three months add up to the quarter's card**. The chart and the cards can
never disagree.

---

## Part 6 — A bug that was fixed, worth knowing

**Until 29 September 2026 the WFS layer was wrong.** It had its own separate query,
which:

- did **not** apply the 90% weight
- did **not** drop deals whose IO was already in Booked

So the same money was counted in **two layers at once**.

**Measured on 9 September 2026:** 4 open WFS deals sat on IOs already inside Booked
Revenue — **$11,452 of WFS value against $8,010 of booked budget**. The stack was
that much too tall.

**The fix:** take the series from the cards instead. That removed the overlap and
added the WTGL layer at the same time.

**Why mention it?** Only if someone compares this chart to an old screenshot and
the numbers moved. This is why.

---

## Part 7 — Conditions

- Four series per month, **stacked in order of certainty**: Actual → Booked → WTGL
  → WFS
- The four are **mutually exclusive** — no dollar appears in two layers
- **Actual is past-only**; Booked, WTGL and WFS are **forward-only**
- Months before the current one show **0** for the three forward layers — this is
  correct
- WFS carries its **90%** weight; WTGL carries **100%** — same as the cards
- Deals whose IO is **Live or Pending** are out of WFS and WTGL — Booked has them
- The **target line breaks** where a month has no target in the CSV
- A quarter's three months **add up to** that quarter's card figures

---

## Part 8 — The slide version

> **Budget Allocation = one bar per month, four layers, stacked by how certain the
> money is.**

| Layer (bottom to top) | Meaning |
| --- | --- |
| **Actual Revenue** | already ran |
| **Booked Revenue** | signed IOs, still to run |
| **Waiting To Go Live** | signed, not started |
| **Waiting for Signature** | not signed yet (90% counted) |
| **Target line** | what that month must hit |

| | |
| --- | --- |
| Past months | **one layer only** — history has no forecast |
| Future months | **all four layers** |
| Bars below the line | the gap we must close |
| Double counting | **impossible** — the layers are mutually exclusive |

---

## Part 9 — Be ready for these questions

**"Why do past months only have one colour?"**
Because the other three layers are forecasts. A month that is over has no
forecast — only what really happened.

**"Can I add the four layers to get the total?"**
Yes. Unlike the activity cards, these four **do** add up. They never overlap.

**"Why is the target line broken in some months?"**
That month has no target in the CSV. The line stops rather than drawing a fake
zero.

**"The bar for next month is short — are we in trouble?"**
It shows the gap **today**. Forward layers grow as the team signs more business. A
short bar three months out is normal; a short bar for next month is a warning.

---

# Visual 14 — Target vs Revenue

## Part 1 — In plain words

**Two bars per month, side by side: what we earned, and what we were supposed to
earn.**

It answers one question:

> **Month by month, did we hit the number?**

```
          Aug        Sep        Oct        Nov

         #=         #=         #=         ==
         ##==       #==        #==        ==
         ####==     ###==      ##==       ==
         ######==   ####===    ###==      ==

         #  Revenue      =  Target
```

**This is the simplest chart on the page.** No layers, no forecast, no weighting.
Just two bars.

---

## Part 2 — How it differs from Visual 13

These two charts sit near each other and look similar. They are not.

| | **Visual 13 — Budget Allocation** | **Visual 14 — Target vs Revenue** |
| --- | --- | --- |
| Shape | One **stacked** bar per month | **Two separate** bars per month |
| Shows | Actual + Booked + WTGL + WFS | Actual **only** |
| Target | A **line** across the top | A **bar** next to revenue |
| Looks | Forward — includes forecast | Backward — history only |
| Question it answers | *Where will we land?* | *Did we hit it?* |

**In one line:** Visual 13 is the **forecast**. Visual 14 is the **scoreboard**.

---

## Part 3 — The formula

> **Revenue bar** = that month's delivered DSP spend
> **Target bar** = that month's cell from the targets CSV
>
> **Tooltip attainment = round(Revenue ÷ Target × 100)**

The attainment percent only appears when you **hover** over a month. It is not
printed on the chart.

---

## Part 4 — Example

**Year 2026:**

| Month | Revenue | Target | Tooltip shows |
| --- | --- | --- | --- |
| Aug | 180,000 | 170,000 | **106%** |
| Sep | 165,000 | 170,000 | **97%** |
| Oct (part month) | 92,000 | 160,000 | **58%** |
| Nov | 0 | 170,000 | **0%** |
| Dec | 0 | 170,000 | **0%** |

**How to read it:**

- **August beat target** — 106%
- **September just missed** — 97%
- **October looks terrible at 58%, but it is not.** Only 14 days of the month have
  run. This chart has **no forecast**, so a part-finished month always looks bad.
- **November and December show zero revenue** against a full target. Nothing has
  run yet. That is correct, not a failure.

**This is the one trap in this chart:** the current month and all future months
will look like misses, because there is no forecast in it. **For the forward view,
use Visual 13.**

---

## Part 5 — Gross, not net — and why it matters

The revenue bar uses **gross** `sum(metric_rm)`, with the discount left in.

**The Delivered Revenue card (Card 2) uses NET** —
`sum(metric_rm) − sum(metric_d1)`.

**So the two will not match.** If someone adds up the revenue bars for Oct–Dec and
compares to the Delivered Revenue card, the chart will read **higher** by the
discount amount.

**Both are correct.** There is a note in the code explaining it: both sides were
netted of `metric_d1` on 23 Sep 2026 and returned to plain `metric_rm` together on
25 Sep 2026 — **they were changed together on purpose**, so the daily and monthly
series reconcile exactly with the DSP revenue leg.

**What to say if asked:** *"The chart shows gross revenue. The Delivered Revenue
card takes the discount off. That is why the card reads a little lower."*

---

## Part 6 — SQL match: no SQL of its own

It reuses the **first query from Budget Allocation** (Visual 13) — the monthly
actual revenue series — and puts the monthly target next to it.

Verified in `CommercialLeadershipSeriesService.ts` lines 171–182:

```sql
SELECT
  toString(toStartOfMonth(g.date)) AS month,
  sum(g.metric_rm) AS revenue
FROM gold_general_data_summary g
LEFT JOIN current_campaign_dimensions cdim ON cdim.campaign_id = g.campaign_id
WHERE g.date >= {year_start} AND g.date < {year_end}
  AND cdim.sales_id != 0 AND cdim.sales_name != ''
  AND cdim.sales_id NOT IN (10217, 4754)
GROUP BY month
```

**One thing worth adding.** This query is **deliberately guarded exactly like** the
main DSP revenue query — same attribution CTE, same owner guard, same excluded
house accounts, same scope filter. The code warns that if you change one, you must
change the other, *"or the board acquires two revenue figures that differ for no
reason a reader can see."*

---

## Part 7 — Conditions

- **Revenue bar** = gross `sum(metric_rm)` for the month — the discount is **not**
  taken off
- **Target bar** = that month's cell from `targets.csv`
- **No forecast.** Booked, WTGL and WFS are not in this chart at all.
- **Months with neither revenue nor target are dropped** from the axis
- Campaign must have a **current owner**; house accounts 10217 and 4754 removed
- **DSP only**
- Tooltip attainment = `round(revenue ÷ target × 100)` — shown on hover only

---

## Part 8 — The slide version

> **Target vs Revenue = did we hit the number, month by month?**

| | |
| --- | --- |
| Left bar | What we **earned** (gross DSP revenue) |
| Right bar | What we were **supposed to** earn |
| Hover | Shows attainment % |
| **No forecast in this chart** | The current and future months will look short |
| For the forward view | Use **Visual 13 — Budget Allocation** |

---

## Part 9 — Be ready for these questions

**"Why does this month look so bad?"**
Because the month is not finished and this chart has no forecast. Half a month of
revenue against a full month's target always reads low.

**"Why are future months at zero?"**
Nothing has run yet. This chart only shows what actually delivered.

**"Why doesn't this match the Delivered Revenue card?"**
This chart is **gross**. The card takes the **discount** off. The chart will always
read slightly higher.

**"Some months are missing from the chart."**
Those months have neither revenue nor a target. They are dropped rather than drawn
as empty.

---

# Visual 15 — Over/Under Achievement (the waterfall)

## Part 1 — In plain words

**This chart shows the gap, month by month, and adds it up as it goes.**

Every other chart shows **how much** we earned. This one shows **how far off
target** we were — and whether the misses are piling up.

```
         Aug    Sep    Oct    Nov    Dec   | TOTAL
                                          |
  +10k   ###                              |
    0 --------------------------------    |
          ^     ###                       |  ###
  -10k    |     ###                       |  ###
          |      ^    ###                 |  ###
  -20k    |      |    ###                 |  ###
          |      |     ^                  |
         over   under under               | -45k
```

**Each bar starts where the last one finished.** That is why it is called a
waterfall — the bars step down (or up) from each other instead of all starting at
zero.

**The final bar is the running total**, measured from zero. It is the one that
matters.

---

## Part 2 — The formula

> **Per month: Revenue − Target**
>
> Positive = we beat target that month
> Negative = we missed target that month
>
> **The last column = all of them added together**

---

## Part 3 — Example

**Year 2026:**

| Month | Revenue | Target | **Gap** | Running total |
| --- | --- | --- | --- | --- |
| Aug | 180,000 | 170,000 | **+10,000** | +10,000 |
| Sep | 165,000 | 170,000 | **−5,000** | +5,000 |
| Oct | 92,000 | 160,000 | **−68,000** | −63,000 |
| **TOTAL** | | | | **−63,000** |

**How to read the chart:**

- The **August** bar sits above zero, 10,000 tall
- The **September** bar starts at +10,000 and drops 5,000, ending at +5,000
- The **October** bar starts at +5,000 and drops 68,000, ending at −63,000
- The **TOTAL** bar rises from zero down to −63,000 — the whole story in one bar

**The story for leadership:** *"August was ahead. September slipped a little.
October is where we lost ground. Year to date we are 63,000 behind."*

---

## Part 4 — The most important rule: months with no target are DROPPED

**A month with no target in the CSV does not appear on this chart at all.**

It is **not** treated as a target of zero.

### Why this matters a lot

If a month had **50,000 revenue** and **no target**:

| Treatment | Result |
| --- | --- |
| **This chart** — drop the month | Month does not appear |
| **Treating no target as 0** | `50,000 − 0 = +50,000` — a huge fake win |

**The second way is wrong.** It would show the team massively over-achieving just
because somebody forgot to fill in a target.

**And here is the part to know for a presentation:**

> **The PowerBI version does it the other way.** The PowerBI DAX reads a month with
> no target as **pure over-achievement**.

So **this chart and the PowerBI report can disagree**, and this chart is the more
honest of the two.

**The chart also reports how many months were dropped** that had revenue — so the
information is not hidden, just kept out of the maths.

---

## Part 5 — This chart uses its OWN year selector

**This is easy to miss.**

| | Follows |
| --- | --- |
| Every other chart and card | The **page period** at the top |
| **This chart** | Its **own year selector**, inside the card |

So the page can be set to **Q4 2026** while this chart shows **all of 2026**, or
even two years.

**Check the selector before reading the numbers**, especially when screenshotting
for a slide. If the page says Q4 and the chart says 2026, the two will not agree —
and both are right.

---

## Part 6 — SQL match: no SQL of its own

It takes the **monthly actual revenue** and the **monthly target** from the Budget
Allocation queries (Visual 13), and subtracts one from the other.

So the chain is:

```
Visual 13's monthly revenue query  |
                                   +-->  revenue - target  -->  Visual 15
Monthly target from targets.csv    |
```

**One consequence worth knowing:** because the revenue comes from the same query as
Visuals 13 and 14, it is **gross** `sum(metric_rm)` — the discount is **not** taken
off. Same caveat as Visual 14.

---

## Part 7 — Conditions

- Per month: **revenue − target**
- **Only months with a target greater than 0** are included
- **Months with no target are dropped**, never treated as zero — and the count of
  dropped months that had revenue is reported
- Each bar **floats** from the running total to the new running total
- The closing **Total** column is the cumulative figure **measured from zero**
- Revenue is **gross** `sum(metric_rm)` — discount not taken off
- **Uses the card's own year selector**, not the page period
- Can span **one or more calendar years**

---

## Part 8 — The slide version

> **Over/Under Achievement = the gap to target, month by month, added up as it
> goes.**

| | |
| --- | --- |
| Bar above zero | Beat target that month |
| Bar below zero | Missed target that month |
| Each bar starts | Where the last one ended |
| **Last bar** | The **running total** — the number that matters |

**Two rules:**

| | |
| --- | --- |
| A month with **no target** | **Dropped from the chart** — never counted as a free win |
| The year shown | Comes from **the card's own selector**, not the page period |

---

## Part 9 — Be ready for these questions

**"Why is a month missing from this chart?"**
It has no target in the CSV. The chart drops it rather than pretending the target
was zero, which would show a fake over-achievement.

**"Why doesn't this match our PowerBI report?"**
Most likely that reason. PowerBI treats a month with no target as pure
over-achievement. This chart drops the month. This one is the more honest
treatment.

**"Why does the chart show a different period than the page?"**
This chart has its own year selector. Check it before comparing.

**"Why is the current month such a big negative?"**
Because the month is not finished. Part-month revenue against a full-month target
always reads as a miss. The same trap as Visual 14.

---

# Visual 16 — Daily Spend

**What it is:** one dot per day = how much money delivered that day.

**Formula:** add up RM for each day. Nothing else.

## Example

**Period = Q4 2026 (1 Oct – 31 Dec). Today is 15 October.**

| Days | Spend |
| --- | --- |
| 1 Oct – 14 Oct (14 finished days) | 980,000 total |
| **15 Oct (today)** | **12,000** <- dotted, still counting |
| 16 Oct – 31 Dec | not drawn |

**Daily average = 980,000 / 14 days = 70,000**

- All **14** finished days are used — not just a few.
- **Today is left out.** It is only part-finished, so including it would pull the
  average down.
- Future days are left out too. Dividing by all 92 days of the quarter would make
  the average far too low.

## The 3 rules

**1. Today's dot is always low.** The day is still running. It is drawn dotted and
left out of the average.

**2. The line stops at today.** Future days are not drawn.

**3. Spend halves on the 1st of every month.** This is real, not a bug:

```
31 Aug  81,832   ->   1 Sep  41,779
```

Clients spend what is left at month end, then budgets reset.

## Conditions

- Gross RM per day — discount not taken off
- DSP only; house accounts 10217 and 4754 removed
- Campaign must have a current owner
- Past day with no delivery = drawn as 0
- Future day = not drawn
- Daily average = completed days only

## SQL match: yes

Matches `CommercialLeadershipSeriesService.ts` lines 299–309 exactly. Built with the
same filters as the main DSP revenue query, so the days add up to the period's DSP
revenue.

---

# Visual 17 — Revenue Year over Year (weekly)

**What it is:** three lines, one per year. Each line = money delivered per week.

**Formula:** add up RM per ISO week (weeks start **Monday**).

## Example

**Selected year 2026 -> chart shows 2026, 2025, 2024.**

| Week | 2024 | 2025 | **2026** |
| --- | --- | --- | --- |
| W40 | 50,000 | 60,000 | **70,000** |
| W41 | 52,000 | 61,000 | **68,000** |
| W42 | 48,000 | 59,000 | **72,000** |
| W43 | 51,000 | 62,000 | *(no data yet)* |

Hover on W42 -> **YoY = 72,000 - 59,000 = +13,000**

**The 2026 line simply ends at W42.** W43 has not happened, so it is blank — not
zero.

## Cumulative view

There is a toggle. It shows a **running total** per year instead of each week on
its own:

| Week | **2026 weekly** | **2026 cumulative** |
| --- | --- | --- |
| W40 | 70,000 | 70,000 |
| W41 | 68,000 | 138,000 |
| W42 | 72,000 | 210,000 |

Use weekly to spot a bad week. Use cumulative to see if you are ahead of last year.

## The 3 rules

**1. A week with no data is blank, never 0.** So a part-finished year just stops.

**2. Weeks start Monday** (ISO weeks), not Sunday.

**3. The % is hidden when last year was zero** — you cannot divide by zero.

## Conditions

- Gross RM — discount not taken off
- DSP only; house accounts 10217 and 4754 removed
- Campaign must have a current owner
- Selected year **plus the two before it**
- Tooltip YoY = this year - last year

## SQL match: yes

Matches the code. `toISOYear` / `toISOWeek` / `toStartOfWeek(date, 1)` — the `1` is
what makes Monday the first day.

---

# Visuals 18–21 — Activity cards (Meetings, First Meetings, Calls, Video Calls)

> **Four cards, one SQL query.** The query returns every activity type, and the
> screen splits them into four tiles.

## Part 1 — In plain words

**These four cards count what the BDMs actually did with clients.**

Not money. Just **activity** — did they meet people, did they call people?

Every time a BDM finishes a meeting or a call, they tick it off in Pipedrive. These
cards count those ticks.

---

## Part 2 — The most important thing: do NOT add these four together

This is the trap, and it is the thing most likely to cause a wrong number on a
slide.

**First Meetings is INSIDE Meetings. It is not a separate card.**

```
Meetings       =  meeting  +  business_meeting  +  first_meeting
                                                   |
First Meetings =                                   +-- the SAME activities,
                                                       shown again on their own
```

| Card | What is counted |
| --- | --- |
| **Meetings** | `meeting` + `business_meeting` + `first_meeting` |
| **First Meetings** | `first_meeting` only — **already inside Meetings above** |
| **Calls** | `call` |
| **Video Calls** | `video_call` |

### Example of the trap

| Card | Shows |
| --- | --- |
| Meetings | **100** |
| First Meetings | **30** |
| Calls | 80 |
| Video Calls | 40 |

**Wrong:** "Total client contacts = 100 + 30 + 80 + 40 = 250"

**Right:** "Total client contacts = 100 + 80 + 40 = **220**"

Those 30 first meetings are **already** among the 100 meetings. Adding them counts
the same meetings twice.

**How to say it on the slide:** *"Of our 100 meetings, 30 were first meetings with
new clients."*

---

## Part 3 — "Completed", not "planned"

The query returns **two** numbers for every BDM and type:

| Counter | Meaning | Date used |
| --- | --- | --- |
| **Planned** | It was **scheduled** in this period | `due_date` |
| **Completed** | It was **ticked done** in this period | `marked_as_done_time` |

**The cards show Completed.** That is set in the code:
`ACTIVITY_COUNTING_MODE = 'completed'`.

### Why completed can be BIGGER than planned

This looks like a bug. It is not.

The two counts use **different dates**:

- A meeting **planned in September** but **ticked done in October** → counts as
  planned in September, completed in **October**
- So October's completed count picks up work scheduled earlier

**A real example from the code:** video calls in Q3 2026 were **330 planned /
436 completed**. The extra 106 were scheduled before the quarter started.

**The number is never forced down.** If completed is higher, that is what shows.

---

## Part 4 — Example

**Q4 2026, one BDM, Rashid.** His Pipedrive activities:

| Type | Ticked done in Q4 |
| --- | --- |
| `meeting` | 55 |
| `business_meeting` | 15 |
| `first_meeting` | 30 |
| `call` | 80 |
| `video_call` | 40 |
| `am___review` (account manager type) | 25 |

**What the four cards show:**

```
Meetings       = 55 + 15 + 30  = 100
First Meetings = 30            =  30   (already inside the 100)
Calls          = 80            =  80
Video Calls    = 40            =  40
```

**The 25 account-manager activities are not counted anywhere.** This board is for
BDMs only.

---

## Part 5 — "Client-linked" — what that means

An activity only counts if it is **attached to a real client**. In Pipedrive terms,
it must carry at least one of:

- a **deal** id, or
- an **organisation** id, or
- a **person** id

**Why?** Because a BDM's internal team meeting, or a personal reminder, is not
client work. Those have no client attached, so they drop out.

---

## Part 6 — SQL match: yes, it matches

Checked against `CommercialLeadershipActivityService.ts` and
`backend/src/services/commercial/foundation.ts`.

| In the script | In the code |
| --- | --- |
| meeting types `('meeting','business_meeting','first_meeting')` | `MEETING_ACTIVITY_TYPES`, foundation.ts line 131 |
| `countIf(... due_date ...)` as planned | matches |
| `countIf(a.done = true AND marked_as_done_time ...)` as completed | matches |
| the deal / org / person check | the client-linked rule |
| `is_deleted = false` | matches |

**Three things to add:**

**1. The query returns RAW types; the merging happens later.** The SQL groups by
`activity_type`, so a BDM with both `meeting` and `first_meeting` comes back as
**two rows**. The backend then merges `meeting` + `business_meeting` +
`first_meeting` into one "Meetings" bucket before the screen ever sees it.

**2. Account-manager types (`am___*`) are excluded.** The type list already does
this by naming only the five BDM types, but it is worth saying out loud — this
board is BDM-scoped by design.

**3. "Completed" is a one-line switch.** The business has **not finally decided**
between planned and completed. The API always returns **both**, so switching is a
single line with no new query. The code marks it `UNDECIDED by the business`.

---

## Part 7 — Conditions

- Activity is **not deleted**
- Type is one of: `meeting`, `business_meeting`, `first_meeting`, `call`,
  `video_call`
- Activity is **client-linked** — has a deal, org or person id
- **Account-manager types (`am___*`) are excluded** — BDM board only
- The card shows **Completed** = done **and** marked-done date inside the period
- **Planned** = due date inside the period (returned, but not displayed)
- The two counts are **not nested** — completed can exceed planned, and is never
  clamped
- **First Meetings is a subset of Meetings** — never add the four cards together

---

## Part 8 — The slide version

> **Four activity cards: what the BDMs actually did with clients.**
>
> Counted when the BDM **ticks it done** in Pipedrive, inside the period.

| Card | Counts |
| --- | --- |
| **Meetings** | Meeting + Business meeting + First meeting |
| **First Meetings** | First meeting only — **a part of Meetings, not an extra** |
| **Calls** | Call |
| **Video Calls** | Video call |

**Two rules:**

| | |
| --- | --- |
| **Do not add the four cards** | First Meetings is already inside Meetings |
| Only **client-linked** work counts | Internal meetings and reminders do not |

---

## Part 9 — Be ready for these questions

**"Why don't the four numbers add up to our total activity?"**
Because First Meetings is already inside Meetings. Add only Meetings + Calls +
Video Calls.

**"Completed is higher than planned — is the report broken?"**
No. A meeting scheduled in September but completed in October lands in October's
completed count. Real example: Q3 2026 video calls were 330 planned, 436 completed.

**"Why is my internal team meeting missing?"**
It has no client attached. Only activities linked to a deal, organisation or person
count.

**"Why don't account manager activities show?"**
This board is for BDMs only. The `am___*` types are excluded on purpose.

---

# Visual 22 — Revenue by BDM

**What it is:** the whole card row, but one line per BDM.

**Formula:** every column uses **its own card's rule**, just for that one person.

## Example

**Q4 2026. Target column comes from the CSV, per BDM.**

| BDM | Delivered | Booked | Total | WFS | WTGL | Pipeline | Potential | M1 | Success Rate |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Rashid | 50,000 | 80,000 | 130,000 | 30,000 | 40,000 | 20,000 | 220,000 | 35% | 28% |
| Asmae | 30,000 | 50,000 | 80,000 | 20,000 | 25,000 | 15,000 | 140,000 | 20% | 21% |
| Cyrus | 12,000 | 28,000 | 40,000 | 6,000 | 15,000 | 5,000 | 66,000 | 30% | 8% |
| **Total** | **92,000** | **158,000** | **250,000** | **56,000** | **80,000** | **40,000** | **426,000** | **—** | **—** |

Rashid's Success Rate: his Delivered **50,000** / his own target **180,000** =
**28%**.

## The 3 rules

**1. The Total row adds money columns only.** M1 and Success Rate show **—** there,
because percentages cannot be added. For the team figures, read Card 5 and
Visual 12.

**2. No target row = blank Success Rate.** Not zero. If a BDM is missing from the
CSV, the cell is empty.

**3. Sorted by Potential**, biggest first.

## Conditions

- One row per sales id, joined across the card queries on **sales id**
- Each column = exactly what its card computes, for that BDM
- **Success Rate** = that BDM's Delivered / that BDM's **own** target
  (the quarter target, or the CSV's monthly cell for a month)
- **EMP and DOOH columns are blank** — no data for them
- **Win Rate has been removed**
- Total row: money only; M1 and Success Rate = **—**

## SQL match: yes

No SQL of its own. It joins the existing payloads — platform revenue, M1, booked,
pipeline outlook and sales — on sales id.

---

# Visual 23 — Revenue by Account

**What it is:** one row per client company. What they spent, and what they still
have booked.

**Formula:** two queries, joined on **company id** (never on name).

## Example

**Q4 2026.**

| Client | DSP Revenue | M1 | Booked | Live IOs |
| --- | --- | --- | --- | --- |
| Acme Ltd | 120,000 | 35% | 80,000 | 3 |
| Star Foods | 60,000 | 28% | — | 0 |
| New Client Co | — | — | 45,000 | 1 |

- **Star Foods** delivered, but has no live IO -> Booked is blank.
- **New Client Co** is brand new -> booked money, nothing delivered yet.

**Both rows still appear.** That is the point of the join.

## The 3 rules

**1. It is a FULL OUTER join.** A client shows up if they have revenue **or**
booked money. Neither side is required.

**2. Joined on company ID, never on name.** Two spellings of the same client would
otherwise become two rows.

**3. The table shows GROSS revenue.** The query also returns a `net_revenue` column
(RM − D1), but that is used **only** by the Delivered Revenue breakdown — not by
this table.

## Conditions

- **Query 1** — per company: gross DSP revenue, net revenue, M1
  - Company id must not be 0; must have a current owner
  - House accounts 10217 and 4754 removed
  - Only companies with **revenue above 0**
  - Sorted by revenue, biggest first
- **Query 2** — Booked per company: exactly the Card 3 rule, grouped by company
- The two are **merged per company** in the code, not in SQL

## One extra thing in Query 1: the category label

The query also tags each company with its **business model** (WPP, Publicis, and so
on). The label is picked by **most recent use**, not by biggest revenue.

**Why that matters:** picking by revenue kept a client filed under their old agency
for as long as the old billing outweighed the new. Measured 31 Aug 2026 — **77 of
1,162 companies carried a stale label, about $6.1m of revenue.**

A company with no label shows as **Unclassified**.

## SQL match: yes

Both queries match the code. Query 2 is identical to the Booked Revenue card
(Card 3).

---

# Visual 24 — Revenue by Agency Holding Group

**What it is:** DSP revenue split by which big agency group the client belongs to
(WPP, Publicis, OMG, IPG, Dentsu, Havas...).

**Formula:** share = **that group's revenue / revenue with a known group**.

## Example

**Q4 2026.**

| Group | Revenue | Share |
| --- | --- | --- |
| WPP | 200,000 | **40%** |
| Publicis | 150,000 | **30%** |
| OMG | 100,000 | **20%** |
| Dentsu | 50,000 | **10%** |
| **Classified total** | **500,000** | **100%** |
| Unclassified | 80,000 | *shown apart* |

**WPP share = 200,000 / 500,000 = 40%**

**Note the denominator is 500,000, not 580,000.** Unclassified money is **left out
of the shares** and reported on its own.

## The 3 rules

**1. Unclassified is excluded from the shares.** Otherwise every group's percentage
would be watered down by clients nobody has labelled.

**2. One label per company, picked by MOST RECENT use** — not by biggest revenue. A
client that moved from WPP to Publicis is filed under **Publicis**.

Measured 31 Aug 2026: picking by revenue left **77 of 1,162 companies** under a
stale label — about **$6.1m**.

**3. A bare "Big 6" means the group was never specified.** It is shown as **"Big 6 —
group unspecified"**. It is a leftover bucket, **not** the parent total of the six
groups.

## Conditions

- Gross RM for the revenue figure
- House accounts 10217 and 4754 removed; must have an owner
- Label taken over a **24-month** lookback; blank and `Unknown` ignored
- Share denominator = **classified revenue only**
- Sorted by revenue, biggest first
- The `net_revenue` column exists but is used **only** by the Delivered Revenue
  breakdown, not here

## SQL match: yes

Matches the code. This is the **same query** as the Business Model Mix row — that
row just rolls these groups up into BIG6 / Independent / Direct / Other.

**One thing to know:** the **in-app definition text is wrong.** It still says the
label is *"revenue-weighted dominant, ties by recency"*. The query does the
**opposite** — most recent wins. It was changed on purpose. If someone reads the
tooltip aloud, that is the mismatch.

---

# Things to keep in your back pocket

These are known and written down in the repository. Do not put them on a slide, but
have the answer ready.

**1. Signed business can be counted twice.** The repo records an open issue about
signed business that has not finished delivering appearing in two places. See
`docs/sales-leadership-metrics.md`, section "Open issue — double-counted signed
business".

**2. The discount is only taken off in one place.** Delivered Revenue takes D1 off.
Booked Revenue does not. So Total Revenue leaves the discount out on work that has
already run.

**3. Sales and Revenue will never match.** Sales measures what was **closed**.
Revenue measures what was **delivered**. Different clocks, on purpose.

**4. House/test accounts are not removed everywhere.** They are removed from every
DSP figure (Delivered Revenue, WFS, WTGL, Pro-rated Pipeline). They are **not**
removed from Sales $, Booked Revenue or the activity counts.
