# Finance Rebate Tracker — the whole project, first to last

**A standalone reference for any new Claude Code session.** It describes what was
asked for, what was decided, how it was built, what was verified, and what is
left. Read it before acting on any task that mentions rebates.

Owner: **Gazi** (`gazi@eskimi.com`). Built 2026-09-13 → 2026-09-14, merged
2026-09-22. This document written 2026-09-23 from the original build session.

**Three documents, three jobs — don't confuse them:**

| Document | Job |
| --- | --- |
| **This file** | The project story and the orientation. Start here. |
| `REBATE_TRACKER_HANDOFF.md` (same folder) | The deep technical briefing — environment gotchas, running and verifying, procedure for changing a calculation. |
| `docs/rebate-tracker-metrics.md` (**in the repo**) | The authoritative metric spec. If this file and that one disagree, **that one wins.** |

Workflow and git mechanics are in `CLICKLESS_WORKFLOW_PROCEDURES.md`.

---

## 0. Read this before you start building anything

> **The report already exists and is merged into `main`.** It was built on
> `feat/finance-rebate-tracker` (commit `b608931`), raised as a merge request,
> and merged by Saugata.
>
> **Do not build it from scratch.** If a task sounds like "create the rebate
> report", it almost certainly means *extend* what is already there — most
> likely the one-pager PDF in §9.

```bash
git checkout main
git pull --ff-only
git log --oneline | grep -i "rebate tracker"

ls backend/src/services/rebateTracker/
ls frontend/src/features/finance/rebate-tracker/
cat docs/rebate-tracker-metrics.md
```

---

## 1. Where it came from

Gazi had built a Claude artifact — **`dashboard.html`**, the "Rebate Cockpit" —
in `C:\Sohan\Eskimi\Power BI Files\Rebate Dashboard Project`. Finance had already
reviewed and **approved** it. It was a single HTML file with the data embedded.

The brief was to stop using an artifact and **deploy the same report inside the
real reporting site**, `https://clickless.eskimi.com`.

That matters for how every later decision was made: **the artifact is the
specification of record.** Where the repo's own conventions and the artifact
disagreed, the artifact won — because Finance had signed off on the artifact, not
on a redesign. Several of the "deviations" in §9 exist for exactly that reason.

### Source materials (on the laptop, **not in the repo**)

| File | What it is |
| --- | --- |
| `dashboard.html` | The approved artifact. UI reference **and** the 294-record dataset used to reconcile the rebuild. |
| `HOW_I_BUILT_THE_TABS.md` | **The calculation spec.** How every card, table and tier ladder was computed. |
| `_Consolidated_Rebate_tracker_2026_ALL_COUNTRIES.xlsx - 2026 Rebates - All.csv` | The data source. 40 columns, 294 rows. |
| `rebate_cockpit_data_contract.json` | Held in reserve for the ClickHouse move. Unused so far. |

Files in that folder that were explicitly **not** used: `rebate_data.json`,
`BDM Regional Leader MAPPING.xls`, `FIN_Client_Regional Lead_Mapping-Grid view.csv`,
`Sales-Grid view.csv`, `Guideline_Saugata_Bhai_1.txt`.

---

## 2. The brief, as given

1. Deploy the report inside Clickless at `https://clickless.eskimi.com`, under a
   **Finance** nav tab, named **"Rebate Tracker"**.
2. **The UI must look exactly like the artifact.** Three tabs: **Overview**,
   **Payments**, **Rebate calculator**.
3. Build the backend from **the CSV**, later switching to a **ClickHouse table**
   that data engineer **Samrat** is building.
4. Follow the Clickless conventions in `docs/`, `backend/`, `frontend/`,
   `openwiki/`.

### Why the CSV and not the Google Drive connector

The same data lives in a Google Sheet that Eskimi stakeholders maintain, and the
Drive connector *could* read it. It was tested and rejected as a data source:
**the connector returns a flattened natural-language representation** — all 294
rows came back as a single line with newlines collapsed. Fine for reading and
cross-checking, useless as an ETL source. The exported CSV was used instead.

