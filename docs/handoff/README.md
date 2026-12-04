# Grading programme handoff: the brief

Written 4 Dec 2026 for the development team taking over WLIQ's grading work. Read this page first.
It says what you are being handed, what state it is in, what will break soon, and what to do in the
first weeks. Project managers plan the detail; this page and the five documents behind it are the
material to plan from.

Every number here was measured on 4 Dec 2026 unless a date is given. Numbers go stale. Section 9
says how to measure them again. This is revision 2 of the page, also 4 Dec 2026.

> **The headline problem: the Prospect Book has stopped learning.** It scores every night, on old
> information. The sales team moved from Pipedrive to Orbit CRM in November 2026, and the book reads
> only Pipedrive. What its readers still pick up waits for a person to approve, and no person has
> approved anything since September. The owner names this a big error (4 Dec 2026). The evidence is
> in §3. The work is W29 and W7 in `05-decisions-and-work.md`. After access and safety, it comes
> first.

---

## 1 · What you are being handed

WLIQ sells white-label development and production work to marketing agencies. "Grading" is how WLIQ
decides which agencies deserve time: which prospects to chase, which clients to invest in, and which
former clients to win back. The owner built it over six months with AI coding sessions and is now
handing it to a development team.

It is a programme of three "books". One is live, one is built and never shipped, one is not built.
The book numbers come from the owner's planning workspace (Notion) and are not a build order.

| Book | Question it answers | Who uses it | State | Where it lives |
|---|---|---|---|---|
| **Book 1: Prospect Book** | Which agencies that are not yet clients should sales chase first? | Sales, the owner | **Live.** Scores every night. | This repository, and a hosted Supabase database |
| **Book 3: Client Book** | How good is each existing client, on economics and on partnership? | Account managers, the owner | **Built, not shipped.** Code and data sit on an unmerged branch of a private repository. No working page outside a private document. | Private repository `wliq-momentum`, branch `claude/client-grading-mvp-plan-nszifm` |
| **Book 2: Win-back** | Which lapsed or cold former clients are worth re-engaging? | Sales | **Not built.** A definition and a planning row exist. No specification, no code. Win-back runs by hand today. | Planning pages only |

Around the books sit four more things you need to know about:

- **The Grading Register.** A set of numbered owner rulings (PRO-0 to PRO-18 for prospects, plus
  client-side series). This repository's rules say the Register overrides everything else. It
  stopped being updated around 12 Sep 2026, so later decisions are in three other places and the
  Register does not know about them. See `04-register-crosscheck.md`. Every ID prefix used in the
  package is listed in `01-programme-map.md` §8.
- **Three more records of owner decisions**: two logs in the planning workspace, and
  `docs/DECISIONS.md` in this repository. That makes four records. Two of them each claim to win on
  a conflict: the planning workspace says it does, and this repository says the Register does.
  This is decision D1.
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
| Agencies in the book | 1,122 accounts (1,101 after merges); 1,038 certified as coming from the sales roster; 866 rows on the board. The board is one row per company: duplicate records of a company collapse into one, and removed agencies and accounts outside the prospect and parked books are left out. |
| Nightly scoring | Runs 06:15 UTC. Succeeded every night from 11 Nov to 3 Dec, about 6 seconds a run, 1,100 agencies scored. |
| Active rubric | 0.1.7 (since 18 Sep). Draft 0.2.1 is registered and held. |
| Edge functions | Six for the Prospect Book, all deployed. Versions in `05-decisions-and-work.md` §4. |
| Scheduled jobs | Twelve active database cron jobs: roster re-read, notes sweep, auto-confirm, events, score, watchdog, monthly lift, reconcile snapshot. The scheduler recorded no failed job in the last 14 days. That means every job started; what the jobs achieved is the "New evidence" row. |
| CRM and call webhooks | Live. 317 Pipedrive deliveries and 51 call deliveries in the last 7 days. Since 16 Nov every Pipedrive delivery was written by an integration through Pipedrive's API, not by a person. |
| CI | Green on every scheduled run since 27 Nov (tests plus the record-versus-running reconcile). |
| **New evidence** | **Stalled.** Three facts have been written since 18 Nov, all by an automatic lane. No person has entered or approved a fact since September. Causes below. |
| The board | A public page (no sign-in) that lists agencies in chase order with a dossier per agency, and a signed-in back office for the review queues. `web/` holds four single-file pages (`board`, `index`, `dashboard`, `method`) served by GitHub Pages at `https://briangerstner23.github.io/prospect-grading/`. The address is the repository's record; the pages were not loaded in this review. |
| People with a login | Two rows hold the owner role. One sign-in account exists, last used on 17 Sep. Nobody holds the rater role. |
| Review queues | 2,356 proposed facts, 1,798 identity matches and 259 open roster-drift rows waiting for a person. Nobody is working them. |
| Outcomes | None recorded. The loop that would check whether the grades predict anything has no data. |
| Tests | 31 test files, about 5,000 checks, all pass under `npm test`. They need Node 22 and nothing else. The agency-names check is not part of `npm test`, because it needs the roster; it reports 28 older hits today (§4 item 1). |

