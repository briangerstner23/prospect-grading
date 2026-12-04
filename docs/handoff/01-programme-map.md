# 01 · Programme map: every system, where it lives, who owns it

Written 4 Dec 2026. This page answers "what exists and where is it". It names systems and places, not
people or companies. Identifiers for planning pages, shared files and published pages are in the
confidential companion (`C3-external-assets.md`), because this repository is public.

---

## 1 · The picture

```
                        SOURCES                                THE DATABASE (one hosted Supabase project, shared)
  ┌───────────────────────────────────────────┐        ┌────────────────────────────────────────────────────────────┐
  │ CRM (Pipedrive)  ── webhooks, nightly ────┼───────▶│  pb_*            PROSPECT BOOK (Book 1)            live      │
  │   roster pipeline, deals, notes           │        │    accounts · facts · candidates · reads · register         │
  │ Call recorder (Fathom) ── webhook ────────┼───────▶│    6 edge functions · 12 cron jobs                          │
  │ Agency websites ── one-off fetch ─────────┼───────▶│                                                            │
  │ Enrichment vendor (Apollo) ── one-off ────┼───────▶│  grading_*       CLIENT BOOK (Book 3)   deployed, stale     │
  │ Delivery system (Orbit) ── READ ONLY, ────┼───────▶│    roster · book · ratings · 2 edge functions               │
  │   one snapshot from 16 Sep                │        │                                                            │
  │ Mail (Gmail) ── not connected             │        │  (no prefix)     meeting-automation product     dormant     │
  │ Accounting (QuickBooks) ── exports, ──────┼──┐     │  marketing_*     marketing library              dormant     │
  │   Client Book only                        │  │     │  prospect_intake / agency_research /                        │
  └───────────────────────────────────────────┘  │     │  manhattan_qualification   COLD-OUTREACH PIPELINE  active   │
                                                 │     │  sales_scorecard           weekly sales scorecard  active   │
        REPOSITORIES                             │     └────────────────────────────────────────────────────────────┘
  ┌───────────────────────────────────────────┐  │                    │                         │
  │ prospect-grading (PUBLIC)                 │  │                    ▼                         ▼
  │   engine, rubric, ingest, migrations,     │  │        public board + dossier        signed-in back office
  │   functions, the two pages, the record    │  │        (static page, no sign-in)     (review queues, register)
  │ wliq-momentum (private)                   │◀─┘
  │   main: meeting-automation product        │        DECISIONS
  │   branch: CLIENT BOOK + GRADING REGISTER  │        the Grading Register (JSON, private repo)  ─┐
  │ WLIQ-MDM-client-profiles (public, EMPTY)  │        two logs in the planning workspace          ├─ no stated precedence
  └───────────────────────────────────────────┘        docs/DECISIONS.md in this repository       ─┘
```

Book 2 (win-back) does not appear because nothing of it is built.

---

## 2 · The systems

| System | What it does | State | Code | Data | Detail |
|---|---|---|---|---|---|
| **Prospect Book (Book 1)** | Grades agencies that are not yet clients; ranks who to chase | Live, scoring nightly; new evidence stalled since mid-November | This repository | `pb_` objects in the shared database | `02`, `03` |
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
company enters the book only through a person. The pipeline's views read six `pb_` tables.

---

## 3 · Repositories

| Repository | Visibility | What is in it | State |
|---|---|---|---|
| `briangerstner23/prospect-grading` | **Public** | The whole Prospect Book except its data and secrets | `main` is current (last change 27 Nov). CI green. GitHub Pages serves the two pages. |
| `briangerstner23/wliq-momentum` | Private | `main`: the meeting-automation product, one commit. Branch `claude/client-grading-mvp-plan-nszifm`: the Client Book and the Register (pull request 1, open, 93 commits, untouched since 12 Sep). Two more branches: one is a duplicate of a single review file; one is superseded early prospect-grading scaffolding that looks like live work and is not. | Needs a decision (D5) |
| `briangerstner23/WLIQ-MDM-client-profiles` | Public | Nothing. No commits. | The name suggests it owns identity. It does not; the identity tables are `pb_mdm_*` in the database. |

Layout of this repository: `CLAUDE.md` "Layout", and `03-prospect-book-code.md` §2.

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

Migrations applied: 151. Of those, 128 are the Prospect Book's and every one has a file here. Twelve
belong to the other systems and have no file in any repository. The migration folder here cannot be
replayed from scratch as it stands (duplicate version numbers, 90 files whose number differs from
the applied one); see W9.

Three things about this database that are not obvious:

1. **A new table arrives open.** The platform's default privileges grant every right on a new table
   or view to both API roles. Each new `pb_` object needs its own `revoke` for both. `CLAUDE.md`
   carries two queries that return nothing when grants are in order; both returned nothing on 4 Dec.
