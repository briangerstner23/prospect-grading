# 01 · Programme map: every system, where it lives, who owns it

Written 4 Dec 2026. This page answers "what exists and where is it". It names systems and places, not
people or companies. Identifiers for planning pages, shared files and published pages are in the
confidential companion (`C3-external-assets.md`), because this repository is public.

---

## 1 · The picture

```
                        SOURCES                                THE DATABASE (one hosted Supabase project, shared)
  ┌───────────────────────────────────────────┐        ┌────────────────────────────────────────────────────────────┐
  │ OLD CRM (Pipedrive) ── webhooks, nightly ─┼───────▶│  pb_*            PROSPECT BOOK (Book 1)            live      │
  │   roster pipeline, deals, notes           │        │    accounts · facts · candidates · reads · register         │
  │ Call recorder (Fathom) ── webhook ────────┼───────▶│    6 edge functions · 12 cron jobs                          │
  │ Agency websites ── one-off fetch ─────────┼───────▶│                                                            │
  │ Enrichment vendor (Apollo) ── one-off ────┼───────▶│  grading_*       CLIENT BOOK (Book 3)   deployed, stale     │
  │ Delivery system (Orbit) ── READ ONLY, ────┼───────▶│    roster · book · ratings · 2 edge functions               │
  │   one snapshot from 16 Sep                │        │                                                            │
  │ NEW CRM (Orbit CRM) ── NOT CONNECTED;     │        │                                                            │
  │   sales works here since Nov 2026         │        │                                                            │
  │ Mail (Gmail) ── not connected             │        │  (no prefix)     meeting-automation product     dormant     │
  │ Accounting (QuickBooks) ── exports, ──────┼──┐     │  marketing_*     marketing library              dormant     │
  │   Client Book only                        │  │     │  prospect_intake / agency_research /                        │
  └───────────────────────────────────────────┘  │     │  manhattan_qualification   COLD-OUTREACH PIPELINE  active   │
                                                 │     │  sales_scorecard           weekly sales scorecard  active   │
        REPOSITORIES                             │     └────────────────────────────────────────────────────────────┘
  ┌───────────────────────────────────────────┐  │                    │                         │
  │ prospect-grading (PUBLIC)                 │  │                    ▼                         ▼
  │   engine, rubric, ingest, migrations,     │  │        public board + dossier        signed-in back office
  │   functions, the four pages, the record   │  │        (static page, no sign-in)     (review queues, register)
  │ wliq-momentum (private)                   │◀─┘
  │   main: meeting-automation product        │        DECISIONS
  │   branch: CLIENT BOOK + GRADING REGISTER  │        the Grading Register (JSON, private repo)  ─┐
  │ WLIQ-MDM-client-profiles (public, EMPTY)  │        two logs in the planning workspace          ├─ two claim to win
  └───────────────────────────────────────────┘        docs/DECISIONS.md in this repository       ─┘
```

Book 2 (win-back) does not appear because nothing of it is built. "Planning workspace" in this
package means the owner's Notion workspace, and "shared files" means Google Drive.

---

## 2 · The systems

| System | What it does | State | Code | Data | Detail |
|---|---|---|---|---|---|
| **Prospect Book (Book 1)** | Grades agencies that are not yet clients; ranks who to chase | Live, scoring nightly; it stopped learning in mid-November, when sales moved to Orbit CRM (`README.md` §3) | This repository | `pb_` objects in the shared database | `02`, `03` |
| **Client Book (Book 3)** | Grades existing clients on two axes, economics and partnership | Built and reproducible; not merged; live tables three approvals behind the code; no rating ever entered | `wliq-momentum`, branch `claude/client-grading-mvp-plan-nszifm`, folder `client-grading/` | Real client data committed to that branch by a governance ruling; `grading_` tables in the shared database | `C1` |
| **Win-back (Book 2)** | Would rank lapsed and cold former clients for re-engagement | Not built. Defined in one planning ruling: lapsed means no invoice for more than 12 months; a win is the first invoice after the gap. | none | none | `C1` §4, `C3` |
| **The Grading Register** | Numbered owner rulings both books cite | Not updated since about 12 Sep 2026 | JSON files in `wliq-momentum`, `client-grading/ingest/` | — | `04`, `C1` §2 |
| **Planning-workspace scoreboard** | An earlier client grade (economic × partnership) kept in the planning workspace | Still marked active there and still the grade people look at | none | planning workspace | `C3` |
| **Client-grading AI skill** | A third client-grading method, a weighted score out of 100 with its own tier names | Advisory only by a planning ruling; still runnable and still prints its own scale | the owner's AI skill; a copy in shared files | — | `C1` §5 |
| **Meeting-automation product** | Unrelated to grading: account-manager meeting briefs and scores | Dormant since March 2026. Shares the repository and the database. | `wliq-momentum`, `main` | unprefixed tables in the shared database | `C1` §6, `C2` |
| **Cold-outreach pipeline** | Unrelated to grading: screens a cold list of people and companies. Built with a different AI tool. | Active, written daily from outside the database | none in these repositories | three schemas in the shared database | `CLAUDE.md` "Another system shares this database"; `C2` §9 |
| **Sales scorecard, marketing library, an analytics connector function** | Unrelated | Scorecard active; the rest dormant | none in these repositories | shared database | `C2` §1e |

