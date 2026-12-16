# Rebate Tracker — handoff briefing

**Read this before touching anything.** It is the working context for the Finance
Rebate Tracker report in the Clickless repository, written for a Claude Code
session that was not present when the report was built.

Written 2026-09-22. Author of the work: Gazi (gazi@eskimi.com).

---

## 0. FIRST: the report already exists — do not rebuild it

> **This work is already merged into `main`.** It was built on
> `feat/finance-rebate-tracker` (commit `b608931`), raised as a merge request,
> and merged by Saugata. Pulling `main` is correct and gives you everything.
>
> **Do not build this report from scratch.** If a task sounds like "create the
> rebate report", it almost certainly means *extend* what is already here — most
> likely the one-pager PDF in §9.

```bash
git checkout main
git pull --ff-only
git log --oneline | grep -i "rebate tracker"   # expect the Rebate Tracker commit
```

Verify you have it:

```bash
ls backend/src/services/rebateTracker/     # csv.ts scope.ts tiers.ts types.ts RebateTracker*.ts
ls frontend/src/features/finance/rebate-tracker/
cat docs/rebate-tracker-metrics.md
```

---

## 1. Repository rules — non-negotiable

**`AGENTS.md` at the repo root is the canonical instruction file. Read it first.**
`CLAUDE.md` just points at it. The rules that bite hardest:

| Rule | Why it matters here |
| --- | --- |
| **Production is out of scope by default.** Do not open `docs/operations/deployment.md`, do not touch a prod host, not even read-only. | A finished feature is *not* a deployment request. Deploying needs an explicit, separate ask. |
| **Always start the app with real, read-only ClickHouse**: `docker compose --env-file backend/.env up --build` | Never fall back to fake ClickHouse for interactive work. If `CH_*` are missing, **stop and ask the owner** — do not substitute fake data. |
| **Never edit an applied migration.** Add a new ordered one. | This feature added no migration; it needs none. |
| **A mocked test is not end-to-end proof.** | Only a real Chromium journey against the Compose stack counts. `./scripts/run-e2e-tests.sh` is *not* end-to-end despite the name. |
| **Record verification only after running it**, with date, command, boundary, result, in `docs/current-verification.md`. | Never turn a skipped step into an implied pass. |
| Review the final diff for generated output, secrets, debug code. | The migrate container rewrites `backend/database_schema.sql` on every start — **never commit it**. |

Other conventions this report follows:

- **The four-place rule** for roles/permissions: backend `config/permissions.ts`,
  the DB (seed **and** migration if a new *role*), frontend `ROLE_PERMISSIONS`
  and `ROLE_KEYS` in `frontend/src/types/index.ts`. A permission missing from the
  frontend mirror fails **silently** — `userApi.updateUser` throws before the
  request is sent.
- A new report permission is granted by **explicit per-role entry**, never by
  adding it to `ALL_COMMERCIAL_TABS` (that would silently hand it to
  `COMMERCIAL_VIEWER`).
- `—` (em dash) for "not recorded". **Never fabricate a zero.**
- Every shipped report gets a metrics doc. This one has
  `docs/rebate-tracker-metrics.md` — **that file is the detailed spec; this
  handoff is the orientation.**

---

## 2. What was asked for

The owner (Gazi) had a Claude-generated artifact — `dashboard.html`, a "Rebate
Cockpit" — that Finance had already reviewed and approved. The brief was:

1. Stop using the artifact. **Deploy the same report inside Clickless** at
   `https://clickless.eskimi.com`, under a **Finance** tab, named
   **"Rebate Tracker"**.
2. **The UI must look exactly like the artifact.** Three tabs: Overview,
   Payments, Rebate calculator.
3. Build the backend from **the CSV** (`_Consolidated_Rebate_tracker_2026_ALL_COUNTRIES.xlsx - 2026 Rebates - All.csv`),
   **later switching to a ClickHouse table** that data engineer **Samrat** is building.
4. Follow the Clickless conventions (`docs/`, `backend/`, `frontend/`, `openwiki/`).