2. **Public pages read through five or six functions, never through tables.** The anonymous role may
   execute `pb_board`, `pb_dossier`, `pb_lift`, `pb_dashboard`, `pb_reconcile_state` and
   `pb_reconcile_latest`, and read a few columns of two tables. A page that needs more gets a new
   function that returns its own columns, never a new grant.
3. **Secrets live in the database vault**, eight of them, all named `PB_…`. Edge functions read them
   through `pb_secret()`. The Client Book and the other systems use function environment secrets
   instead, which were not listable in this review.

---

## 5 · Outside systems the Prospect Book depends on

| System | Role | How it connects | State |
|---|---|---|---|
| CRM (Pipedrive) | The roster: which agencies are in the book, their deals and stage. Also notes. | Four webhooks into `pb-pipedrive-webhook`; a nightly crawl of one pipeline from inside the database; a notes reader in `pb-notes` | Webhooks and crawl live. Notes reader has pulled nothing since 13 Nov. The stored field map is a 14 Sep snapshot and the CRM has since gained one deal field and one organisation field. |
| Call recorder (Fathom) | Sales calls and internal sales meetings | One webhook into `pb-fathom-webhook`; `pb-notes` reads the stored calls | Live. Internal sales meetings are registered but not read (41 waiting). |
| Model API (Anthropic) | Reads prose (notes, call summaries, sites, meeting transcripts) into proposed facts | Called by `pb-notes` and `pb-verify` with a key from the vault | Key replaced 10 Nov after four weeks of refusals |
| Delivery system (Orbit) | Which agencies are already clients; project quotes | Read by hand once, 16 Sep. **Never written.** | A frozen snapshot. No automated read. |
| Enrichment vendor (Apollo) | Company size and similar | A one-off staging load, 11 Sep | Access expired; no budget set |
| Mail (Gmail) | Would feed an `email` channel | Three vault secrets that do not exist | Not connected |
| Agency websites | Self-described services and size | A fetcher inside the database, last run 16–17 Sep | Idle |
| GitHub Actions and Pages | Tests, reconcile, manual deploy; serves the two pages | `.github/workflows/` | Green. The deploy job needs a repository secret that is reportedly not set, so functions are deployed by hand. |

**The CRM is being replaced.** The company is retiring it in favour of the CRM module of its
delivery system (owner task, 29 Nov 2026; no date given). Everything in the first row of this table
will have to be re-pointed (D26, W29).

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

Roles in the Prospect Book are `owner`, `rater` and `viewer` (`pb_members`). There are two owners and
nobody else.

---

## 7 · Access the team needs

Ask the owner for these in this order. Items marked ★ wait on an owner decision.

| # | Access | For | Note |
|---|---|---|---|
| 1 | Write access to `prospect-grading` | All Prospect Book work | The repository is public; reading needs nothing |
| 2 | The confidential companion | Client side, database inventory, access findings, asset index | Four files, held by the owner |
| 3 | The database project, with a role of your own | Everything | Today there is one administrator login. Ask for separate roles before you start (W6). Read-only is enough for orientation. |
| 4 ★ | Read access to `wliq-momentum` | The Client Book and the Register | Waits on D4: the branch contains real client data |
| 5 | The planning workspace pages for the three-book programme | Governance, the two decision logs, Book 2's definition | Identifiers in `C3` |
| 6 | The CRM, read | Checking the roster, field map, webhooks | Admin is needed to see webhooks |
| 7 | The call recorder's settings, read | Checking the webhook | |
| 8 | A sign-in to the back office with the `owner` or `rater` lane | Seeing the review queues as a user | Sign-in is by email; the lane is a row in `pb_members` |
| 9 | The GitHub repository's settings | Secrets, Pages, branch rules | The deploy secret is reportedly missing |
| 10 | The delivery system, read | Only if refreshing the client snapshot | Writes are forbidden by owner rule |

Not needed to run the tests: any of the above. `npm test` runs on a clean clone with Node 22.

---

## 8 · Words that mean different things in different places

| Word | In the Prospect Book | In the Client Book | In the older AI skill |
|---|---|---|---|
| **Platinum, Gold, Silver, Bronze** | An *anticipated* tier from the fit read. A guess at what kind of client the agency would be. Always printed with "anticipated", a confidence and "UNVALIDATED". | An earned tier from two scored axes with a minimum on each. | A different ladder with different names and cut-offs. |
| **Score** | There is none. Four reads are kept apart on purpose; the order comes from a rank key. | A number out of 100, two halves. | A weighted number out of 100, three parts. |
| **Register** | (1) The Grading Register, the owner's rulings. (2) `pb_register`, a database table of overrides, removals, notes and decisions about single agencies. (3) In planning rulings, "register rows" for sales-meeting decisions. | The Register's client-side series. | — |
| **Client Journey** | The CRM pipeline the roster comes from. | — | — |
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
Book. Both cannot hold; it is part of decision D1.
