# 05 · Decisions, deadlines, the work list and the live state

Written 4 Dec 2026. This is the planning page. §1 lists what only the owner can decide. §2 lists
dates. §3 is the work, ranked. §4 is what was measured in the running system. §5 lists where the
repository's own instructions are wrong today. §6 lists what was not verified.

"C1", "C2" and "C3" are the files of the confidential companion (see `README.md` §8).

---

## 1 · Decisions that belong to the owner

Each row has a current default. The system keeps running on the default until the owner rules.
**Bold** rows block planning.

### Governance

| ID | Decision | Current default | Why it matters |
|---|---|---|---|
| **D1** | **Which decision log binds.** There are four records of owner decisions: the Grading Register (JSON in the private repository), two logs in the planning workspace, and `docs/DECISIONS.md` here. The planning workspace says it wins. This repository says the Register wins. Then: one sitting that writes the later decisions into whichever record wins. | None. Each record claims authority. | The Register and the code agree on 10 of 18 prospect rulings, partly on 5, and disagree on 3 (who may read the book; whether existing clients may be in it; one gate that the code treats as ruled and the Register as open). At least seven later owner decisions exist only in `docs/DECISIONS.md`. Detail: `04-register-crosscheck.md`. |
| **D2** | **Who rules after the handoff, and who rates.** Name the person who answers method questions, and the two raters the design has always assumed. | The owner rules everything. Two rows hold the owner role, nobody holds the rater role, and the one sign-in account was last used on 17 Sep. | 2,356 proposed facts, 1,798 identity matches and 259 open roster-drift rows are waiting and nobody is assigned. No person has reviewed a fact candidate since September, which is one of the reasons the book stopped learning (`README.md` §3). |
| D3 | Where build work is tracked. The programme's governance page says build tasks live in an internal project in the delivery system; this repository forbids automated writes there. | Tracked in documents here. | The team needs one place. People creating tasks by hand does not conflict with the rule. |

### Access and exposure (answer before granting access)

| ID | Decision | Current default | Why it matters |
|---|---|---|---|
| **D4** | **May the development team see real client data?** The Client Book branch carries it by an earlier governance ruling, in its history as well as its files. | Not yet shared with anyone outside. | Access to the private repository gives all of it, permanently. The alternative is a scrubbed copy with synthetic fixtures (part of W22). |
| **D5** | **Where the Client Book lives.** Merge its branch into `main` of the meeting-automation repository, or move it to a repository of its own. | An open pull request, untouched since 12 Sep. | Merging puts the data into the default branch of an unrelated product. A new repository is cleaner and lets D4 be answered by what gets copied. |
| **D6** | **Does this repository stay public?** | Public. | Its history holds agency names from September (cleaned from the files, permanent in history). A few leftover strings are listed in `C0`. Staying public means the no-names check on every commit, forever. Going private has a cost too: deployed functions are pinned to this repository's public file addresses (`06-running-it.md` §3). |
| D7 | Database logins. Separate roles for the development team, for the cold-outreach pipeline (read-only on `pb_`), and for automation. | Everyone connects as the administrator. | The boundary between systems is a rule today, not a lock. It was broken once (7 Nov). |
| D8 | The board is public with no sign-in, and an override's written reason is readable through it. Keep both? | Both public (owner rulings of 17 Sep; the second was left open). | Written reasons are candid notes about named companies. |
| D9 | Keep or reverse the cold-outreach pipeline's 7 Nov edit, which attached 320 identity candidates to accounts. | Kept. Audited, reversible, none approved. | They sit in the identity queue as if the book had proposed them. |
| D10 | The public snapshot of the book shared with sales on 16 Sep (a static published page, not the board). Retire or relabel it. | Still public and still reachable. | Sales may be reading a grading that is eleven weeks old. |

### Prospect Book method

