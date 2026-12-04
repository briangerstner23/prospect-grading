# Grading programme handoff: the brief

Written 4 Dec 2026 for the development team taking over WLIQ's grading work. Read this page first.
It says what you are being handed, what state it is in, what will break soon, and what to do in the
first weeks. Project managers plan the detail; this page and the five documents behind it are the
material to plan from.

Every number here was measured on 4 Dec 2026 unless a date is given. Numbers go stale. The last
section says how to measure them again.

---

## 1 · What you are being handed

WLIQ sells white-label development and production work to marketing agencies. "Grading" is how WLIQ
decides which agencies deserve time: which prospects to chase, which clients to invest in, and which
former clients to win back. The owner built it over six months with AI coding sessions and is now
handing it to a development team.

It is a programme of three "books". One is live, one is built and never shipped, one is not built.

| Book | Question it answers | Who uses it | State | Where it lives |
|---|---|---|---|---|
| **Book 1: Prospect Book** | Which agencies that are not yet clients should sales chase first? | Sales, the owner | **Live.** Scores every night. | This repository, and a hosted Supabase database |
| **Book 3: Client Book** | How good is each existing client, on economics and on partnership? | Account managers, the owner | **Built, not shipped.** Code and data sit on an unmerged branch of a private repository. No working page outside a private document. | Private repository `wliq-momentum`, branch `claude/client-grading-mvp-plan-nszifm` |
| **Book 2: Win-back** | Which lapsed or cold former clients are worth re-engaging? | Sales | **Not built.** A definition and a planning row exist. No specification, no code. Win-back runs by hand today. | Planning pages only |

Around the books sit four more things you need to know about:

- **The Grading Register.** A set of numbered owner rulings (PRO-0 to PRO-18 for prospects, plus
  client-side series). The repositories call it the authority. It has not been updated since about
  12 Sep 2026 and several later owner decisions are recorded elsewhere. See `04-register-crosscheck.md`.
- **Three more records of owner decisions**: two logs in the owner's planning workspace, and
  `docs/DECISIONS.md` in this repository. That makes four records with no stated order of
  precedence between them. This is decision D1.
- **Two older client-grading methods still in circulation**: a planning-workspace scoreboard and an
  AI skill that prints a different scale. The three methods use overlapping tier words for different
  things.
- **Other systems in the same database** that are not part of grading: a meeting-automation product,
  a separate cold-outreach pipeline built by another AI tool, a sales scorecard, marketing tables.
  You do not own them. You share a database with them.

---

## 2 · The Prospect Book in five sentences

One row per agency. Four separate reads (fit, qualification, potential, signals) plus deal health,
never added into one score. The output is a position on a grid (how ready they are, by how much they
could be worth), then a tier word that is always printed as "anticipated" and "unvalidated". All
thresholds live in a versioned rubric file, not in code; the scoring engine is a pure function with
tests. Facts arrive from the CRM, call recordings, notes and websites; a machine may propose a fact,
but a rule set decides when a person must approve it.

Method: `02-prospect-book-record.md` §2. Code: `03-prospect-book-code.md`.

---

## 3 · What is running today

| Thing | State on 4 Dec 2026 |
|---|---|
| Agencies in the book | 1,122 accounts (1,101 after merges); 1,038 certified as coming from the sales roster; 866 rows on the board |
| Nightly scoring | Runs 06:15 UTC. Succeeded every night from 11 Nov to 3 Dec, about 6 seconds a run, 1,100 agencies scored. |
| Active rubric | 0.1.7 (since 18 Sep). Draft 0.2.1 is registered and held. |
| Edge functions | Six for the Prospect Book, all deployed. Versions in `05-decisions-and-work.md` §4. |
| Scheduled jobs | Twelve active database cron jobs: roster re-read, notes sweep, auto-confirm, events, score, watchdog, monthly lift, reconcile snapshot. No job failed in the last 14 days. |
| CRM and call webhooks | Live. 317 CRM deliveries and 51 call deliveries in the last 7 days. |
| CI | Green on every scheduled run since 27 Nov (tests plus the record-versus-running reconcile). |
| **New evidence** | **Stalled.** The pipeline runs but learns almost nothing: no fact has been written since 17 Nov, the CRM-notes reader has pulled no note since 13 Nov, the sales-meeting reader last ran on 12 Nov with 41 meetings waiting, and the claim-support check has not run on any candidate since 18 Sep. |
| The board | A public page (no sign-in) that lists agencies in chase order with a dossier per agency. A signed-in back office for review queues. Both are single HTML files served by GitHub Pages. |
| People with a login | Two owner seats, one sign-in account, last used 17 Sep. **No raters.** |
| Review queues | 2,356 proposed facts, 1,798 identity matches and 257 roster-drift rows waiting for a person. Nobody is working them. |
| Outcomes | None recorded. The loop that would check whether the grades predict anything has no data. |
| Tests | 31 test files, about 5,000 checks, all pass. They need Node 22 and nothing else. |

