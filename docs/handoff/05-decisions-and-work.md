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
| **D2** | **Who rules after the handoff, and who rates.** Name the person who answers method questions, and the two raters the design has always assumed. | The owner rules everything. Two owner seats, no raters, one sign-in account last used 17 Sep. | 2,356 proposed facts, 1,798 identity matches and 257 roster-drift rows are waiting and nobody is assigned. |
| D3 | Where build work is tracked. The programme's governance page says build tasks live in an internal project in the delivery system; this repository forbids automated writes there. | Tracked in documents here. | The team needs one place. People creating tasks by hand does not conflict with the rule. |

### Access and exposure (answer before granting access)

| ID | Decision | Current default | Why it matters |
|---|---|---|---|
| **D4** | **May the development team see real client data?** The Client Book branch carries it by an earlier governance ruling, in its history as well as its files. | Not yet shared with anyone outside. | Access to the private repository gives all of it, permanently. The alternative is a scrubbed copy with synthetic fixtures (part of W22). |
| **D5** | **Where the Client Book lives.** Merge its branch into `main` of the meeting-automation repository, or move it to a repository of its own. | An open pull request, untouched since 12 Sep. | Merging puts the data into the default branch of an unrelated product. A new repository is cleaner and lets D4 be answered by what gets copied. |
| **D6** | **Does this repository stay public?** | Public. | Its history holds agency names from September (cleaned from the files, permanent in history). One document still names three company domains and one old branch still names an agency. Staying public means the no-names check on every commit, forever. |
| D7 | Database logins. Separate roles for the development team, for the cold-outreach pipeline (read-only on `pb_`), and for automation. | Everyone connects as the administrator. | The boundary between systems is a rule today, not a lock. It was broken once (7 Nov). |
| D8 | The board is public with no sign-in, and an override's written reason is readable through it. Keep both? | Both public (owner rulings of 17 Sep; the second was left open). | Written reasons are candid notes about named companies. |
| D9 | Keep or reverse the cold-outreach pipeline's 7 Nov edit, which attached 320 identity candidates to accounts. | Kept. Audited, reversible, none approved. | They sit in the identity queue as if the book had proposed them. |
| D10 | The public snapshot of the book shared with sales on 16 Sep (a static published page, not the board). Retire or relabel it. | Still public and still reachable. | Sales may be reading a grading that is eleven weeks old. |

### Prospect Book method

| ID | Decision | Current default | Why it matters |
|---|---|---|---|
| D11 | Activate rubric 0.2.1 (seven observable fit criteria replace the ICP mapping). | Held. In September only 239 of 830 accounts answered the three criteria it needs; 587 would have lost their tier. | Needs a collection sprint first (W16), then a new preview on today's 1,100 accounts. |
| **D12** | **The nine overrides that expire 16–17 Dec 2026.** Renew each, or let it lapse. | They lapse. | Dated. See §2. |
| D13 | Should an agency marked unqualified or do-not-contact on its live CRM card still be graded as a live prospect? | Yes. 61 were on 27 Nov. The board shows the stage as a label only. | Sales sees agencies ranked that the CRM says not to contact. |
| **D14** | **Lapsed and delivering clients.** Do lapsed clients belong in Book 1 or wait for Book 2? Do delivering clients get their own expansion lane? | A September decision says a client is still a prospect; 151 were admitted from the delivery system then. No lane, no Book 2. | Without it, lapsed clients are graded twice or not at all, and an active client carries two tier words. |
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
| D21 | The owner's own input that the programme's first planning gate has been waiting on since September. | Pending. | The three-book plan's gates do not open without it. |

### Operations

| ID | Decision | Current default | Why it matters |
|---|---|---|---|
| D22 | Database compute size. | The smallest tier. The board's main query averages about 1 second against a 3-second limit for public reads, and the lift query takes about 25 seconds and never completes for the public page. | Cheap to change. Removes a class of intermittent failures. |
| D23 | Add the deploy token as a repository secret so CI can deploy functions. | Not set; functions are deployed by hand. | Hand deploys have gone wrong twice. |
| D24 | Finish or park the sales-meeting reader. | Half rolled out: the reader is deployed, 176 recordings are registered, 41 wait to be read, the schedule that would read them is not applied. | See W13. |
| D25 | Model-reading costs. Notes, calls and meetings are read by a paid model API on a key in the vault. | No budget or alert. The key was refused for four weeks in October–November before anyone noticed. | Needs an owner for the key and a monitor. |
| **D26** | **The CRM replacement.** The company is retiring its current CRM in favour of the CRM module of its delivery system (owner task, 29 Nov 2026; no date given). When does it happen, and what does the Prospect Book read from the successor? | The book reads everything from the current CRM. | Roster, deals, stages, notes, four webhooks, the nightly crawl, the field map and the certification rule all assume the current CRM. The rule that the delivery system is never written still holds; reading it is allowed. |

