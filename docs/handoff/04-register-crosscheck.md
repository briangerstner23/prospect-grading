# 04 · The Grading Register checked against the Prospect Book

Written 4 Dec 2026. This is the first time the Register has been read directly and compared with
what this repository says and does. Until now every PRO-number here was second-hand
(`docs/START-HERE.md` §2).

**In plain words, what the owner has to re-rule.** The Register and this repository disagree on
three rulings. (1) Who may read the book: the Register says signed-in staff only, and the board has
been public since September. (2) Whether existing clients may be in the Prospect Book: the Register
says a client is not a prospect, and a September decision admitted 151. (3) One gate, broker
character: this repository records it as ruled on 17 Sep and the Register still lists it as open. A
fourth has appeared since: the Register names Pipedrive as the only certified roster source and
says Orbit CRM "may not feed" the book, and sales moved to Orbit CRM in November (decision D26 in
`05-decisions-and-work.md`). The table below gives the line-by-line evidence. "PB" is the Prospect
Book and "CB" the Client Book; file and line citations into the Register point at the private
repository.

**What the Register is.** A set of JSON files of owner rulings in the private `wliq-momentum`
repository, on its Client Book branch, under `client-grading/ingest/`. The prospect rulings
(PRO-0 … PRO-18) are in `prospect_rulings.json`; one ruling, PRO-2r, sits only in
`prospect_questions_draft.json`. `CLAUDE.md` rule 1 makes the Register the authority for this
repository.

**Short names used below.** PB = this repository (the Prospect Book). CB = the Client Book,
`client-grading/` in `wliq-momentum`. A bare `prospect_rulings.json:182` is a line in the Register.
`DECISIONS.md` §n is this repository's ledger.

**What to do with this.** The mismatches are not code bugs. Each is a place where the owner decided
something after the Register stopped being updated (about 12 Sep 2026), or where this repository's
own documents disagree with each other. The fix is a Register sitting that records the later
decisions, then a clean-up of the stale documents. It is item D1 in `05-decisions-and-work.md`.

---

## The cross-check: every PRO-n this repository cites

**Method.** Every PRO citation in this repository was collected by search, excluding `supabase/functions/_shared` and
`.git`.

**Citation counts by id:**

| Id | Count | Id | Count | Id | Count |
|---|---|---|---|---|---|
| PRO-0 | 98 | PRO-1r | 49 | PRO-2r | 60 |
| PRO-2r-a | 46 | PRO-4 | 43 | PRO-5 | 60 |
| PRO-6 | 42 | PRO-7 | 13 | PRO-8 | 139 |
| PRO-9 | 13 | PRO-10 | 70 | PRO-12 | 2 |
| PRO-13 | 1 | PRO-14 | 2 | PRO-15 | 32 |
| PRO-16 | 65 | PRO-17 | 26 | PRO-18 | 94 |

- **18 distinct ids.** One more string, "PRO-7-as-implemented"
  (`supabase/migrations/20260913060000_prospect_book_movement_views.sql:9`), is a PRO-7 citation.
- **Registered but never cited:** PRO-1, PRO-2, PRO-11, PRO-12-EXEC.
- **PB orients itself to the register.** `docs/START-HERE.md:25` points at
  `prospect_rulings.json`, and `:34-39` admits no session had read it.

**Headline:** 10 MATCH (several with caveats), 5 PARTIAL (the substance matches but a part
diverges), **3 MISMATCH**.

Beyond those, some ids fall outside the cited set:

- **Not in the register:** PRO-3 (it exists only as a draft in CB `docs/PROSPECT_PHASE0.md` §6,
  `:232-253`).
- **In the register but unused by PB:** PRO-1, PRO-2, PRO-11, PRO-12-EXEC.