The boundary with the cold-outreach pipeline is an owner ruling (27 Nov 2026, `docs/DECISIONS.md`
§70): `pb_` belongs to the Prospect Book; neither system writes the other's tables; a cold-list
company enters the book only through a person. The pipeline's views read six `pb_` objects (five
tables and the view `pb_current_facts`).

---

## 3 · Repositories

| Repository | Visibility | What is in it | State |
|---|---|---|---|
| `prospect-grading` | **Public** | The whole Prospect Book except its data and secrets | `main` is current (last change 27 Nov). CI green. GitHub Pages serves the four pages in `web/`. |
| `wliq-momentum` | Private | `main`: the meeting-automation product, one commit. Branch `claude/client-grading-mvp-plan-nszifm`: the Client Book and the Register (pull request 1, open, 93 commits, untouched since 12 Sep). Two more branches: one is a duplicate of a single review file; one is superseded early prospect-grading scaffolding that looks like live work and is not. | Needs a decision (D5) |
| `WLIQ-MDM-client-profiles` | Public | Nothing. No commits. | The name suggests it owns identity. It does not; the identity tables are `pb_mdm_*` in the database. |

All three sit under the owner's GitHub account. Layout of this repository: `CLAUDE.md` "Layout", and
`03-prospect-book-code.md` §2.

---

## 4 · The database

One hosted Supabase project (the id is in `CLAUDE.md`). Size about 1.1 GB. Row-level security is on
for every table in every application schema.

| Owner | Where | Objects | Activity |
|---|---|---|---|
| Prospect Book | `public.pb_*` | 47 tables, 24 views, 1 materialised view, 68 functions | Written nightly and by webhooks |
| Client Book | `public.grading_*` | 5 tables, 3 helper functions | Last written 5 Sep 2026 |
| Meeting-automation product | `public`, unprefixed | 5 tables | Last written 13 Mar 2026 |
| Marketing library | `public.marketing_*` | 2 tables | Last written 9 Mar 2026 |
| Cold-outreach pipeline | `prospect_intake`, `agency_research`, `manhattan_qualification` | 21 tables, 21 views, 3 functions | Written daily |
| Sales scorecard | `sales_scorecard` | 2 tables | Written weekly |

Edge functions deployed: 14. Six are the Prospect Book's (`pb-score`, `pb-notes`, `pb-verify`,
`pb-sync`, `pb-fathom-webhook`, `pb-pipedrive-webhook`), two are the Client Book's (`grading-app`,
`grading-sync`), five belong to the meeting-automation product, one serves analytics data and
touches no table.

Scheduled jobs: 12, all the Prospect Book's. `05-decisions-and-work.md` §4 lists them with times.

Migrations applied: 151. Of those, 128 are the Prospect Book's and every one has a file here. The
other 23 belong to the Client Book, the meeting-automation product and the other systems; about a
dozen of them have no file in any repository (`C2` §4 has the breakdown). The migration folder here
cannot be replayed from scratch as it stands (duplicate version numbers, 90 applied migrations filed
under a different number); see W9.

Three things about this database that are not obvious:

