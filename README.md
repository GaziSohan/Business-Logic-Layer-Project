# Business Logic Layer Project

My own record of the Business Logic Layer work I did at Eskimi: writing down, in plain
language, what every number on the Clickless commercial reports actually means, and
checking each one against the SQL the report really runs.

The audience for the write-ups was commercial leadership, so everything is written in
simple words with a worked example for every metric.

## What is in here

| File | What it is |
|---|---|
| `SALES_LEADERSHIP_KPI_CARDS_BUSINESS_LOGIC.md` | The main deliverable. KPI Cards 1-10 and Visuals 11-24 of the Sales Leadership report. For each one: business formula, SQL match check, conditions, worked example. |
| `DAILY_TRACKER_BUSINESS_LOGIC.md` | The same treatment for the Daily Tracker report (Forecast tab, region roll-up, Big 6 tab). |
| `conversation/FULL_CONVERSATION.md` | The complete working session in which the two files above were built - every question I asked and every answer, in order. This is the method, not just the result. |
| `reference/CLICKLESS_WORKFLOW_PROCEDURES.md` | How I moved work between my laptop and the office VM using a git bundle when the VPN blocked GitLab. |
| `reference/REBATE_TRACKER_PROJECT_OVERVIEW.md` | The Finance Rebate Tracker report I built in Clickless, start to finish. |
| `reference/REBATE_TRACKER_HANDOFF.md` | The handoff note for that same report. |

Also in the folder, not in git (see `.gitignore`): two meeting recordings (`.mp4`) and the
earlier Power BI measure documents (`.docx`, `.xlsx`).

## How each metric is written up

Every card and visual follows the same shape, kept short on purpose:

1. **What it is** - one line.
2. **Formula** - one line, in business words with the real field names.
3. **Example** - real numbers worked through.
4. **The rules / Conditions** - a short bullet list.
5. **SQL match** - whether the query I was given is the one the report actually runs.

## One thing recorded but not fixed

The Daily Tracker Forecast tab reads **WFS** from a different source than the Sales
Leadership report does, and the Sales Leadership definition is the agreed correct one.
Five differences, all pushing the Daily Tracker number up, including double-counting
against Booked Revenue. Written up in full in `DAILY_TRACKER_BUSINESS_LOGIC.md`.
Decision was still pending when I left.

## Continuing this later

Open this folder in VS Code and start Claude Code in it. The conversation log gives the
full context, so you can pick up from any point without re-explaining the project.

To push to a private GitHub repo:

```bash
cd "C:\Sohan\Eskimi\Business Logic Layer Project"
git add .
git commit -m "Business Logic Layer project"
git remote add origin https://github.com/<your-username>/<your-repo>.git
git branch -M main
git push -u origin main
```

Create the repo on GitHub as **private** first, and leave it empty (no README) so the
first push is clean.