Source materials live in `C:\Sohan\Eskimi\Power BI Files\Rebate Dashboard Project`
on Gazi's laptop (**not in the repo**):
`dashboard.html`, `HOW_I_BUILT_THE_TABS.md` (the calculation spec), the CSV, and
`rebate_cockpit_data_contract.json` (held in reserve, unused).

### Explicitly out of scope — do not touch

The owner ruled these out by name. They are a **different, older** rebate feature
that happens to share the word "rebate":

- `backend/data/rebates/rebate-tracker.csv` (31 columns, 300 rows — **not ours**)
- `backend/src/services/RebatesService.ts`
- `GET /api/commercial/agreements/summary`
- the legacy `/finance/rebate-report` XLSX-download page

Ours is a separate 40-column, 294-row export at
`backend/data/rebate-tracker/rebate-tracker-2026.csv`. **Do not merge, reuse or
"consolidate" the two.**

---

## 3. What exists now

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

`frontend/src/features/finance/rebate-tracker/` — `tabs/{OverviewTab,PaymentsTab,CalculatorTab}.tsx`,
`components/*`, `filters.ts`, `format.ts`, `tips.ts`, `types.ts`,
`RebateTrackerContext.tsx`, and `rebateTracker.css`.
Page shell: `frontend/src/pages/finance/RebateTracker.tsx`.
Transport/hook: `services/financeApi.ts`, `hooks/finance/useRebateTracker.ts`.

---

## 4. How the CSV becomes the report

**Grain: one row = one rebate annex.** A client can hold several, which is why
294 agreements map to 277 clients.

### Reading the file

The CSV has a totals row, a merged band of section labels, a spacer, then the
real header on **row 4**; data starts row 5. The reader locates the header by its
first cell (`Client Name`) rather than trusting the row index, because Finance
hand-edits the workbook.

Two things a naive reader gets wrong, both handled:

1. **Several `Rebate conditions` cells contain newlines inside quotes** (tier
   ladders typed across lines). A line-by-line splitter tears those records in
   half. `parseCsv` walks the document character by character.
2. Columns are read **by position, not header text**, so a renamed heading cannot
   silently null a column. 33 of 40 columns are used; 7 are deliberately ignored
   (P, Y, Z, AA, AC, AH — working columns).

Cell coercion: thousands separators, currency symbols, parenthesised negatives,
and spreadsheet errors (`#DIV/0!` genuinely appears) → `null`, **never `NaN`,
never `0`**. Dates arrive in three spellings including bare Excel serials in the
`Document date` column — those need the 1900 leap-year bug accounted for
(46112 = 2026-03-31).

### The five derived fields

| Field | Rule |
| --- | --- |
| `status` | Expired if expiry < today; else Upcoming if effective > today; else Active; Unknown if neither date. No expiry ⇒ never expires. |
| `rate` | **Not the row's own rate cell** — the *most common* rate per currency across the book. USD and EUR = 1. Unrated currency (IDR) stays `null`. |
| `spend_usd` | local spend ÷ `rate`; `null` when the currency has no rate. |
| `tc_margin_pct` | spend-bonus margin as a percent. Cell is written both ways (`0.1256` or `13%`); the `%` sign decides the scale. |
| `dq` | review flag: DSP auto-rebate ≠ 0 **and** manual calc = 0 **and** spend > 0. Flags exactly 5 rows. Surfaced, **never auto-corrected**. |

**Why the modal rate:** one row had its currency mislabelled with rate 1, which
would have reported 320k PKR as $320k. Letting a currency's other rows outvote a
stray cell stops one bad edit distorting a total.

**Why EUR = 1:** the tracker itself records rate 1 on every EUR line. That is the
workbook's convention, not an FX rate — and the main reason every USD figure is
labelled *approximate*.

### Tier ladders

`Rebate conditions` is prose. `tiers.ts` handles four wordings — flat
(`Any amount 15%`), compact pairs (`1-17,20001-20`), arrows (`$60k→3.5%`), and
prose (`from X to Y: Z%`). **267 of 294 parse confidently; 146 produce a
multi-tier ladder.** The rest come back `confident: false` and the UI shows the
annex's own wording instead of a guess.