| ID | Decision | Current default | Why it matters |
|---|---|---|---|
| D11 | Activate rubric 0.2.1 (seven observable fit criteria replace the ICP mapping). | Held. In September only 239 of 830 accounts had answers for three or more of the seven criteria, the minimum the rubric accepts; 587 would have been Unclassified (the ledger's figures). | Needs a collection sprint first (W16), then a new preview on today's 1,100 accounts. |
| **D12** | **The nine overrides that expire 16–17 Dec 2026.** Renew each, or let it lapse. Renewing is a new override entered from the tier chip in an agency's dossier on the board, signed in on the owner lane, with a reason code, a written reason and a new expiry. The sign-in account was last used on 17 Sep, so sign in first. The nine account ids and dates are in `C0`. | They lapse. | Dated. See §2. One of the nine sits on an account with no tier, so only eight show as overridden. |
| D13 | Should an agency marked unqualified or do-not-contact on its live CRM card still be graded as a live prospect? | Yes. 61 were on 27 Nov. The board shows the stage as a label only. | Sales sees agencies ranked that the CRM says not to contact. |
| **D14** | **Lapsed and delivering clients.** Do lapsed clients belong in Book 1 or wait for Book 2? Do delivering clients get their own expansion lane? | A September decision says a client is still a prospect; 151 were admitted from the delivery system then. Today 352 accounts carry a delivery-system id and 50 still show the delivery system as their source. No lane, no Book 2. | Without it, lapsed clients are graded twice or not at all, and an active client carries two tier words. |
| D15 | Where a ready agency with no tier ranks. | Last, in the unranked cell. In September that cell held 28 of the 44 most recent quotes. | The grid hides the accounts most likely to be buying. |
| D16 | The remaining open rulings: about 25 smaller ones (minimum facts before a tier is published, what the economic floor measures, the geography gate, capacity cap for the top list, and others). | Each has a toggle in the rubric with a stated default. | None blocks work. Full table with defaults: `02-prospect-book-record.md` §5. |

### Client Book and the older methods

| ID | Decision | Current default | Why it matters |
|---|---|---|---|
| **D17** | **Which client grade is "the" grade in practice.** A planning ruling says the Client Book code is the grade of record. The planning-workspace scoreboard is what people look at. The AI skill prints a third scale. | All three in circulation. | Three methods, three sets of cut-offs, overlapping tier names. Retire or label two of them. |
| D18 | Publish the Client Book's three unpublished approvals, or re-run from current data first. | Live tables are at the 5 Sep approval; the code is three approvals ahead (12 Sep). | Decides whether the first client-side job is "publish" or "refresh then publish". |
| D19 | The partnership rating questions. Two "version 2" texts exist and many ratings are stand-ins entered by the owner. | Unsettled. No account manager has ever entered a rating in the app. | The partnership half of the grade rests on it. |

### Book 2

| ID | Decision | Current default | Why it matters |
|---|---|---|---|
| **D20** | **Commission a Book 2 specification**: roster source, the ranking inputs, who uses it, what "worked" means. | A two-line definition and a ruling that it may launch on a backtest. Win-back runs as a hand-kept list of about 30 agencies. | Nothing to build from. |
| D21 | The planning workspace holds a three-book plan with seven gates. It was proposed and never ratified, and its first gate has waited since September for one input from the owner. Say whether that plan still governs. | Pending. This handoff's order of work does not depend on it. | If the plan governs, its gates sit on top of §3 below. |

### Operations

| ID | Decision | Current default | Why it matters |
|---|---|---|---|
| D22 | Database compute size. | The smallest tier. The board's main query averages about 1 second against a 3-second limit for public reads, and the lift query takes about 25 seconds and never completes for the public page. | Cheap to change. Removes a class of intermittent failures. |
| D23 | Add the deploy token as a repository secret so CI can deploy functions. | Not set; functions are deployed by hand. | Hand deploys have gone wrong twice. |
| D24 | Finish or park the sales-meeting reader. | Half rolled out: the reader is deployed, 176 recordings are registered, 41 wait to be read, the schedule that would read them is not applied. | See W13. |
| D25 | Model-reading costs. Notes, calls and meetings are read by a paid model API on a key in the vault. | No budget or alert. The key was refused for four weeks in October–November before anyone noticed. | Needs an owner for the key and a monitor. |
| **D26** | **The CRM has been replaced.** Sales moved from Pipedrive to the CRM module of Orbit in November 2026 (owner, 4 Dec 2026). Decide three things: what the Prospect Book reads from Orbit CRM; which lifecycle stages there make an organisation part of the roster (this replaces the "has a Client Journey card" test); and when Pipedrive and the integration still writing to it are switched off. | The book reads everything from Pipedrive, which people stopped using in the week of 9 Nov. | Roster, deals, stages, notes, four webhooks, the nightly crawl, the field map and the certification rule all assume Pipedrive. The Register's PRO-6 names Pipedrive as the only roster source and says Orbit CRM "may not feed", so this needs a ruling, not only a build. The rule that Orbit is never written still holds; reading it is allowed. |

---

## 2 · Dated deadlines

| Date | Item | Consequence | Action |
|---|---|---|---|
| **15 Dec 2026** | The active rubric's `validation.rerun_on` date | Nothing fails. September's validation was inconclusive and names this date for the next attempt. There is no outcome data to run it on. | Tell the owner it will be missed (W17) |
| **16–17 Dec 2026** | Nine overrides expire | Those agencies return to the engine's tier overnight. No warning on the board. | D12, and W2 |
| **25 Dec 2026** | Conformance ledger's hand-verified rows pass their 45-day limit | `npm test` and CI fail from that day with no code change (confirmed by running the test with the date set forward: it passes on 24 Dec and fails on 25 Dec) | W1 |
| Nightly, 05:00–07:00 UTC | The nightly chain | A deploy or migration inside the window can cost a night's run | Work outside it |
| 1st of the month, 07:30 UTC | Lift snapshot | None | — |

---

## 3 · The work, ranked

Size is a rough guide for planning: **S** under a day, **M** days, **L** weeks. "Needs" names the
owner decision a row waits on. The table after W12 says what "done" looks like for the first items.
Skills, staffing and dependencies beyond the "Needs" column are for the project managers to add.

### Now (before the two dates)

| ID | Work | Size | Needs | Where to read |
|---|---|---|---|---|
| W1 | Re-verify every hand-verified row of the conformance ledger and update its date. The ledger is the fenced JSON block in `docs/RESEARCH-CONFORMANCE.md`. Fifteen rows have `"mode": "manual"`; each carries a `reverify` query. Run the query against the database (read-only is enough), correct the row's `claim` text if the numbers moved, set `verified_on` to the day you ran it, then run `node --experimental-strip-types scripts/conformance_test.ts`. About an hour. Fix the three rows already known to be stale. Decide whether 45 days is the right interval for a team rather than daily AI sessions. | S | — | `docs/RESEARCH-CONFORMANCE.md`; `scripts/conformance_test.ts`; `02` §6 items 3–4 |
| W2 | Show "expires soon" on the board for overrides. The rubric already has a 14-day setting; the page does not show it. Five of six override-refusal paths give the user no message. | S–M | — | `02` §6 item 5; `core/engine.ts` override block |
| W3 | Close the access-review findings in the confidential companion. Some concern objects outside `pb_`; those need the owner's go-ahead before anyone changes them. | S | Owner go-ahead | `C0`; `C2` §6 |

### Next (get the book learning again, and fix what is damaging data)

| ID | Work | Size | Needs | Where to read |
|---|---|---|---|---|
| W29 | **Re-point the intake at Orbit CRM.** Sales works there since November and the book reads only Pipedrive (`README.md` §3). Steps: (1) get from the Orbit team how the CRM can be read (an API, events or database access) and a read-only credential; (2) inventory what the book takes from Pipedrive (`ingest/pipedrive_seed.ts`, `ingest/pipedrive_webhook.ts`, the roster crawl functions, the `pipedrive_note` channel of `pb-notes`, the field map, the stage classes the board shows) and map each to Orbit CRM, starting from the table in `README.md` §3; (3) state the roster rule in Orbit terms (D26); (4) build the reader so that a changed CRM field becomes a fact, which the Pipedrive webhook never did; (5) read activities and notes as a new channel under the existing candidate rules; (6) key accounts to Orbit organisations (kind plus id) and keep the Pipedrive ids; (7) cut over, then retire the Pipedrive webhooks, crawl and secrets. Read-only throughout. | L | D26 | `03` §3–§4, §6; `docs/RUNBOOK.md` §5, §22; `ingest/record_sources.ts` |
| W4 | **Certification bypass.** The CRM webhook's attach path sets `roster_certified` on any confident match, so an organisation that entered uncertified becomes certified on its next edit, with no roster card. Remove the flag from the attach patch and leave certification to the nightly check. Twelve accounts created on 27 Nov before the fix was deployed were also certified on create; review them. | S | — | `03` §10.2 issue 1; `ingest/pipedrive_webhook.ts`; `supabase/functions/_shared/webhook_pure.ts` |
| W5 | **Unpaged reads.** Both webhooks read `pb_accounts` (and one reads `pb_deals`) with no paging; the platform returns at most 1,000 rows and the book has 1,122 accounts. Accounts past the cap are invisible to matching, which produces duplicate accounts and unattributed calls. Use the paging helper that already exists. The back office has the same pattern in three places. | S | — | `03` §10.2 issue 2 |
| W6 | **Roles and guard rails.** Separate database roles (D7). Remove the blanket pre-approvals for migrations, SQL, deploys and pushes from `.claude/settings.json`. Protect `main`. Add a staging project or a branch database, because there is none. | M | D7 | `03` §10.2 issue 9 |
| W7 | **Restart the evidence that does not depend on the CRM.** The cause of the stall is known (`README.md` §3). Schedule the claim-support check: nothing runs `pb-verify`, 1,315 waiting claims have no verdict, and a claim with no verdict cannot use an automatic lane. Close the five score runs from early November still marked running. Add a freshness alarm: reconcile reports healthy today while three facts have landed in three weeks. The notes reader needs no fix; its cursor sits on the newest Pipedrive note (12 Nov). | M | — | §4 below; `C2` §5 |
| W8 | **Stale-document sweep.** `README.md` describes September. `CLAUDE.md` is wrong in about ten places (§5). The functions README says four functions and an unset token. Delete the five dead bundles under `pb-score/`. Remove the leftover identifying strings listed in `C0`. Fix the citations that point at the wrong decision section. Bring the names check back to zero (28 hits today, §4): reword, or add the word to the checker's allow-list with a reason, and run the check in CI from a roster the workflow fetches at run time. The roster is one agency name per line, written from `pb_accounts.name` to a file outside the repository (`docs/RUNBOOK.md` §27). | M | — | `02` §12; `03` §10.2 issues 6 and 10 |
| W9 | **Make migrations replayable.** 90 of the 128 applied migrations are filed under a version number different from the applied one, seven numbers are used twice, three names exist twice, five files were applied under other names, a sixth (the meeting schedule) is a draft never applied, and one applied migration is still filed under its draft number. Rename to the applied versions and add a check for "file never applied", which reconcile does not make. | M | — | `C2` §4 |
| W10 | **List what the other system reads from `pb_`, and check that list before every migration.** Six `pb_` objects (five tables and the view `pb_current_facts`) are read by that system's views. Write the list into `CLAUDE.md`, add a pre-migration check, never use `CASCADE`. Agree a contract or a set of stable views with whoever runs that pipeline. | S–M | D7 | `C2` §9 |
| W11 | Rubric safety. Activation through `pb-sync` skips the preview, can overwrite a registered version and is not atomic: remove that path or put it behind one function. The rule grammar fails silently on a typo: validate every `when` clause when a rubric loads. | M | — | `03` §10.2 issues 4 and 5 |
| W12 | Tests where there are none: nothing executes an edge-function handler; no test checks that `pb_board()` returns every column the page reads (the grid vanished from the board for ten weeks for that reason); no check on function grants beside the table-grants check. Only 2 of 25 golden fixtures pin the active rubric. | M | — | `03` §1, §10 |

### What "done" looks like for the first items

| ID | Done when |
|---|---|
| W1 | The conformance test passes with its date set six weeks ahead |
| W2 | An override inside 14 days of its expiry shows as expiring on the board |
| W3 | Each finding in `C0` is re-checked with the query that found it and no longer shows |
| W29 | A deal stage moved, a field edited and a note written in Orbit CRM today each appear in tomorrow's run, and no Pipedrive job is left scheduled |
| W7 | No waiting claim lacks a support verdict, and reconcile fails when no fact has landed for a set number of days |
| W4 | A new organisation edited twice stays uncertified until the roster rule certifies it, with a test that pins it |
| W5 | The webhook tests pass against 1,500 synthetic accounts |
| W6 | Each system and each person connects with its own role, and no tool setting pre-approves a production write |
| W14 | Each queue has a named owner and a weekly count that goes down |

### Then (finish what was started)

| ID | Work | Size | Needs | Where to read |
|---|---|---|---|---|
| W13 | **Sales-meeting reader.** Steps left: a dry run with a hand check (at most 2 wrong in 20), three real reads reviewed by the owner, the schedule migration, a morning check. Also make reconcile see waiting meetings; today it reports healthy with 41 unread. | M | D24 | `docs/RUNBOOK.md` §33; `02` §6 item 1 |
| W14 | **Queues.** With raters named (D2): work down the fact queue (2,353 need a person; the largest reasons are "disagrees with the book" 641, "unsupported" 638, "unsupported sentence" 371, "judgement" 289, "records disagree" 286), the identity queue (1,798) and roster drift (259 open). Bulk tools exist for some. Consider whether the website reader's 824 waiting claims should be rejected in bulk. | L | D2 | `docs/RUNBOOK.md` candidate sections; `web/index.html` |
| W15 | Refresh the Pipedrive field map (two fields are invisible to the webhook) and make it refresh on a schedule. Only worth doing if Pipedrive stays after D26; W29 replaces it otherwise. | S | D26 | `docs/RUNBOOK.md` §5 |
| W16 | **Collection sprint for the fit criteria**, then preview 0.2.1 again, then D11. Fourteen input keys have never been collected for any account. | L | D11 | `docs/FIT-v0.2-CRITERIA.md`; `02` §6 items 21 and 28 |
| W17 | **Outcome loop.** Nothing records what happened to a graded agency, so nothing can validate a tier. Load actuals, wire promotion, compute the first lift report anyone reads. | L | D1, D14 | `02` §6 item 7; `docs/RUNBOOK.md` §28 |
| W18 | Performance: the lift query (about 25 seconds), the board's margin, 12 unindexed foreign keys, `pb_reads` growing about 1,100 rows a night with no retention rule (448 MB). | M | D22 | `C2` §5–6 |
| W19 | Dormant inputs: connect the mail channel or delete it; decide on the enrichment vendor; refresh the delivery-system snapshot (frozen 16 Sep) by a read-only job; give the website fetcher link-following or retire it. | M each | — | `02` §6 items 15, 20, 30, 31 |
| W20 | Configuration spread across code, SQL and pages (CRM field ids and stage ids, the internal mail domain, the project address in four pages). Move to one place. Pin the page's client library and add an integrity check. Remove the API token from a URL query string. | M | — | `03` §10.2 issues 7–9 |
| W21 | Housekeeping in the repository: 24 branches, two stale open pull requests (one is the other system's audit branch), a tracked review folder. | S | — | — |

### Client Book (after D4 and D5)

| ID | Work | Size | Needs | Where to read |
|---|---|---|---|---|
| W22 | **Give it a home.** Move to its repository; make the build scripts use repository-relative paths (they point at a folder that no longer exists); export the owner's hand edits and notes from the published private page into the repository; bring six stale documents up to date; delete the two misleading branches. If D4 says no data: rewrite history and build synthetic fixtures. | L | D4, D5 | `C1` §1, §7, §8 |
| W23 | Publish it somewhere real. The page host failed on its first run; the function cannot serve the page; the live tables hold 75 of 285 rows and are three approvals behind. | M | D18 | `C1` §1; `C2` §8 |
| W24 | Roll the measurement window forward. The two half-year windows are field names in the types and end in June 2026, so every month since is invisible. This is a type, rubric and engine change. | M–L | — | `C1` §8 risk 6 |
| W25 | Settle the rating instrument and get account managers rating (D19). | M | D19 | `C1` §8 risk 8 |

### Not yet designed

| ID | Work | Size | Needs | Where to read |
|---|---|---|---|---|
| W26 | **The promotion bridge** between Book 1 and Book 3: the trigger, who confirms, what key joins the two, what the Client Book reads. | L | D1, D14 | `01` §9; `C1` §8 risk 9 |
| W27 | **Book 2.** Specification, then a backtest on recency and value, then a surface. Orbit CRM's Inactive Client, Past Client and Lost Client lifecycle stages are the obvious roster. | L | D20 | `C1` §4; `C3` |
| W28 | Write-back of the tier and its reasons to the CRM, and a digest for sales. Placed in a later phase by an early ruling; never built. | M | D1, D26 | `02` §5 row 32 |

W29 moved up: it is the first row under "Next".

---

## 4 · The live state on 4 Dec 2026

Measured read-only between 05:30 and 07:30 UTC. Counts only.

### Health

| Check | Result |
|---|---|
| Nightly score | Success every night 11 Nov – 3 Dec. Last failures 9–10 Nov (a compute-time limit, fixed by the version deployed 11 Nov). |
| Scheduled jobs | 12 active. The scheduler recorded no failure in 14 days. For a job that posts to a function this means the request was queued; the outcome is in `pb_runs`. |
| Active rubric | 0.1.7, activated 18 Sep. The stored specification is identical to `core/rubric.prospect.v0.1.7.json`. Every current scorecard carries its fingerprint. |
| Reconcile | Run offline against the live state: 0 failures, 1 warning (one account created after the last score). |
| CI | Scheduled runs green since 27 Nov. |
| Table grants | Both checks in `CLAUDE.md` return nothing, as they should. |
| Migrations | 128 Prospect Book migrations applied; every one has a file; the twelve most recent are byte-identical to their files. |
| Names check | **Fails on `main`.** `scripts/no_prospect_names.ts`, run with the 4 Dec roster, reports 28 occurrences in 19 files that were already tracked. Most are ordinary words that have since become the first word of a roster entry (in the rubric files, the seed mapper, the checker's own test); the rest are a published source's name that now matches a roster entry. None is in this handoff folder. Nobody has run the check since the roster grew. It is not part of `npm test`, because it needs the roster. |

### Deployed functions (Prospect Book)

| Function | Version | Deployed | Pinned to commit |
|---|---|---|---|
| `pb-score` | 15 | 11 Nov | `0040e9c` |
| `pb-notes` | 19 | 14 Nov | `237b7f5` |
| `pb-pipedrive-webhook` | 4 | 27 Nov | `4294bb8` |
| `pb-verify` | 3 | 18 Sep | `81dc617` |
| `pb-sync` | 2 | 14 Sep | a bundle; commit not readable from metadata |
| `pb-fathom-webhook` | 2 | 13 Sep | a bundle; commit not readable from metadata |

All six run with gateway token checking off and their own check inside, as the design requires.

### Scheduled jobs (UTC)

| Job | When | Does |
|---|---|---|
| `pb-roster-begin` | 05:00 | Starts the nightly re-read of the CRM roster pipeline |
| `pb-roster-step` | 05:01–05:10, every minute | Walks the pages |
| `pb-roster-report` | 05:12 | Recomputes roster drift |
| `pb-nightly-attribution` | 05:13 | Attributes calls to accounts by exact domain |
| `pb-roster-guard` | 05:14 | Certifies accounts that now have a roster card; refreshes the outreach guard |
| `pb-nightly-notes` | 05:15–05:42, every 3 minutes | Ten runs of the prose reader |
| `pb-autoconfirm` | 06:00 | Approves candidate facts on the lanes the owner switched on |
| `pb-nightly-events` | 06:05 | Builds contact events from calls, mail and quotes |
| `pb-nightly-score` | 06:15 | Scores every account |
| `pb-nightly-watchdog` | 07:00 | Writes a failed run if either nightly job left none |
| `pb-monthly-lift` | 07:30 on the 1st | Stores the lift report |
| `pb-reconcile-snapshot` | minutes 7, 27, 47 | Stores the state that CI's reconcile reads |

There is no `pb-meetings` job; its migration is not applied.

### Volumes

| Thing | Count |
|---|---|
| Accounts | 1,122 (21 merged, 1,101 live) |
| By source | CRM roster 1,039 (1,038 certified) · delivery-system admissions 50 · early planning-workspace import 12 live. September admitted 151 from the delivery system; about 100 of them now show the CRM as their source. That is consistent with the webhook's attach path overwriting the source (W4) and was not checked row by row. |
| Status of live accounts | Ranked 600 · Unclassified 485 · Overridden 8 · Parked 7 · not yet scored 1 |
| Rows on the board | 866. One row per company: duplicate records collapse into the best one, and removed agencies and accounts outside the prospect and parked books are left out. |
| Scorecards stored | 92,470 (448 MB), about 1,100 a night |
| Facts | 8,650. By writer: 6,469 from the September seeds, 1,915 under an email address (newest 17 Nov), 266 by an automatic lane (newest 4 Dec). Three written since 18 Nov. All 5,741 CRM facts are dated 9 Sep. |
| Facts written per month | late Sep 483 · Oct 99 · Nov 298 · Dec 3 |
| Fact candidates reviewed | Sep 671 (23 by a person, 648 automatic) · Oct 57 · Nov 196 · Dec 4, all automatic since September |
| Fact candidates | 3,284: 2,356 waiting, 276 confirmed, 4 rejected, 648 superseded |
| Waiting, by source | calls 1,138 · website 824 · CRM notes 394 |
| Waiting, by support verdict | none yet 1,315 · states 258 · implies 409 · unsupported 371 |
| Created since 10 Nov | 687: 522 waiting (all need a person), 50 approved automatically, 115 superseded |
| Identity candidates | 1,840: 1,798 waiting, 42 merged |
| Roster drift | 308 rows; 259 open (247 "departed", 12 "missing"); 49 resolved |
| Register rows | 1,046: 990 notes, 46 decisions, 9 overrides on 9 accounts, 1 removal |
| Calls | 1,294; 258 not attributed to an account |
| Sales-meeting recordings | 176: 133 skipped, 41 waiting, 2 duplicates. Proposals: 0. |
| Outcomes, promotions | 0, 0 |
| Members | 2 rows with the owner role; 1 sign-in account |

### Freshness

| Input | Newest |
|---|---|
| Scores | 3 Dec 06:15 |
| CRM roster crawl | 4 Dec 05:04 |
| CRM and call webhooks | 3 Dec 17:5x. Every Pipedrive delivery since 16 Nov was written through its API by an integration. |
| Last change made by a person in the Pipedrive app | week of 9 Nov |
| Fact candidates | 4 Dec (27 in 7 days) |
| **Facts** | **4 Dec by an automatic lane (3 since 18 Nov); 17 Nov for anything else** |
| Signals | 6 Nov |
| CRM notes | Newest note 12 Nov; the last run that pulled one was 13 Nov. Pipedrive holds no newer note. |
| Sales meetings read | 12 Nov |
| Website reads, research briefs, delivery-system snapshot, mail sweep, enrichment | 11–17 Sep |

### Orbit CRM, where sales works now

Read on 4 Dec through the delivery system's read tools. Nothing was written.

| Thing | Count |
|---|---|
| Organisations (clients and leads in one list) | 1,396 |
| Deals, all statuses | 1,794; 222 open |
| Deals created in the last 30 days | 77 |
| Deals won in the last 30 days | 30 |
| Deal stages · lifecycle stages · activity types · custom fields | 7 · 11 · 7 · 48 |
| Earliest sales-call log | 12 Jul 2026 |

Many deals carry `pipedrive` as their source, so the Pipedrive history was migrated in. The book's
own view of the same period, through Pipedrive: 20 deals changed and 22 accounts created since
13 Nov.

### Client Book, live side

Five tables. Roster 285 rows; published book 75 rows at the approval of 5 Sep; rating events 0, ever.
Two functions last deployed 30 Aug. No scheduled job. The code on its branch is three approvals
ahead of what is published.

---

## 5 · Where `CLAUDE.md` is wrong today

`CLAUDE.md` is the instruction file every AI session reads first. These lines will mislead the next
reader. Fixing them is part of W8.

| # | It says | The running system |
|---|---|---|
| 1 | The reconcile-snapshot migration is "one draft, not yet applied" | Applied 27 Nov under a different version number; its file was never renamed |
| 2 | The `pb-reconcile-snapshot` job is "pending" | Active; 474 runs |
| 3 | The anonymous role executes "five" reader functions | Six: `pb_reconcile_latest()` was added |
| 4 | Account counts of 829, 830, 849 | 1,122 |
| 5 | The vault table | One rotated-out secret is not listed; one secret it calls safe to delete is still there |
| 6 | `pb-verify` is part of the claim pipeline | Nothing schedules it; no candidate has been checked since 18 Sep |
| 7 | The sales-meeting reader waits only on its schedule | It has not run since 12 Nov; 41 meetings wait; reconcile cannot see that |
| 8 | `pb-notes` sweeps CRM notes nightly | It runs nightly and pulls nothing, because nobody has written a Pipedrive note since 12 Nov |
| 9 | The 16 Sep migration files were applied | Five were applied under other names |
| 10 | One gate ruling is listed under "Open rulings" | It was ruled on 17 Sep (`docs/DECISIONS.md` §40) |
| 11 | "Orbit is read, never written … in any session, for any reason" | Still the rule for anything automated. A planning page assigns build tasks inside the delivery system, and on 4 Dec the owner asked for this handoff's project to be created there. D3 asks the owner to write the exception down. |
| 12 | The book is "the Pipedrive roster", and the board's sales stage "comes from the live card" | Sales works in Orbit CRM since November. The Pipedrive card is now moved by an integration, not by a person. |

Elsewhere in the repository: `README.md` (September throughout), `supabase/functions/README.md`,
headers in `core/engine.ts`, `core/prospect_types.ts` and `pb-notes/index.ts`. List: `03` §10.2
issue 10 and `02` §12.

---

## 6 · What was not verified

- The four pages were not loaded in a browser.
- The source of `pb-sync` and `pb-fathom-webhook` as deployed (they are bundles from September).
- What Orbit CRM offers for reading, and which integration still writes to Pipedrive.
- The sign-in service's settings.
- Database backups, the hosting plan and who is billed for each account (`06-running-it.md`).
- Whether a deployed function takes its source from GitHub at deploy time or at start.
- Function environment secrets for the Client Book and the other systems.
- GitHub repository secrets, Pages settings and branch protection.
- The CRM's and the call recorder's webhook registrations.
- Platform logs.
- Who wrote each recent `pb_` row, beyond the one known cross-system write.
- The Grading Register against the Client Book's code. Only the prospect rulings were cross-checked.
