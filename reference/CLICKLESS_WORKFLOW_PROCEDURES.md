# Clickless — how Gazi moves work between his laptop, the office VM and GitLab

**Read this at the start of any Clickless session, on either machine, before
running a single git command.** It tells you which of two workflows is active,
and what you are and are not allowed to do on the machine you are running on.

Owner: **Gazi** (`gazi@eskimi.com`).
Written 2026-09-23. Applies to the Clickless repository and to any future
project that lives in the same GitLab.

> This document covers **how code travels**. It does not cover what the code
> does. For the Finance Rebate Tracker itself see
> `REBATE_TRACKER_PROJECT_OVERVIEW.md` (the project story) and
> `REBATE_TRACKER_HANDOFF.md` (the deep technical briefing), both in this folder.

---

## 0. The cast, the machines, the constraint

| | |
| --- | --- |
| **Laptop** | Gazi's own PC. Repo at `C:\Sohan\Eskimi\codebase\clickless`. This is where development has historically happened. |
| **VM** | Office virtual machine Gazi has access to. Repo at `C:\work\clickless`. Bundles are staged in `C:\work`. |
| **GitLab** | `git@gitlab.eskimi.com:eskimi/miscellaneous/clickless.git` |
| **Saugata** | Automation engineer. **He reviews and merges the merge requests.** Nothing reaches `main` without him. |

**The constraint that causes all of this:** the laptop has a VPN/network problem
and **cannot reach GitLab over SSH**. The symptom is exactly this:

```
ssh: connect to host gitlab.eskimi.com port 22: Permission denied
fatal: Could not read from remote repository.
```

The laptop can `commit` perfectly well. It cannot `push`, `fetch`, `pull` or
`git ls-remote`. **The VM has no such problem** and the *same SSH key* is
installed there, so it pushes normally.

That single fact is why Procedure-1 exists.

---

## 1. First thing every session: work out where you are

Do not assume. Run these two checks before planning anything.

```bash
pwd                       # C:\Sohan\Eskimi\codebase\clickless  -> laptop
                          # C:\work\clickless                   -> VM

git ls-remote origin -h 2>&1 | head -3
                          # "Permission denied" / "Could not read" -> laptop (offline)
                          # a list of refs                         -> VM (online)
```

Then work out which procedure is running:

- Gazi says something like **"I will continue the development work from this
  VM"** → **Procedure-2**. Everything happens on the VM. No bundles.
- Otherwise, on the laptop, with GitLab unreachable → **Procedure-1**. Develop
  and commit here; the VM does the pushing.
- If it is genuinely ambiguous, **ask**. Guessing wrong here creates duplicate
  commits or a branch that exists in two divergent copies.

---

## 2. Procedure-1 — develop on the laptop, push from the VM (the bundle relay)

**This is what was actually used to deliver the Finance Rebate Tracker.**

The relay vehicle is a **git bundle**: a single file containing real git objects
and refs. It is not a remote and not a zip of the working tree — it is a
transportable slice of the repository that the other machine can `clone` from or
`fetch` from, with full history and nothing lost.

### The loop, end to end

```
  LAPTOP                         VM                          GITLAB
  ------                         --                          ------
  1 develop
  2 commit  ------ bundle ---->  3 fetch from bundle
                                 4 git push  ---------------> 5 MR opened
                                                              6 Saugata merges
                                 7 pull main <-------------- (main updated)
  9 fetch from bundle <-- bundle 8 bundle main
  10 continue developing
```

### Step 1–2 — laptop: develop and commit

Normal work. Branch per task, follow `AGENTS.md`.

```bash
cd /c/Sohan/Eskimi/codebase/clickless
git checkout -b feat/<short-task-name>
# ...work...
git add -A && git commit
git status          # must be clean before bundling
```

**Do not attempt `git push` from the laptop.** It will fail. That is expected,
not a problem to debug.

### Step 2 — laptop: create the bundle