---

## 4 · What to know before you touch anything

1. **The repository is public and the data is not.** No agency name, staff name, contact, dollar
   figure tied to a company, or data export may ever be committed here. A script checks for agency
   names, but only when someone runs it with the roster (`scripts/no_prospect_names.ts`). Run today
   it reports 28 older hits, nearly all ordinary words (`05-decisions-and-work.md` §4).
2. **The database is production and shared.** There is no staging copy. Other systems write to the
   same project. Every Prospect Book object is prefixed `pb_`; touch nothing else. Another system's
   views read six `pb_` tables directly, so a migration that reshapes one of them fails, and the
   same migration with `CASCADE` silently deletes that system's views. Never use `CASCADE` here.
3. **Everyone connects as the database administrator.** The separation between systems is a written
   rule, not a lock. Setting up proper roles is early work (W6).
4. **The record and the running system drift apart.** Changes have been applied to the database with
   no file in the repository, more than once. A reconcile script compares the two and CI runs it on
   a schedule; it is green today. It checks the Prospect Book only, and `CLAUDE.md` is already wrong
   in about ten places (`05-decisions-and-work.md` §5). Trust measurements over prose, including
   this page.
5. **The written rules are long and partly stale.** `CLAUDE.md`, `docs/DECISIONS.md` (70 sections,
   six section numbers used twice) and `docs/RUNBOOK.md` are the working record. `README.md` and
   several comments describe September. `02-prospect-book-record.md` §12 lists what is stale.
6. **Tier words are not validated.** No grade has been checked against an outcome. Do not build
   alerts, automation or reporting that treats a tier as a forecast. On the client side, the review
   found that billing cadence predicts churn better than the grade does.
7. **Two known defects affect correctness now.** A CRM webhook path marks agencies as certified
   when the rule says only the nightly check may (W4), and both webhooks read the account list
   without paging, so accounts past the first 1,000 are invisible to matching (W5). The book passed
   1,000 accounts.
8. **The Client Book has no proper home.** It reproduces byte for byte from its branch and its 10
   test suites pass, but it lives on a feature branch of another product's repository, its build
   scripts point at paths that no longer exist, and its published page exists only as a private
   document. The branch also carries real client data by an earlier governance ruling. Who may see
   that data is decision D4 and comes before any access is granted.
9. **Orbit is the delivery system of record and is read-only to this programme.** Nothing in grading
   writes to it. The same goes for the cold-outreach pipeline's tables.
10. **One change stream at a time.** Most past incidents came from parallel sessions each writing
    their own version of the truth. Start from `main`, finish or park before starting the next
    thing, and file every database change as a migration before calling it applied.
11. **The CRM is being replaced.** The company is retiring its current CRM in favour of the CRM
    module of its delivery system (stated in an owner task of 29 Nov 2026; no date given). The
    Prospect Book takes its roster, deals, stages and notes from the current CRM through four
    webhooks, a nightly crawl and a stored field map. Plan the switch before investing in that
    intake (D26, W29).

---

## 5 · Dates that will bite

| Date | What happens | What to do |
|---|---|---|
| **16–17 Dec 2026** | All nine owner overrides on the board expire. The affected agencies fall back to the engine's tier. Nothing on the board warns of it. | The owner renews or lets each lapse (D12). Then show expiring overrides on the board (W2). |
| **25 Dec 2026** | The test suite goes red with no code change. Hand-verified rows in the research-conformance ledger are valid for 45 days and were last verified on 9 Nov. | Re-verify the rows and update their dates before 24 Dec (W1). |
| **1st of each month, 07:30 UTC** | The monthly lift snapshot runs. It stores numbers nobody reads yet. | No action. Know that it exists. |
| **Every night, 05:00–07:00 UTC** | The nightly chain runs (roster, notes, auto-confirm, events, score, watchdog). | Do not deploy or migrate inside this window. |

---

## 6 · Decisions that belong to the owner

The team cannot settle these in code. The full list, with the current default for each, is
`05-decisions-and-work.md` §1. The ones that block planning:

| ID | Decision | Why it blocks |
|---|---|---|
| D1 | Which record of decisions binds, and a sitting to bring it up to date | Four records disagree. The team cannot tell which ruling to build to. |
| D2 | Who owns rulings after handoff, and who the two raters are | Review queues have no one assigned. Every method change needs a named decider. |
| D4 | Whether the development team may see real client data | Decides whether the Client Book is handed over as is or scrubbed first. |
| D5 | Where the Client Book lives (merge the branch, or its own repository) | Nothing on the client side can start until it has a home. |
| D6 | Whether this repository stays public | Its history holds agency names from September. Staying public keeps the no-names discipline on every commit. |
| D12 | The nine overrides expiring 16–17 Dec | Dated. |
| D14 | Whether lapsed clients belong in Book 1 or wait for Book 2 | Without it, lapsed clients are graded twice or not at all. |
| D17 | Which client grade is "the" grade in practice, and what happens to the two older methods | Three methods and three tier vocabularies are in use. |
| D20 | Commission a Book 2 specification | Nothing to build from today. |
| D26 | When the CRM is replaced, and what the Prospect Book reads from its successor | The book's whole intake is built on the current CRM. |

