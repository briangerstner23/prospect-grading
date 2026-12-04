# 02 · Prospect Book: product, method, rules and operations

Written 4 Dec 2026 from the repository's own documents (read in full, listed below). No database or
deployed function was consulted for this document; live measurements are in `05-decisions-and-work.md`.
The code is specified separately in `03-prospect-book-code.md`.

**Two things to keep straight while reading.** (1) Every count in this document is the count a
source document recorded on its own date, mostly September. Where it differs from the live figures
in `05-decisions-and-work.md` §4, the live figure is current. (2) "D1" to "D7" in this document
are the 18 Sep grading review's own decision numbers, written with the key GR. They are not the
D-numbers of `05-decisions-and-work.md`. (3) "The brief" in this document means the 9 Sep build
brief, which is not in the repository; it does not mean the handoff's `README.md`.

**Superseded since this document was written (measured 4 Dec, see `README.md` §3 and `05` §4).**
The reconcile-snapshot migration is applied and the scheduled reconcile has been green since 27 Nov,
so §1.4, §4 row 68, §6 item 2, §8 and §8.1 describe a failure that is fixed. The Register has now
been read directly (`04-register-crosscheck.md`), so "never read" in §3.1, §5, §9 and §11 is out of
date; the Register is a set of JSON files in the private repository, and the published artifact is a
stale copy of it. Six public read functions exist, not five. The sales team moved from Pipedrive to
Orbit CRM in November, which this document does not mention anywhere. Several September counts in
§2 do not add up among themselves (for example 223 against 224 untiered accounts); they are quoted
as the ledger recorded them and were not re-derived.

**Read in full:** `CLAUDE.md`, `README.md`, every file in `docs/` (START-HERE, DESIGN, DECISIONS
4,949 lines, RUNBOOK 2,942 lines, METHOD, PHASE0, PLAN, REPAIR-PLAN, BASELINE, FIT-v0.2-CRITERIA,
GRADING-REVIEW-2026-09-18, STANDARDS, RESEARCH-CONFORMANCE, HANDOFF-2026-09-17,
STATE-SNAPSHOT-2026-09-17), `.review/DECISIONS-2026-09-18.md`, `.review/REVIEW-2026-09-18.md`,
`web/CONTRACT.json`, `core/rubric.prospect.v0.1.7.json` (active) and `core/rubric.prospect.v0.2.1.json`
(held draft).

**Publication rule followed here.** No agency, company, person, email address or company-tied
dollar figure appears below. People are roles: *the owner*, *a rater*, *the sales team*. Several
source documents break this rule themselves; §12 lists where, without repeating what they say.

**Citation keys.** CL = `CLAUDE.md`; RM = `README.md`; SH = `docs/START-HERE.md`; DES = `docs/DESIGN.md`;
DEC = `docs/DECISIONS.md`; RB = `docs/RUNBOOK.md`; MET = `docs/METHOD.md`; P0 = `docs/PHASE0.md`;
PLAN = `docs/PLAN.md`; RP = `docs/REPAIR-PLAN.md`; BL = `docs/BASELINE.md`; FIT =
`docs/FIT-v0.2-CRITERIA.md`; GR = `docs/GRADING-REVIEW-2026-09-18.md`; STD = `docs/STANDARDS.md`;
RC = `docs/RESEARCH-CONFORMANCE.md`; HO = `docs/HANDOFF-2026-09-17.md`; SS =
`docs/STATE-SNAPSHOT-2026-09-17.md`; RVD = `.review/DECISIONS-2026-09-18.md`; RVR =
`.review/REVIEW-2026-09-18.md`; CON = `web/CONTRACT.json`; R017 / R021 = the two rubric files.
`DEC L1713` means DECISIONS.md line 1713.

**The six collided DECISIONS numbers.** §28–§33 each exist twice. This report writes the 16 Sep
boards-branch sections (heading style `## §28 —`, DEC L1713–L2193) as **§28A … §33A**, and the
17 Sep audit sections (heading style `## 28 ·`, DEC L2194–L2522) as **§28B … §33B**. A bare "§30"
in the source documents is ambiguous; SH says 109 such citations exist across 34 files.

**Measurement caveat.** Every count in this report is the count a document recorded on the date it
gives. Nothing was re-measured. Where the record is the only evidence that something happened (a
deploy, a migration applied, a cron added), the report says "recorded", not "true".

---

## 1 · Product brief

### 1.1 What it is

The Prospect Book grades agencies that are not yet WLIQ clients, so that a two-person sales pod and
the owner know **who to chase first and how much each is worth pursuing** (PRO-0; CL "What this is";
HO §1). It is account-based partner recruitment in the field's vocabulary: the buyer is an agency
that resells WLIQ's development and production work under its own name (GR §3).

Each agency gets four reads, never summed: **Fit** (Dimension B, which produces the anticipated
tier), **Qualification** (Dimension A, BANT-shaped), **Potential** (a ceiling band and a year-one
band), **Signals** (urgency from decayed behaviour) — plus **deal health** on open deals (CL; DES
§1a; R017 `what_the_grade_is_for`). The output is a rank (a chase cell, then the tier, then
tiebreaks) and bands, never a composite number. Every tier word is printed as *anticipated*, with a
confidence, and with **UNVALIDATED (PRO-8)** (CL rule 10).

It is a separate system from the Client Book, which grades existing clients in another repository;
the two meet only at promotion (PRO-10, PRO-17, PRO-18; CL). Since 27 Nov a third, unrelated
cold-outreach pipeline also lives in the same database under schema `prospect_intake` (DEC §70).

### 1.2 Roles

| Role | Who | What they can do | Source |
|---|---|---|---|
| Owner | the business owner (2 owner rows in `pb_members`) | everything a rater can, plus: overrides (any distance since §49), removals and reinstatements, tier calls and removals on sales-meeting cards, switching autoconfirm lanes, meeting include/title rules, bulk confirm | CL rules 7, 7a, 8; DEC §44, §45, §53, §59, §65 |
| Rater | the two sales raters named under PRO-5 | enter facts, review fact and identity candidates, approve fact cards from sales meetings. **None exists**: 0 rater rows on 17 Sep, still 0 on 9 Nov | DEC §1 row 4, §37; RC `R8-no-raters` |
| Viewer | any signed-in WLIQ address | reads the back office; reads `pb_register` (which is why register rows never carry meeting quotes) | DEC §65; RB §33.5 |
| Sales team | the people who talk to agencies | not a database role: their Pipedrive notes, recorded calls and the daily internal sales meeting are the book's richest sources | DEC §64, §65 |
| Public (`anon`) | anyone with the page | the board and the dossier, through five SECURITY DEFINER read functions only; no table reads except three narrow ones | CL "Supabase"; DEC §61 |

### 1.3 The surfaces

| Surface | What it is | Source |
|---|---|---|
| `web/board.html`, board view | THE working surface. Every prospect, grouped under a header per chase cell with its play and SLA, ranked by the engine's own `chase_rank_key`; filters; a live Pipedrive sales-stage chip per row (display only); override by clicking the tier chip; an "Off the board" list for a signed-in owner | CL `web/`; DEC §37, §41, §47, §52, §59, §70; CON |
| `web/board.html`, dossier view | Everything held about one agency, 25+ ordered blocks from `pb_dossier(uuid)`, the order fixed by `web/CONTRACT.json` and pinned by `scripts/contract_test.ts` | DEC §43, §46; CON |
| `web/index.html` | Signed-in back office: candidate review, merge queue, register, the automatic and manual halves of the fact queue, `#meetings` (sales-meeting cards, owner and rater lanes only) | CL; DEC §53, §65 |
| `web/dashboard.html`, `web/method.html` | Book-level numbers; the method read from the active rubric | DEC §46; CON |
| `docs/METHOD.md` | Generated from the active rubric; a test fails when it is stale | DEC §35 |

### 1.4 The daily cycle (UTC)

| Time | Job | What it does | Source |
|---|---|---|---|
| continuous | Pipedrive and Fathom webhooks | deals, orgs, persons, activities; call recordings (summary, transcript, attendees) into `pb_webhook_inbox`, `pb_calls` | RB §4, §5; DEC §30B |
| 05:00 / 05:01–05:10 / 05:12 | `pb-roster-begin` / `pb-roster-step` / `pb-roster-report` | re-crawl the Pipedrive Client Journey pipeline inside the database; recompute `pb_roster_drift` (missing / departed). Reports, never acts | CL; RB §22 |
| 05:13 | `pb-nightly-attribution` | exact-domain attribution of unattached calls | DEC §64 |
| 05:14 | `pb-roster-guard` | certify pipedrive-sourced accounts whose org now has a Client Journey card; refresh `pb_outreach_guard` | DEC §70 |
| 05:15–05:42 | `pb-nightly-notes`, ten runs | the notes sweep (pb-notes): `pipedrive_note`, `fathom_call`, `website`, `email` (no credential) → facts or candidates | DEC §64; CL |
| 06:00 | `pb-autoconfirm` | approve candidates on the lanes the owner switched on | DEC §53 |
| 06:05 | `pb-nightly-events` | rebuild contact events from calls, email and quotes | DEC §62 |
| 06:15 | `pb-nightly-score` | pb-score grades every account, writes `pb_reads` and one potential snapshot per ranked account | CL; DEC §36 |
| 07:00 | `pb-nightly-watchdog` | writes a `failed` run row for any nightly job that left none | CL; RB §15 |
| 07:30 on the 1st | `pb-monthly-lift` | snapshots the lift-by-cell report, circular and forward | DEC §52, §62 |
| every 6 h | CI reconcile | declared versus running, from GitHub, no secrets | DEC §34 |
| **pending** | `pb-meetings` (every 3 min outside 05:00–06:59) | in an unapplied draft migration. `pb-reconcile-snapshot` (minutes 7/27/47) was applied on 27 Nov and is active. | CL; DEC §65, §68 |

The order is deliberate: the roster runs before the notes so a card that moved overnight is in the
same morning's queue, and the notes run before the score so a note read at 05:30 changes the 06:15
tier (CL).

### 1.5 What "done" looks like, as the record states it

1. **The running system matches its record.** Every applied migration has a file, byte-identical
   by md5; the active rubric is a file pinned by the engine's fingerprint; the deployed functions
   are pinned commits; `scripts/reconcile.ts` is green (HO §1 "end state"; DEC §29B, §34; RB §28.6).
2. **The grade is earned from observations, not relabelled from a dropdown**: the seven-criteria fit
   read (0.2.1) active once the collection sprint makes it answerable (GR §4.1, §6 move 2).
3. **The board is used.** Each cell has a play, an owner role and an SLA; the register shows decisions
   made from the board weekly; raters exist (GR §6 move 6; DEC §37).
4. **People enter what they learn once, in plain language**: the notes sweep and the sales-meeting
   reader turn conversations into facts a person confirms (DEC §64, §65).
5. **Validation**: the pre-registered test in BL §4 — 12-month outcome from 10 Sep 2026, Spearman and
   Kendall with 95% intervals, the interval's low end above zero, win rate and revenue rising
   Bronze→Platinum with no reversal, and beating three alternative rankings. Until then UNVALIDATED
   stays on every card (BL §4–§5; PRO-8).

The brief's own phase acceptance tests (P0 §2–§3) were never formally re-run after 17 Sep, when HO §2
recorded that "no phase passes its own acceptance test".

---

## 2 · The grading method, fully specified (rubric 0.1.7, active)

Active since 18 Sep 2026 03:37:57 UTC, engine fingerprint `dec7d291`, 830 reads on activation
(DEC §52; CL; RC `active_rubric`). Every threshold below is read from R017 at run time (rule 4).
Basis labels: `ruled` (owner/register), `reasoned` (builder, argued), `unruled_default`, `locked`
(headroom method, PRO-16), `research`.

### 2.1 Pipeline and status

| Step | Rule | Source |
|---|---|---|
| Inputs | `pb_current_facts` (one value per account and key, rule 9) + live `pb_signals` + contact events + open deals + the register | CL rule 9; DEC §9, §22, §24 |
| Gates | evaluated first, in order service_shape → economics → broker_character → geography; unknown never parks | R017 `gates` |
| Status precedence | **Parked** (a park-mode gate fired; grade still computed and stored, PRO-0) → **Unclassified** (no ICP label) → **Overridden** (live owner override) → **Ranked** | R017 `status_rules`; MET |
| Output | scorecard with every fired rule and its basis in the trace; reason sentence; flags; cell; chase key | CL rule 3 |

### 2.2 Gates

| Gate | Mode | Parks when | Basis | Note |
|---|---|---|---|---|
| service_shape | park | service shape stated `Off` | unruled_default | 78 accounts carry the fact (GR §1.1) |
| economics | park | stated fail, or stated deal size below the $2,000 floor | floor $2K reasoned; `floor_basis = deal_size` unruled | hourly-rate vs deal-size is an open ruling |
| broker_character | **flag** | never parks | **ruled 17 Sep** (PRO-2r-a, DEC §40) | a deliberate divergence from disqualification practice (STD §1) |
| geography | **off** | — | none | no territory list and no ruling recorded (RC `R3-geography-off`, DEC §28B) |

On 18 Sep 7 of 830 were parked (GR §1.1).

### 2.3 Fit — Dimension B (produces the base tier)