1. **A new table arrives open.** The platform's default privileges grant every right on a new table
   or view to both API roles. Each new `pb_` object needs its own `revoke` for both. `CLAUDE.md`
   carries two queries that return nothing when grants are in order; both returned nothing on 4 Dec.
2. **Public pages read through six functions, never through tables.** The anonymous role may
   execute `pb_board`, `pb_dossier`, `pb_lift`, `pb_dashboard`, `pb_reconcile_state` and
   `pb_reconcile_latest`, and read three narrow things directly: the removal-reason list, six
   columns of the rubric versions and seven columns of successful score runs. A page that needs more gets a new
   function that returns its own columns, never a new grant.
3. **Secrets live in the database vault**, eight of them, all named `PB_…`. Edge functions read them
   through `pb_secret()`. The Client Book and the other systems use function environment secrets
   instead, which were not listable in this review.

---

## 5 · Outside systems the Prospect Book depends on

| System | Role | How it connects | State |
|---|---|---|---|
| **Orbit CRM** (the CRM module of the delivery system) | **Where sales works since November 2026**: organisations with a lifecycle stage, deals, activities, notes, custom fields | **Nothing. The book has no reader for it.** | 1,396 organisations and 1,794 deals on 4 Dec. This is the main reason the book stopped learning (`README.md` §3; W29). |
| Old CRM (Pipedrive) | The roster the book was built on: which agencies are in the book, their deals and stage. Also notes. | Four webhooks into `pb-pipedrive-webhook`; a nightly crawl of one pipeline from inside the database; a notes reader in `pb-notes` | Webhooks and crawl still run, fed since 16 Nov only by an integration writing through Pipedrive's API. People stopped using the app in the week of 9 Nov; the newest note is 12 Nov. The stored field map is a 14 Sep snapshot. |
| Call recorder (Fathom) | Sales calls and internal sales meetings | One webhook into `pb-fathom-webhook`; `pb-notes` reads the stored calls | Live. Internal sales meetings are registered but not read (41 waiting). |
| Model API (Anthropic) | Reads prose (notes, call summaries, sites, meeting transcripts) into proposed facts | Called by `pb-notes` and `pb-verify` with a key from the vault | Key replaced 10 Nov after four weeks of refusals |
| Delivery system (Orbit) | Which agencies are already clients; project quotes | Read by hand once, 16 Sep. **Never written.** | A frozen snapshot. No automated read. |
| Enrichment vendor (Apollo) | Company size and similar | A one-off staging load, 11 Sep | Access expired; no budget set |
| Mail (Gmail) | Would feed an `email` channel | Three vault secrets that do not exist | Not connected |
| Agency websites | Self-described services and size | A fetcher inside the database, last run 16–17 Sep | Idle |
| GitHub Actions and Pages | Tests, reconcile, manual deploy; serves the four pages | `.github/workflows/` | Green. The deploy job needs a repository secret that is reportedly not set, so functions are deployed by hand. |

**The CRM has already changed** (owner, 4 Dec 2026). Every feed in the Pipedrive row reads the old
CRM and has to be rebuilt to read Orbit CRM (D26, W29). Orbit as a whole stays read-only to this
programme; that rule covers its CRM module too.

The pipeline the code calls "Client Journey" is named differently in the CRM today. The code uses its
numeric id, so nothing breaks; people will be confused. That pipeline also has stages for inactive,
past and lost clients, which are the natural roster for Book 2. Nothing uses them that way.

The Client Book's inputs are accounting exports, delivery-system exports and account-manager ratings,
loaded by scripts and committed to its branch (`C1` §1).

---

## 6 · Who decides what

| Thing | Who decides | Where it is recorded today |
|---|---|---|
| A ruling on method (what a tier means, what gates exist, who may override) | The owner | Split across four places: the Grading Register; two logs in the planning workspace (one for the three-book programme, one older); and `docs/DECISIONS.md` here. The planning workspace says it wins on conflict. This repository says the Register wins. The Register is the stalest of the four. |
| An override or a removal of one agency | Owner lane, signed in, on the page | `pb_register` rows in the database |
| Approving a proposed fact | Owner or rater lane; or an automatic lane the owner switched on | `pb_fact_candidates`, `pb_fact_autoconfirm_policy` |
| Approving an identity match or a merge | Owner or rater lane | `pb_identity_candidates` |
| A threshold, weight, band or lifespan | The owner, through a new rubric version that is previewed, then activated | `core/rubric.prospect.v*.json` and `pb_rubric_versions` |
| A Client Book grade | A gate loop with numbered approvals | `client-grading/` on its branch |