---

## 2 · Dated deadlines

| Date | Item | Consequence | Action |
|---|---|---|---|
| **16–17 Dec 2026** | Nine overrides expire | Those agencies return to the engine's tier overnight. No warning on the board. | D12, then W2 |
| **25 Dec 2026** | Conformance ledger's hand-verified rows pass their 45-day limit | `npm test` and CI fail from that day with no code change (confirmed by running the test with the date set forward: it passes on 24 Dec and fails on 25 Dec) | W1 |
| Nightly, 05:00–07:00 UTC | The nightly chain | A deploy or migration inside the window can cost a night's run | Work outside it |
| 1st of the month, 07:30 UTC | Lift snapshot | None | — |

---

## 3 · The work, ranked

Size is a rough guide for planning: **S** under a day, **M** days, **L** weeks. "Needs" names the
owner decision a row waits on.

### Now (before the two dates)

| ID | Work | Size | Needs | Where to read |
|---|---|---|---|---|
| W1 | Re-verify every hand-verified row of the conformance ledger and update its date. Fix the three rows already known to be stale. Decide whether 45 days is the right interval for a team rather than daily AI sessions. | S | — | `docs/RESEARCH-CONFORMANCE.md`; `scripts/conformance_test.ts`; `02` §6 items 3–4 |
| W2 | Show "expires soon" on the board for overrides. The rubric already has a 14-day setting; the page does not show it. Five of six override-refusal paths give the user no message. | S–M | D12 | `02` §6 item 5; `core/engine.ts` override block |
| W3 | Close the access-review findings. The most serious one is in another system's tables in the same database, and anyone can exploit it today. | S | — | `C2` §6 |

### Next (stop the bleeding)

| ID | Work | Size | Needs | Where to read |
|---|---|---|---|---|
| W4 | **Certification bypass.** The CRM webhook's attach path sets `roster_certified` on any confident match, so an organisation that entered uncertified becomes certified on its next edit, with no roster card. Remove the flag from the attach patch and leave certification to the nightly check. Twelve accounts created on 27 Nov before the fix was deployed were also certified on create; review them. | S | — | `03` §10.2 issue 1; `ingest/pipedrive_webhook.ts`; `supabase/functions/_shared/webhook_pure.ts` |
| W5 | **Unpaged reads.** Both webhooks read `pb_accounts` (and one reads `pb_deals`) with no paging; the platform returns at most 1,000 rows and the book has 1,122 accounts. Accounts past the cap are invisible to matching, which produces duplicate accounts and unattributed calls. Use the paging helper that already exists. The back office has the same pattern in three places. | S | — | `03` §10.2 issue 2 |
| W6 | **Roles and guard rails.** Separate database roles (D7). Remove the blanket pre-approvals for migrations, SQL, deploys and pushes from `.claude/settings.json`. Protect `main`. Add a staging project or a branch database, because there is none. | M | D7 | `03` §10.2 issue 9 |
| W7 | **Find out why evidence stopped arriving.** No fact since 17 Nov. The CRM-notes reader has pulled no note since 13 Nov with no error: check the CRM for newer notes, then the reader's cursor. The claim-support check (`pb-verify`) is scheduled nowhere and has not marked a candidate since 18 Sep, and unsupported or unchecked claims are a large part of the queue. Five score runs from early November are still marked running. | M | — | §4 below; `C2` §5 |
| W8 | **Stale-document sweep.** `README.md` describes September. `CLAUDE.md` is wrong in about ten places (§5). The functions README says four functions and an unset token. Delete the five dead bundles under `pb-score/`. Remove the three company domains from one design note and the owner's first name from one type file and the rubric text. Fix the citations that point at the wrong decision section. Bring the names check back to zero (28 hits today, §4): reword, or add the word to the checker's allow-list with a reason, and run the check in CI from a roster the workflow fetches at run time. | M | — | `02` §12; `03` §10.2 issues 6 and 10 |
| W9 | **Make migrations replayable.** 90 of 128 files carry a version number different from the applied one, seven numbers are used twice, three names exist twice, six files were applied under other names, and one applied migration is still filed under its draft number. Rename to the applied versions and add a check for "file never applied", which reconcile does not make. | M | — | `C2` §4 |
| W10 | **Know the coupling with the other system.** Six `pb_` tables and one view are read by that system's views. Write the list into `CLAUDE.md`, add a pre-migration check, never use `CASCADE`. Agree a contract or a set of stable views with whoever runs that pipeline. | S–M | D7 | `C2` §9 |
| W11 | Rubric safety. Activation through `pb-sync` skips the preview, can overwrite a registered version and is not atomic: remove that path or put it behind one function. The rule grammar fails silently on a typo: validate every `when` clause when a rubric loads. | M | — | `03` §10.2 issues 4 and 5 |
| W12 | Tests where there are none: nothing executes an edge-function handler; no test checks that `pb_board()` returns every column the page reads (the grid vanished from the board for ten weeks for that reason); no check on function grants beside the table-grants check. Only 2 of 25 golden fixtures pin the active rubric. | M | — | `03` §1, §10 |