| Element | Rule (0.1.7) | Source |
|---|---|---|
| ICP label | stated on the Pipedrive Client Journey card or Notion (612 of 627 classified accounts, 98%); a six-step derivation from facts otherwise (15 accounts); none → Unclassified (224) | GR §1.1; R017 |
| Base tier | ICP-1, ICP-2, ICP-4 → Gold; ICP-6 → Silver; ICP-3, ICP-5 → Bronze | R017 `base_tier_from_icp` (unruled_default) |
| Adjustments | net cap +1 / −1 rung; only two rules active: **ADJ-WL** (ICP-3/5 boutique with white-label signal High/Very High, agency-only, +1) and **ADJ-REF** (referral from the network, +1) | R017; DEC §52 D2 |
| Parked rules (never fired; 18 Sep) | ADJ-ICP3-FLOOR, RECUR, NICHE, AMPM, BADGE, PEER, AI, ICP4-UNPROVEN, TINY, INHOUSE, DEVSHOP, SHRINK — each reads a fact with zero rows | DEC §52; GR §1.5 |
| Flag rule | FLAG-ICP3-BELOW-FLOOR: ICP-3 and `avg_project_size` < $10,000 → "Below the small-shop project floor" (flag, never park; inert, 0 facts) | DEC §40 (A1); R017 `flag_rules` |
| Platinum | adjusted tier Gold **and** ceiling Partner. A **size** label, need not be scarce | DEC §20, §40 (A2) |
| Non-agencies | kept and graded, `is_agency = false`, flagged, excluded from agency-only rules (PRO-4) | DEC §8 |
| Fit confidence | High: ICP label labelled `evidence` and ≥ 3 Dimension A facts; Medium: label evidence or inferred and ≥ 1 fact; else Low. 0 accounts at High on 17 Sep | R017; STD §2 |

What decides a tier today, stripped (GR §1.1): a Pipedrive dropdown translated into a tier word,
+1 for a referral, and a headcount (Platinum ≈ "Gold-base label and headcount ≥ 12", 60 of 65).
The engine's tier agrees with the sales team's own High/Medium/Low grade 88% of the time (512 of 584,
GR §1.3).

### 2.4 Qualification — Dimension A

| Element | Rule | Source |
|---|---|---|
| Facts | money, authority, timing, specification (BANT with need spelled "specification", PRO-2r) | R017 `dimension_a` |
| Labels | present count ≥ 4 Qualified; ≥ 2 Partly qualified; else Conversation | R017; MET |
| Publication floor | `min_facts_to_publish_tier = 0` (open ruling) | CL open rulings |
| Known defect | `absent` and `unknown` both score zero, so an unresearched agency ranks with a researched bad one (two-thirds of slots unknown) — a register question, unruled | DEC §10; GR P5 |

### 2.5 Potential

| Term | Value (0.1.7) | Basis / source |
|---|---|---|
| Headroom | wallet × winnable share − trailing 12-month revenue | locked (PRO-16) |
| Wallet | capacity × revenue per head × outsourceable share × serviceable share | locked |
| Capacity | `delivery_headcount` (employees + regular contractors) if known, else `headcount` | DEC §21 |
| Revenue per head | blended $175K; strategy-led $200K; production-led $150K; warn below $120K | locked; the owner calls the per-head figure aspirational (DEC §57) |
| Outsourceable share | by white-label signal: Low 10%, Medium 20%, High / Very High 30%; default 20% | locked |
| Serviceable share | default 0.5 | reasoned |
| Winnable share | (1 − rank / (n_vendors + 1)) × (2 / n_vendors); default 0.5 ("#1 of 3"), which raises "Ceiling assumed: vendor share defaulted" | reasoned; the method is challenged by the owner and **open** (DEC §18 (3)) |
| Under defaults | wallet = headcount × $8,750, so Partner (≥ $100K) needs ≥ 12 people on record | GR §1.1 |
| Ceiling (headroom band) | ≥ $100K **Partner**; $35K–$100K **Embedded**; < $35K **Project** | R017 |
| Year-one band | ≥ $100K; $46K–$100K; $16K–$46K; $6K–$16K; < $6K — from the quote if one exists, else an ICP prior (ICP-1/2: $16K–$46K; others $6K–$16K, reasoned, unfitted) | anchors from a 31-client cohort's quartiles (BL; STD §3) |
| Potential confidence | **Low wherever winnable share is defaulted** (D6) — 823 of 830 on 18 Sep | DEC §52 |
| Snapshot | one `pb_potential_snapshots` row per ranked account per night: band edges as p10/p90; p50 and the two probabilities null (no estimator) | DEC §36; RC `R4-snapshots-empty` |

Climb evidence (DEC §17, restored by §31B): five signals — strong: *2nd person engaged*, *Champion
identified*, *Structural break*; weak: *Future-state language*, *Strategy question asked*; lift needs
1 strong or 2 weak; *2nd project scoped* and *Referred someone* retired. Since §20,
`caps_ceiling: false`: it is computed and traced and does not limit the ceiling.

### 2.6 Signals and urgency

Decay: `weight × max(0, 1 − age / lifespan)` when `decays`, else full weight until the lifespan ends;
`as_of` is an input, so every run replays (R017 `decay_formula`; STD §4). `top_n` = 5.

| Signal | Wt | Life (d) | Decays | SLA h | Signal | Wt | Life (d) | Decays | SLA h |
|---|---|---|---|---|---|---|---|---|---|
| referral_warm_intro | 10 | 90 | yes | 48 | owner_capacity_post | 4 | 30 | yes | — |
| quote_requested | 9 | 14 | yes | 8 | service_mix_change | 4 | 90 | yes | — |
| champion_job_change | 9 | 90 | yes | 72 | platform_tier_change | 4 | 90 | yes | — |
| quote_sent | 8 | 30 | yes | — | peer_group_attendance | 3 | 365 | no | — |
| pa_sent | 8 | 30 | yes | — | manual_note | 2 | 90 | yes | — |
| orbit_pa_sent | 8 | 30 | yes | — | review_award_relaunch | 1 | 90 | yes | — |
| orbit_pa_signed | 8 | 60 | no | — | prior_grade | 0 | — | no | — |
| verbally_accepted | 8 | 30 | yes | — | quote_lost | −4 | 180 | yes | — |
| orbit_verbally_accepted | 8 | 30 | yes | — | neg_no_decision_maker | −5 | 90 | no | — |
| next_step_agreed | 8 | 30 | yes | — | neg_needs_to_figure_out | −5 | 90 | no | — |
| inbound_reply | 6 | 14 | yes | — | neg_dark_21_days | −6 | 90 | no | — |
| meeting_accepted | 6 | 14 | yes | — | neg_end_client_inhousing | −6 | 90 | no | — |
| new_client_win | 6 | 90 | yes | — | neg_hiring_inhouse_dev_lead | −6 | 90 | no | — |
| freelance_dev_posting | 6 | 60 | yes | — | neg_champion_left | −8 | 90 | no | — |
| cluster_hiring | 5 | 56 | yes | — | leadership_change | 5 | 84 | yes | — |

| Urgency element | Rule | Source |
|---|---|---|
| Stated timing wins | a timing fact sets urgency: within_1_week → Super Hot; within_1_month → Hot; within_3_months → Warm; no_timeline → Cold | R017 `signals.urgency` |
| Stamps age (D3) | a stamp stops deciding after 14 / 45 / 120 days respectively (no_timeline never); then the computed ladder decides | DEC §52 D3 |
| Computed ladder | decayed total ≥ 15 Super Hot; ≥ 8 Hot; ≥ 3 Warm; else Cold | reasoned |
| Routing | one strong (≥ 8) or two medium (≥ 4) within 30 days → a task with an SLA (default 120 h); one medium → a note; weak → profile only | R017 `routing` |

On 18 Sep urgency came from a stated stamp on 428 accounts, from nothing on 413, from the ladder on
10 (GR §1.1). 1,149 of 1,479 signals were weight-zero `prior_grade` rows (GR §1.5).

### 2.7 Deal health (open deals only)

| Colour | Rule | Condition |
|---|---|---|
| Red (any) | DH-DARK | no buyer touch for ≥ 21 days |
| Red | DH-PUSHES | close date pushed ≥ 3 times, or by > 21 days |
| Red | DH-STALLED | in stage longer than 2 × the stage median |
| Red | DH-NO-DM | no decision-maker engaged after ≥ 2 calls |
| Red | DH-INDECISION | indecision language present |
| Yellow (any) | DH-QUIET, DH-PUSHED, DH-NO-NEXT, DH-NO-PRICE, DH-THIN, DH-VELOCITY, DH-NO-CRITICAL | 14–20 days quiet; pushed 1–2 times; no next meeting; price not discussed; < 2 contacts; zero email velocity; no critical event |

Stage median is the 21-day placeholder (`default_stage_median_days`); measured history says won deals
close in a median of 8 days and lost ones in 97 (RB §18). Unknown never warns. Stage-exit criteria
are a note, enforced nowhere (RC `R6-stage-exit-unenforced`). RB §18 adds that deal health points at
the wrong system: project deals now live in Orbit, and no open Pipedrive deal carries a buyer-touch
date, so the read is silent by construction.

### 2.8 Overrides

Owner lane only; reason code (`data_wrong`, `relationship_known`, `timing_known`, `conflict`,
`other`), written reason and expiry all required; default expiry 90 days, "expires soon" at 14 days;
`max_tiers_moved: null` (no cap since 0.1.6, DEC §49) — an **absent** key is an error, and a move of
more than one tier raises "Override moved more than one tier" (CL rule 7; R017 `override`). An
override is not a removal (§3 below, rule 7a).

### 2.9 The chase grid and rank (owner decisions D1, D7; DEC §52)

| Readiness | When |
|---|---|
| ready | ≥ 2 qualification facts present, OR urgency Hot / Super Hot, OR engagement `engaged` / `responsive` |
| stirring | ≥ 1 fact, OR engagement `fading` / `pursued`, OR a live signal |
| cold | otherwise |

| Cell | Potential × readiness | ABM | Owner role | SLA | Play (abridged) |
|---|---|---|---|---|---|
| Chase now | big (Platinum, Gold) × ready | 1:1 | salesperson | 7 d | named next step, decision-maker in the room, price by the second call; keep it to what the pod can carry |
| Work the deal | small (Silver, Bronze) × ready | 1:few | salesperson | 14 d | quote it, book the next meeting, keep the reply cadence |
| Open the door | big × stirring or cold | 1:few | salesperson | 30 d | earn a first conversation: warm intro, peer group, recognisable work |
| Nurture | small × stirring or cold | 1:many | marketing | 90 d | programmatic; promote the row on a stir |
| No tier yet (unranked, last) | no tier | — | rater | 30 d | answer the fit questions first |

`chase_rank_key.order` = **cell → tier → facts present → urgency → engagement recency → year-one band
→ name**, read by the engine from the rubric (rule 4). Activation counts: Chase now 33, Work the deal
154, Open the door 65, Nurture 355, No tier yet 223 (DEC §52). On 18 Sep 68 of the 223 no-tier rows
were ready and the unranked cell held 28 of the 44 quotes of the previous 90 days; whether a ready
row with no tier should sit last is an open owner call (CL open rulings; DEC §52).

### 2.10 Validation and flags

PRO-8 requires Spearman ρ ≥ 0.5 on 31 retrodictable clients; measured once, ρ = 0.270, 95% CI
[−0.142, 0.647] — inconclusive, not a failure (BL §5). `validation.rerun_on` is **2026-12-15**, eleven
days from this review; DEC §62 rules that this date is a monitoring read of the forward lift (window
closes 17 Dec), not a PRO-8 verdict, which needs pooled outcome counts or a year. `sizing_pass_mark`
is null (PRO-16 open). R017 keeps two flags that can no longer fire ("Ceiling capped: no climb
evidence", "Override refused: beyond one-tier cap") in its vocabulary (§12).

### 2.11 What draft 0.2.1 changes, and why it is held

| | 0.1.7 (active) | 0.2.1 (registered draft, fp `101ee7c1`) |
|---|---|---|
| Base tier from | the ICP label map | **seven equal-weight criteria**, one point per yes: `sells_build_work`; `build_capacity_gap` (feature `build_demand_exceeds_capacity`, fallback `no_inhouse_dev_team`, DEC §19); `size_band_fit` (headcount 8–40); `client_budget_size == buys_real_projects`; `recurring_work_shape`; `is_agency`; `white_label_signal` (wl_signal High / Very High, D5) |
| Bands | ICP-1/2/4 Gold, 6 Silver, 3/5 Bronze | ≥ 5 yes Gold; ≥ 3 Silver; else Bronze |
| Publication | ICP label present | `unclassified_when_answered_below: 3`; a fallback "no" counts as unknown (D2) |
| ICP | the fit read | retired as the fit read (DEC §8, r = −0.135 against observed fit), kept as a label (PRO-15) |
| ADJ-WL | active | parked (the signal became a criterion) |
| Confidence | label-based | High: ≥ 5 answered and ≥ 3 facts; Medium: ≥ 3 answered or ≥ 1 fact |
| Everything else | — | identical to 0.1.7 (grid, signals, potential, overrides) |

**Why held** (DEC §52; GR status line; RB §28.4): the preview on 18 Sep left 587 of 830 accounts
Unclassified because only 239 answer three of the seven criteria. The owner sequenced activation
*after* a collection sprint on the ready cells (four fit questions per account, about ninety seconds
each from the work page). **Before activating, also**: re-audit the `medium_observation` autoconfirm
lane, because three of its five keys become grade-bearing under 0.2.1 and 21 of its 32 admitted
claims sit on them (DEC §60 carry-forward); confirm the engine quirk GR P2 found (status keyed on the
ICP label, so a labelled account with zero answered criteria read "Ranked" with no tier) is handled;
and settle DEC §38's open items (potential confidence reads payroll, the capacity feature is chosen
in code, a `delivery_headcount` of 0 zeroes the wallet). RB §28.4 does not mention the §60 or §38
items.