Roles in the Prospect Book are `owner`, `rater` and `viewer` (`pb_members`). Two rows hold the owner
role and nobody holds another.

---

## 7 · Access the team needs

Ask the owner for these in this order. Items marked ★ wait on an owner decision.

| # | Access | For | Note |
|---|---|---|---|
| 1 | Write access to `prospect-grading` | All Prospect Book work | The repository is public; reading needs nothing |
| 2 | The confidential companion | Client side, database inventory, access findings, asset index | Four files, held by the owner |
| 3 | The database project, with a role of your own | Everything | Today there is one administrator login. The owner adds you to the hosting project and creates a first read-only role from its dashboard; that is enough for orientation. Proper roles for every system are the team's follow-up (W6). How a person connects: `06-running-it.md`. |
| 4 ★ | Read access to `wliq-momentum` | The Client Book and the Register | Waits on D4: the branch contains real client data |
| 5 | The planning workspace (Notion) pages for the three-book programme | Governance, the two decision logs, Book 2's definition | Identifiers in `C3` |
| 6 | Orbit CRM, read, and an answer from the Orbit team on how it can be read by a program | Rebuilding the intake (W29) | The development team already works in Orbit |
| 6a | Pipedrive, read | Checking the old roster, field map and webhooks until they are retired | Admin is needed to see webhooks |
| 7 | The call recorder's settings, read | Checking the webhook | |
| 8 | A sign-in to the back office with the `owner` or `rater` lane | Seeing the review queues as a user | Sign-in is by email; the lane is a row in `pb_members` |
| 9 | The GitHub repository's settings | Secrets, Pages, branch rules | The deploy secret is reportedly missing |
| 10 | The delivery system, read | Only if refreshing the client snapshot | Writes are forbidden by owner rule |

Not needed to run the tests: any of the above. `npm test` runs on a clean clone with Node 22.

---

## 8 · Words, prefixes and platform terms

### ID prefixes used in this package

| Prefix | What it numbers | Where it lives | Current? |
|---|---|---|---|
| D1–D26 | Owner decisions raised by this handoff | `05-decisions-and-work.md` §1 | Yes |
| W1–W29 | Work items of this handoff | `05-decisions-and-work.md` §3 | Yes |
| C0–C3 | The four files of the confidential companion | The owner's shared files | Yes |
| § with a number | A section of `docs/DECISIONS.md` (the decisions ledger), unless a file is named | This repository | Yes. §28–§33 exist twice; `02` writes them §28A and §28B. |
| PRO-0 … PRO-18 | The owner's prospect rulings | The Grading Register (private repository) | Stale since about 12 Sep |
| GOV-1 … GOV-5 | The owner's governance rulings (for example, what data may sit in a repository) | The Grading Register | Stale since about 12 Sep |
| APR-001 … APR-016 | Numbered approvals of the Client Book's grading runs | The Grading Register | The live tables are at APR-013, the code at APR-016 |
| Other short series (POD, REG, INF, DEF and similar) | Client-side items that appear once or twice | `C1` explains each where it is used | — |
| RUL | Rulings in the planning workspace's master log | Notion | Marked active there |
| TB | Decisions in the planning workspace's three-book log | Notion | Newest of the logs |
| GR D1–D7 | The seven owner decisions of the 18 Sep grading review, used only inside `02` | `docs/GRADING-REVIEW-2026-09-18.md` | Ruled 18 Sep |
| RC, RECON | Rows of the research-conformance ledger | `docs/RESEARCH-CONFORMANCE.md` | Machine-checked |
| R1–R10 | The ten requirements of the 9 Sep research | Same file | Yes |
| ICP-1 … ICP-6 | The July ideal-customer classes: 1 established full-service agency, 2 ambitious growing agency, 3 lean boutique operator, 4 niche vertical specialist, 5 strategic consultant, 6 direct end-client | The rubric; also a field in both CRMs | In force. The active rubric maps 1, 2 and 4 to Gold, 6 to Silver, 3 and 5 to Bronze before adjustments. |