### Why the book stopped learning

Measured 4 Dec 2026. Seven causes, heaviest first.

| # | Cause | Evidence | Work |
|---|---|---|---|
| 1 | **Sales moved to Orbit CRM. The book reads only Pipedrive.** | The last change a person made in the Pipedrive app was in the week of 9 Nov. The newest Pipedrive note is dated 12 Nov (checked in Pipedrive itself). Orbit CRM on 4 Dec holds 1,396 organisations and 1,794 deals, 222 of them open, with 77 deals created in the last 30 days and records edited that day. | W29 |
| 2 | **What still arrives from Pipedrive is written by an integration, not by people.** | Every Pipedrive webhook delivery since 16 Nov carries the change source `api`. It still moves roster cards (96 changed since 13 Nov) and creates accounts (22 since 13 Nov), so the roster looks alive. It carries no notes. Which integration writes it, and how long it keeps running, was not established. | W29 |
| 3 | **A CRM field edit has never updated a fact.** | The CRM webhook writes deals, accounts, contacts and signals. It does not write facts. All 5,741 CRM facts are dated 9 Sep, the day of the seed. An agency type, a service list or a size changed in the CRM after that day has never reached a grade. | W29 |
| 4 | **Everything the readers learn waits for a person, and nobody reviews.** | A person last reviewed a fact candidate in September (23 that month, none since). Of the 687 candidates created since 10 Nov, 50 were approved automatically and 522 still wait, every one in the lane that needs a person: 163 disagree with what the book holds, 146 have no support verdict, 123 are judgements, 74 are two records disagreeing, 16 have no quote. | D2, W14 |
| 5 | **The claim-support check is not scheduled.** | `pb-verify` gives each claim a verdict (states, implies, unsupported), and the automatic lanes depend on it. Nothing runs it. 1,315 of the 2,356 waiting claims have no verdict. | W7 |
| 6 | **The sales-meeting reader was never switched on.** | 176 internal recordings are registered, 41 wait to be read, no proposal has been written. Its schedule migration is not applied. | W13 |
| 7 | **The other inputs were one-time loads.** | Websites, enrichment and the delivery-system snapshot were read once in September. The mail channel has no credential. CRM signals stop on 6 Nov. | W19 |

What does get through: three facts since 18 Nov, all from call summaries, all approved by an
automatic lane. Facts written per month: 483 in late September, 99 in October, 298 in November, 3 so
far in December. The notes reader itself is not broken. Its cursor sits exactly on the newest
Pipedrive note; the notes stopped, not the reader.

What Orbit CRM holds that the book would read (its configuration was read on 4 Dec; nothing was
written):