---

## 3 · The rules, restated with their reasons

### 3.1 CLAUDE.md rules 1–11 and 7a

| # | Rule | Why it exists | Where enforced / evidence |
|---|---|---|---|
| 1 | **The register wins over the brief.** PRO-0…PRO-18 are authoritative; nothing in the repo is a new ruling | the owner's rulings were made in the Grading Register, outside the repo; the brief predates them | by convention only. **No session has read the register directly** (RC `RECON-register-unread`; GR §7); every PRO claim here is second-hand |
| 2 | **No prospect data in the repo** (public): no agency names, dollar bands, seed exports, gate reports, staff names; examples are shaped, never named | the repository is public; names entered as prose examples for five days (DEC §23) | `scripts/no_prospect_names.ts` against the live roster kept outside the repo (RB §27; DEC §58). Still blind to hyphen splits, initialisms, paraphrase and git history (DEC §58) |
| 3 | **The engine is pure**: `grade(features, rubric, options) → scorecard`, deterministic, every fired rule traced with its basis | reproducibility; a grade can be replayed for any `as_of` | `core/engine.ts`; `as_of` is an input (CL conventions) |
| 4 | **The rubric is data.** Every threshold, band, weight and lifespan comes from the active spec; a new version is a new file and a `pb_rubric_versions` row, previewed before activation | versioning, preview diffs and audit (STD §6 "champion–challenger") | preview path `?rubric=<v>&preview=1` (RB §10); fingerprint pin in CI (DEC §34). The rule's own text still names `v0.1.json` as "today" (stale) |
| 5 | **Unknown is never evidence.** A null never fires a gate, adjustment or warning; it produces a flag; a grade is labelled, never withheld | a missing fact must not lower a grade; most inputs are unknown | `unknown_never_parks`, `unknown_never_warns`; the largest live exposure is Dimension A counting unknown as absent (DEC §10, unruled) |
| 6 | **Never edit a read by hand.** `pb_reads` is written by pb-score only | reads are an append-only audit trail; the baseline depends on them (BL §3) | RLS; no API role writes `pb_reads` |
| 7 | **Overrides go through the register**: owner lane, reason code, written reason, expiry; **no distance cap since 0.1.6**; a move > 1 tier raises a flag; an absent cap key is an error | an override argues with the engine's answer, whose inputs keep moving, so it must lapse and be re-looked at; "no cap" must be stated on purpose | engine + `pb_register` policy (DEC §44, §49) |
| 7a | **A removal is not an override and never expires.** Owner lane; `do_not_contact` (permission, no review date) or `unqualified` (fit, optional review date that only queues a person); reversal is a `reinstatement` row, never a delete; touches no tier | whether to pursue at all is a standing decision nothing overnight makes stale | DB guard refuses an expiry (DEC §59; RB §31) |
| 8 | **Identity never auto-merges below `high`; fact candidates auto-approve only on lanes the owner switched on**, never past four refusals (no quote; disagrees with the book; two records disagree; explicit judgement); prose facts need a verbatim quote; meeting claims wait in `pb_meeting_proposals` until a person clicks | a machine proposes, a person decides; a quote proves a sentence exists, not who said it or about whom (RVD; DEC §60) | `pb_fact_autoconfirm_policy`, `pb_fact_candidate_lanes`; `notes_sweep.ts` quote check; `pb_decide_meeting_card` (DEC §9, §53, §54, §60, §65) |
| 9 | **Evidence outranks recency, a person outranks a machine.** Resolve a key by evidence > inferred > unknown, then source precedence `rater = sales_meeting > fathom_call > pipedrive_note > website > notion_master > apollo > pipedrive > other`, then newest written, then newest observed | without precedence the tiebreak was which seed ran last: 38 accounts flipped across the Partner line on write order alone (DEC §22) | stated three times (the view, `latestFactPerKey`, the rule9 CTE in `pb_reconcile_state()`); CI compares them; they drifted for two days once (DEC §33B) |
| 10 | **Tier words always carry "anticipated", a confidence, and UNVALIDATED (PRO-8)** | PRO-1r; the grade is a hypothesis until outcomes test it | page and scorecard (P0 P1-6) |
| 11 | **Orbit is read, never written** — only `list_*` / `get_*`, in any session, for any reason | Orbit is the delivery system of record; a wrong row reaches real projects, invoices and people (owner instruction, 16 Sep) | convention; drift goes to `pb_orbit_admission_queue` / `pb_orbit_overlap` for a person (DEC §27) |

### 3.2 The shared-database boundary (DEC §70, owner ruling 27 Nov; CL "Another system shares this database")

| # | Rule | Reason |
|---|---|---|
| 1 | `pb_` belongs to the book; `prospect_intake` and `agency_research` to the other system. Neither writes the other's tables; reading across is fine | the other system wrote into a `pb_` table once (7 Nov: 320 identity candidates given an account; audited, reversible, none approved) |
| 2 | A cold-list company enters the book only through a person: a Pipedrive Client Journey card or a seed admission (`scripts/seed.ts --only-orgs`). Never by a script inserting into accounts, facts, signals or the candidate queues | the book's prospects are mostly sales-qualified leads; cold names must not pass for them |
| 3 | Outreach pipelines check `pb_outreach_guard` first (domain, else normalised name); every match is not cold. Never grant it to `anon` or `authenticated` | the guard names companies |
| 4 | A new Pipedrive organisation enters **uncertified** and is certified only when it has a Client Journey card (`pb_certify_from_roster_cards()`, nightly) | 16 accounts arrived 21–27 Nov from Pipedrive with no card, looking like qualified leads |
| 5 | The board's sales stage comes from the live card (`pb_roster_cards`), never from the `pipedrive_cj_stage` fact, which the 10 Sep seed wrote and nothing updates | the fact is three months stale |
| — | Heavy scans run outside 05:00–07:00 UTC, set-based (DEC §70 point 1.5) | both systems share a Micro-size CPU (DEC §68) |

Both systems log in as the database administrator, so these are rules, not locks (DEC §70). A
separate login for the other system is an open owner decision.

### 3.3 Standing process rules recorded in the ledger (not in CLAUDE.md's numbered list)

| Rule | Source |
|---|---|
| Nothing is activated that does not have a file, and nothing has a file that is not tested | DEC §29B; RP preamble |
| A ruling is applied when the deployed artefact contains it — fetch the deployed bytes and diff | DEC §32A; CL "Supabase" |
| Deploy functions as a one-line entrypoint pinned to a full commit sha; check `verify_jwt: false` in every deploy response | RB §3; DEC §49, §63 |
| Apply a migration through the MCP with the file's bytes unchanged, then file it under the version the database recorded, md5-identical, in the same sitting | RB §28.6, §33.1 |
| Before `create or replace` on a function or view, fetch the live definition (`pg_get_functiondef` / `pg_get_viewdef`) and diff; sections 0 of the meeting migrations refuse to run if the live body moved | DEC §53a, §59 (§50a), §65 |
| A grant on a view is a grant on everything it reads; test as the role. A new public read is a SECURITY DEFINER function returning its own columns, never a new `anon` grant | DEC §41, §61 |
| No email address leaves a definer function; verify privacy by output, as the role, over the population | DEC §43a |
| Every new `pb_` table **and view** needs its own `revoke` for `anon` and `authenticated` (Supabase default privileges grant everything); functions need `revoke execute … from public, anon` (13 were open until 18 Sep) | CL; DEC §52; RVR finding 9 |
| When an owner ruling and a builder default disagree, ask; never record your own answer as the decision | DEC §43 |
| One line of work at a time; fetch every branch before claiming something is missing; the default branch is the line of work (`main`) | DEC §39, §40 |
| New DECISIONS sections take the next free number (a docs consistency test grandfathers the six collisions) | SH; RVD question 3 |
| Read twelve real sentences from a lane before switching it on; more than one wrong in twelve means not ready | RB §29 |

---

## 4 · DECISIONS ledger index (§1 … §70)

Heading styles: §1–§27 and §28B–§42 use `## N · Title`; §28A–§33A and §43–§70 use `## §N — Title`
(SH says the split is at §42/§43; in fact the 16 Sep set §28A–§33A also uses `§`). Subsections §43a,
§50a (inside §59), §53a, §54a, §54b exist. "OWNER" marks a recorded owner ruling; everything else is
a builder record, measurement or repair. Status: **in force**, **superseded** (by what), **partly**,
**open**, **draft**, **historical**.