### Platform terms in plain words

| Term | Meaning here |
|---|---|
| Edge function | A small server program hosted beside the database. Six of them do the book's work (score, read notes, receive webhooks). |
| Webhook | A message another system sends the moment something changes there. Pipedrive and the call recorder each send them. |
| Cron job | A task the database starts by itself on a schedule. |
| Migration | A numbered SQL file that changes the database's structure. Applied once, in order. |
| Vault | The database's store for secrets such as API keys. |
| Row-level security | Database rules that decide which rows each kind of user may see or change. |
| `anon` and `authenticated` | The two roles the public API uses: anyone with the page, and anyone signed in. |
| Definer function | A database function that runs with its owner's rights. The public pages read only through six of these. |
| `CASCADE` | An SQL option that also deletes everything depending on the thing you drop. Never use it here. |
| Paging | Reading a long list in pages. The platform returns at most 1,000 rows per request unless the code asks for the next page. |
| CI | The automatic checks GitHub runs on every push and every six hours. |
| MCP | The connector the AI sessions used to reach the database and deploy. A person uses the hosting dashboard or the vendor's command-line tool instead (`06-running-it.md`). |
| Pinned commit | A deployed function whose only content is an import of one exact commit of this repository. |
| Fingerprint | A short hash of a rubric file, stored on every scorecard, that proves which rules produced it. |
| Fact, candidate, lane | A fact is something the book holds about an agency. A candidate is a fact a machine proposed. A lane is a rule that lets a kind of candidate become a fact without a person. |
| Claim-support check | A second pass (`pb-verify`) that asks whether a candidate's quoted sentence really states its value. |
| Lift | How much better the top of the ranking converts than the whole list. The measure that would validate the grades. |
| Certified | The account came from the sales roster, as opposed to a cold or imported row. |

### Words that mean different things in different places

| Word | In the Prospect Book | In the Client Book | In the older AI skill |
|---|---|---|---|
| **Platinum, Gold, Silver, Bronze** | An *anticipated* tier from the fit read. A guess at what kind of client the agency would be. Always printed with "anticipated", a confidence and "UNVALIDATED". | An earned tier from two scored axes with a minimum on each. | A different ladder with different names and cut-offs. |
| **Score** | There is none. Four reads are kept apart on purpose; the order comes from a rank key. | A number out of 100, two halves. | A weighted number out of 100, three parts. |
| **Register** | (1) The Grading Register, the owner's rulings. (2) `pb_register`, a database table of overrides, removals, notes and decisions about single agencies. (3) In planning rulings, "register rows" for sales-meeting decisions. | The Register's client-side series. | — |
| **Client Journey** | The Pipedrive pipeline the roster comes from. In Orbit CRM its place is taken by the organisation's lifecycle stage. | — | — |
| **Certified** | The account came from the sales roster (has a card in that pipeline), as opposed to a cold or imported row. | — | — |
| **Chase cell** | A square on the readiness × potential grid: chase now, work the deal, open the door, nurture, plus an unranked cell. | — | — |
| **Gate** | A rule that can cap or park a tier. | A step in the approval loop. | — |
| **Promotion** | The one event where a prospect becomes a client and the two books meet. Designed on both sides, built on neither. | Same | — |

The full glossary for the Prospect Book is `02-prospect-book-record.md` §10.

---

## 9 · How the books are meant to connect, and what exists

On paper the books are separate products that share inputs and one identity spine, and meet only when
a prospect becomes a client: a person confirms the first invoice, the prospect's row is closed with
its history, and the Client Book takes over.

What exists: a `pb_promotions` table with no rows and no screen; no reader on the Client Book side;
an open ruling on who confirms; and a rule in this repository that it may never import the Client
Book's keys, which the promotion record needs. Separately, an owner decision in September let 151
existing clients into the Prospect Book as expansion prospects, so an active client can now carry two
different tier words from two systems.

A planning ruling says the identity spine is the Prospect Book's `pb_accounts` and `pb_mdm_*` tables
and that other systems consume it. This repository's rules say never share tables with the Client
Book. These two rules contradict each other. The owner picks one under D1.