The intended progression is: **Google Sheet (stakeholder-maintained) → CSV
(today) → ClickHouse table (once Samrat's table exists).**

### Explicitly out of scope — do not touch

Gazi ruled these out **by name**. They are a **different, older** rebate feature
that happens to share the word "rebate":

- `backend/data/rebates/rebate-tracker.csv` (31 columns, 300 rows — **not ours**)
- `backend/src/services/RebatesService.ts`
- `GET /api/commercial/agreements/summary`
- the legacy `/finance/rebate-report` XLSX-download page

Ours is a separate **40-column, 294-row** export at
`backend/data/rebate-tracker/rebate-tracker-2026.csv`. **Do not merge, reuse or
"consolidate" the two.** This is the single most likely mistake a fresh session
will make, because the two look like duplicates of each other.

---

## 3. Conventions the build had to follow

`AGENTS.md` at the repo root is canonical; `CLAUDE.md` only points at it. The
rules that shaped this work:

| Rule | Consequence here |
| --- | --- |
| **Production is out of scope by default.** | A finished, merged feature is not a deployment request. Deploying needs a separate explicit ask. |
| **Always run the app with real, read-only ClickHouse:** `docker compose --env-file backend/.env up --build` | Never substitute fake ClickHouse for interactive work. If `CH_*` are missing, stop and ask the owner. |
| **Never edit an applied migration.** | This feature added none; it needs none. |
| **A mocked test is not end-to-end proof.** | Only a real Chromium journey against the Compose stack counts. |
| **Record verification only after running it** — date, command, boundary, result, in `docs/current-verification.md`. | Never turn a skipped step into an implied pass. |
| Review the final diff for generated output and secrets. | The migrate container rewrites `backend/database_schema.sql` on every start — **never commit it**. |

Plus the repo's own reporting conventions:

- **The four-place rule** for roles and permissions: backend
  `config/permissions.ts`, the database (seed **and** a migration if a new
  *role*), and the frontend mirrors `ROLE_PERMISSIONS` and `ROLE_KEYS` in
  `frontend/src/types/index.ts`. A permission missing from the frontend mirror
  fails **silently** — `userApi.updateUser` throws before the request is sent.
- A new report permission is granted by **explicit per-role entry**, never by
  adding it to `ALL_COMMERCIAL_TABS` (which would silently hand it to
  `COMMERCIAL_VIEWER`).
- `—` (em dash) means "not recorded". **Never fabricate a zero.**
- Every shipped report gets a metrics doc — hence `docs/rebate-tracker-metrics.md`.

---

## 4. What was built

Route **`/finance/rebate-tracker`**, three tabs (`/overview`, `/payments`,
`/calculator`), reachable from **Finance → Rebate Tracker** in the top nav.

### Backend

| File | Role |
| --- | --- |
| `backend/data/rebate-tracker/rebate-tracker-2026.csv` | the data; a repository input, not a live integration |
| `services/rebateTracker/csv.ts` | whole-document CSV reader + cell coercion |
| `services/rebateTracker/types.ts` | `RebateAnnex` + column positions |
| `services/rebateTracker/RebateTrackerDataSource.ts` | reads the CSV, derives 5 fields |
| `services/rebateTracker/tiers.ts` | parses tier ladders from free text |
| `services/rebateTracker/scope.ts` | **access control** — who sees which rows |
| `services/rebateTracker/RebateTrackerService.ts` | composes the payload; **the ClickHouse swap seam** |
| `controllers/rebateTrackerController.ts` | resolves scope, returns the book |
| `routes/finance.ts` | `GET /api/finance/rebate-tracker`, mounted in `app.ts` |

### Frontend

`frontend/src/features/finance/rebate-tracker/` —
`tabs/{OverviewTab,PaymentsTab,CalculatorTab}.tsx`, `components/*`, `filters.ts`,
`format.ts`, `tips.ts`, `types.ts`, `RebateTrackerContext.tsx`,
`rebateTracker.css`.
Page shell: `frontend/src/pages/finance/RebateTracker.tsx`.
Transport and hook: `services/financeApi.ts`, `hooks/finance/useRebateTracker.ts`.

---

## 5. How the CSV becomes the report

**Grain: one row = one rebate annex.** A client can hold several annexes, which
is why 294 agreements map to 277 clients.

### Reading the file

The CSV has a totals row, a merged band of section labels, a spacer, then the
real header on **row 4**; data starts on row 5. The reader locates the header by
its first cell (`Client Name`) rather than trusting a row index, because Finance
hand-edits the workbook.

Two things a naive reader gets wrong, both handled:

1. **Several `Rebate conditions` cells contain newlines inside quotes** (tier
   ladders typed across several lines). A line-by-line splitter tears those
   records in half. `parseCsv` walks the document character by character.
2. Columns are read **by position, not by header text**, so a renamed heading
   cannot silently null a column. 33 of 40 columns are used; 7 are deliberately
   ignored (P, Y, Z, AA, AC, AH — spreadsheet working columns).

**Cell coercion:** thousands separators, currency symbols, parenthesised
negatives, and spreadsheet errors (`#DIV/0!` genuinely appears) all become
`null` — **never `NaN`, never `0`**. Dates arrive in three spellings including
bare Excel serials in `Document date`, which need the 1900 leap-year bug
accounted for (46112 = 2026-03-31).

### The five derived fields

| Field | Rule |
| --- | --- |
| `status` | Expired if expiry < today; else Upcoming if effective > today; else Active; Unknown if neither date. No expiry ⇒ never expires. |
| `rate` | **Not the row's own rate cell** — the *most common* rate per currency across the whole book. USD and EUR = 1. An unrated currency (IDR) stays `null`. |
| `spend_usd` | local spend ÷ `rate`; `null` when the currency has no rate. |
| `tc_margin_pct` | spend-bonus margin as a percent. The cell is written both ways (`0.1256` or `13%`); the `%` sign decides the scale. |
| `dq` | review flag: DSP auto-rebate ≠ 0 **and** manual calc = 0 **and** spend > 0. Flags exactly 5 rows. Surfaced, **never auto-corrected**. |

**Why the modal rate:** one row had its currency mislabelled with rate 1, which
would have reported 320k PKR as $320k. Letting a currency's other rows outvote a
stray cell stops one bad edit distorting a total.

**Why EUR = 1:** the tracker itself records rate 1 on every EUR line. That is the
workbook's convention, not an FX rate — and the main reason every USD figure on
the page is labelled *approximate*.

### Tier ladders

`Rebate conditions` is free prose. `tiers.ts` handles four wordings — flat
(`Any amount 15%`), compact pairs (`1-17,20001-20`), arrows (`$60k→3.5%`), and
prose (`from X to Y: Z%`). **267 of 294 parse confidently; 146 produce a
multi-tier ladder.** The rest come back `confident: false`, and the UI then shows
the annex's own wording rather than a guess.

**Rebate is retroactive** — the reached tier's rate applies to the *whole* period
spend, not marginally per band. Getting this wrong overstates every multi-tier
client.

Parsing happens **once on the server** and ships with each annex, so the row
expand and the calculator can never disagree.

### Two deduplication rules that matter

- **DSP spend is deduplicated.** Several annexes of one client restate the same
  media spend; a plain `SUM` counts it twice. Identical client + currency +
  amount collapses to a single contribution.
- **Invoiced totals are per-currency and are never summed** into one number.

---

## 6. Access control

Decided by Gazi on 2026-09-14, before the commit. **Read
`docs/rebate-tracker-metrics.md` §"Who sees what" before changing any of it.**

| Role | Sees |
| --- | --- |
| `ADMIN`, `FINANCE` | the whole book, including rows with no recorded leader |
| `COMMERCIAL_MANAGER` | every annex led by any leader in their region subtree |
| `COMMERCIAL_BDM` | **the same — their whole region**, not just their own clients |
| everyone else | 403 |

Three things that are easy to break:

1. **This report does NOT use `injectCommercialScope`.** The tracker has no
   `sales_id` and no region column — ownership is only a free-text
   `Regional leader` name. `resolveRebateTrackerScope` reads the region hierarchy
   from **application MySQL** and matches the first token of leader emails
   against that column. Using `injectCommercialScope` would also give a
   CSV-backed report a hard ClickHouse dependency.
2. **It fails closed.** An account in no region, or one whose subtree has no
   leader, sees **nothing** and is told why — never the whole book.
3. **Scoping is server-side, before serialisation.** The on-screen filter bar is
   a convenience, never the boundary.

The BDM-sees-whole-region rule is deliberately **wider** than Sales Leadership,
where `restrictBdmToOwnRow` pins a BDM to their own row. **Do not "align" them.**

**8 of 294 rows have no recorded leader** and are ADMIN/FINANCE-only. An
integrity test pins that count, and another asserts that leader first names stay
unique — a second "Linda" would silently merge two leaders' books.

---

## 7. Verification that was actually done

Reconciled field by field against the 294 records embedded in `dashboard.html`:

- **294/294 rows, all 37 fields** — no real differences
- **294/294 tier ladders identical**, 267 confident, 146 multi-tier
- **5/5 review flags**, the same five rows
- Headline figures reproduce exactly: **294 agreements, 214 active, 73 expired,
  $763k spend, $65,547 payable, 8 outstanding, 15 client groups**

Browser-verified against the local Compose stack: all three tabs render, row
expand works, the calculator loads a client's recorded spend and computes
correctly.

API-verified per role: ADMIN 200 / 294 rows; a real regional leader 200 / **67
rows — exactly theirs, zero unowned rows leaked**; seeded manager 0; seeded BDM 0
(fail-closed); unauthenticated 401.

Gate status when the work was merged (originally commit `b608931`): backend
**643 tests**, frontend **611 tests**, lint **0 errors** in both packages, both
typechecks clean, Prettier clean.

**Do not blindly redo all of this.** Re-verify what your change actually touches.

---

## 8. Running it

```bash
docker compose --env-file backend/.env up --build

# app     http://localhost:3000   -> "Login as Development Admin"
# report  http://localhost:3000/finance/rebate-tracker
# api     http://localhost:5000/api/finance/rebate-tracker
```

Seeded users: `dev-admin@clickless.local`, `dev-manager@clickless.local`,
`dev-bdm@clickless.local`, via `POST /api/dev/login-as {"email": "..."}`
(non-production only).

> The seeded manager and BDM correctly see **0 rows** — their synthetic emails
> resolve to leader key `dev`, which matches no real leader in the tracker, and
> the seeded BDM's region has no leader at all. **That is correct fail-closed
> behaviour, not a bug to "fix" by widening access.** To demo real scoping,
> create a region led by an email whose first token matches a real leader
> (e.g. `linda@eskimi.com` → 67 rows) and clean it up afterwards.

Gates:

```bash
npm run check:fast                       # format, lint, typecheck
npm run check                            # + all tests + builds
npm --prefix backend test -- src/services/rebateTracker
npm --prefix frontend test -- src/pages/finance
```

Environment traps that cost hours the first time — `backend/.env`, the CRLF
problem with the `.sh` scripts, whole-repo `format:check` being meaningless on a
Windows checkout, Node possibly being absent, and CORS when testing from a
container — are documented in full in **`REBATE_TRACKER_HANDOFF.md` §7**. Read
that section before debugging a startup failure.

---

## 9. What is left to do

In rough priority order.

1. **The client one-pager PDF is NOT built — the main known gap.** The
   calculator's "📄 Client one-pager (PDF)" button from the artifact — a branded
   Eskimi status sheet with progress thermometer, tier ladder and value-per-tier
   bars, rendered via `html2canvas` + `jsPDF`, with multi-annex support and a
   period selector — was never ported. Everything else in the artifact was. Spec:
   `HOW_I_BUILT_THE_TABS.md` §"Client one-pager (PDF)"; implementation to port:
   `dashboard.html` (search `LOGO_WHITE`, `buildOnePager`, `computeAnnex`).
2. **Switch the data source to ClickHouse** once Samrat's table exists. The seam
   is `RebateAnnexSource` in `RebateTrackerService.ts` — a single `getAnnexes()`
   method. Write a second implementation and pass it to the constructor;
   controller, route, payload shape and every component stay unchanged. Two
   decisions arise at that point, both noted in `docs/rebate-tracker-metrics.md`:
   whether the derivations move into the warehouse, and whether the endpoint
   should still ship the whole book in one response (it should not, if the table
   carries years of history).
3. **Add `.gitattributes`** containing `*.sh text eol=lf`, for the CRLF bug.
   Ask the owner before adding it.
4. **Data quality for Finance:** 8 annexes have no regional leader and 4 have no
   BDM (some literally `???`). They are invisible in every regional view.
5. **One CSV precision loss:** the Mediacom Limited spend-bonus margin is
   `0.12562339608881967` in the xlsx but `13%` in the CSV export, so the page
   shows 13%, not 12.56%. Every other field reconciles exactly. It resolves
   itself when ClickHouse replaces the CSV.

### Deliberate deviations — do not "fix" these without asking

- **Info-icon tooltips.** The repo's Sales Leadership convention is "no info
  icons; a card opens a breakdown". This report uses `?` tooltips because the
  approved artifact does, and its tooltip copy is the **definition of record**
  for each figure.
- **The artifact's CSS was ported verbatim**, scoped under `.rebate-cockpit`, and
  the report keeps its **own** light/dark toggle. It was never designed against
  the app-wide Tailwind theme, and the requirement was "exactly the same UI".
- **The whole book ships in one response.** Correct while the source is a few
  hundred rows and all three tabs filter the same set client-side. Revisit with
  ClickHouse.
- **The prose tier parser can misread a year as a threshold** when a sentence
  contains a direction word ("applies *to* the 2026 campaign at 12%"). Left alone
  deliberately: the parser was verified to match the approved artifact on all 294
  annexes, and a single-band ladder is never drawn as a ladder, so it never
  reaches the screen. A test asserts this behaviour. Tightening it requires
  re-verifying the whole book.

---

## 10. If you change a calculation

The repo's mandated procedure: write down the intended rule and a worked
synthetic example, identify the data source, add a focused test, compare at the
real boundary when authorised, and record whether the result was
**code-verified** or **owner-approved**. Then update
`docs/rebate-tracker-metrics.md` in the same commit, and
`docs/current-verification.md` with the date, command, boundary and result of
what you actually ran.

---

## 11. Thirty-second version

A Finance-approved Claude artifact (`dashboard.html`) was rebuilt as a real
three-tab report at `/finance/rebate-tracker` in Clickless, pixel-matching the
artifact, backed by a 294-row CSV with five server-derived fields, a prose tier
parser, two deduplication rules and region-scoped fail-closed access control. It
was reconciled 294/294 against the artifact, passed 643 backend and 611 frontend
tests, and is merged into `main`. **The one unbuilt piece is the client one-pager
PDF.** The next structural step is swapping the CSV for Samrat's ClickHouse table
behind the `RebateAnnexSource` seam.