| § | Line | Date | Title (short) | Decision / content in one line | Status | Follow-ups recorded as open |
|---|---|---|---|---|---|---|
| 1 | 9 | 9 Sep | The seven decisions | How the brief's seven questions landed against the register (tier-1 sizing unruled; PRO-4 keeps ICP-6; PRO-8 UNVALIDATED; PRO-5 raters, owner alone overrides; SPICED not adopted; PRO-6 Pipedrive roster; PRO-7 sign-in) | partly superseded (PRO-7 row by §5, then §61) | tier-1 sizing; SPICED |
| 2 | 21 | 9 Sep | Where the register changed the brief | PRO-17 separate systems; PRO-1r tier words; PRO-16 bands; PRO-0 gates do not erase the grade; PRO-6 only Pipedrive certified | in force | — |
| 3 | 33 | 9 Sep | Assumptions (toggles) | eight build assumptions, each a rubric toggle (ICP map, min facts 0, $2K floor on deal size, net cap, promotion lane owner, prior bands, signal weights) | partly stale (Platinum assumption changed by §20) | — |
| 4 | 50 | 9 Sep | Two things to flag | repo is public → no prospect data | in force (rule 2) | — |
| 5 | 60 | 10 Sep | The book reads publicly | owner instruction: public reads; PRO-7 not re-ruled | **superseded by §61** | PRO-7 never re-ruled |
| 6 | 92 | 9 Sep | Where the roster came from | certified roster = Client Journey cards in prospect stages + orgs on open deals with no card; 665 orgs | in force (refined §12, §13, §70) | — |
| 7 | 104 | 10 Sep | External evidence review | five proposals P1–P5 (billing link; qualification on the deal with three states; external fit with evidence level; cut worked list to rater capacity; pre-registered four-way test) | **open, never decided** | all five |
| 8 | 136 | 11 Sep | ICP retired as the fit read | OWNER: ICP measured r = −0.135 (n = 172) against observed fit; six-criteria fit in draft 0.2.0; non-agencies get `is_agency = false`, not parked | draft (now 0.2.1, held) | `unclassified_when_answered_below` (answered by §52 D2) |
| 9 | 273 | 11 Sep | Notes become a source | evidence > recency; verbatim-quote check; observation vs judgement markers; nightly pb-notes | in force (precedence extended §22) | extractor precision |
| 10 | 368 | 13 Sep | The chase order collapses | 78% of ranked rows tied in groups ≥ 20; unknown counted as absent; nothing stamps the engine | diagnosis; order superseded by §52 grid | unknown-as-absent is a register question, **unruled** |
| 11 | 471 | 13 Sep | One meeting, several recorders | `meeting_key` (UTC date + normalised title + external attendees); one recording per meeting | in force | — |
| 12 | 550 | 13 Sep | The book is a CRM mirror | most facts scraped from Pipedrive and inferred; duplicates merged; non-agencies on roster | historical measurement | duplicate pairs and no-domain rows for a person |
| 13 | 632 | 13 Sep | One roster, several books | `cohort` column; vocabulary agency_partner / direct_client / peer_community / friend_of_wliq / not_a_prospect | partly built | scope grade to agency_partner; direct-client grading; load peers/friends |
| 14 | 727 | 13 Sep | The conversation arrives | Fathom back-fill (~1,800 crawled, 987 replayed); evidence-labelled facts rose | historical | — |
| 15 | 800 | 13 Sep | Calendar does not disagree | 69% of meetings are with partner-stage cards; five missing cards → nightly roster sync | in force (roster sync built, RB §22) | — |
| 16 | 890 | 14 Sep | What blocks 0.2.0 | coverage per criterion; 0 raters is the cheapest unblock | superseded in part by §52 | raters |
| 17 | 958 | 14 Sep | Climb evidence is engagement depth | OWNER: five signals, 1 strong or 2 weak; two signals retired | in force (restored §31B) | nothing collects climb signals at scale |
| 18 | 1044 | 14 Sep | Three owner answers | OWNER: settle fit before climb; lift bar confirmed; **vendor count is potential** | (1)(2) in force; **(3) open** | winnable-share method (PRO-16 locked) |
| 19 | 1111 | 15 Sep | Developers question reworded | OWNER: `build_capacity_gap` with fallback `no_inhouse_dev_team` | in 0.2.1 (held) | collector for the new feature |
| 20 | 1184 | 15 Sep | Potential stops depending on engagement | OWNER: `caps_ceiling: false`; Platinum 2 → 66 | in force (reached the engine only via §32A) | rename urgency → engagement (proposed) |
| 21 | 1283 | 15 Sep | Headcount was the wrong number | OWNER: `delivery_headcount` sizes the wallet; `years_operating` recorded only | in force | no collector |
| 22 | 1365 | 15 Sep | Which source wins | source precedence (rule 9); website ranked above Apollo | in force | — |
| 23 | 1440 | 16 Sep | Rule 2 broken for five days | 26 agencies and other data reached tracked files; removed at head, still in history | in force; mechanical check built | **OWNER choice open**: make private / rewrite history / leave |
| 24 | 1487 | 16 Sep | Engagement is recorded contact | OWNER: `pb_contact_events` + engagement labels engaged / responsive / pursued / fading / dormant / unknown | in force | — |
| 25 | 1554 | 16 Sep | Identity registry mirrored | read-only mirror of a separate MDM registry; registry not signed off | in force (mirror) | the registry's own questions |
| 26 | 1600 | 16 Sep | Nine owner rulings on the chase list | OWNER: delivery is not disqualification; open quote outranks talk; lost quote not terminal; stage label tiebreak at most; up to 100; facts learned in contact; identity by name + URL; one screen per account; connected systems are the source | in force | — |
| 27 | 1670 | 16 Sep | Orbit companies in the book | 151 admitted, existence only, uncertified; **Orbit read-only forever** | in force (rule 11) | 35 in the admission queue |
| 28A | 1713 | 16 Sep | The email sweep | every prospect domain read once from a mailbox page; 448 contact events | historical one-off | volume beyond page 1; Gmail credential |
| 29A | 1788 | 16 Sep | Orphan calls; quote history | 558 delivery calls attached; quote history → quote events | in force | 3 aliases for a person |
| 30A | 1879 | 16 Sep | Chase board on evidence | `pb_chase_board` + `pb_chase_weights` (summed contact points) | kept as the contact board; points disowned as a ranking (§33A, §52 D4) | `pb_chase_board` not filtered for removals (§59) |
| 31A | 1993 | 16 Sep | Board ranks companies | group by normalised name; union over events | in force | — |
| 32A | 2050 | 16 Sep | §20 never reached the engine | 0.1.3 activated; placeholder-bundle outage; "a ruling is applied when the deployed artefact contains it" | historical; principle in force | — |
| 33A | 2128 | 16 Sep | Prospect board ranks potential | `pb_prospect_board` sorts on the engine's chase key; engagement is a column | in force | — |
| 28B | 2194 | 16 Sep | Research never checked against build | conformance ledger + test created | in force (RC) | geography off unexplained |
| 29B | 2267 | 17 Sep | The 17 Sep audit | active rubric had no file; Fathom never delivered; 33 unfiled migrations; composite score; 0 writes | historical; rule adopted | — |
| 30B | 2360 | 17 Sep | Fathom reconnected | webhook created via REST from the database | **closed** (proof 9 Nov, RC) | flip reconcile's Fathom source from warn to fail |
| 31B | 2411 | 17 Sep | §17 restored | rubric 0.1.4 | historical (superseded by 0.1.5–0.1.7) | — |
| 32B | 2461 | 17 Sep | Four migrations filed | verbatim from `schema_migrations` | done | — |
| 33B | 2490 | 17 Sep | Rule 9 drifted | view vs function differed; fixed; three statements of the order | in force | — |
| 34 | 2523 | 17 Sep | Reconcile from CI | `pb_reconcile_state()` + `scripts/reconcile.ts` + `ci.yml` | in force (deploy part replaced by §63) | — |
| 35 | 2569 | 17 Sep | METHOD.md generated | from the active rubric, held by `ACTIVE-method-source` | in force | — |
| 36 | 2595 | 17 Sep | Snapshots nightly | freeze at promotion = selection at `first_invoice_at`; actuals from Orbit/QuickBooks | in force | scoring pass built 18 Sep but `pb_actuals` empty |
| 37 | 2643 | 17 Sep | Working surface | OWNER: the live Prospect Board is the surface; the 16 Sep boards stay; raters at release | in force | composite (→ §52 D4); raters |
| 38 | 2706 | 16 Sep | What the redeploy changes | old vs new engine identical under 0.1.0; four items before the collector | **open** items 1–3 (item 4 answered by D2) | see §6 below |
| 39 | 2764 | 17 Sep | Eleven branches, one database | standing rules for parallel sessions | in force | — |
| 40 | 2802 | 17 Sep | Four owner rulings | OWNER: trunk is `main`; PRO-2r-a: character stays a flag; small-shop floor is a flag; Platinum is a size → 0.1.5 | in force | — |
| 41 | 2880 | 17 Sep | Board goes live | `pb_board()` definer instead of a view grant | in force | — |
| 42 | 2940 | 17 Sep | Board 8 s → 0.8 s | materialised CTE fence | in force (later §67) | — |
| 43 | 2991 | 17 Sep | Dossier restored | OWNER "no sign in required"; `pb_dossier(uuid)` definer; §43a no address leaves a function | in force | — |
| 44 | 3073 | 17 Sep | Override on the board | OWNER: written from the page into `pb_register` | in force | `pb_movement` does not name which accounts moved |
| 45 | 3117 | 17 Sep | Bulk confirm narrowed | OWNER: high + quoted + nothing held, owner only, 250 per batch | in force (widened §51) | website reader's ~470 queued claims |
| 46 | 3174 | 17 Sep | Screens contract | `web/CONTRACT.json` written from the approved artifact; test fails on a missing section | in force | "Who they buy for" has no reader |
| 47 | 3227 | 17 Sep | Override from the tier chip | — | in force | — |
| 48 | 3266 | 17 Sep | One sign-in for both pages | — | in force | — |
| 49 | 3296 | 17 Sep | One-tier cap removed | OWNER: `max_tiers_moved: null` in 0.1.6 | in force | the register itself should be updated to match |
| 50 | 3348 | 17 Sep | Website becomes a channel | `website` channel, never-read sites only, withheld keys, `site@v1` | in force | link-following fetcher; 336 domains without a page |
| 51 | 3443 | 17 Sep | Bulk confirm widened | OWNER: corroborated claims; `kind` (observation/judgement) column | in force | ~950 still need reading then |
| 52 | 3512 | 18 Sep | The grid (D1–D7) | OWNER: cell first; criteria fit threshold 3 / fallback no = unknown; stamps age; composite retired; WL criterion 7; assumed ceiling = Low confidence; plays per cell. 0.1.7 active | in force; D2/D5 held in 0.2.1 | rank of ready no-tier row; re-cut thresholds; collection sprint; Pages protection |
| 53 | 3685 | 18 Sep | Autoconfirm lanes | OWNER: lanes as data, four hard refusals, trust per source, undo | in force (§53a restored §51's function) | `medium_observation`; whether the website reader earns trust |
| 54 | 3834 | 18 Sep | Does the sentence say it | `support` = states / implies / unsupported; `unsupported` refuses from every lane; pb-verify | in force; 32% unsupported on 1,150 (§54a) | §54b: demote the lexicon to flagging (**recommendation, not ruled**) |
| 55 | 3981 | 18 Sep | LinkedIn company page | 602 of 830 sourced; personal profiles refused | in force | Apollo OAuth expired; Pipedrive native field |
| 56 | 4055 | 18 Sep | Every source field read or refused | `scripts/source_coverage_test.ts` | in force | native Pipedrive industry field unwired |
| 57 | 4120 | 18 Sep | Ceiling shows its arithmetic | disclosure only; per-head figure is the owner's | in force | archetype input is a live wire |
| 58 | 4181 | 18 Sep | Names check blind spots | whitespace-normalised and first-word matching | in force | remaining blind spots |
| 59 | 4312 | 18 Sep | Removals | OWNER: removal ≠ override, never expires; two dispositions; reinstatement | in force | **override reasons are public via the dossier (owner)**; `pb_chase_board` unfiltered |
| 60 | 4470 | 18 Sep | Autoconfirm opens on the field | OWNER question: `medium_observation` limited to keys the active rubric does not read (32 claims) | in force | **re-audit before 0.2.1** |
| 61 | 4522 | 23 Sep | Close anon reads | OWNER: anon keeps three narrow reads + five definer functions | in force (supersedes §5) | anything read 10–23 Sep; access logs not examined; PRO-7 not re-ruled |
| 62 | 4582 | 24 Sep | Lift reads forward | OWNER: forward lift with intervals; delivering clients excluded; 15 Dec is a monitoring read | in force | proof needs pooled counts or a year |
| 63 | 4623 | 2 Oct | CI deploys only what a person names | OWNER (24 Sep): manual dispatch, pinned sha | in force | `SUPABASE_ACCESS_TOKEN` (owner) |
| 64 | 4642 | 10 Oct | Sales notes intake | OWNER "ship all of it": 40-char floor for Pipedrive notes; ten runs a night; nightly attribution; webhook create race | in force | — |
| 65 | 4680 | 10 Oct | Daily sales meeting is the review | OWNER: internal meeting read into proposals; a person approves; never public | migration A applied 12 Nov; **cron (B) draft; first real read not recorded** | RB §33 steps 5–8 |
| 66 | 4703 | 13 Nov | Long meeting read in windows | 40,000-char windows; part-names become "Who is this?" cards | in force (pb-notes v19) | `learnable` column; hand check |
| 67 | 4781 | 15–17 Nov | Board reads by index | `pb_board()` 6.65 s → 1.05 s | in force | **`pb_lift()` ~25 s, times out for anon** |
| 68 | 4810 | 17 Nov | Reconcile reads a snapshot | snapshot table + cron + `pb_reconcile_latest()` | **applied 27 Nov** (the repository still files it as a draft) | **compute size (owner)**; anon on live reconcile |
| 69 | 4841 | 20/27 Nov | Board cells restored | `pb_board()` lost its ten cell columns 18 Sep → 27 Nov through a duplicate migration version | applied 27 Nov | a test that `pb_board()` returns every column the page reads |
| 70 | 4866 | 27 Nov | Two systems, one database | OWNER (points 1, 2, 3, 5): boundary; outreach guard; uncertified new orgs; live sales-stage chip | in force | **61 Unqualified/DNC graded live**; separate login; other system's migrations; 320 candidates keep/reverse |

External references the ledger relies on and this repo does not contain: the Grading Register
(PRO-0…18), the 9 Sep research and build brief, the July ledger, the "Three Books log" (TB-41, TB-42,
TB-48), "Book 1", "Build 1", CL-02, and the 16 Sep artifact the contract was written from (DEC §37,
§62–§65; CON `source_of_truth`).

---

## 5 · Open rulings and pending owner decisions, consolidated

"Register" means the Grading Register (the owner rules there; first read directly on 4 Dec, see `04`). "Owner"
means the owner rules directly, as in DEC §37, §40, §52, §70. Toggles live in R017 unless noted.

| # | Decision | Current default / toggle | Where it lives | Who decides | Sources |
|---|---|---|---|---|---|
| 1 | **Activate the criteria fit read (0.2.1)** | held; 0.1.7 ICP map grades the book; 239 of 830 answer ≥ 3 criteria | R021 `dimension_b.base_tier_from_fit`; `pb_rubric_versions` | owner (sequenced after a collection sprint) | DEC §52; GR D2, D5; RB §28.4 |
| 2 | Rank of a READY row with no tier | the unranked cell sits last; it held 28 of 44 recent quotes | `chase.unranked_cell` | owner | CL open rulings; DEC §52 |
| 3 | Readiness thresholds and cell plays | first setting, basis reasoned; re-cut from lift once outcomes exist | `chase.readiness`, `chase.cells` | owner, on evidence | DEC §52; R017 `still_open` |
| 4 | Tier-1 (1:1 list) size — research decision 1 | no cap in the engine; the page shows Chase now and the play says "what the pod can carry" | absent (RC `R7-capacity-cap-not-in-grade`) | owner | DEC §1; GR D7; STD §8 |
| 5 | **Who rates** — research decision 4, PRO-5 | 2 owners, 0 raters; "yes, at release" with plain-language questions | `pb_members` | owner (names two raters) | DEC §37; RC `R8-no-raters`; P0 A10 |
| 6 | SPICED vs Dimension A — research decision 5 | Dimension A (BANT-shaped) is the qualification read; SPICED elements feed deal health only | `dimension_a` | owner | DEC §1; RC R5; STD §5 |
| 7 | Minimum Dimension A facts before a tier is published | `min_facts_to_publish_tier = 0` | `dimension_a` | register | CL; R017 `still_open` |
| 8 | Is the $2K economic floor about hourly rate or deal size | `floor_basis = deal_size` | `gates.items.economics` | register | CL; R017 |
| 9 | Who confirms a promotion (PRO-18) | owner lane | — (nothing promotes; 0 rows) | register | CL; RB §22–§23 |
| 10 | Sizing pass mark on bands (PRO-16) | `sizing_pass_mark: null` | `validation` | register | CL; R017 |
| 11 | The five July elements never ruled: gates as written; ICP → grade mapping (answered by 0.2.x); adjustment rules as written (12 parked); climb-evidence requirement; Grade × Ceiling output shape | as in 0.1.7 | `still_open` | register | R017; CL |
| 12 | Winnable share / vendor-count method | formula kept; ceiling printed as assumed and potential confidence Low (D6) | `potential.winnable_share` (PRO-16 locked) | owner then register | DEC §18 (3); GR D6; STD §9 |
| 13 | Unknown counted as absent in Dimension A (three-state facts) | `absent` and `unknown` both score 0 | `dimension_a` | register | DEC §10; DEC §7 P2; GR P5 |
| 14 | Geography gate | `off`, no territory list, no ruling or open item recorded | `gates.items.geography` | owner | RC `R3-geography-off`; DEC §28B |
| 15 | PRO-7 (who may read the book) | implemented by §61: anon reads the board and dossier through definer functions only; PRO-7 itself never re-ruled | `pb_` grants | register | DEC §5, §61 |
| 16 | Rule-2 history: make the repo private, rewrite history, or leave | public, history intact | GitHub | owner | DEC §23; P0 A8b |
| 17 | Override written reasons are public through the dossier | public | `pb_dossier()` | owner | DEC §59 "Open" |
| 18 | Whether the website reader ever enters a lane's trusted `sources`; the `medium_observation` lane's scope | website untrusted; `medium_observation` restricted to keys the active rubric does not read | `pb_fact_autoconfirm_policy` | owner | DEC §53, §60; CL rule 8 |
| 19 | Demote the claim-support lexicon from overruling to flagging | lexicon still overrules (about 1 in 200 wrong) | `ingest/verify_support.ts` | owner | DEC §54b |
| 20 | **61 accounts marked Unqualified/DNC on their live card are graded as live prospects** — should `book` follow the live card | `book` fixed at the 10 Sep seed; the chip shows the stage | `pb_accounts.book` | owner | DEC §70 "Open" |
| 21 | A separate, read-only-on-`pb_` login for the other system | both log in as admin | database roles | owner | DEC §70 point 4 |
| 22 | Keep or reverse the other system's 7 Nov edit of 320 identity candidates | kept, audited, none approved | `pb_identity_candidates` | owner | DEC §70 |
| 23 | **Compute size** (Micro, shared two-core CPU) | Micro | Supabase project settings | owner | DEC §68 |
| 24 | Whether `anon` keeps execute on the live `pb_reconcile_state()` once snapshots exist | granted | grants | owner / builder | DEC §68 |
| 25 | `SUPABASE_ACCESS_TOKEN` as a repository secret | not set (the manual deploy job refuses) | GitHub secrets | owner | DEC §63; CL `.github/` |
| 26 | Rename urgency → engagement | proposed, not ruled | vocabulary | owner | DEC §20 |
| 27 | Scoping by cohort: grade only `agency_partner`; how to grade direct clients; load peers and friends | all graded | `cohort` column; rubric | owner | DEC §13, §15 |
| 28 | The 10 Sep external review's P1–P5 | never decided | — | owner | DEC §7 |
| 29 | Pipedrive as system of record (research decision 6) | settled in practice, never ruled | — | register | RC "seven decisions" |
| 30 | `standard_source` field beside `basis` on every rubric entry | proposed, not applied | rubric | owner / builder | STD §10 |
| 31 | An expansion lane for the ~227 delivering accounts (whitespace scoring) apart from new-logo recruitment | not ruled; delivering accounts share the grid | — | owner | GR §3 |
| 32 | CRM write-back of tier and reasons; a digest | not built; PRO-6 placed write-back in Phase 3 | — | owner | DEC §1 row 6; RC `R8-no-writeback` |

**Already closed, so a newcomer does not reopen them:** REPAIR-PLAN's five "blocked on you"
decisions (all ruled in DEC §37 and §40); STANDARDS §9's two accidental divergences A1 and A2 (ruled
§40; ledger expects zero open); GR's D1, D3, D4, D6, D7 (live in 0.1.7); PRO-2r-a (ruled a flag, §40 —
CL still lists it as open, see §12); the one-tier override cap (removed, §49); the 18 Sep
renumbering question (in effect settled by leaving the six collisions in place, grandfathered by
`scripts/docs_consistency_test.ts`, which fails on a seventh — SH; no ruling recorded).