**Rebate is retroactive** — the reached tier's rate applies to the whole period
spend, not marginally per band. Getting this wrong overstates every multi-tier
client.

Parsing happens **once on the server** and ships with each annex, so the row
expand and the calculator cannot disagree.

### Two deduplication rules that matter

- **DSP spend is deduplicated.** Several annexes of one client restate the same
  media spend; a plain `SUM` counts it twice. Identical client + currency +
  amount collapses to one contribution.
- **Invoiced totals are per-currency, never summed** into one number.

---

## 5. Access control

Decided by the owner on 2026-09-14. **Read `docs/rebate-tracker-metrics.md`
§"Who sees what" before changing any of this.**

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
   from **application MySQL** and matches leader emails' first token against that
   column. Using `injectCommercialScope` would also give a CSV-backed report a
   hard ClickHouse dependency.
2. **It fails closed.** An account in no region, or one whose subtree has no
   leader, sees **nothing** and is told why — never the whole book.
3. **Scoping is server-side, before serialisation.** The on-screen filter bar is
   a convenience, never the boundary.

The BDM-sees-whole-region rule is deliberately **wider** than Sales Leadership,
where `restrictBdmToOwnRow` pins a BDM to their own row. Do not "align" them.

**8 of 294 rows have no recorded leader** and are ADMIN/FINANCE-only. An
integrity test pins that count, and another asserts leader first names stay
unique — a second "Linda" would silently merge two leaders' books.

---

## 6. Verification already done — do not redo blindly

Reconciled field by field against the 294 records embedded in `dashboard.html`:

- **294/294 rows, all 37 fields** — no real differences
- **294/294 tier ladders identical**, 267 confident, 146 multi-tier
- **5/5 review flags**, the same five rows
- Headline figures reproduce exactly: **294 agreements, 214 active, 73 expired,
  $763k spend, $65,547 payable, 8 outstanding, 15 client groups**