| The book reads from Pipedrive today | In Orbit CRM |
|---|---|
| Cards in the "Client Journey" pipeline: the roster, the certification test, the stage chip on the board | An organisation's lifecycle stage. Eleven values: New, Schedule Sales Call, Sales Call Done, Quoting, Quote Lost, Active Client, Inactive Client, Past Client, Lost Client, Unqualified/DNC, Friends of WLIQ. |
| Deals: stage, value, won and lost | Deals in seven stages (Discovery, Quoted, Refine/Discussion, Verbally Accepted, PA sent, Unresponsive, On Hold), with won, lost, lost reasons and a linked delivery project |
| Custom fields on organisations and deals (69 in the stored field map) | 48 custom fields on leads, deals and people, including agency type (the ICP class), priority, a High/Medium/Low grade, a 1 to 5 qualification score, services, memberships and event history |
| Notes | Activities in seven types (call, meeting, email, waiting on, quotes, onboarding, LinkedIn conversation), deal notes and person notes |
| Four webhooks and a nightly crawl | Not established. The Orbit team has to say what the CRM offers: an API, events, or database access. |

Two things to raise with the owner while re-pointing. Orbit CRM carries its own grade and
qualification score on a deal, which makes a fourth grading vocabulary (D17). And Orbit CRM keeps
clients and leads in one organisation list, which bears on where lapsed clients belong (D14).

---

## 4 · What to know before you touch anything

1. **The repository is public and the data is not.** No agency name, staff name, contact, dollar
   figure tied to a company, or data export may ever be committed here. A script checks for agency
   names, but only when someone runs it with the roster (`scripts/no_prospect_names.ts`). Run today
   it reports 28 older hits, nearly all ordinary words (`05-decisions-and-work.md` §4).
2. **The database is production and shared.** There is no staging copy. Other systems write to the
   same project. Every Prospect Book object is prefixed `pb_`; touch nothing else without the owner's
   say-so. Another system's views read six `pb_` objects directly (five tables and one view), so a
   migration that reshapes one of them fails, and the same migration with `CASCADE` silently
   deletes that system's views. Never use `CASCADE` here.
3. **Everyone connects as the database administrator.** The separation between systems is a written
   rule, not a lock. Setting up proper roles is early work (W6).
4. **The record and the running system drift apart.** Changes have been applied to the database with
   no file in the repository, more than once. A reconcile script compares the two and CI runs it on
   a schedule; it is green today. It checks the Prospect Book only, and `CLAUDE.md` is already wrong
   in about ten places (`05-decisions-and-work.md` §5). Where this page and the database disagree,
   the database is right. §9 gives four queries to check.
5. **The written rules are long and partly stale.** `CLAUDE.md`, `docs/DECISIONS.md` (70 sections,
   six section numbers used twice; this package tells the pairs apart as §28A and §28B, explained
   at the top of `02-prospect-book-record.md`) and `docs/RUNBOOK.md` are the working record. `README.md` and
   several comments describe September. `02-prospect-book-record.md` §12 lists what is stale.
6. **Tier words are not validated.** No grade has been checked against an outcome. Do not build
   alerts, automation or reporting that treats a tier as a forecast. On the client side, the Client
   Book's own validation (September 2026) found that billing cadence predicts churn better than the
   grade does.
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
11. **The CRM has already changed.** Sales moved from Pipedrive to the CRM module of Orbit in
    November 2026 (owner, 4 Dec 2026). The Prospect Book still takes its roster, deals, stages and
    notes from Pipedrive through four webhooks, a nightly crawl and a stored field map. Re-pointing
    that intake at Orbit CRM is the first build job (W29). It reads Orbit and never writes it; item
    9 still holds. The Register's PRO-6 says Orbit CRM "may not feed" the book, so the owner has to
    re-rule that as part of D26.
12. **Plain words for the platform terms** used on this page (edge function, webhook, cron,
    migration, vault, lane, candidate and the rest) are in `01-programme-map.md` §8. How a person
    connects, deploys, rolls back and is alerted is `06-running-it.md`.

---

## 5 · Dates that will bite