---

## 6 · Known defects, unfinished work and backlog

Severity is a reading of the record: **H** = wrong output, data exposure or a dated
deadline; **M** = a control or loop that does not run; **L** = hygiene.

| # | Item | Last recorded state | Sev | Sources |
|---|---|---|---|---|
| 1 | **Sales-meeting reader rollout** | steps 1–4 done (migration A applied 12 Nov, pb-notes v19, alias-forget applied 15 Nov, 176 recordings registered, 41 waiting). **Not recorded:** step 5 dry run with the hand check (≤ 2 of 20 wrong), step 6 three real reads reviewed by the owner, step 7 migration B (`pb-meetings` cron), step 8 morning check and anon probe | M | RB §33 table; CL; DEC §65, §66 |
| 2 | **Reconcile could not run reliably (fixed 27 Nov)** | scheduled CI reconcile failed on anon's 3 s timeout from 14 Nov; the §68 snapshot was applied on 27 Nov and CI has been green since. Left to do: rename the migration file to its applied version. | L | DEC §68; RC `RECON-ci-green` |
| 3 | **Conformance manual rows expire 24 Dec 2026** | every manual row was re-verified 9 Nov; `manual_max_age_days` = 45; `npm test` goes red when they lapse | M | RC JSON |
| 4 | Ledger rows stale against the live system | `RECON-rule9-view-matches-function` still says the view lacks `sales_meeting` (applied 12 Nov); `RECON-pb-score-bundle-behind-source` names v14 (v15 since 11 Nov); reconcile policy keeps Fathom at `warn` although proof closed 9 Nov | L | RC JSON; CL |
| 5 | **Nine owner overrides lapse 16–17 Dec 2026** with nothing on the board saying so; five of six override-refusal paths are silent | raised 18 Sep; no later record of a fix (rubric does carry a 14-day "expires soon" setting; whether the board shows it is not recorded) | H | RVD final paragraph; R017 `override` |
| 6 | Override written reasons are public via the dossier | open | H | DEC §59 |
| 7 | **The outcome loop has no outcomes** | `pb_actuals` empty, so the 6/12/24-month scoring pass writes nothing; 0 promotions; no estimator (p50, probabilities, Brier null); pre-signing harvest for PRO-8 never run; lift snapshots stored monthly and read by nobody; no acceptance-rate KPI; no Blind Test | M | RB §28.3; RC R4, R9; STD §6–§7 |
| 8 | `pb_lift()` ~25 s, always times out for `anon` | the board renders without its lift line | M | DEC §67, §68 |
| 9 | Board margin on the Micro CPU | `pb_board()` mean 1.1 s, up to 4.2 s observed against anon's 3 s limit | M | DEC §68 |
| 10 | No test that `pb_board()` returns every column the page reads | the cells vanished for ~10 weeks (18 Sep–27 Nov) because of it | M | DEC §69 |
| 11 | Duplicate / invented migration versions | three 18 Sep version pairs collide; the 17 Sep set carries invented timestamps; a replay from scratch runs them out of order | M | RVR §4; CL migrations note; DEC §69 |
| 12 | No function-grants check beside the table-grants check; five functions with a mutable `search_path` | the 13-function exposure was fixed 18 Sep; the regression check was deliberately left out of CL and never added | M | RVR findings 9, 12 |
| 13 | Identity queue never worked | 1,761 candidates, 1,719 proposed, none reviewed since 13 Sep (9 Nov) | M | RC `R1-queue-mostly-unmatched` |
| 14 | Fact queue | ~1,053 needing a person on 18 Sep, 831 of them from the website reader; later size unrecorded (the 23–24 Sep catch-up alone wrote 889 candidates) | M | RVD; CL migrations note |
| 15 | Email channel dark | no `PB_GMAIL_*` secret (9 Nov); skipped nightly | L | RC R2; RB §17 |
| 16 | 61 Unqualified/DNC accounts graded live | open owner decision | H | DEC §70 |
| 17 | The other system's migrations have no file here | reconcile cannot see them | L | DEC §70 |
| 18 | `pb_chase_board` not filtered for removals | nothing reads it today | L | DEC §59; RB §31 |
| 19 | `pb_movement` counts moves but does not name accounts | open since 17 Sep | L | DEC §44, §46 |
| 20 | Website fetcher guesses paths and strips links | no link-following; 336 domains without a readable page | L | RB §25; DEC §50, §55 |
| 21 | Inputs never collected | 14 keys at 0% (e.g. `avg_project_size`, `inhouse_dev_team`, `n_vendors`, `our_rank`); no collector for `build_demand_exceeds_capacity`, `delivery_headcount`, climb signals; `client_budget_size` needs a person | M | GR §1.5; DEC §19, §21 |
| 22 | Deal health is pointed at the wrong system | 21-day placeholder median; Pipedrive stage history not captured; project deals live in Orbit | M | RB §18; RC R6 |
| 23 | No write-back to Pipedrive, no digest | inbound only | M | RC `R8-no-writeback`; STD §8 |
| 24 | Nothing stamps the engine version on a read | an engine-only change is invisible in the data | L | BL §1; DEC §10 |
| 25 | Snapshot gaps 29 Oct and 2–6 Nov | pb-score runs died at the CPU ceiling (fixed v15, 11 Nov); missing nights are permanent | L | RC R4; RB §15 |
| 26 | Pages publishing | blocked 18 Sep by the environment rule (default branch); §52's "not published as of …" line was never updated; RC (9 Nov) implies `main` is now the default — publishing state unverified | M | DEC §52; RB §28.5; RC `RECON-ci-green` |
| 27 | Rule-2 residue | a few leftover identifying strings in one document and one stale branch (listed in the confidential companion, `C0`); history permanent | H | FIT "Before it can be built"; RVR §6 |
| 28 | 0.2.1 prerequisites | DEC §38 items 1–3; DEC §60 re-audit; GR P2 status quirk | M | §2.11 above |
| 29 | Briefs and research reads are hand-loaded | no pipeline regenerates `pb_briefs` / `pb_account_reads`; several dossier blocks read them | L | RB §26; CON |
| 30 | Apollo enrichment blocked | OAuth expired; no credit budget ever confirmed | L | DEC §55; P0 A6 |
| 31 | Orbit data frozen at 16 Sep | `pb_orbit_clients` and the guard's Orbit side are a one-time snapshot; no automated read path | M | SS §4; DEC §70 |
| 32 | PLAN's mechanical items | deal-contradiction and stale-deal exception reports, and the "own firm's numbers filed as prospect facts" subject check, have no later record | L | PLAN §4 |
| 33 | Promotion path / Phase 4 bridge | not built | M | DES §8; P0 |

---

## 7 · The runbook: index and operator essentials

### 7.1 Index (sections in file order, which is not numeric order)

The header still says "state as of the evening of 9 Sep". Order in the file: 1–15, 18, 19, 16, "32"
(whose subsections are numbered 9.1–9.4), 17, 20–31, 33. There is no §34.