| PRO | Register (path:line, paraphrase) | Prospect Book usage (path:line) | Verdict |
|---|---|---|---|
| PRO-0 | `prospect_rulings.json:182`: chase order and how much to pursue; not a gate or forecast; sizing core; pass mark owed | `CLAUDE.md` "What this is" "never summed … never a composite"; migrations, e.g. `20260917330000…:69`, `20260916240000…:31` "No composite score (PRO-0)"; the pass mark is still open in the open rulings | **MATCH**, with a caveat. The substance matches. "No composite" is over-attributed: the register text does not say it, so it is a design choice made under PRO-0. |
| PRO-1r | `:202`: client words, always "anticipated" plus confidence; retires Black and H/M/L; never share a table with client rows unlabelled | `CLAUDE.md` rule 10; `DECISIONS.md` §40 (`:2802`) "Platinum is a SIZE label" (Platinum 67 > Gold 39 on the live board) | **PARTIAL.** The words and the "anticipated" label match. The same word means two things. For a prospect, Platinum means a large agency. For a client it means a top partnership score that only a small minority of clients reach. So a prospect's Platinum cannot be compared with a client's, which was the reason for sharing the words. |
| PRO-2r | `prospect_questions_draft.json:2` (draft file, not `rulings[]`): Dimension A qualification and Dimension B fit, no character | Rubric `dimension_a` / `dimension_b`; `DESIGN.md:3-13`; `DECISIONS.md` §1-§3 | **MATCH**, with a caveat. It is faithful to the draft. The ruling is not in the register's ruling array, so the authority is a file marked "draft". |
| PRO-2r-a | `prospect_questions_draft.json:102`; `still_open[1]` (`prospect_rulings.json:408-416`): open | `DECISIONS.md` §40 (`:2802`) **ruled 17 Sep**: broker character stays a FLAG, not a safety gate. Rubric `gates` broker mode `flag`, `basis: ruled` (`rubric.prospect.v0.1.7.json:72-76`). Yet `CLAUDE.md` "Open rulings" still lists it open. | **MISMATCH.** PB records an owner ruling the register never received, and PB's own CLAUDE.md contradicts PB's DECISIONS. |
| PRO-4 | `:97`: direct-to-client in scope, flagged, excluded from agency-only fit weights | Rubric flags and fit weights; `DECISIONS.md` §1 | **MATCH** |
| PRO-5 | `:120`: two sales raters on their own rows; owner stand-in recorded; departed person's override lane retired | `DECISIONS.md` §1 row 4: "A third rater lane is retired"; `pb_members.role` owner/rater/viewer | **MATCH**, with a caveat. PB calls it a rater lane where the register retired an override lane. Rater rows are mostly unfilled. |
| PRO-6 | `:253`: Pipedrive is truth; Orbit CRM and the sales sheet are uncertified and **may not feed** | `ingest/pipedrive_seed.ts` (certified roster); the Notion seed, Apollo, and 151 Orbit admissions (`DECISIONS.md` §27) all graded with `roster_certified=false`; `fixtures/golden.json:983` "Roster source uncertified"; `CLAUDE.md` "Another system shares this database" rule 4 | **PARTIAL.** Uncertified sources do feed graded rows, labelled rather than excluded. That is a softer reading than "may not feed". |
| PRO-7 | `:276`: anyone at WLIQ who signs in; **not public** | `web/board.html` is public with no sign-in (`CLAUDE.md` layout, `web/`; `DECISIONS.md` §43 `:2991`); anon executes `pb_board()`, `pb_dossier()` and 3 more (`DECISIONS.md` §61 `:4522`: "PRO-7 is still not re-ruled"); `README.md:90-92` still claims every read needs sign-in | **MISMATCH.** PB knows it departs (§5, §43, §61), but the register was never updated, and README states the opposite of what is deployed. |
| PRO-8 | `:106`: Spearman ≥ 0.5 on 31 retrodictable clients, pre-first-invoice facts, anticipated vs reached; below it UNVALIDATED, never the sole basis | Label in `CLAUDE.md` rule 10; "not sole basis" in `web/index.html:1902`, `:2111`; `rubric.prospect.v0.1.7.json:583` "PRO-8's literal test is unrun"; but `DECISIONS.md` §1 row 3 and `docs/BASELINE.md` §5 (`:91-104`) say PRO-8 "was not met" at ρ = 0.270 | **PARTIAL.** The label and threshold match. Two PB docs treat a different test, tier vs year-one dollars (CB `PROSPECT_PHASE0.md` §15 `:831-870`), as PRO-8's verdict, which the rubric correctly calls unrun. Under PRO-17's no-import rule the literal test also cannot run from PB alone. |
| PRO-9 | `:237`: prospect **ratings** carry as a dated prior, never overwrite, no tier carry | `pb_promotions.handoff` jsonb "PRO-9: the dated prospect-era facts" (`supabase/migrations/20260909120000_prospect_book_schema.sql:272-284`) | **MATCH**, with a caveat. PB hands off facts where the register says ratings. Neither side has built it, and the Client Book has no input for a prior. |
| PRO-10 | `:145`: invoice → Agency Partner, no invoice → prospect; membership derived; `does_not_settle`: expansion episodes | `DECISIONS.md` §26 (`:1600`): "a client buying one line is a prospect for every line"; §27: 151 Orbit clients admitted (698 → 849 accounts). Yet `DESIGN.md:213`, `:244` say invoice-holders "never enter the book" | **MISMATCH.** PB answered PRO-10's open `does_not_settle` question itself and put invoiced clients in the prospect book. PB's own DESIGN still states the register's rule. |
| PRO-12 | `:6`: enrichment first, then fit bands against first-year billings | `DECISIONS.md:15`, `:117`; a rubric written with `reasoned` bases before any fit; Apollo spent on the 200 warmest prospects, 173 credits (`DECISIONS.md:144`) | **PARTIAL.** The rubric preceded the fit, and the enrichment went to prospects, outside PRO-12-EXEC's cohort-only scope (`:159`). |
| PRO-13 | `:35`: 17 never-billed rows move at Phase 4 | `DESIGN.md:409` (bridge unbuilt) | **MATCH.** Not executed on either side. |
| PRO-14 | `:64`: 78 lapsed rows move at Phase 4 | `core/prospect_types.ts:173` `lineage: "lapsed_client"`; `fixtures/golden.json:983` | **MATCH.** The type exists and the bridge is unbuilt. Tension: PRO-14 infers lapse from 365 days' silence, while GOV-5 says "never inferred from silence" for Ended. They govern different stages, but a developer will see the conflict. |
| PRO-15 | `:214`: keep the July structure and test each piece; five elements never ruled | Active 0.1.7 keeps ICP; `DECISIONS.md` §8 (`:136`): owner, 11 Sep, retires ICP as the fit read in draft 0.2.x; `CLAUDE.md` open rulings | **MATCH** for the active rubric. The §8 decision is not in the register. |
| PRO-16 | `:226`: rough band; rank and band; no point estimate | Rubric `potential.ruling` and `year1_bands`; the board shows bands only | **MATCH** |
| PRO-17 | `:315`: two independent systems, joined only at promotion | `CLAUDE.md` "never import … never copy its data, never share its tables" | **MATCH**, with caveats. §26/§27 re-create the overlap from the prospect side. In the other direction, CB `data/supabase/schema.sql` and `export.mjs` hold `pb_*` state. |
| PRO-18 | `:344`: a person confirms; trigger is the first QuickBooks invoice; person and date recorded; who is open | `pb_promotions` (`decision confirmed/corrected/no_prospect`, `confirmed_by/at`) at `20260909120000…:272-284`; `docs/METHOD.md:371` signal `orbit_pa_signed` "promotion pending (PRO-18)"; `CLAUDE.md` "Supabase" | **PARTIAL.** The person/date/decision design matches. The trigger differs: PB has no QuickBooks route and uses an Orbit PA signature or a Pipedrive "departed" stage as a proxy. `pb_promotions.client_key` expects a Client Book key that PB "may never import". The UI is unbuilt. "Who" is open on both sides (consistent). |