---

## 7 · Suggested order of work

A starting sequence for the project managers. Item numbers refer to `05-decisions-and-work.md` §3.

**Week 1: access, safety, the two dates.**
Get access per `01-programme-map.md` §7. Run the five-minute orientation check in §9 below. Re-verify
the conformance rows (W1). Get the owner's answer on the overrides (D12, W2). Hold the owner session
on D1, D2, D4, D5 and D6. Read the access review in the confidential companion and close its findings
(W3).

**Weeks 2–3: stop the known bleeding in the Prospect Book.**
Fix the two webhook defects (W4, W5). Find out why new evidence stopped arriving and restart it
(W7). Set up database roles and remove the blanket tool approvals (W6). Sweep the stale documents
and delete the dead bundles (W8). Make the migration folder replayable (W9).

**Weeks 4–6: finish what was started.**
Complete or park the sales-meeting reader rollout (W13). Name raters and work the queues down, or
change the rules so they do not grow (W14). Refresh the CRM field map (W15). Run the collection
sprint that the held rubric 0.2.1 is waiting for (W16).

**In parallel, once D4 and D5 are answered: give the Client Book a home.**
Move it, make its build scripts portable, bring its documents up to date, publish its page somewhere
real, roll its measurement window forward (W22–W25).

**After that: the parts that were designed and never built.**
The outcome loop (W17), the promotion bridge between the books (W26), Book 2 (W27), and the CRM
switch (W29), which may have to come sooner depending on D26.

---

## 8 · The package

Public, in this folder:

| File | What it is | Read it when |
|---|---|---|
| `README.md` | This brief | First |
| `01-programme-map.md` | Every system, where it lives, who owns it, how data flows, what access you need, the vocabulary | Before asking for access |
| `02-prospect-book-record.md` | The Prospect Book's product brief, method, rules, a section-by-section index of all 70 decisions, open rulings, backlog, runbook index, incident history, glossary | Before changing behaviour |
| `03-prospect-book-code.md` | Module-by-module code specification, data flow, engine contract, function contracts, build and deploy, code health, invariants | Before changing code |
| `04-register-crosscheck.md` | Every Register ruling the code cites, checked against the Register's actual text | Before relying on a PRO number |
| `05-decisions-and-work.md` | Owner decisions, dated deadlines, the ranked work list, live measurements, what was not verified | To plan |

Confidential companion, **not in this repository** (it describes private systems, client-side detail
and access findings). The owner holds it and shares it with the development lead directly:

| File | What it is |
|---|---|
| `C0-README.md` | Cover page and reading order |
| `C1-client-book-register-skill.md` | The Client Book specification, the Register's files, the older grading skill, the meeting-automation product, the unmerged branches, client-side risks |
| `C2-live-database.md` | The live database: every schema and object, who owns it, health, scheduled jobs, access review and findings, differences between the record and what is running |
| `C3-external-assets.md` | Every planning page, document, shared file and published page that belongs to the programme, with identifiers, and what is missing |

The repository's own documents stay authoritative for detail. Start at `docs/START-HERE.md`, then
`CLAUDE.md`, then `docs/DECISIONS.md` and `docs/RUNBOOK.md`.

---

## 9 · Prove you are oriented (five minutes)

```bash
git clone https://github.com/briangerstner23/prospect-grading && cd prospect-grading
npm test                 # Node 22+. Expect every file to pass. No install step, no dependencies.
ls core/rubric*          # eleven rubric files; the database says which one is active
```

Then, with database access (read-only is enough):

```sql
select version, status from pb_rubric_versions order by created_at;      -- one row is 'active'
select jobname, schedule, active from cron.job order by jobname;         -- the scheduled jobs
select source, status, max(started_at) from pb_runs group by 1, 2;       -- did last night run
select pb_reconcile_state();                                             -- record vs running
```

If the active rubric, the job list or the function versions differ from this package, the package is
out of date, not the database. Say so and update the page.

---

## 10 · What this review did not verify

- The public board and back-office pages were not loaded. Their addresses come from the repository.
- GitHub Actions secrets, the Pages configuration, the four CRM webhooks and the call-recorder
  webhook could not be read. Confirm each in its own settings screen.
- Reconcile was run offline against a state read from the database (0 failures, 1 warning). The
  live script needs a route to the database host, which the review machine did not have.
- Whether sign-up is open on the project's sign-in service was not checked. It decides how serious
  one access finding is (confidential companion, C2).
- Whether the CRM really has no note newer than 12 Nov was not checked against the CRM itself.
- Database request-row limits were not read from the hosting settings. The paging defect assumes the
  platform default of 1,000 rows.
- Nothing in the database was changed. Nothing was deployed. No migration was applied.