### Then (finish what was started)

| ID | Work | Size | Needs | Where to read |
|---|---|---|---|---|
| W13 | **Sales-meeting reader.** Steps left: a dry run with a hand check (at most 2 wrong in 20), three real reads reviewed by the owner, the schedule migration, a morning check. Also make reconcile see waiting meetings; today it reports healthy with 41 unread. | M | D24 | `docs/RUNBOOK.md` §33; `02` §6 item 1 |
| W14 | **Queues.** With raters named (D2): work down the fact queue (2,353 need a person; the largest reasons are "disagrees with the book" 641, "unsupported" 638, "unsupported sentence" 371, "judgement" 289, "records disagree" 286), the identity queue (1,798) and roster drift (257). Bulk tools exist for some. Consider whether the website reader's 824 waiting claims should be rejected in bulk. | L | D2 | `docs/RUNBOOK.md` candidate sections; `web/index.html` |
| W15 | Refresh the CRM field map (two fields are invisible to the webhook) and make it refresh on a schedule. | S | — | `docs/RUNBOOK.md` §5 |
| W16 | **Collection sprint for the fit criteria**, then preview 0.2.1 again, then D11. Fourteen input keys have never been collected for any account. | L | D11 | `docs/FIT-v0.2-CRITERIA.md`; `02` §6 items 21 and 28 |
| W17 | **Outcome loop.** Nothing records what happened to a graded agency, so nothing can validate a tier. Load actuals, wire promotion, compute the first lift report anyone reads. | L | D1, D14 | `02` §6 item 7; `docs/RUNBOOK.md` §28 |
| W18 | Performance: the lift query (about 25 seconds), the board's margin, 12 unindexed foreign keys, `pb_reads` growing about 1,100 rows a night with no retention rule (448 MB). | M | D22 | `C2` §5–6 |
| W19 | Dormant inputs: connect the mail channel or delete it; decide on the enrichment vendor; refresh the delivery-system snapshot (frozen 16 Sep) by a read-only job; give the website fetcher link-following or retire it. | M each | — | `02` §6 items 15, 20, 30, 31 |
| W20 | Configuration spread across code, SQL and pages (CRM field ids and stage ids, the internal mail domain, the project address in four pages). Move to one place. Pin the page's client library and add an integrity check. Remove the API token from a URL query string. | M | — | `03` §10.2 issues 7–9 |
| W21 | Housekeeping in the repository: 22 branches, two stale open pull requests (one is the other system's audit branch), a tracked review folder. | S | — | — |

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
| W27 | **Book 2.** Specification, then a backtest on recency and value, then a surface. The CRM's inactive, past and lost stages are the obvious roster. | L | D20 | `C1` §4; `C3` |
| W28 | Write-back of the tier and its reasons to the CRM, and a digest for sales. Placed in a later phase by an early ruling; never built. | M | D1, D26 | `02` §5 row 32 |
| W29 | **Plan the CRM switch.** Inventory what the book takes from the current CRM (`ingest/pipedrive_seed.ts`, `ingest/pipedrive_webhook.ts`, the roster crawl functions, the notes reader, the field map, the stage classes the board shows), map each to the successor, and decide the cut-over. Do this before W15 and before rebuilding the notes intake in W7. | L | D26 | `03` §3–§4, §6; `docs/RUNBOOK.md` §5, §22 |

---

## 4 · The live state on 4 Dec 2026

Measured read-only between 05:30 and 06:00 UTC. Counts only.

### Health

| Check | Result |
|---|---|
| Nightly score | Success every night 11 Nov – 3 Dec. Last failures 9–10 Nov (a compute-time limit, fixed by the version deployed 11 Nov). |
| Scheduled jobs | 12 active. No failure in 14 days. |
| Active rubric | 0.1.7, activated 18 Sep. The stored specification is identical to `core/rubric.prospect.v0.1.7.json`. Every current scorecard carries its fingerprint. |
| Reconcile | Run offline against the live state: 0 failures, 1 warning (one account created after the last score). |
| CI | Scheduled runs green since 27 Nov. |
| Table grants | Both checks in `CLAUDE.md` return nothing, as they should. |
| Migrations | 128 Prospect Book migrations applied; every one has a file; the twelve most recent are byte-identical to their files. |
| Names check | **Fails on `main`.** `scripts/no_prospect_names.ts`, run with the 4 Dec roster, reports 28 occurrences in 19 files that were already tracked. 21 are ordinary words that have since become the first word of a roster entry (in the rubric files, the seed mapper, the checker's own test); 7 are one vendor cited as a published source in `docs/STANDARDS.md` whose name now matches a roster entry. None is in this handoff folder. Nobody has run the check since the roster grew. |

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
| By source | CRM roster 1,039 (1,038 certified) · delivery-system admissions 50 · early planning-workspace import 12 live |
| Status of live accounts | Ranked 600 · Unclassified 485 · Overridden 8 · Parked 7 · not yet scored 1 |
| Rows on the board | 866 |
| Scorecards stored | 92,470 (448 MB), about 1,100 a night |
| Facts | 8,647. 6,469 from the September seeds, 1,915 entered by a person, 263 automatic. Newest 17 Nov. |
| Fact candidates | 3,284: 2,356 waiting, 276 confirmed, 4 rejected, 648 superseded |
| Waiting, by source | calls 1,138 · website 824 · CRM notes 394 |
| Identity candidates | 1,840: 1,798 waiting, 42 merged |
| Roster drift | 308 rows; 257 unreviewed (247 "departed", 12 "missing" among them) |
| Register rows | 1,046: 990 notes, 46 decisions, 9 overrides, 1 removal |
| Calls | 1,294; 258 not attributed to an account |
| Sales-meeting recordings | 176: 133 skipped, 41 waiting, 2 duplicates. Proposals: 0. |
| Outcomes, promotions | 0, 0 |
| Members | 2 owners |

### Freshness

| Input | Newest |
|---|---|
| Scores | 3 Dec 06:15 |
| CRM roster crawl | 4 Dec 05:04 |
| CRM and call webhooks | 3 Dec 17:5x |
| Fact candidates | 4 Dec (27 in 7 days) |
| **Facts** | **17 Nov** |
| Signals | 6 Nov |
| CRM notes pulled | 12 Nov |
| Sales meetings read | 12 Nov |
| Website reads, research briefs, delivery-system snapshot, mail sweep, enrichment | 11–17 Sep |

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
| 8 | `pb-notes` sweeps CRM notes nightly | It runs nightly and has pulled nothing since 13 Nov |
| 9 | The 16 Sep migration files were applied | Five were applied under other names |
| 10 | One gate ruling is listed under "Open rulings" | It was ruled on 17 Sep (`docs/DECISIONS.md` §40) |
| 11 | "Orbit is read, never written … in any session, for any reason" | Still the rule. Note the governance page that puts build tasks in that system (D3). |

Elsewhere in the repository: `README.md` (September throughout), `supabase/functions/README.md`,
headers in `core/engine.ts`, `core/prospect_types.ts` and `pb-notes/index.ts`. List: `03` §10.2
issue 10 and `02` §12.

---

## 6 · What was not verified

- The two pages were not loaded in a browser.
- The source of `pb-sync` and `pb-fathom-webhook` as deployed (they are bundles from September).
- Whether the CRM has notes newer than 12 Nov.
- The sign-in service's settings (whether sign-up is open, which providers).
- Function environment secrets for the Client Book and the other systems.
- GitHub repository secrets, Pages settings and branch protection.
- The CRM's and the call recorder's webhook registrations.
- Platform logs.
- Who wrote each recent `pb_` row, beyond the one known cross-system write.
- The Grading Register against the Client Book's code. Only the prospect rulings were cross-checked.