**The worst mismatches, in order:**

1. **PRO-7: public vs sign-in.** The ruling says "not public", and the deployed board and dossier
   are public. This is the only case where the register's text and the deployed behaviour
   contradict each other in a way an outsider can see.
2. **PRO-10: clients inside the prospect book.** PB redefined book membership under §26/§27 without
   a register entry, and its DESIGN still says the opposite.
3. **PRO-2r-a: three states in three places.** The register says open, PB DECISIONS says ruled,
   and PB CLAUDE.md says open.
4. **PRO-8: a different test reported as the verdict.** Two PB documents call a different test
   "PRO-8 not met"; the rubric correctly says the literal test is unrun.
5. **PRO-6: uncertified sources feed grades.** They are labelled, not excluded.

**Owner decisions recorded only in PB that the register should hold:**

- §5 / §43 / §61: public read.
- §8: ICP retired as the fit read (draft).
- §26 / §27: clients in the book.
- §40: PRO-2r-a, and Platinum as a size label.
- §49: the override cap removed. The register's PRO-5 addendum and PRO-15 still cite July's
  one-grade cap as ruled, and §49 itself says "the Grading Register should be updated to match"
  (`DECISIONS.md:3296`). PB `DESIGN.md` step 6 still says "one tier max".
- §52: the chase grid.
- §70: the cold-list boundary.

**Open-items agreement.** The register's `still_open[0..5]` (`prospect_rulings.json:408-416`)
matches PB `CLAUDE.md`'s open-rulings list item for item, except PRO-2r-a, which PB has since
ruled.