Browser-verified against the local Compose stack (all three tabs render, row
expand works, calculator loads a client's recorded spend and computes correctly).
API-verified per role: ADMIN 200/294 rows, a real regional leader 200/**67 rows —
exactly theirs, zero unowned rows leaked**, seeded manager 0, seeded BDM 0
fail-closed, unauthenticated 401.

Gate status when the work was merged (originally commit `b608931`): backend
**643 tests**, frontend **611 tests**,
lint **0 errors** both packages, both typechecks clean, Prettier clean.

---

## 7. Environment gotchas that will waste your time

These cost hours on the original machine. Check them first.

### a) `backend/.env` — the only thing Compose needs

`docker-compose.yml` hard-codes the local MySQL credentials and dev JWT/session
secrets. **Only three values must come from `backend/.env`:**

```
CH_HOST=
CH_PORT=8443
CH_USER=
CH_PASSWORD=
```

Fill from the authorised **read-only** ClickHouse account. The file is gitignored;
never commit it, never print the values.

> **The Rebate Tracker itself does not need ClickHouse** — it reads the CSV. But
> every Commercial page fails without it, and `AGENTS.md` requires real ClickHouse
> for interactive work.

### b) CRLF breaks the shell scripts on Windows checkouts

The repo has **no `.gitattributes`**. With `core.autocrlf=true` (Windows default)
every `.sh` file is checked out with CRLF, and `bash` inside the Linux containers
cannot run them. **The seed container fails with
`set: - : invalid option` and the whole stack never comes up.**

Workaround used: convert the 7 `.sh` files to LF in the working tree (this
produces **no git diff** — the repo already stores LF).

**The permanent fix, not yet applied, is a `.gitattributes` containing:**

```
*.sh text eol=lf
```

Ask the owner before adding it.

### c) Whole-repo `npm run format:check` is meaningless on a Windows checkout

Same cause: every pre-existing file reads as CRLF against Prettier's
`endOfLine: 'lf'`, so all ~572 files report unformatted. **Format-check only the
files you changed.**

### d) Node may not be installed

On the original laptop Node 24 was absent; Docker was present. Every gate was run
inside a `node:24` container against a *copy* of the tree (so no Linux-built
`node_modules` landed in the working tree). If Node 24 + npm 11 are installed on
the VM, just use `npm run check` normally — much simpler.

### e) Browser testing from a container hits CORS

The API allows only `http://localhost:3000` and `http://127.0.0.1:3000` in dev. A
containerised browser reaching `host.docker.internal:3000` is rejected **403**.
Fix used: run the browser on the compose network with Chromium's
`--host-resolver-rules=MAP localhost frontend`, so the page's Origin really is
`http://localhost:3000`.

---

## 8. Running and verifying

```bash
# start (requires backend/.env)
docker compose --env-file backend/.env up --build

# app        http://localhost:3000   → "Login as Development Admin"
# report     http://localhost:3000/finance/rebate-tracker
# api        http://localhost:5000/api/finance/rebate-tracker
```

Seeded users: `dev-admin@clickless.local`, `dev-manager@clickless.local`,
`dev-bdm@clickless.local`. Log in as any of them via
`POST /api/dev/login-as {"email": "..."}` (non-production only).

> The seeded manager and BDM correctly see **0 rows** — their synthetic emails
> resolve to leader key `dev`, which matches no real leader in the tracker, and
> the seeded BDM's region has no leader at all. **That is correct fail-closed
> behaviour, not a bug.** To demo real scoping, create a region led by an email
> whose first token matches a real leader (e.g. `linda@eskimi.com` → 67 rows) and
> clean it up afterwards.

Gates:

```bash
npm run check:fast                       # format, lint, typecheck
npm run check                            # + all tests + builds
npm --prefix backend test -- src/services/rebateTracker
npm --prefix frontend test -- src/pages/finance
```

---

## 9. Outstanding work

In rough priority order.

1. **The client one-pager PDF is NOT built.** The calculator's
   "📄 Client one-pager (PDF)" button from the artifact — a branded Eskimi status
   sheet with progress thermometer, tier ladder and value-per-tier bars, rendered
   via `html2canvas` + `jsPDF`, with multi-annex support and a period selector —
   was never ported. Everything else in the artifact was. The spec is
   `HOW_I_BUILT_THE_TABS.md` §"Client one-pager (PDF)" and the implementation is
   in `dashboard.html` (search `LOGO_WHITE`, `buildOnePager`, `computeAnnex`).
   **This is the main known gap.**
2. **Switch the data source to ClickHouse** once Samrat's table exists. The seam
   is `RebateAnnexSource` in `RebateTrackerService.ts` — a single `getAnnexes()`
   method. Write a second implementation and pass it to the constructor;
   controller, route, payload shape and every component stay unchanged. Two
   decisions at that point, both noted in `docs/rebate-tracker-metrics.md`:
   whether the derivations move into the warehouse, and whether the endpoint
   should still ship the whole book in one response (it should not, if the table
   carries years of history).
3. **`.gitattributes`** for the CRLF bug (§7b).
4. **Data quality for Finance:** 8 annexes have no regional leader and 4 have no
   BDM (some literally `???`). They are invisible in every regional view.
5. **One CSV precision loss:** the Mediacom Limited spend-bonus margin is
   `0.12562339608881967` in the xlsx but `13%` in the CSV export, so the page
   shows 13%, not 12.56%. Every other field reconciles exactly. Resolves itself
   when ClickHouse replaces the CSV.

### Deliberate deviations — do not "fix" without asking

- **Info-icon tooltips.** The repo's Sales Leadership convention is "no info
  icons; a card opens a breakdown". This report uses `?` tooltips because the
  approved artifact does, and its tooltip copy is the **definition of record**
  for each figure.
- **The artifact's CSS was ported verbatim**, scoped under `.rebate-cockpit`, and
  the report keeps its **own** light/dark toggle. It was never designed against
  the app-wide Tailwind theme. The requirement was "exactly the same UI".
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

The repo's mandated procedure: write the intended rule and a worked synthetic
example, identify the data source, add a focused test, compare at the real
boundary when authorised, and record whether the result was **code-verified** or
**owner-approved**. Then update `docs/rebate-tracker-metrics.md` in the same
change — it is the definition of record, and the tooltip copy in `tips.ts` must
agree with it.