| § | Line | Purpose | Currency |
|---|---|---|---|
| 1 | 14 | Set Vault secrets (`vault.create_secret` / `update_secret`); verify by name list | table dated 9 Sep (API token "pending" — set 12 Sep) |
| 2 | 63 | Apply migrations through the MCP; never edit an applied one | "all six applied" — stale |
| 3 | 99 | Deploy edge functions: bundle route (`build_functions.sh`) and the preferred **pinned-commit entrypoint**; stale-function check; boot check; `verify_jwt` false | current method; function table lists four |
| 4 | 209 | Register the Fathom webhook from the database via REST (`destination_url`, per-account secret, scrub the response); proof = a delivery with Fathom's user agent | current; keeps the 12 Sep entry for the record |
| 5 | 301 | Pipedrive webhooks (four, v2, HTTP Basic) created via REST from the database; field map begin/finish | current |
| 6 | 416 | Enable GitHub Pages | historical (contains an account handle) |
| 7 | 427 | Add the Pages URL to Supabase Auth redirect URLs (never the Site URL: shared project) | current |
| 8 | 454 | Insert `pb_members` rows | rater rows still waiting; PRO-7 wording stale |
| 9 | 470 | Manual score via the bearer; `?account=` | current |
| 10 | 496 | Preview a draft rubric, then activate (retire/activate SQL, `preview_diff`) | current, but omits "deploy pb-score first" (see 32/9.1, CL) |
| 11 | 520 | Running the seed (`scripts/seed_README.md`) | current |
| 11b | 540 | Bulk-reject a class of fact claims | says "no bulk confirm, ever" — superseded by DEC §45, §51, §53 |
| 12–13 | 578–620 | Merge queue review; `pb_merge_accounts` | current |
| 14 | 652 | Emergency fact by SQL | current |
| 15 | 672 | Read `pb_runs`; watchdog; missed-night query; incidents (12 Sep gateway 504; 12 Sep 1,000-row truncation; 24 Oct–10 Nov CPU ceiling) | current |
| 18 | 820 | Closed-deal history from Pipedrive; Client Journey cards as the conversion record (§18b); deal health points at the wrong system | current analysis |
| 19 | 931 | `pb_pulse` / `pb_movement`: is the book moving | says "public-read" — stale since §61 |
| 16 | 987 | Quick health checks, incl. a grants query | the grants query is OLDER than CL's — use CL's |
| 32 (9.1–9.4) | 1094 | Preview and activate 0.2.0; pb-score must carry the engine first; GET answers 405 | historical (0.2.0 replaced by 0.2.1, §28.4) |
| 17 | 1185 | The notes sweep: credentials, run by hand, bounds (`budget_ms` ≤ 105,000 because of the gateway's 150 s idle timeout), counters, model choice (`PB_EXTRACTOR_MODEL`), changing the prompt version, Gmail OAuth | schedule ("05:45"), "three channels" and secrets table stale (DEC §50, §64) |
| 20 | 1513 | The Fathom back-fill, run inside Postgres with temporary crons | current as a procedure |
| 21 | 1602 | Triage unattributed call domains by Client Journey stage | current |
| 22 | 1687 | Nightly roster re-read and `pb_roster_drift` (reports, never acts) | current |
| 23 | 1758 | Admit a `missing` drift row with `seed.ts --only-orgs` | current |
| 24 | 1837 | Confidence as a letter grade A–F and its override | **not live**: only rubric 0.1.1 (never registered) carries it |
| 25 | 1908 | Fetching agencies' own sites (`pb_website_fetch_begin/step`) | current; known gap: guessed paths |
| 26 | 1973 | The research log (`pb_account_reads`, `pb_briefs`); loading by hand; md5 checks; recovering from the published artifact | names `pb_chase_scores`, dropped 18 Sep |
| 27 | 2107 | Rule-2 names check before a commit | current; cites "§50" for §58 |
| 28.1–28.6 | 2177–2337 | The grid by cell; lift report; scoring pass (`pb_actuals`, `pb_score_snapshots()`, `pb_calibration`); activating 0.2.1; publishing the page; 18 Sep migration versions vs files | current except 28.5's branch name (18 Sep) |
| 29 | 2338 | Autoconfirm: dry run, read twelve sentences, switch a lane, run, undo a batch | current |
| 30 | 2428 | pb-verify: auditing the sentence behind a claim | current |
| 31 | 2486 | Removals and reinstatements | current; cites "§50" for §59 |
| 33 (33.1–33.6) | 2558 | Sales-meeting reader: the eight-step rollout, md5 transcription rule, privacy harness, registration, dry run and hand check, real reads and re-reads, halts and CI checks, the anon probe | current to 15 Nov; 33.1 still names the draft file by its old stamp |

### 7.2 Operator essentials

**Reaching the database.** The build container has no route to the Supabase gateway; everything goes
through the Supabase MCP (`execute_sql`, `apply_migration`, `deploy_edge_function`,
`list_edge_functions`) or through `pg_net` from inside the database (CL; RB §3, §9). Edge functions
are called from SQL with `net.http_post(..., 'Bearer ' || pb_secret('PB_SYNC_TOKEN'))` and the answer
read from `net._http_response` by request id; scrub responses that carry secrets or quotes (RB §4,
§33.4).

**Deploy a function (pinned commit).** Push the commit; confirm the raw GitHub URL at the full 40-char
sha serves exactly the committed file (compare sha256); deploy a one-line entrypoint importing that
URL; read `verify_jwt: false` in the deploy response (the call defaults it to true); fetch the
deployed function back and diff; GET-check boot (only the webhooks answer GET; sync/score/notes answer
405). Since 2 Oct the CI `deploy` job does the same on manual dispatch for named functions, once the
owner sets `SUPABASE_ACCESS_TOKEN` (RB §3; DEC §32A, §49, §63). The commit must stay reachable: a
deleted branch can let GitHub collect it and the function would 404 on its own source (RVR §1).

**Apply and file a migration (RB §28.6, §33.1).** Apply once with the file's bytes unchanged; read the
recorded `version` and `md5(statements[1])` from `supabase_migrations.schema_migrations`; `git mv` the
file to that version; check `md5sum` matches; merge in the same sitting, or CI's reconcile reports it
unfiled. Then run both grants queries in CL (and, by RVR's advice, the function-grants query) — they
must return nothing. Never edit an applied migration in place (DEC §55).

**Rotate a secret (RB §1; CL secrets table).** `vault.update_secret` by name; verify with
`select name from vault.secrets where name like 'PB_%'` (never trust a written list); functions read
Vault on each call through `pb_secret()`, so no redeploy. `PB_EXTRACTOR_MODEL` changes the extractor
without a deploy (RB §17). An `PB_ANTHROPIC_API_KEY` refusal halts every notes run and is visible only
in `pb_runs` and CI (13 Oct–9 Nov incident; CL).

**Activate a rubric (RB §10, §28.4; CL rule 4).** New file + `pb_rubric_versions` draft row → deploy
pb-score first if the rubric uses anything the deployed engine lacks (DEC §40, §49, §52) → preview
`?rubric=<v>&preview=1` and read tier, status, confidence **and order** changes → activate with the
retire/activate SQL storing `preview_diff` → pin a golden fixture, move RC's `active_rubric` block and
the METHOD generator default, regenerate METHOD.md → verify every read carries the new fingerprint.

**Roster crawl (RB §22–§23).** Runs itself 05:00–05:12; by hand: `pb_roster_crawl_reset()` then step;
it refuses on an unfinished crawl; a 429 with a null body is a trap. Drift rows are actioned by a
person: `missing` through `seed.ts --only-orgs`, `departed` waits on PRO-18.

**Webhooks (RB §4, §5).** Both registered from the database through the vendors' REST APIs. Proof of
life is an inbox row with the vendor's own user agent, `verified = true`, that becomes a table row —
never a test post from `pg_net`, which is exactly the evidence that produced the false Pass of 12–17
Sep (DEC §29B, §30B). The Pipedrive field map is a snapshot: re-run begin/finish after field renames.

**Recover from a failed nightly (RB §15).** Read `pb_runs` (the watchdog writes a `failed` row at 07:00
for a job that left none); `cron.job_run_details` "succeeded" only means the POST was sent; `pg_net`
prunes responses after ~6 h. Re-run by hand through `net.http_post`. Known causes: a gateway failure on
`pb_secret()` before any write (no run row), PostgREST's 1,000-row cap, the edge CPU ceiling (a run
left `running`), an extractor API refusal (a "HALTED" run note).

**Sales-meeting reader (RB §33).** Strict order: 1 apply A, 2 verify (grants queries empty; run
`scripts/meeting_privacy_check.sql` inside `begin … rollback`), 3 deploy pb-notes pinned to the merge,
3b alias-forget migration, 4 register (`{sources:["sales_meeting"], register_only:true}` — `sales_meeting`
must be the only source or it is a 400), 5 dry-run one meeting and hand-check 20 proposals (≤ 2 wrong;
otherwise bump `MEETING_PROMPT_VERSION`), 6 read the three newest for real, one recording per call,
and have the owner review them in one sitting, 7 apply migration B (`pb-meetings`), 8 next morning
confirm the 06:15 run carried approvals and the anon probe finds no quote. Invariant at all times:
`select count(*) from pb_fact_candidates where source = 'sales_meeting'` is 0. Stop the cron with
`cron.unschedule('pb-meetings')`.

---

## 8 · Incident timeline, 9 Sep → 27 Nov 2026

| When | What happened | Impact | How it was found / fixed | Source |
|---|---|---|---|---|
| 9 Sep | The Fathom MCP's webhook-create call dropped the destination URL | live calls not captured | worked around 17 Sep by creating the webhook through Fathom's REST API from the database | P0 A3; DEC §30B |
| 10 Sep | Seed loaded 8,884 rows as SQL text; 6 rows arrived wrong (a fabricated fact, drifted timestamps, a copied note, a mis-shaped signal) | wrong facts in the book | found by content hash, not row count; repaired | P0 §5 |
| 11–16 Sep | 26 agency names, two colleagues' names, two domains and two deal values entered tracked files as prose examples | data published in a public repo; still in history | found 16 Sep; removed at head; mechanical check built; history decision open | DEC §23, §58 |
| 12 Sep | API gateway 504 on `pb_secret()` before any write | both nightly jobs lost with no run row | pg_net timeout raised; in-database watchdog added | RB §15; migrations 20260912130000/150000 |
| 12 Sep | PostgREST's 1,000-row cap silently truncated an `in (...)` select | wrong reads on part of the book | pb-score v5 pages every select | RB §15 |
| 12–17 Sep | PHASE0 recorded Fathom as Pass on 988 "deliveries" that were the database posting to itself | five days of status reporting false; no live calls after 11 Sep | 17 Sep audit; webhook re-created; proof only 9 Nov | DEC §29B, §30B; RC `RECON-fathom-proof-pending` |
| 15–17 Sep | `pb_current_facts` gained source precedence through a migration with no file; the pure function did not | view and function disagreed on 50 keys | fixed 17 Sep; order now stated three times and compared in CI | DEC §33B |
| 15–16 Sep | Owner ruling §20 was recorded but the deployed engine predated it | the ruling had no effect for a day | 0.1.3 activated; principle "applied when the deployed artefact contains it" | DEC §32A |
| 16 Sep | pb-score v7 deployed from a placeholder string; `deploy_edge_function` reported success | scoring down ~10 minutes | fetched back and diffed; v8; pinned-commit entrypoints adopted | DEC §32A; RB §3 |
| 16 Sep | A second system (boards, registry, contact events, a summed chase score) built directly in the database | 33 migrations with no file; a composite score against the founding rule | 17 Sep audit; boards kept and filed (§37); composite dropped 18 Sep (§52 D4) | DEC §29B, §37; SS §2 |
| 16–17 Sep | The active rubric 0.1.3 existed only as a database row, without §17 | extractor and engine disagreed on climb vocabulary | recovered to a file by fingerprint; 0.1.4 restored §17 | SS §1; DEC §31B |
| 17 Sep | A builder dropped 13 of 25 dossier sections the owner had approved and recorded it as a decision | owner-approved screens degraded with a green build | dossier restored; contract written from the artifact | DEC §43, §46 |
| 17 Sep | The restored dossier returned email addresses for 332 call attendees to anon | personal data exposed | regexp over the whole result; "no address leaves a function" | DEC §43a |
| 17 Sep | pb-score v12 deployed with `verify_jwt` true | the cron's bearer would have been refused at the gateway | caught in the deploy response; v13 | DEC §49 |
| 17 Sep → ~Nov | Repository default branch was a stale session branch | scheduled reconcile never ran; GitHub Pages refused every deploy from 17 Sep 22:31 | owner set `main` (date unrecorded; RC on 9 Nov says scheduled runs fire from `main`) | DEC §34, §40; RVD; RB §28.5 |
| 18 Sep | Three sessions wrote the same database in parallel | two rewrote `pb_dossier()` 11 minutes apart; one `create or replace` from a stale file overwrote §51's confirm function; three migration versions collided | §50a (in §59) and §53a repairs; section-0 guards in later migrations | DEC §53a, §59; RVR §4 |
| 18 Sep → 27 Nov | Two migrations shared version 20260918100000; the removals one re-created `pb_board()` from an older body | the public board lost its chase cells for ~10 weeks ("No cell") | found 20 Nov; fixed 27 Nov | DEC §69 |
| 18 Sep | Autoconfirm was run by hand three times | 89 facts on 53 agencies written with no person reading them (one batch undone) | disclosed to the owner the same day | RVD |
| 18 Sep | 13 SECURITY DEFINER functions that write were executable by anon (PUBLIC default) | anyone could trigger writes and external API calls | revoked 16:03 UTC (migration 20260918160352) | RVR finding 9 |
| 18 Sep | An applied migration was edited in place | file no longer matched what ran | reverted; separate migration | DEC §55 |
| 10–23 Sep | Anon could read call attendees' addresses, call summaries and staff addresses from tables | exposure window of 13 days; access logs never examined | owner ruling closed anon reads | DEC §61 |
| to 23 Sep | Note and call watermarks had advanced past records never read | silent loss of notes | cursors wound back; catch-up read 383 facts and 889 candidates | CL migrations 20260923210628 … 20260924010622 |
| late Sep – 10 Oct | Pipedrive webhook failed 11 runs in 14 days on a create race; short notes (< 120 chars), incl. the owner's two explicit tier disagreements, were never read | sales notes lost | 40-char floor, ten runs a night, race classified | DEC §64 |
| 13 Oct – 9 Nov | The extractor API key was refused (401) | every notes run halted for four weeks | replaced 10 Nov; time-boxed catch-up | CL migration 20261110004329 |
| 24 Oct – 10 Nov | pb-score hit the edge CPU ceiling on 11 of 18 nights | reads landed but listings and snapshots were killed; runs left `running`; snapshot nights lost | v15 (11 Nov): write only what moved, snapshots first, 500 if the run row cannot close | RB §15; RC R4 |
| 7 Nov | The other system attached accounts to 320 identity candidates and applied migrations here | a `pb_` table written by a non-book process; three migrations unfiled until 10 Nov | audited, reversible; boundary ruled 27 Nov | DEC §70; RC |
| 12 Nov | First dry read of a 93-minute meeting never finished pass 1 inside the ceiling | reader blocked | windows (§66), pb-notes v19 | DEC §66 |
| 14–27 Nov | `pb_reconcile_state()` exceeded anon's 3 s timeout on the shared Micro CPU | scheduled CI reconcile failed | snapshot design (§68) applied 27 Nov; green since | DEC §68 |
| 15–17 Nov | Board timeouts as `pb_reads` grew to ~72,000 rows | public board errors | index-driven reads, 6.65 s → 1.05 s | DEC §67 |
| 21–27 Nov | 16 Pipedrive organisations with no Client Journey card entered as certified prospects | could pass for sales-qualified leads | new orgs uncertified until a card exists | DEC §70 |

### 8.1 Lessons the record draws (and repeats)

1. **Status documents lie unless they are checked against the running system.** PHASE0, METHOD and
   CL each described a system that was not running on 17 Sep (SS), and CL's versions line has been
   wrong at least three times since (CL; RVR finding 11). The reconcile script exists to catch this.
   From 14 Nov its scheduled run timed out at the public role's 3-second limit; it has been green
   since 27 Nov.
2. **A success response is not evidence.** `deploy_edge_function` succeeds on a placeholder; a
   `pg_net` self-post verifies as a delivery; a cron "succeeded" only sent a POST (DEC §32A, §29B;
   RB §15). Fetch back and diff; demand external evidence.
3. **Parallel sessions on one database corrupt each other's work through `create or replace`** and
   colliding migration versions (DEC §39, §53a, §59, §69). Read the live definition first; guard with
   prosrc md5 (the meeting migrations do).
4. **Defaults open things.** New tables, views and functions arrive granted to `anon` and
   `authenticated` or PUBLIC (CL; DEC §52; RVR finding 9). Every object needs its own revoke and a
   check that runs.
5. **Tests derived from the page confirm what was built, not what was ruled** (DEC §46); a test that
   pins what a function may NOT return does not pin what it MUST return (DEC §69).
6. **Model-read facts need a second question.** A verbatim quote proves the sentence exists, not that
   it states the value, nor who said it about whom: 32% unsupported (§54a); one in three of a lane's
   claims on the wrong field or company (RVD; DEC §60).
7. **Unattended failure is silent.** A refused API key halted notes for four weeks and a CPU ceiling
   killed parts of 11 scoring nights before anyone acted (CL; RB §15).

---

## 9 · Integrations and external dependencies

| System | Direction | Mechanism | Credential (Vault name only) | State as recorded | Source |
|---|---|---|---|---|---|
| Supabase (Postgres, PostgREST, Edge Functions, Auth, Vault, pg_cron, pg_net) | host | one project **shared with other WLIQ systems and the cold-list pipeline**; everything ours is `pb_`; reached only through the MCP or `pg_net`; Micro compute | `PB_SYNC_TOKEN` (the book's own bearer for pb-sync/score/notes and the crons) | live; CPU-bound at peak (§68) | CL "Supabase"; DEC §68, §70 |
| GitHub | code, CI, Pages, **runtime** | public repo; Actions: test on push, reconcile on push and every 6 h, manual deploy; Pages manual; pinned functions import their source from the raw-content host (whether at deploy time or at each start was not established; `03` §8.3 says deploy time) | `SUPABASE_ACCESS_TOKEN` (repo secret, not set) | the deployed functions depend on commits staying reachable | CL `.github/`; DEC §34, §63; RVR §1 |
| Pipedrive | read only (inbound) | four v2 webhooks (deal, organization, person, activity) with HTTP Basic; REST reads for the Client Journey roster crawl, notes (`GET /v1/notes`) and the field map | `PB_PIPEDRIVE_API_TOKEN`, `PB_PIPEDRIVE_WEBHOOK_BASIC`, `PB_PIPEDRIVE_FIELD_MAP` | live; certified roster = Client Journey cards; no write-back; an unrelated "Orbit deal sync" webhook in the same account must not be disturbed | RB §5, §22; DEC §6, §64, §70 |
| Fathom | read only | Standard Webhooks delivery to pb-fathom-webhook (summary, transcript, attendees) kept whole in `pb_webhook_inbox`; operator REST calls for webhook management and back-fill (~10 req/min) | `PB_FATHOM_WEBHOOK_SECRET`; `PB_FATHOM_API_KEY` (operator only) | delivering since 17 Sep, proven 9 Nov | RB §4, §20; RC |
| Anthropic API | outbound | the extractor in pb-notes (notes, calls, websites, sales meetings) and pb-verify | `PB_ANTHROPIC_API_KEY`; optional `PB_EXTRACTOR_MODEL` (default recorded as `claude-sonnet-5`) | key replaced 10 Nov after a four-week refusal | CL; RB §17 |
| Gmail | read only | `email` channel of pb-notes; one-off sweep 16 Sep through a session's connector | `PB_GMAIL_REFRESH_TOKEN`, `_CLIENT_ID`, `_CLIENT_SECRET` — **not set** | dark | RC R2; DEC §28A |
| Orbit (delivery system) | **read only, forever** (rule 11) | `list_*` / `get_*` from sessions; `pb_orbit_clients` snapshot of 16 Sep; quote sweep | none in Vault | no automated path; data frozen at 16 Sep | DEC §27, §29A; SS §4 |
| QuickBooks / Orbit (actuals) | read only, by an operator | rows typed into `pb_actuals` for the scoring pass | none | `pb_actuals` empty | RB §28.3 |
| Notion | read (seed) | master prospect list seeded 10 Sep as uncertified intake | none | one-time | DES §4b; P0 A13 |
| Apollo | read (enrichment) | staging table `pb_apollo_enrichment` | session connector | OAuth expired; no budget confirmed | DEC §55; P0 A6 |
| Agency websites | read | in-database fetcher (`pb_website_fetch_begin/step`) into `pb_website_reads`; read by the `website` channel | none | paths guessed; no link-following | RB §25; DEC §50 |
| Identity registry (wliq-mdm) | read-only mirror | `pb_mdm_*` tables; proposals carry `origin = 'prospect-book'` | none | registry not signed off | DEC §25 |
| Client Book (separate repository) | **never imported** | the seed's PRO-10 cross-check reads a keys file at admission time; the systems meet only at promotion | none | — | CL; RB §23; DEC §2 |
| The cold-list pipeline (`prospect_intake`) | neighbour | reads `pb_outreach_guard` before outreach; must never write `pb_` | admin login (shared) | separate login an open decision | DEC §70 |
| External documents | reference | the Grading Register (JSON files in the private repository; a published artifact is a stale copy), the 9 Sep research and build brief, the July ledger, the Three Books log, the 16 Sep artifact, the Blind Test | — | none in the repo; the register first read directly on 4 Dec (`04`) | HO §3; RC `RECON-register-unread` |

Functions deployed (CL, as of the 27 Nov webhook deploy; read `list_edge_functions`, not this):
pb-score v15, pb-notes v19, pb-pipedrive-webhook v4, pb-verify v3, pb-sync v2, pb-fathom-webhook v2,
all `verify_jwt: false`. pb-sync and pb-fathom-webhook are bundle deploys from 14 Sep, not pinned
commits (CL).

---

## 10 · Glossary

| Term | Meaning | Source |
|---|---|---|
| Account | one row in `pb_accounts`; an agency (or a direct client) on the roster | CL |
| `book` | `prospect` or `parked` (parked = the Client Journey Unqualified/DNC stage at seed time) | DEC §59, §70 |
| Anticipated tier | Platinum / Gold / Silver / Bronze, always printed "anticipated" (PRO-1r) | CL rule 10 |
| Effective vs computed tier | computed = the engine's; effective = after a live override | DEC §47 |
| Dimension A | qualification: money, authority, timing, specification | R017 |
| Dimension B | fit; produces the base tier | R017 |
| ICP-1…ICP-6 | the July ideal-customer classes (definitions kept verbatim, PRO-15); retired as the fit read (§8) | DEC §8 |
| Adjustment (ADJ-*) | a ±1-rung rule on the base tier; net cap ±1 | R017 |
| Flag | a reason to check, never a reason a tier fell | CON method |
| Gate | a pre-scoring disqualifier: park, flag or off | R017 |
| Parked / Unclassified / Overridden / Ranked | read statuses, in precedence order | R017 `status_rules` |
| Ceiling | Partner / Embedded / Project, from headroom | R017 |
| Headroom | wallet × winnable share − trailing 12-month revenue | R017 |
| Wallet | capacity × revenue per head × outsourceable × serviceable share | R017 |
| Winnable share | share of the agency's outsourced spend WLIQ could win, from vendor rank (Wallet Allocation Rule) | DEC §18 |
| Year-one band | expected first-year billing band, from a quote or an ICP prior | R017 |
| Climb evidence | engagement-depth signals; traced, does not cap the ceiling | DEC §17, §20 |
| Signal | a dated behavioural event with weight, lifespan and decay (`pb_signals`) | R017 |
| Urgency | Super Hot / Hot / Warm / Cold, from a stated timing stamp (ages out) or the decayed total | R017 |
| Engagement state | engaged / responsive / pursued / fading / dormant / unknown, from recorded contact events | DEC §24 |
| Readiness | ready / stirring / cold; the first axis of the grid | DEC §52 |
| Chase cell | Chase now / Work the deal / Open the door / Nurture / No tier yet | DEC §52 |
| Chase rank key | cell → tier → facts → urgency → engagement recency → year-one band → name | R017 |
| Play, owner role, SLA | what to do with a cell, who does it, within how many days | R017 `chase.cells` |
| Lift (by cell) | a cell's share of quotes/replies against its share of accounts; "forward" = outcomes after the as-of date | DEC §52, §62 |
| Potential snapshot | the nightly frozen prediction per ranked account, scored later | DEC §36 |
| Fact | a resolved value for a key (`pb_facts`), with `evidence_label` evidence / inferred / claimed / unknown | CL |
| Fact candidate | a machine-proposed fact waiting for a person or a lane (`pb_fact_candidates`) | DEC §9 |
| Observation vs judgement | the extractor's own classification of a claim; a judgement never auto-confirms | DEC §51, §53 |
| Support | states / implies / unsupported: does the quote say the value (pb-verify) | DEC §54 |
| Lane | an autoconfirm rule (`corroborates_book`, `high_quote_open_key`, `corroborated_records`, `medium_observation`) | DEC §53 |
| Identity candidate | a medium/low-confidence match waiting for a person (merge queue) | CL rule 8 |
| Register | `pb_register`: overrides, removals, reinstatements, decisions, notes | CL rules 7, 7a |
| Grading Register | the owner's external ruling document, PRO-0…PRO-18 | CL rule 1 |
| Override | owner's register row that replaces the computed tier until it expires | CL rule 7 |
| Removal / reinstatement | owner's register rows taking an agency off / back on the board; no expiry | CL rule 7a |
| Promotion | the moment a prospect becomes a client (`pb_promotions`, PRO-10/18) | DEC §36 |
| Certified roster | accounts from a Pipedrive Client Journey card (PRO-6); others carry "Roster source uncertified" | DEC §6, §70 |
| Client Journey | Pipedrive pipeline 9, one card per company, stages New … Friends of WLIQ | DES §4d; P0 A1 |
| Roster drift | `missing` (card, no account) / `departed` (card moved to a client stage) | RB §22 |
| Outreach guard | `pb_outreach_guard`: every company the book or Orbit knows, for cold pipelines to check | DEC §70 |
| Sales-meeting reader | pb-notes route that reads internal sales-meeting transcripts into `pb_meeting_proposals` | DEC §65 |
| Watermark | per-channel cursor `(time, id)` in `pb_source_watermarks` | CL |
| Fingerprint | `fingerprint(rubric)` from `core/engine.ts`, stored on every read; the pin CI compares | RC |
| Reconcile | `pb_reconcile_state()` + `scripts/reconcile.ts`: declared versus running | DEC §34 |
| Conformance ledger | RC's JSON block, run by `scripts/conformance_test.ts`; symmetric | RC |
| Pinned-commit entrypoint | an edge function whose whole body imports one commit's raw source URL | RB §3 |
| Definer read | a SECURITY DEFINER function granted to anon that returns its own columns | DEC §41, §61 |
| `basis` | ruled / reasoned / unruled_default / locked / research, on every rubric entry | R017 |
| UNVALIDATED (PRO-8) | label on every grade until the pre-registered test passes | BL §4 |
| SQL (in §70) | sales-qualified lead, not the query language | DEC §70 |

---

## 11 · PRO numbers (second-hand; the first-hand check is `04-register-crosscheck.md`)

Everything below is reconstructed from DEC, DES, CL and R017. RC `RECON-register-unread` and GR §7
say so explicitly; the register wins wherever this disagrees.

| PRO | What the repo says it rules | Where cited | Implemented as |
|---|---|---|---|
| PRO-0 | The grade orders the chase; it does not gate. Gates park but never erase the computed grade | DEC §2; R017 `chase_rank_key.ruling` | status Parked keeps the grade; rank + bands |
| PRO-1r | Use the client tier words, labelled *anticipated*, with a confidence | DEC §2; CL rule 10 | tier vocabulary and labels |
| PRO-2r | Dimension A (money, authority, timing, specification) is the qualification read; character is not an input; raters enter facts, not judgements | DEC §1 row 4, §2 | `dimension_a` |
| PRO-2r-a | Broker character as a safety gate — **ruled 17 Sep: flag, never park** | DEC §40 | `gates.broker_character.mode = flag` |
| PRO-4 | Direct-to-client accounts (ICP-6, non-agencies) stay in scope, flagged, excluded from agency-only rules | DEC §1, §8 | `is_agency = false`, flags |
| PRO-5 (revised) | Two sales raters rate their own rows; the owner may stand in; **the owner alone overrides**; no third rater lane | DEC §1 row 4 | `pb_members.role`; owner-only override policy |
| PRO-6 | Pipedrive is the source of truth for the roster "until it is not"; other sources uncertified | DEC §1, §2, §6 | `roster_certified`; §70 certification from cards |
| PRO-7 | Anyone at WLIQ who signs in may read; not public | DEC §1 row 7 | superseded in practice by §5 then §61; never re-ruled |
| PRO-8 | Pre-registered validation: rank agreement ρ ≥ 0.5 on 31 retrodictable clients; UNVALIDATED until passed | DEC §1 row 3; BL; R017 `validation` | label on every card |
| PRO-9 | Prospect-era facts cross the seam as a dated prior and never overwrite a first-hand client judgement; the anticipated tier never becomes a client tier | MET "Promotion"; R017 | promotion not built |
| PRO-10 | An agency with an invoice is an Agency Partner, without one a prospect; client-stage organisations and Client Book keys are held out of the book | MET "Promotion"; DEC §2; P0 P1-8; RB §23 | seed cross-check; `pb_promotions` (0 rows) |
| PRO-12 | Enrichment first, then fit | DEC §1 row 3, §7 P3 | Apollo staging (blocked) |
| PRO-13 / PRO-14 | Concern the Phase 4 bridge moving existing Client Book rows (content not stated in the repo) | DES §8 | not built |
| PRO-15 | Keep the six ICPs and the July structure, definitions verbatim; test each piece as data arrives | DEC §1 row 2, §8 | ICP kept as a label |
| PRO-16 | Bands, not figures; the headroom method is locked; the sizing pass mark is open | DEC §2, §18; R017 | `potential`; `sizing_pass_mark: null` |
| PRO-17 | Two independent systems (Prospect Book and Client Book) that connect only as a prospect becomes a client | DEC §2; CL | separate repo and tables |
| PRO-18 | A person confirms the match at the first invoice, with the person and date recorded; WHO confirms is open (owner lane until ruled) | MET "Promotion"; CL open rulings; RB §23 | nothing promotes |

PRO-1, PRO-2, PRO-3 and PRO-11 are never cited anywhere in the repository; PRO-1 and PRO-2 appear
only in their revised forms (1r, 2r).

---

## 12 · Staleness, contradictions, and which documents are current

### 12.1 Contradictions and stale claims, by location

| # | Where | What it says | What is true per the newer record | Fix |
|---|---|---|---|---|
| 1 | RM throughout | five migrations, all applied; rubric 0.1.0 (`v0.1.json`) active; four functions; `web/index.html` is the page; every read needs a signed-in WLIQ address (PRO-7) | 119 prospect-book migrations applied by 9 Nov (RC); 0.1.7 active; six functions; `board.html` is the working surface; anon reads board and dossier through definer functions (DEC §41, §43, §61) | rewrite RM as a pointer to SH and CL |
| 2 | SH line 99 | ledger is "§1 … §60" | §1 … §70 | one-line edit |
| 3 | R017 (`urgency`, `chase_rank_key.ruling`, `still_open`), MET, the 18 Sep migration comments | cite "DECISIONS §50" for the 18 Sep owner decisions D1–D7 | those are §52; §50 is the website channel | renumber citations (comments in applied migrations stay; note it) |
| 4 | CL layout (removals migration) and rule 7a; RB §31; DEC §69, §70 | removals are "DECISIONS §50" | §59 | edit |
| 5 | CL `scripts/` line; RB §27 | names-check shapes are "DECISIONS §50" | §58 | edit |
| 6 | CL migrations line (website team pages / retry window) | "transcribed 17 Sep … DECISIONS §26" | §32B (four migrations filed); §26 is the nine chase-list rulings | edit |
| 7 | DEC §63 | "replaces §28's push-to-deploy" | the push deploy was introduced in §34; "§28" is ambiguous (§28A email sweep, §28B conformance) | edit |
| 8 | CL "Open rulings" | PRO-2r-a listed as open ("flag until ruled") | ruled 17 Sep, flag stays (DEC §40; R017 says "listed for the record") | move to closed |
| 9 | CL `docs/` line | STANDARDS §9 has "two open" accidental divergences | both ruled §40; ledger expects zero | edit |
| 10 | CL rule 4 | "`core/rubric.prospect.v0.1.json` today" | 0.1.7 is active | edit |
| 11 | CL "Deployed versions as of 11 Nov 2026" | the list includes deploys of 14 Nov and 27 Nov | header date stale; the file itself says read `list_edge_functions` | edit |
| 12 | CL secrets table "State (12 Sep 2026)" | the extractor key "set" | refused 13 Oct–9 Nov, replaced 10 Nov (CL's own migrations note) | date the column |
| 13 | CL migrations line | lists the 15 Sep website set twice under two different stamps, and the "20260918 claim support" entry twice | one each; plus invented vs real timestamps make replay order wrong | dedupe |
| 14 | CL "Read DESIGN.md and DECISIONS.md … they are the contract" | DESIGN as contract | DESIGN §1a/§3 still say Platinum needs climb evidence and ≥ 3 facts, overrides are capped at one tier, and the chase order is tier-first — all reversed (DEC §20, §49, §52); its layout lists one rubric, four functions, five migrations | mark DESIGN as the 9 Sep design, superseded where DEC says |
| 15 | CON (board "Change this grade", dossier "Change this grade", method "Overrides") | "one-tier cap" | no cap since 0.1.6 (DEC §49); CON is the owner-approved contract the pages are tested against | owner-approved edit |
| 16 | CON `_changes` | only the 18 Sep cell change | removals ("Off the board", "Remove from the board") and the §70 sales-stage chip are not logged | append |
| 17 | STD §6, §8 | "one tier max", "refused beyond cap", "0 overrides ever", "the working surface … undecided", stated timing "recorded in the rubric only" | cap removed §49; 9 overrides (RC, 9 Nov); surface ruled §37; stamps age (D3) | add a status line, as GR has |
| 18 | RC prose tables (top) | STANDARDS "not yet written"; "25 fixtures all pin 0.1.0"; R7 not met; composite awaits decision 2; scoring pass absent | the JSON rows below them say CLOSED 18 Sep for each | the prose is unchecked; regenerate it from the JSON |
| 19 | RC JSON rows | rule-9 view "does NOT yet carry sales_meeting"; pb-score "v14"; Fathom source policy `warn` "until the first external delivery" | migration A applied 12 Nov; v15 since 11 Nov; Fathom proven 9 Nov | re-verify and bump (all manual rows expire 24 Dec anyway) |
| 20 | P0 status cells | A2 "pending"; A3 "blocked (Fathom MCP)"; P0-2/P1-4 "PENDING PROOF"; A11 "all six" migrations; A11b "four" functions; A12 0.1.0 active; A8 "needs no sign-in" | done 14 Sep; created 17 Sep; proven 9 Nov; 119 by 9 Nov; six; 0.1.7; sign-in-free only via definer functions | close P0 with a dated final line |
| 21 | All eleven rubric files | `"status": "DRAFT"` in the JSON, so MET prints "Status: DRAFT" for the active rubric | activation lives in `pb_rubric_versions` only | document, or have MET print the database status |
| 22 | R017 `flag_rules` note; `vocabulary.flags`; `status_rules` | ADJ-ICP3-FLOOR "still lifts"; flags "Ceiling capped: no climb evidence" and "Override refused: beyond one-tier cap"; Overridden "within the cap" | ADJ-ICP3-FLOOR is parked; neither flag can fire; no cap | next rubric version (a file change moves the fingerprint, so not an in-place edit) |
| 23 | BL §1 | the chase key is built from hard-coded constants at `engine.ts:837-843` | since 0.1.7 the engine reads `chase_rank_key.order` from the rubric | footnote (BL is a frozen record) |
| 24 | RB header and §2, §3, §8, §16, §17, §19, §24, §26, §33.1 | "as of 9 Sep"; six migrations; four functions; PRO-7 reads; an older grants query; notes at 05:45 with three channels; "public-read" views; a confidence letter grade that only an unregistered rubric carries; `pb_chase_scores`; the draft meeting file's old stamp | see §7.1 | edit section by section |
| 25 | RB §11b | "there is no bulk confirm and there should never be one" | bulk confirm exists, narrowed then widened, and autoconfirm runs nightly (DEC §45, §51, §53) | edit |
| 26 | RB §28.4 (activating 0.2.1) | the activation checklist | omits DEC §60's re-audit and DEC §38's open items | add both |
| 27 | DEC §1 row 7, §5, §61 | PRO-7 "sign-in"; then "public"; then "board only" | §61 governs; PRO-7 itself never re-ruled | register action |
| 28 | DEC §65 | implementation "in progress" | migration A applied 12 Nov; B draft; no real read recorded | dated status line |
| 29 | FIT | six criteria with `no_inhouse_dev_team`; tier mapping "left open"; `prospect_types.ts` "do not change" | 0.2.1 has seven criteria (§19 capacity gap; WL signal); bands and threshold ruled (D2); types are additive-only | mark FIT superseded by R021 |
| 30 | PLAN move 3 | chase weights become `core/rubric.chase.v0.1.json` | weights went to a table (`pb_chase_weights`), then the grid made the rubric's key the only rank | historical |
| 31 | SS §1 table | a column headed "fingerprint" holding sha256 prefixes | the engine fingerprint (the pin) is a different, 8-hex value | footnote |
| 32 | HO §7, RP preamble | orientation expects 0.1.3 / `909b3747`, a 17 Sep branch, 17 tests | 0.1.7 / `dec7d291`, `main` | historical; SH supersedes |
| 33 | GR §1.2, §5 | `pb_chase_scores` exists; Platinum counts | dropped 18 Sep | its status line already says so |
| 34 | .review/* (18 Sep) | CL "says v13"; branch lists; queue sizes | point-in-time | historical |

### 12.2 Rule-2 issues inside the documents (not repeated here)

| Where | What kind of item | Note |
|---|---|---|
| One design note | company web domains given as examples | rule 2 bans agency domains; the names check matches names, perhaps not domains. Location in `C0`. |
| Several documents, one type file and one rubric text | the owner's first name | rule 2 bans staff names; whether the owner's own name counts is the owner's call. Locations in `C0`. |
| P0 A8, HO §3, RB §6 | the GitHub account handle in the Pages URL | same |
| A public stale branch (RVR §6) | an agency name | close the old PR, delete the branch; history is permanent |

### 12.3 Which documents describe the system now

| Document | Class | Use it for | Caveat |
|---|---|---|---|
| CL | **current**, the operating manual | layout, rules, Supabase posture, grants checks, cron list | several stale lines (#4–#13 above); verify versions, secrets and cron from the database, as it says |
| SH | **current** orientation | first read; what lives outside the repo | ledger range stale |
| DEC | **current**, append-only ledger to 27 Nov | why anything is the way it is | six collided numbers; citation drift (#3–#7) |
| RB | **mostly current** | procedures (§3–§5, §9–§15, §18, §20–§23, §25, §27–§31, §33) | §1, §2, §8, §11b, §16, §17, §19, §24, §26 partly stale; §32/9.x historical |
| MET | **current** (generated from 0.1.7) | the method in prose | prints DRAFT; cites §50 for §52 |
| R017, R021 | **current** (active; held draft) | every threshold | stale notes and dead flags (#22) |
| CON | **current** contract, test-enforced | what every screen must show | "one-tier cap" wording |
| RC (JSON block) | **current**, machine-checked | what is declared open or closed | manual rows expire 24 Dec; several rows stale (#19) |
| GR, STD, RC (prose) | **advisory** analyses of 17–18 Sep | the field comparison; the D1–D7 reasoning | counts are 17–18 Sep; the register governs |
| BL | **frozen record**, still load-bearing | the 12-month pre-registered test (window to 10 Sep 2027) | do not edit; footnote #23 |
| SS, HO, RP | **historical** (17 Sep version point and repair plan) | how the 17 Sep repair happened | every item executed; orientation steps stale |
| PLAN | **historical** proposal (16 Sep) | the "read → know, assess → remember, predict → check" framing | moves landed differently |
| P0 | **historical** (9–17 Sep), partly corrected | Phase 0/1 acceptance evidence, seed verification method | status cells stale (#20) |
| FIT | **superseded** by R021 | criterion definitions and rater rule for client budget size | six vs seven; contains domains |
| DES | **historical design** (9 Sep), partly superseded | identity join keys, Pipedrive stage ids, Notion and Orbit mappings | §1a, §3, layout and access table stale (#14) |
| RM | **stale** | nothing beyond the repo's purpose | #1 |
| .review/* | **historical** owner memos (18 Sep) | the autoconfirm disclosure; the function-grant finding; the nine-override expiry warning | point-in-time |
| Rubric files | 0.1.0 retired · 0.1.1 and 0.3 files with no database row · 0.1.2 and 0.2 registered drafts, 0 reads · 0.1.3–0.1.6 retired · **0.1.7 active** · **0.2.1 held draft** | — | eleven files, nine registered (CL) |