```bash
git bundle create "/c/Sohan/Eskimi/transfer/clickless-$(date +%Y%m%d).bundle" --all
git bundle verify  "/c/Sohan/Eskimi/transfer/clickless-$(date +%Y%m%d).bundle"
```

`--all` packs **every local branch and tag with full history**. It is bigger than
strictly necessary but it is the safe default: it can never fail because the
receiving side is missing a base commit. (If the VM already has a recent clone
and the bundle is inconveniently large, an incremental bundle
`git bundle create out.bundle main..feat/<task>` also works — but only if the
VM's `main` really contains that base. Verify before relying on it.)

Copy the `.bundle` file to the VM by whatever transfer you normally use, and put
it in **`C:\work`**.

### Step 3 — VM: get the commits out of the bundle

**First time only** (no clone on the VM yet):

```bash
cd /c/work
git clone clickless-YYYYMMDD.bundle clickless
cd clickless
git remote set-url origin git@gitlab.eskimi.com:eskimi/miscellaneous/clickless.git
```

> A clone from a bundle sets `origin` to the **bundle file**. You must repoint
> `origin` at GitLab or the push will go nowhere useful.

**Every time after that** (a clone already exists on the VM):

```bash
cd /c/work/clickless
git bundle verify /c/work/clickless-YYYYMMDD.bundle
git fetch /c/work/clickless-YYYYMMDD.bundle "refs/heads/*:refs/remotes/laptop/*"
git checkout -B feat/<short-task-name> laptop/feat/<short-task-name>
git log --oneline -3          # confirm it is the commit the laptop made
```

### Step 4 — VM: push

```bash
git push -u origin feat/<short-task-name>
```

**Push only when Gazi asks for it.** Per `AGENTS.md`, delivering to the remote is
an explicit request, not something that follows automatically from a commit.

### Step 5–6 — the merge request

Open the MR against `main` (GitLab web UI, or `glab mr create` if installed).
**Saugata reviews and merges it.** Do not merge it yourself and do not push to
`main` directly.

### Step 7 — VM: pull the updated main

Once Saugata confirms the merge:

```bash
cd /c/work/clickless
git checkout main
git pull --ff-only
git log --oneline -3
```

### Step 8 — VM: bundle main back for the laptop

```bash
git bundle create "/c/work/clickless-main-$(date +%Y%m%d).bundle" --all
git bundle verify  "/c/work/clickless-main-$(date +%Y%m%d).bundle"
```

Copy that file back to the laptop.

### Step 9 — laptop: absorb the updated main

Fetch into remote-tracking refs first, then fast-forward. This mirrors exactly
what a normal `git pull` would have done, and it refuses rather than clobbers if
something unexpected happened.

```bash
cd /c/Sohan/Eskimi/codebase/clickless
git bundle verify /c/Sohan/Eskimi/transfer/clickless-main-YYYYMMDD.bundle
git fetch /c/Sohan/Eskimi/transfer/clickless-main-YYYYMMDD.bundle \
          "refs/heads/*:refs/remotes/origin/*"
git checkout main
git merge --ff-only origin/main
git log --oneline -3
```

If `--ff-only` refuses, **stop and report it**. It means the laptop's `main` has
commits the VM's `main` does not, and quietly merging or resetting would lose or
duplicate work. That is a question for Gazi, not something to improvise past.

The delivered feature branch can be deleted on the laptop once its work is
visibly in `main`:

```bash
git branch -d feat/<short-task-name>
```

### Step 10 — laptop: carry on

Back to step 1 for the next task.

### Procedure-1 rules

- **The laptop never pushes and never fetches from GitLab.** Its `origin` URL
  stays pointed at GitLab, but every transfer is done against a bundle *file
  path*, explicitly.
- **The VM is a courier, not a second development machine**, in this procedure.
  Do not start editing code on the VM while Procedure-1 is running — the laptop
  is the source of truth, and edits made on the VM will be overwritten or will
  diverge.
- **Bundles are one-directional per trip.** Laptop→VM carries the feature
  branch. VM→laptop carries the updated `main`. Do not try to make one bundle do
  both jobs in one hop.
- **Always `git bundle verify` before fetching from a bundle.** A truncated copy
  is the most likely transfer failure, and verify catches it immediately.
- **Never force-push** and never rewrite history that has been bundled out. Two
  machines holding the same commits is precisely the situation where a rewrite
  causes real damage.

---

## 3. Procedure-2 — everything on the VM (no laptop, no bundles)

**Not used yet. This is the intended simpler workflow going forward**, for this
project or the next one.

**Trigger:** Gazi says something to the effect of
**"I will continue the development work from this VM."**
When you hear that, Procedure-1 is off. There are no bundles at all.

### The loop

```bash
cd /c/work/clickless

# 1. start from current main
git checkout main
git pull --ff-only

# 2. task branch
git checkout -b feat/<short-task-name>

# 3. develop, following AGENTS.md
docker compose --env-file backend/.env up --build     # real read-only ClickHouse
# ...work, run the narrowest validation, then the broader gate...

# 4. commit
git add -A && git commit

# 5. push — only when Gazi asks
git push -u origin feat/<short-task-name>

# 6. open the MR against main; Saugata merges it

# 7. after he confirms the merge
git checkout main
git pull --ff-only
```

That is the whole procedure. No bundle, no file copying, no second machine.

### If the laptop still holds unpushed work when Procedure-2 starts

Do one final Procedure-1 relay (steps 2→4) to get it onto GitLab **before**
switching. Otherwise that work is stranded on a machine that can no longer
deliver it. Say so explicitly rather than assuming Gazi has already handled it.

### One thing to carry across

The source materials in `C:\Sohan\Eskimi\Power BI Files\Rebate Dashboard Project`
(`dashboard.html`, `HOW_I_BUILT_THE_TABS.md`, the CSV, and these three MD files)
live on the **laptop** and are **not in the repository**. Under Procedure-2 they
must be copied to the VM as well, or the VM session loses the calculation spec
and the approved-artifact reference.

---

## 4. What stays true in both procedures

These come from `AGENTS.md` in the repo root, which is canonical and overrides
anything here.

- **`AGENTS.md` first.** `CLAUDE.md` only points at it.
- **Branch per task.** Descriptive name. Do not move a dirty worktree to another
  branch.
- **Commit when one coherent change is complete** and its checks pass. Never
  commit secrets, generated output, or unrelated user changes. Note that the
  migrate container rewrites `backend/database_schema.sql` on every start —
  **never commit that file**.
- **Push only when asked.** A finished, validated commit is not a push request.
- **Never force-push, never rewrite shared history** without explicit approval.
- **`main` is merged by Saugata via MR.** Never push to `main`, never
  self-merge.
- **Production is out of scope by default.** Not the deployment guide, not a
  prod host, not even a read-only command. A merged feature is *not* a
  deployment request. It takes a separate, explicit ask.
- **Report honestly** at handoff: what changed, which checks actually ran, what
  failed, and whether the branch was committed and whether it was pushed.

---

## 5. Quick reference

| I want to… | Procedure-1 | Procedure-2 |
| --- | --- | --- |
| Write code | Laptop | VM |
| Commit | Laptop | VM |
| Push | **VM only** | VM |
| Open MR | From VM / web UI | From VM / web UI |
| Merge to `main` | Saugata | Saugata |
| Get `main` back | VM pulls → bundle → laptop fetches | VM pulls directly |
| Bundle staging | `C:\Sohan\Eskimi\transfer` (laptop), `C:\work` (VM) | not used |

**One-line summary for a fresh session:**
*Procedure-1 = develop and commit on the laptop, relay by git bundle to the VM,
push and open the MR from the VM, Saugata merges, bundle `main` back to the
laptop. Procedure-2 = do all of it on the VM.*