| Date | What happens | What to do |
|---|---|---|
| **16–17 Dec 2026** | All nine owner overrides on the board expire. The affected agencies fall back to the engine's tier. Nothing on the board warns of it. | The owner renews or lets each lapse (D12). Then show expiring overrides on the board (W2). |
| **15 Dec 2026** | The date the active rubric names for re-running its validation (`validation.rerun_on`). Nothing fails. September's attempt was inconclusive and there is still no outcome data to run it on. | Tell the owner it will be missed, and why (W17). |
| **25 Dec 2026** | The test suite goes red with no code change. Fifteen hand-verified rows in the research-conformance ledger are valid for 45 days and were last verified on 9 Nov. The suite passes on 24 Dec and fails on 25 Dec. | Re-verify the rows and update their dates by 24 Dec (W1). The steps are in `05-decisions-and-work.md` W1. |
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
| D26 | What the Prospect Book reads from Orbit CRM, which lifecycle stages make the roster, and when Pipedrive is switched off | The move has happened. The book's intake has not followed, and the Register still names Pipedrive as the only roster source. |

---

## 7 · Suggested order of work

A starting sequence for the project managers. Item numbers refer to `05-decisions-and-work.md` §3.

**Week 1: access, safety, the two dates.**
Get access per `01-programme-map.md` §7. Run the five-minute orientation check in §9 below. Re-verify
the conformance rows (W1). Get the owner's answer on the overrides (D12, W2). Hold the owner session
on D1, D2, D4, D5, D6 and D26. Read the access review in the confidential companion and close its
findings with the owner's go-ahead (W3). Ask the Orbit team how Orbit CRM can be read, because W29
starts with that answer.

**Weeks 2–3: get the book learning again, and fix the defects that are damaging data now.**
Re-point the intake at Orbit CRM (W29). Schedule the claim-support check, close the stuck runs and
add a freshness alarm (W7). Name the raters so the review queue has an owner (D2, W14). Fix the two
webhook defects (W4, W5). Set up database roles and remove the blanket tool approvals (W6). Sweep
the stale documents and delete the dead bundles (W8). Make the migration folder replayable (W9).

**Weeks 4–6: finish what was started.**
Complete or park the sales-meeting reader rollout (W13). Work the queues down, or change the rules
so they do not grow (W14). Run the collection sprint that the held rubric 0.2.1 is waiting for
(W16). The Pipedrive field-map refresh (W15) is only worth doing if Pipedrive stays.

**In parallel, once D4 and D5 are answered: give the Client Book a home.**
Move it, make its build scripts portable, bring its documents up to date, publish its page somewhere
real, roll its measurement window forward (W22–W25).

**After that: the parts that were designed and never built.**
The outcome loop (W17), the promotion bridge between the books (W26) and Book 2 (W27).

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
| `06-running-it.md` | How a person connects, changes the database, deploys, rolls back and gets alerted; what to rotate at handoff; what "done" means | Before the first change |

Where two files give different counts, this page and `05` are right: they were measured on 4 Dec.
`02` and `03` quote the repository's own record, much of which is dated September.

Confidential companion, **not in this repository** (it describes private systems, client-side detail
and access findings). It is kept in a private folder of the owner's shared files (Google Drive),
and the owner shares it with the development lead directly:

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

The last query needs no database login. It is one of the six public read functions and can be
called with the project's publishable key. Deployed function versions are on the hosting dashboard
under Edge Functions; compare them with `05-decisions-and-work.md` §4.

If the active rubric, the job list or the function versions differ from this package, the package is
out of date, not the database. Say so and update the page.

---

## 10 · What this review did not verify

- The public board and back-office pages were not loaded (the review machine could not reach the
  host). Their address comes from the repository.
- GitHub Actions secrets, the Pages configuration, the four CRM webhooks and the call-recorder
  webhook could not be read. Confirm each in its own settings screen.
- Reconcile was run offline against a state read from the database (0 failures, 1 warning). The
  live script needs a route to the database host, which the review machine did not have.
- The sign-in service's settings were not read.
- What Orbit CRM offers for reading (an API, events, database access) was not established. Neither
  was which integration still writes to Pipedrive.
- Whether a deployed function takes its source from GitHub when it is deployed or each time it
  starts was not established (`02` and `03` say different things). Test it before deciding D6.
- Database backups and the hosting plan were not read (`06-running-it.md`).
- Database request-row limits were not read from the hosting settings. The paging defect assumes the
  platform default of 1,000 rows.
- Nothing in the database was changed. Nothing was deployed. No migration was applied.
