# 03 · Prospect Book: code specification

Repository: `prospect-grading`, commit `53980a1` (merge of PR #14, 27 Nov 2026), read on 4 Dec 2026.
Scope: the code only: TypeScript, SQL touchpoints, HTML pages, scripts and CI. The prose docs
(`docs/*.md`) are covered in `02-prospect-book-record.md`. This document is written for engineers who have never
seen the system. It names no agency, person, email address or company-linked dollar figure.
Every non-obvious claim is cited as `path:line`.

Conventions used below:
- "the book" means the Prospect Book system as a whole.
- "account" means one row of `pb_accounts`, i.e. one prospect agency.
- "the owner" and "the rater" are the two write lanes (roles) in `pb_members`.
- Line numbers refer to commit `53980a1`.

---

## 1. Build and test results

### 1.1 Toolchain

| Item | Value | Where it is set |
|---|---|---|
| Runtime for tests and scripts | Node 22 with `--experimental-strip-types` (measured with v22.23.5) | `scripts/test_all.sh`, `.github/workflows/ci.yml:51` |
| Runtime for edge functions | Deno, via Supabase Edge Functions | `supabase/functions/*/index.ts` (`Deno.serve`) |
| Package manager | none. `package.json` has one script (`"test": "bash scripts/test_all.sh"`) and no dependencies | `package.json` |
| Deno locally | not installed in the build container, so no `index.ts` handler is executed by any test | `CLAUDE.md` "Tests" |
| Bundler | `npx esbuild@0.24.2`, used only by `scripts/build_functions.sh` | `scripts/build_functions.sh` |
| Test framework | none. Each `*_test.ts` is a plain script that prints a count and exits non-zero on failure | e.g. `core/engine_test.ts:57-68` |

### 1.2 `npm test`, the exact result

```
test_all: 31 test file(s) — 31 passed, 0 failed; shared copies: in sync
```

Wall time was 5.7 s. `sync_shared.sh --check` reported 22 copies matching. Per-file check counts
(about 5,036 checks in total):

| File | Checks | File | Checks |
|---|---|---|---|
| core/engine_test.ts | 863 | scripts/board_page_test.ts | 136 |
| explain/method_test.ts | 105 | scripts/conformance_test.ts | 39 auto (15 manual, 0 stale) |
| ingest/fathom_webhook_test.ts | 86 | scripts/contract_test.ts | 65 |
| ingest/identity_test.ts | 134 | scripts/docs_consistency_test.ts | 11 |
| ingest/meeting_claims_test.ts | 178 | scripts/meeting_contract_test.ts | 183 |
| ingest/meeting_mentions_test.ts | 270 | scripts/meeting_privacy_static_test.ts | 139 |
| ingest/meeting_transcript_test.ts | 107 | scripts/no_prospect_names_test.ts | 30 |
| ingest/notes_sweep_test.ts | 226 | scripts/page_pure_test.ts | 565 |
| ingest/notion_seed_test.ts | 140 | scripts/reconcile_test.ts | 62 |
| ingest/orbit_quotes_test.ts | 57 | scripts/seed_scope_test.ts | 35 |
| ingest/pipedrive_seed_test.ts | 143 | scripts/source_coverage_test.ts | 131 |
| ingest/pipedrive_webhook_test.ts | 135 | supabase/functions/_shared/helpers_test.ts | 244 |
| ingest/record_sources_test.ts | 95 | supabase/functions/_shared/score_pure_test.ts | 192 |
| ingest/resolve_features_test.ts | 151 | supabase/functions/pb-notes/meetings_pure_test.ts | 294 |
| ingest/verify_support_test.ts | 51 | | |
| ingest/webhook_signatures_test.ts | 68 | | |
| ingest/written_record_test.ts | 101 | | |

### 1.3 The suite will go red on 25 Dec 2026 with no code change

`scripts/conformance_test.ts:273-305` expires "manual" conformance claims older than
`manual_max_age_days` (45, set in the fenced JSON ledger at `docs/RESEARCH-CONFORMANCE.md:119`). The
manual claims were last verified on 2026-11-09. Measured locally:

- `CONFORMANCE_AS_OF=2026-12-24 node --experimental-strip-types scripts/conformance_test.ts` exits 0.
- `CONFORMANCE_AS_OF=2026-12-25 …` exits 1.

`npm test` and CI's scheduled `test` job (every 6 h, `.github/workflows/ci.yml:31-32`) will therefore
fail from 25 Dec 2026 until someone re-verifies the 15 manual claims and updates the ledger dates. This
is by design (it forces a re-look), but an incoming team should expect it.

### 1.4 `scripts/reconcile.ts`

`node --experimental-strip-types scripts/reconcile.ts` ended with `reconcile: fetch failed` and
exit 1. The container has no route to `*.supabase.co`. That is expected: the script reads live state
through `pb_reconcile_latest()` and then `pb_reconcile_state()` using the page's publishable key, which
it takes out of `web/index.html` (`scripts/reconcile.ts:338-405`). It runs offline with
`--state <file.json>`, which is how `scripts/reconcile_test.ts` exercises it. In CI it runs as the
`reconcile` job (`.github/workflows/ci.yml:54-63`), which needs network access but no secret.

---

## 2. Repository map

```
prospect-grading/
├── core/                  the pure engine and its rubric files (no I/O, no npm deps)
│   ├── prospect_types.ts  583 lines. The contract types. Additive, nullable changes only
│   ├── engine.ts          1467 lines. grade(), dealHealth(), fingerprint(), canonicalJson()
│   ├── classify.ts        395 lines. Strict rubric readers, the `when` grammar, gates, ICP
│   ├── decay.ts           221 lines. Signal decay, urgency, task routing
│   ├── reason.ts          105 lines. The one-sentence reason
│   ├── engine_test.ts     863 checks: unit, golden replay, rubric fingerprints
│   └── rubric.prospect.v*.json   11 rubric files (section 5.9)
├── ingest/                pure mappers from source payloads to pb_* rows (no I/O)
├── explain/               generate_method.ts → docs/METHOD.md, method_test.ts (staleness gate)
├── fixtures/golden.json   25 synthetic accounts, expected scorecards per rubric version
├── scripts/               test runner, sync/build scripts, guards, reconcile, seed composer
├── supabase/
│   ├── migrations/        137 .sql files (schema, RLS, views, definer functions, cron)
│   └── functions/
│       ├── _shared/       helpers + byte COPIES of core/*.ts and ingest/*.ts (generated)
│       ├── pb-sync/ pb-score/ pb-notes/ pb-verify/ pb-fathom-webhook/ pb-pipedrive-webhook/
│       └── README.md      function list, secrets, deploy file lists (partly stale, §10)
├── web/                   four static pages + CONTRACT.json + README.md (no build step)
├── pb-score/              STALE committed esbuild bundles (section 2.1)
├── .review/               historical review from 18 Sep 2026 (REVIEW-…, DECISIONS-…)
├── .claude/settings.json  Claude Code permission allow-list for this repo
├── .github/workflows/     ci.yml (test, reconcile, manual deploy) and deploy-pages.yml
├── docs/                  prose: DESIGN, DECISIONS, RUNBOOK, METHOD (generated), and others
├── CLAUDE.md              agent/operator instructions (long; partly a changelog)
└── package.json           a single "test" script
```

### 2.1 Directories and files that need explaining

| Path | What it is | Notes |
|---|---|---|
| `pb-score/` (top level) | Five esbuild bundles (`pb-score/{pb-fathom-webhook,pb-notes,pb-pipedrive-webhook,pb-score,pb-sync}/index.js`), last touched in commit `a0b1ab6` on 2026-09-17 | Stale. `dist/` is gitignored (`.gitignore`, "deployment bundles"), but this directory is tracked. It is not mentioned in CLAUDE.md's layout. No current deploy path reads it: deploys use the pinned-commit entrypoint (section 8.3). Candidate for deletion. |
| `.review/` | `REVIEW-2026-09-18.md` (366 lines) and `DECISIONS-2026-09-18.md` (159 lines) | Historical. Not referenced by code. |
| `.claude/settings.json` | Pre-approves, with no prompt, `git add/commit/push origin *`, `npm test`, `node --experimental-strip-types *`, `bash scripts/*`, and the Supabase MCP calls `apply_migration`, `deploy_edge_function` and `execute_sql`. It denies only `git push --force *`. | Any Claude Code session in this repo can change the production database (a project shared with other systems) without asking a person. Review before handing over. |
| `.github/workflows/ci.yml` | Jobs `test`, `reconcile`, `deploy`. Triggers: push, pull_request, workflow_dispatch, cron `17 */6 * * *` (`ci.yml:22-32`) | Section 8.4 |
| `.github/workflows/deploy-pages.yml` | Manual dispatch. Publishes `web/` to GitHub Pages | Section 8.5 |
| `fixtures/golden.json` | 25 synthetic fixtures `{id, description, features, expected: {<rubric version>: slim scorecard}}`. Expectations: 25 at 0.1.0, 2 at 0.1.4, 2 at 0.1.7 | Replayed by `core/engine_test.ts:1076-1082`. Only two fixtures pin the active rubric (section 10) |
| `web/` | `board.html` (2,249 lines), `index.html` (4,198), `dashboard.html` (471), `method.html` (493), `CONTRACT.json` (434), `README.md` (140) | Section 7 |
| `explain/` | `generate_method.ts` (600 lines) and `method_test.ts` (273) | Section 3.3 |
| `scripts/` | 19 files (section 3.4) | `seed.ts` contains three literal NUL bytes (lines 201, 231, 238), which is why `grep` reports it as binary |

---

## 3. Module-by-module specification

### 3.1 `core/`: the engine (pure)

All `core/` modules obey the same rules: no clock, network or filesystem access; `as_of` is an input;
every threshold is read from the rubric through the strict readers in `classify.ts`, which throw a
`RubricError` naming the JSON path when a key is missing (`core/classify.ts:29-140`).

| Module | Purpose | Key exports (line) | Pinned by |
|---|---|---|---|
| `prospect_types.ts` | The contract. `ProspectFeatures` (input), `ProspectScorecard` (output), `Override`, `ConfidenceOverride`, `GradeOptions`, the read sub-types, vocabularies | `Tier:17`, `TIER_ORDER:20`, `ProspectStatus:29`, `Ceiling:33`, `Urgency:37`, `EvidenceLabel:63`, `FactState:66`, `EngagementState:84`, `RosterSource:91`, `SignalInput:109`, `DealInput:123`, `ProspectFeatures:165`, `Override:316`, `ConfidenceOverride:335`, `GradeOptions:344`, `FitRead:395`, `QualificationRead:417`, `PotentialRead:424`, `SignalsRead:462`, `ReadinessRead:480`, `ChaseCellRead:493`, `ChaseRankKey:511`, `DealHealthRead:513`, `ProspectScorecard:520`, `Rubric = any:583` | `core/engine_test.ts`; `scripts/source_coverage_test.ts` |
| `engine.ts` | `grade(features, rubric, options) → ProspectScorecard`; also deal health and fingerprinting | `canonicalJson:91`, `fingerprint:108` (FNV-1a, 8 hex chars), `pickBand:123`, `dealHealth:804`, `grade:986` | `core/engine_test.ts` (863 checks, golden replay, fingerprints pinned at `:96-103`) |
| `classify.ts` | Strict readers, the `when` mini-language, gates, ICP derivation | `RubricError:29`, `reqNum/reqBool/reqStr/reqArr/reqObj/reqOneOf:61-99`, `BASES:144` (`ruled`/`unruled_default`/`reasoned`), `evalClause:184`, `evalWhen:210`, `evalWhenDetailed:218`, `effectiveEconomics:244`, `evaluateGates:262`, `deriveIcp:333`, `classifyIcp:380`, `isDirectRow:393` | engine_test |
| `decay.ts` | Signal weight over time, urgency band, routed tasks | `daysBetween:26`, `addHours:34`, `weightNow:41`, `decaySignals:92`, `computeUrgency:129`, `routeTasks:179` | engine_test |
| `reason.ts` | The one sentence a salesperson reads | `agencyTypeWords:58`, `qualificationWords:64`, `buildReason:69` | engine_test |

`grade()` work order (`core/engine.ts:986-1467`): 1 gates `:994` · 2 ICP `:1005` · 3 base tier `:1020`
· 4 adjustments `:1054` · 5 qualification `:1067` · 6 potential `:1070` · 7 platinum rule `:1073` · fit
confidence `:1091` · 8 signals `:1110` · 9 deal health `:1136` · 10 override `:1139` · 10b confidence
grade and its override `:1206` · 11 status `:1289` · 12 effective tier and cell `:1307` · 12b readiness
and chase cell `:1321` · 12c chase rank key `:1333` · 13 flags `:1364` · 14 reason `:1381` · 15 trace
`:1403`. Private helpers: `runFlagRules:167`, `runAdjustments:200`, `runFitCriteria:263`,
`fitBandTier:360`, `qualify:375`, `confidenceFrom:412`, `confidenceGradeFrom:435`,
`overrideExpiry:456`, `potentialOf:486`, `nextMeetingBooked:726`, `dealRuleParams:769`,
`evalWhenOr:869`, `chaseOf:888`.

### 3.2 `ingest/`: pure mappers (source payload → rows)

Every module is pure. The edge functions and `scripts/seed.ts` do the I/O around them. Each has a
sibling `*_test.ts`.

| Module | Lines | Purpose | Main exports | Feeds |
|---|---|---|---|---|
| `identity.ts` | 405 | Name and domain normalisation; match proposals with confidence high/medium/low. High = same `pipedrive_org_id`, then `orbit_client_id`, then domain (`identity.ts:280-300`); trigram name similarity gives medium/low | `norm`, `normalizeDomain`, `domainFromEmail`, `trigram`, `proposeMatches`, `normalizeLinkedinCompany` | both webhooks, seed |
| `resolve_features.ts` | 1033 | Facts + signals + deals + register + engagement → `ProspectFeatures`. Contains rule-9 precedence `SOURCE_RANK` (`:462-466`; unknown source = 7) and `latestFactPerKey` (`:489-509`) | `resolveFeatures:591` (plus row interfaces `FactRow:61` … `ResolveResult:185`) | pb-score |
| `pipedrive_seed.ts` | 1417 | Maps the certified Pipedrive roster pull into seed rows. Hard-codes the tenant's custom-field hash keys (`PipedriveKeys`, `:61-99`), pipeline stage ids (`STAGE`, `:113-129`) and the Client Journey stage groups (`:131-137`) | `PipedriveKeys`, `STAGE`, `CJ_*_STAGES`, `parseBudgetText`, `classifyAgencyType`, … | `scripts/seed.ts` |
| `pipedrive_webhook.ts` | 947 | Parses a Pipedrive Webhooks v2 delivery into deal/account/contact/signal/candidate effects. Organisation handling `:636-701` | `parsePipedriveEvent`, `labelCustomFields`, `isClientJourneyTitle`, `stripHtml`, `toIso`, `primaryEmail` | pb-pipedrive-webhook |
| `fathom_webhook.ts` | 568 | Parses a Fathom delivery into a `pb_calls` row and identity candidates; detects internal-only calls (`INTERNAL_DOMAINS`, `:228`) | `parseFathomWebhook`, `meetingKey`, `markdownToPlain`, `CALL_FIELD_KEYS` | pb-fathom-webhook, seed |
| `webhook_signatures.ts` | 295 | Standard Webhooks HMAC verification and HTTP Basic verification, constant-time compares | `verifyStandardWebhook`, `verifyBasicAuth`, `timingSafeEqual*`, `signStandardWebhook` | both webhooks |
| `notion_seed.ts` | 844 | Notion prospect database → seed rows | `mapNotionProspects`, `parseContactEntry` | seed |
| `orbit_quotes.ts` | 413 | Orbit (the delivery system) quote projects → evidence signals; read only. Hard-codes the delivery app's project URL base (`:62`) | `mapOrbitQuotes`, `signalTypeForLifeCycle` | seed, SQL sweep |
| `written_record.ts` | 437 | A written record's verified claims → `pb_facts` or `pb_fact_candidates`; never overwrites a fact a person entered | `mapPipedriveNotes`, `noteFingerprint`, `sameValue` | pb-notes |
| `record_sources.ts` | 453 | Fathom / Gmail / Pipedrive / website → `WrittenRecord`; the domain attribution that picks one account or none | `attribute`, `attributeAll`, `gmailToRecord`, `fathomToRecord`, `websiteReadToRecord`, `stripQuotedReply`, `isChatter` | pb-notes |
| `notes_sweep.ts` | 771 | Which records are worth a model call; the prompt; the verifier that refuses a claim whose quote is not in the record; per-channel key sets (`keysFor`); cursors. Prompt versions `notes@v4` (`:656`), `site@v1` (`:665`), `meeting@v1` (`:673`) | `planSweep`, `verifyClaims`, `extractionPrompt`, `keysFor`, `promptVersionFor`, `extractorId`, `classifyExtractorFailure`, `compareCursor`, `isPastCursor`, `MIN_NOTE_CHARS` | pb-notes |
| `verify_support.ts` | 344 | The second question: does a stored quote state the value? Model verdict, then a lexicon that can only lower it. Auditor id `support@v1+<model>` (`:342-343`) | `supportPrompt`, `verifySupport`, `batchClaims`, `lexiconCeiling`, `auditorId` | pb-verify |
| `meeting_transcript.ts` | 623 | Sales-meeting reader, step 1: which internal recordings are read; transcript to numbered lines with S1..Sn speakers; the quote guarantee (`quoteInLines`) | `internalOnly`, `selectMeeting`, `groupRecording`, `transcriptLines`, `renderLines`, `MEETING_TITLE_PATTERNS` | pb-notes/meetings.ts |
| `meeting_mentions.ts` | 1315 | Step 2: companies named in the meeting, resolved in code against the roster (whole name resolves; token, domain or prefix only suggests). Our own names are refused (`OWN_NAMES`, `:36`) | `buildRosterIndex`, `resolveMention`, `clusterMentions`, `speechKey` | meetings.ts |
| `meeting_claims.ts` | 952 | Step 3: pass-2 prompts, `verifyMeetingClaims`, `reduceClaims`, `proposalRows` → `pb_meeting_proposals` | `segmentPrompt`, `claimsPrompt`, `proposalRows`, `MODES`, `BATCH_SIZE`, … | meetings.ts |
| `name_tokens.ts` | 119 | Word lists shared by the names guard and the meeting matcher | `GENERIC`, `FIRST_TOKEN_ALLOW`, `MIN_TOKEN` | `scripts/no_prospect_names.ts`, meeting_mentions |

### 3.3 `explain/`

| Module | Purpose | Details |
|---|---|---|
| `generate_method.ts` | Generates `docs/METHOD.md` from a rubric JSON. Deterministic: no clock, no randomness. Every number comes from the rubric | `DEFAULT_RUBRIC_FILE = "rubric.prospect.v0.1.7.json"` (`:34`); `generateMethod(rubric, sourceFile)` (`:89`); CLI `--rubric`, `--out` (`:594`). The usage comment at `:4` still names `v0.1.json` as the default |
| `method_test.ts` | Regenerates and compares byte for byte with the committed `docs/METHOD.md`; checks every number moves with the JSON; checks no person is named | Fails when someone changes the active rubric file without regenerating. `scripts/conformance_test.ts` fails when `DEFAULT_RUBRIC_FILE` and the conformance ledger disagree (`generate_method.ts:34` comment) |

### 3.4 `scripts/`

| File | Kind | What it does |
|---|---|---|
| `test_all.sh` (72) | runner | Finds `*_test.ts` under `core ingest explain scripts supabase/functions` (excluding `_shared/core` and `_shared/ingest`), runs each with Node, then `sync_shared.sh --check` |
| `sync_shared.sh` (67) | build | Copies `core/*.ts`, `ingest/*.ts` (non-test) and `core/rubric.prospect.v0.1.json` into `supabase/functions/_shared/{core,ingest}`; deletes stale copies; `--check` diffs only. Note that it copies the 0.1.0 rubric, not the active one (`sync_shared.sh:10,27`) |
| `build_functions.sh` (49) | build | esbuild bundles five functions to `dist/functions/<fn>/index.js` (pb-verify is not in its list). Externals: `jsr:`, `npm:`, `https:`, `node:`. A fallback deploy payload for the MCP |
| `reconcile.ts` (415) | ops check | DECLARED vs RUNNING. Reads the live state through `pb_reconcile_latest()` then `pb_reconcile_state()` (anon definer RPCs), with credentials taken from `web/index.html` constants (`:338-405`). Fails when the active rubric, applied migrations, source liveness or the rule-9 precedence disagree with the repo. `--state f.json` runs offline; `--as-of`; `--dump` writes `reconcile-state.json` into the repo root, which is not gitignored (`:378-381`) |
| `reconcile_test.ts` | test | Drives `reconcile.ts` over saved states |
| `conformance_test.ts` (306) | test | Runs the fenced JSON ledger in `docs/RESEARCH-CONFORMANCE.md`: automatic claims are checked against code; manual claims expire after 45 days (section 1.3) |
| `contract_test.ts` (124) | test | `web/CONTRACT.json` vs the four pages: every declared section exists, in order where `ordered`, and no undeclared section heading appears |
| `board_page_test.ts` (360) | test | Structural checks on `web/board.html`: reads only `pb_board()`/`pb_dossier()`/`pb_lift()`/anon-readable objects, never sorts, publishable key only, prints UNVALIDATED and anticipated, the §70 sales-stage chip is display-only. Its header (`:9`) still says the page reads `pb_prospect_board`; the checks themselves test `rpc("pb_board")` (`:38`) |
| `page_pure_test.ts` (1404) | test | Slices the `@pure-start`…`@pure-end` block out of `web/index.html` and runs it in an empty `vm` context; mirrors of meeting-review helpers pinned against `ingest/meeting_*.ts` |
| `docs_consistency_test.ts` (213) | test | No duplicate DECISIONS section numbers; counts in CLAUDE.md that can be generated must match |
| `source_coverage_test.ts` (172) | test | Every field a source type declares (e.g. `PipedriveOrg`) is either read or listed as deliberately skipped |
| `meeting_contract_test.ts` (863) | test | The sales-meeting reader's four layers (migration, ingest core, pb-notes orchestration, review screen) agree on every column, check-constraint value, RPC argument and result key |
| `meeting_privacy_static_test.ts` (429) | test | Pins, in text, the filters that keep meeting content behind sign-in, read from the newest migration defining each object |
| `meeting_privacy_check.sql` (1275) | ops harness | Run by an operator inside `begin … rollback` through `execute_sql` after the meeting migration |
| `no_prospect_names.ts` (179) | guard | Rule 2 made mechanical. Takes the live roster as a file (from SQL, outside the repo) and scans tracked files for whole names and distinctive first tokens. Exit 0 clean, 1 found, 2 no roster given |
| `no_prospect_names_test.ts` | test | Pins both match shapes with synthetic names; needs no roster |
| `seed.ts` (1361) | generator | One-time seed composer: four intake exports → numbered SQL files (≤150 KB each, one transaction each) applied by hand through `execute_sql`. `--only-orgs` admits named organisations later. Writes files only, never the database. See `scripts/seed_README.md` |
| `seed_scope_test.ts` | test | Drives `seed.ts --only-orgs` as a subprocess over synthetic inputs |

### 3.5 `supabase/functions/_shared/`

| File | Lines | Purpose | Exports (line) |
|---|---|---|---|
| `auth.ts` | 42 | Bearer check (constant time) and Vault secret read through the `pb_secret` RPC; an unset secret refuses everything | `SECRET_NOT_CONFIGURED:22`, `bearerOk:25`, `getSecret:36` |
| `db.ts` | 108 | Service-role client and batch/paging helpers. `selectIn` and `selectAll` page past PostgREST's 1000-row cap (`:54-100`) | `serviceClient:14`, `upsertBatches:27`, `insertBatches:38`, `selectIn:71`, `selectAll:100` |
| `log.ts` | 88 | `pb_runs` bookkeeping | `RUN_KINDS:14`, `runStatus:25`, `startRun:30`, `closeAbandonedRuns:50`, `finishRun:71` |
| `helpers.ts` | 269 | JSON responses, bearer parsing, 1 MB body cap, safe JSON parse, paging helper, dates | `json:40`, `MAX_WEBHOOK_BODY_BYTES:109`, `readBodyCapped:142`, `safeJsonParse:178`, `collectPages:226`, `errorMessage:254`, `DbLike:17` (typed `any`) |
| `rubric.ts` | 133 | Loads the active (or named) rubric row; the signal catalog | `loadRubric:28` (newest `created_at` among `status='active'`), `catalogEntry:66`, `fillSignalFromCatalog:97` |
| `score_pure.ts` | 371 | pb-score's pure parts: read rows, potential snapshots, listing patches, preview diff, answer | `buildReadRow:50`, `buildSnapshotRow:94`, `listingUpdates:176`, `scoreAnswer:227`, `rankDiff:298`, `diffEntry:324`, `tallyScorecards:357` |
| `sync_pure.ts` | 392 | pb-sync body validation and per-pack row preparation | `validateSyncBody:119`, `prepareAccounts:204` … `prepareCandidates:376`, `COLUMNS:32`, `PACKS:68` |
| `webhook_pure.ts` | 258 | Inbox rows (whole body vs digest), Pipedrive field map, account attach/create rows, deal merge | `inboxRow:89`, `parseFieldMap:150`, `accountAttachPatch:171`, `accountCreateRow:183`, `classifyCreateConflict:208`, `dealAccountsMap:250` |
| `core/`, `ingest/` | | Byte copies written by `scripts/sync_shared.sh`; never edit by hand. 22 files | |
| `helpers_test.ts`, `score_pure_test.ts` | | Cover helpers, rubric catalog, auth, log, sync_pure, score_pure, webhook_pure | |

### 3.6 Edge functions (summary; full contracts in section 6)

| Function | Lines | Role |
|---|---|---|
| `pb-sync/index.ts` | 253 | Bearer-token bulk ingest of "packs" (accounts, contacts, facts, signals, deals, calls, identity candidates, rubric) |
| `pb-score/index.ts` | 307 | Scores every live account under the active rubric and writes `pb_reads`; preview mode for a draft rubric |
| `pb-notes/index.ts` | 877 | Nightly sweep of written records (Pipedrive notes, Fathom call summaries, email, websites) into facts and fact candidates |
| `pb-notes/extractor.ts` | 192 | The one Anthropic Messages API call both pb-notes paths make: request, refusal classification, JSON salvage, usage |
| `pb-notes/meetings.ts` | 1049 | Sales-meeting reader orchestration (register, lease, pass 1, resolve, pass 2, write proposals) |
| `pb-notes/meetings_pure.ts` | 828 | Every non-I/O branch of the meeting reader (budget, lease, ceiling stops, counts) |
| `pb-verify/index.ts` | 227 | Asks a model whether each stored quote states its value; writes `pb_fact_candidates.support` |
| `pb-fathom-webhook/index.ts` | 186 | Fathom deliveries → inbox → `pb_calls` |
| `pb-pipedrive-webhook/index.ts` | 298 | Pipedrive deliveries → inbox → deals, accounts, contacts, signals, candidates |

---

## 4. End-to-end data flow

### 4.1 Diagram

```
 SOURCES (outside the repo)                 INGEST (edge functions / SQL)                 BOOK (Postgres, pb_*)
 ───────────────────────────                ─────────────────────────────                 ─────────────────────
 Pipedrive (CRM) ──webhook v2, Basic──────▶ pb-pipedrive-webhook ───────────────────────▶ pb_webhook_inbox (always)
                                                  │ parsePipedriveEvent                     pb_deals, pb_accounts,
                                                  └────────────────────────────────────────▶ pb_contacts, pb_signals,
                                                                                            pb_identity_candidates
 Pipedrive Client Journey pipeline ──pg_net crawl, SQL only (pb-roster-*)───────────────▶ pb_roster_cards, pb_roster_drift,
                                                                                            pb_outreach_guard (SQL, §70)
 Fathom (calls) ──Standard Webhooks HMAC──▶ pb-fathom-webhook ─────────────────────────▶ pb_webhook_inbox (whole body)
                                                  └─ external calls ───────────────────────▶ pb_calls, pb_identity_candidates
 Seed exports (Pipedrive, Notion, Orbit, Fathom) ─▶ scripts/seed.ts → SQL files ─(operator, execute_sql)─▶ pb_* rows
 Any bulk pack ─────────────bearer─────────▶ pb-sync ──────────────────────────────────▶ accounts/contacts/facts/signals/
                                                                                            deals/calls/candidates/rubric
 Pipedrive notes API ─┐
 pb_calls summaries ──┤                      pb-notes (nightly, 10 runs)                    pb_facts (quote-backed, high)
 Gmail (unconfigured) ┼─▶ attribute ─▶ plan ─▶ model call ─▶ verifyClaims ─▶ decide ────▶ pb_fact_candidates (the rest)
 pb_website_reads ────┘                      (extractor.ts → Anthropic API)                 pb_source_watermarks, pb_runs
 pb_webhook_inbox (internal recordings) ─▶ pb-notes {sources:["sales_meeting"]} ─────────▶ pb_meetings, pb_meeting_proposals
                                                                                            (a person decides each card via
                                                                                             pb_decide_meeting_card)
 pb_fact_candidates (support is null) ──▶ pb-verify ─▶ model + lexicon ─────────────────▶ pb_fact_candidates.support
 pb_fact_candidate_lanes ───────────────▶ pb_autoconfirm_facts() (SQL, cron 06:00) ──────▶ pb_facts (entered_by auto:<lane>)

                       pb_current_facts ┐
 pb_signals (unexpired), pb_deals ─────┼─▶ pb-score ─ resolveFeatures ─▶ grade() ──────▶ pb_reads (append-only),
 pb_register (overrides), pb_engagement┘   (cron 06:15)                                     pb_potential_snapshots,
                                                                                            pb_accounts listing columns, pb_runs
 pb_reads → pb_current_reads → pb_prospect_board → pb_board() (definer) ──▶ web/board.html, dashboard.html (anon)
                                                   pb_dossier(uuid)       ──▶ board.html dossier view (anon)
 signed-in person (owner/rater) ──▶ web/index.html, board.html ──▶ pb_facts, pb_signals, pb_register, RPCs (RLS-checked)
```

### 4.2 The nightly order (database-side; the schedule lives in migrations, not in this code)

Per CLAUDE.md "Supabase" and the cron migrations: `pb-roster-begin` 05:00, `pb-roster-step` every minute
05:01-05:10, `pb-roster-report` 05:12, `pb-nightly-attribution` 05:13, `pb-roster-guard` 05:14,
`pb-nightly-notes` ten runs 05:15-05:42, `pb-autoconfirm` 06:00, `pb-nightly-events` 06:05,
`pb-nightly-score` 06:15, `pb-nightly-watchdog` 07:00, `pb-monthly-lift` 07:30 on the 1st. Two jobs
are pending their migrations: `pb-meetings` (every 3 min outside 05:00-06:59) and
`pb-reconcile-snapshot`. The order matters: roster first, then notes, then autoconfirm, then score,
so a change made overnight shows in the same morning's read.

### 4.3 Invariants of the flow

- A machine never writes a read by hand: `pb_reads` is written by pb-score only (CLAUDE.md rule 6).
- Prose becomes a fact only with a verbatim quote that is actually in the record, rated high and
  observed, and not contradicting a person (`ingest/notes_sweep.ts` `verifyClaims`; `ingest/written_record.ts`).
- Meeting content never becomes a fact or candidate automatically; it waits in `pb_meeting_proposals`.
- Overrides and removals are `pb_register` rows written by a signed-in owner, never by code.

---

## 5. Engine contract

### 5.1 Signature

```ts
grade(features: ProspectFeatures, rubric: Rubric, options?: GradeOptions): ProspectScorecard   // core/engine.ts:986
```

Deterministic and pure. `GradeOptions` (`core/prospect_types.ts:344-362`): `override`,
`confidence_override`, and `rubric_fingerprint` (an optimisation: pb-score computes the fingerprint once
per run, because hashing the whole rubric per call cost about a third of the function's CPU ceiling;
anything other than eight lower-case hex characters is ignored).

### 5.2 Input: `ProspectFeatures` (`core/prospect_types.ts:165-314`)

One flat object per account, produced by `resolveFeatures` (`ingest/resolve_features.ts:591`). Groups:

- Identity: `account_id`, `name`, `as_of`, `relationship_type` (`agency`/`direct`), `roster_source`,
  `roster_certified`, `lineage`.
- Fit inputs: `icp_class` and its evidence label, `is_agency`, `agency_type`, `headcount` (+ label),
  revenue band, white-label signal, service shape, the July adjustment inputs (referral, vertical,
  recurring revenue share), and the seven 0.2.x criteria inputs (sells build work, capacity gap, etc.).
- Qualification facts (Dimension A): money, authority, specification, timing, each with a fact state
  (`present`/`absent`/`unknown`) and evidence label (`evidence`/`inferred`/`unknown`).
- Potential inputs: wallet and headroom figures, deal size estimate, hourly-rate acceptance.
- Signals: `SignalInput[]` (`:109`): type, observed time, weight, lifespan, decays, expiry.
- Deals: `DealInput[]` (`:123`): stage, close date and its pushes, next meeting, last activity.
- Engagement: `engagement_state` (`engaged`/`responsive`/`pursued`/`fading`/`dormant`/`unknown`) and
  `days_since_engaged` (from `pb_engagement`).
- `prior_grades: PriorGrade[]` (`:155`).

Every field is nullable. Null means unknown, and unknown is never evidence (CLAUDE.md rule 5): a null
input never fires a gate, adjustment or warning (`core/classify.ts:184-208`: a clause on a null field
is false except `== null` / `!= null`).

### 5.3 Output: `ProspectScorecard` (`core/prospect_types.ts:520-575`)

| Field | Meaning |
|---|---|
| `account_id`, `name`, `rubric_version`, `rubric_fingerprint`, `as_of` | identity of the read |
| `anticipated: true` | always true; the word prints beside every tier (PRO-1r) |
| `validation` | `UNVALIDATED` or `VALIDATED`, read from `rubric.validation.status` (`engine.ts:992`) |
| `status` | `Parked` (a gate in park mode fired) > `Unclassified` (no base tier) > `Overridden` (a valid override applied) > `Ranked` (`engine.ts:1299-1304`) |
| `gates` | `GateResult[]`, one per rubric gate |
| `fit` | `FitRead` (`:395`): ICP class, base tier and its source (`icp` or `criteria`), criteria traces, adjustments fired with basis, computed tier, confidence |
| `qualification` | `QualificationRead` (`:417`): label and `present_count` of the four Dimension A facts |
| `potential` | `PotentialRead` (`:424`): ceiling (`Project`/`Embedded`/`Partner`), year-1 band, confidence, whether the ceiling was assumed |
| `signals` | `SignalsRead` (`:462`): decayed signals, urgency (`Super Hot`/`Hot`/`Warm`/`Cold`), tasks |
| `deal_health` | `DealHealthRead[]` (`:513`), one per open deal |
| `override` | the applied override or null; refused overrides appear in the trace |
| `confidence_grade`, `computed_confidence_grade`, `confidence_grade_reason`, `confidence_override` | the A-F letter, null when the rubric has no `confidence_grade` block |
| `effective_tier` | the override's tier if applied, else the computed tier; null when withheld by `min_facts_to_publish_tier` (`engine.ts:1308-1314`) |
| `cell` | `"<tier> × <ceiling>"` or null (`engine.ts:1315`) |
| `readiness`, `chase_cell` | 0.1.7+ only: readiness band (`ready`/`stirring`/`cold`) and chase cell with its play, owner role and SLA (`engine.ts:1321-1331`) |
| `chase_rank_key`, `chase_rank_terms` | the sort key (ascending, best first) and the name of each element (`engine.ts:1333-1362`) |
| `flags` | sorted strings; every flag-rule flag must be in `flags.vocabulary` (`engine.ts:175-187`) |
| `reason` | one sentence (`core/reason.ts:69`) |
| `trace` | `{tier_reasoning, notes[]}`: every fired rule with its basis (`ruled` / `unruled_default` / `reasoned`) |

No composite number exists anywhere in the output. The order is the job (PRO-0): the page sorts by
`chase_rank_key` as returned.

### 5.4 The four reads and deal health

1. **Fit (Dimension B).** Under 0.1.x the base tier comes from the ICP class through
   `dimension_b.base_tier_from_icp`. Under 0.2.1 it comes from seven criteria
   (`dimension_b.base_tier_from_fit`). Then `dimension_b.adjustments.rules` fire (net caps
   `net_cap_up`/`net_cap_down`; agency-only rules excluded for direct rows), then the platinum rule
   (`engine.ts:1073`) and `flag_rules` (`engine.ts:167-198`).
2. **Qualification (Dimension A).** Counts present facts among money, authority, specification and
   timing (`engine.ts:375-410`). `min_facts_to_publish_tier` is 0 today (an open ruling), so no tier
   is withheld.
3. **Potential.** Ceiling and year-1 band from wallet, headroom and revenue band (`engine.ts:486-711`).
   Under 0.1.7 an assumed ceiling prints at Low confidence.
4. **Signals.** Each signal decays by its catalog weight and lifespan (`core/decay.ts:41-108`); urgency
   comes from the decayed total and rubric bands (`decay.ts:129`); tasks are routed (`decay.ts:179`).
5. **Deal health.** Per open deal, rule-driven (stalled, close date pushed, no next meeting),
   `dealHealth()` at `engine.ts:804`. It never moves the tier.

### 5.5 Override handling (`engine.ts:1139-1205`)

- The contract is read from `rubric.override` strictly: lane, `reason_code_required`,
  `written_reason_required`, `reason_codes`, `expiry_default_days`, `expires_soon_days`, and
  `max_tiers_moved`.
- `max_tiers_moved`: a number caps the move; explicit `null` means no cap (0.1.6+); an absent key is a
  `RubricError` (no silent "uncapped").
- An override with a missing reason code, written reason or a lapsed expiry is refused and the refusal
  is in the trace. A move of more than one tier adds the flag `Override moved more than one tier`.
- `ConfidenceOverride` follows the same discipline for the A-F letter (`engine.ts:1206-1288`).
- Stale comment: `core/prospect_types.ts:315` still says "One tier max (July, ruled)", which rubric
  0.1.6 retired.

### 5.6 Flags

Two sources: rubric `dimension_b.flag_rules` (validated against `flags.vocabulary`,
`engine.ts:175-187`) and literals in code (`engine.ts:1365-1377`: `UNVALIDATED (PRO-8)`,
`Direct-to-client`, `Roster source uncertified`, `Lapsed client`, `Headcount unknown`, `Prior grade
differs`; `Conversation only` at `:1313`). All seven literals are present in 0.1.7's 22-entry vocabulary
(checked), but the code does not validate its own literals against the vocabulary, so a rubric that
renames one would not fail.

### 5.7 The `when` mini-language (`core/classify.ts:146-232`)

Clauses `<path> <op> <value>` joined by `AND`; ops `== != >= <= > < in`; values `true`, `false`,
`null`, numbers, bare words, `[a, b]` lists; parentheses are stripped, not parsed. `OR` is handled
only by `evalWhenOr` (`engine.ts:869-872`), which splits on `" OR "` first and is used by the readiness
ladder and chase cells. Hazards for rubric authors:

- A clause that does not match the regex (typo in an operator, extra spaces in a path) evaluates
  **false** silently (`classify.ts:185-186`). A misspelt path resolves to undefined and also evaluates
  false. Neither throws, so a broken rule looks like a rule that did not fire.
- `OR` inside gates, adjustments or flag rules (which use `evalWhen`, AND-only) is compared as part
  of a literal value and is silently false.
- `a AND (b OR c)` in the ladder is split on `OR` before parentheses are stripped, so it evaluates as
  `(a AND b) OR c`.

### 5.8 Chase rank key (`engine.ts:1333-1362`)

Terms come from `rubric.chase_rank_key.order`. Absent → the legacy five-term key. Supported terms:
`cell` (chase cell rank), `readiness`, `tier` (negated index), `facts_present`, `urgency`,
`engagement_recency` (days; 100000 when none), `year1_band`, `name`. Any other term is a
`RubricError`. 0.1.7's order is `cell, tier, facts_present, urgency, engagement_recency, year1_band,
name`. Sorting is ascending, element by element; the SQL board reads this array out of the scorecard
rather than restating the order (`pb_key_num`, `pb_key_last_text` in migration `20260918100000`).

### 5.9 Rubric files

All eleven files carry `"status": "DRAFT"` inside the JSON. Which version is active is decided only
by `pb_rubric_versions.status` in the database; the repo's claim of which file is active is pinned by
`explain/generate_method.ts:34` and the conformance ledger.

| File | `version` | Role (per CLAUDE.md and the ledger; DB is authoritative) |
|---|---|---|
| `rubric.prospect.v0.1.json` | 0.1.0 | retired; the base of 25 golden fixtures; also the copy shipped to `_shared/core/` |
| `rubric.prospect.v0.1.1.json` | 0.1.1 | file only, no DB row |
| `rubric.prospect.v0.1.2.json` | 0.1.2 | registered draft, never read |
| `rubric.prospect.v0.1.3.json` | 0.1.3 | retired, recovered from the DB |
| `rubric.prospect.v0.1.4.json` | 0.1.4 | retired |
| `rubric.prospect.v0.1.5.json` | 0.1.5 | retired (added `dimension_b.flag_rules`) |
| `rubric.prospect.v0.1.6.json` | 0.1.6 | retired (override cap removed) |
| `rubric.prospect.v0.1.7.json` | 0.1.7 | **ACTIVE**, fingerprint `dec7d291` (pinned at `core/engine_test.ts:102`) |
| `rubric.prospect.v0.2.json` | 0.2.0 | registered draft |
| `rubric.prospect.v0.2.1.json` | 0.2.1 | **registered draft, held**, fingerprint `101ee7c1` (`engine_test.ts:103`) |
| `rubric.prospect.v0.3.json` | 0.3.0 | file only, no DB row |

**0.1.7 vs 0.2.1** (structural diff of the JSON): identical except `version`, `still_open`, the note
keys, and `dimension_b`.
- 0.1.7 `dimension_b`: `icp, ruling, confidence, adjustments, platinum_rule, base_tier_from_icp,
  flag_rules`. Two adjustment rules are evaluated (`ADJ-WL`, `ADJ-REF`); twelve are parked under
  `adjustments.parked_rules` (`core/engine_test.ts:1013`).
- 0.2.1 `dimension_b`: `base_tier_from_icp` is renamed `base_tier_from_icp_retired`, and
  `base_tier_from_fit` is added: seven criteria (`sells_build_work` boolean, `build_capacity_gap`
  boolean, `size_band_fit` range, `client_budget_size` equals, `recurring_work_shape` boolean,
  `is_agency` boolean, `white_label_signal` in), bands `≥5 yes → Gold`, `≥3 → Silver`, `≥0 → Bronze`,
  and `unclassified_when_answered_below: 3`. A fallback "no" counts as unknown. The ICP label becomes
  descriptive. Effect per CLAUDE.md: 587 of 830 accounts would be Unclassified today.
- Both carry the same `chase` block (`readiness` ladder, `potential_bands`, 5 `cells` + `unranked_cell`)
  and the same `chase_rank_key.order`.
- `validation.rerun_on` is `2026-12-15` in 0.1.7 (`engine_test.ts:1021`). Nothing in code acts on it;
  it is printed in `docs/METHOD.md` only (`explain/generate_method.ts:150`).

### 5.10 Required vs optional rubric keys

Required (read with `req*`; absence throws `RubricError` naming the path): `version`,
`validation.status`, `vocabulary.*`, `gates.items`/`evaluation_order`, `dimension_b.icp`,
`dimension_b.adjustments.*` (rules, caps), `dimension_b.platinum_rule`, `dimension_b.confidence`, either
`base_tier_from_icp` or `base_tier_from_fit`, `dimension_a.min_facts_to_publish_tier` and the fact
lists, `potential.*` bands including `potential.year1_bands`, `signals` catalog and urgency bands,
`deal_health` rules, `override.*` including `max_tiers_moved` (number or explicit null),
`flags.vocabulary`, `reason_sentence`.

Optional (presence changes behaviour; absence is a defined fallback, never a default threshold):
`chase` (readiness and cells; null reads under older rubrics), `chase_rank_key.order` (legacy
five-term key), `dimension_b.flag_rules` (0.1.5+), `dimension_b.adjustments.parked_rules`,
`confidence_grade` (null letter), `validation.rerun_on`. The engine header still says "Every
threshold lives in rubric.prospect.v0.1.json" (`core/engine.ts:12`), which is no longer true.

---

## 6. Edge function API contracts

Common to all six: `Deno.serve`, deployed with `verify_jwt = false` (the deploy command passes
`--no-verify-jwt`, `.github/workflows/ci.yml:102`), service-role client from `_shared/db.ts:14`,
secrets read from Vault through the `pb_secret` RPC (`_shared/auth.ts:36`), JSON responses
(`_shared/helpers.ts:40`).

### 6.1 pb-sync

| Item | Contract |
|---|---|
| Method / path | `POST /functions/v1/pb-sync` |
| Auth | `Authorization: Bearer <PB_SYNC_TOKEN>`; 503 when the secret is unset, 401 on mismatch |
| Body | `{run: {kind, source, triggered_by}, accounts?, contacts?, facts?, signals?, deals?, calls?, identity_candidates?, rubric?: {version, spec, activate?}}` (`pb-sync/index.ts:1-30`, `_shared/sync_pure.ts:100-165`) |
| Writes, in order, batches of 200 | `pb_accounts` upsert on `key`; `pb_contacts` insert; `pb_facts` insert (append-only, `entered_by` defaults to `system:<run.source>`); `pb_signals` insert (type must be in the rubric catalog, else 400; weight/lifespan filled from the catalog); `pb_deals` upsert on `pipedrive_deal_id`; `pb_calls` upsert on `fathom_recording_id`; `pb_identity_candidates` insert; `pb_rubric_versions` upsert |
| Rows referencing `account_key` | resolved after the accounts pack; unplaceable rows are refused and listed in `errors` |
| Response | `{ok, run_id, wrote, errors, notes}` and a `pb_runs` row |
| Rubric activation | `upsertRubric` (`pb-sync/index.ts:52-85`): upsert the row with `status: active`, then a second statement retires every other active row. Not atomic; no single-active constraint exists in the repo's migrations (`20260909120000_prospect_book_schema.sql:228-237`); `loadRubric` picks the newest `created_at` among active rows (`_shared/rubric.ts:28-41`). It also bypasses the preview-before-activate rule, and re-posting an existing version silently replaces that version's spec. `spec_sha256` is over `JSON.stringify(spec)` as sent, not canonical JSON |
| Model calls | none |

### 6.2 pb-score

| Item | Contract |
|---|---|
| Method / path | `POST /functions/v1/pb-score[?account=<uuid>][&rubric=<version>&preview=1]` |
| Auth | Bearer `PB_SYNC_TOKEN` (read inside `try`, `pb-score/index.ts:77`) |
| Body | optional `{triggered_by?, as_of?}`; `as_of` replays a date; otherwise the handler's clock |
| Reads | active `pb_rubric_versions` row (or `?rubric=`; 503 if none, `:112`); `pb_accounts` with `book in (prospect, parked)`; `pb_current_facts`; unexpired `pb_signals`; open non-Client-Journey `pb_deals`; `pb_register` overrides; `pb_engagement`; `pb_current_reads` (for listing and preview diff) |
| Per account | `resolveFeatures` → `grade` with the fingerprint computed once; a per-account error is collected and the run continues |
| Writes (not preview) | `pb_reads` insert (`scorecard_sha256` over `JSON.stringify(scorecard)`); `pb_potential_snapshots` upsert (one per ranked account per day per estimator); `pb_accounts` listing columns (`status`, `effective_tier`, `cell`) only where changed, one call per patch (`_shared/score_pure.ts:176`); `pb_runs` with counts `{scored, parked, unclassified, overridden, ranked, errors, snapshots, listing_updated}` |
| Preview (`preview=1`) | writes nothing, not even a run row; returns `{diff: [{account_id, name, from_tier, to_tier, from_status, to_status, from_rank, to_rank, order_changed}], counts, changed, reordered}`. A non-active rubric can only be scored with `preview=1` |
| Failure | `scoreAnswer` (`score_pure.ts:227`): 500 if the run row could not be finished, rather than `ok: true` over a row left `running` |
| Budget | Edge CPU ceiling; v15 optimisations (fingerprint once, listing patched only on change) exist because the grid engine was killed by the CPU ceiling on 11 of 18 nights (`prospect_types.ts:350-356` comment) |
| Model calls | none |

### 6.3 pb-notes (sweep)

| Item | Contract |
|---|---|
| Method / path | `POST /functions/v1/pb-notes`; non-POST → 405 (`pb-notes/index.ts:463`) |
| Auth | Bearer `PB_SYNC_TOKEN` (`:466-468`). The `getSecret` call is not inside `try`: a Vault/gateway failure there throws out of the handler with no `pb_runs` row |
| Body | `{as_of?, max_notes?, since?, dry_run?, sources?, model?, budget_ms?, concurrency? (default 3, max 6)}` (`:100-120`). `sources: ["sales_meeting"]` alone routes to the meeting reader; `sales_meeting` beside any other source is 400 (`meetings_pure.ts:57`) |
| Channels | `pipedrive_note` (needs `PB_PIPEDRIVE_API_TOKEN`; pulls `/v1/notes` with the token in the query string, `:157`), `fathom_call` (reads `pb_calls`, no credential), `email` (needs `PB_GMAIL_REFRESH_TOKEN` + client id/secret; not configured per CLAUDE.md), `website` (reads `pb_website_reads` for accounts with no live `pb_account_reads` row, `:291`). A channel without its credential is skipped and noted. The header comment still says "THREE CHANNELS" (`:11`) |
| Secrets | `PB_SYNC_TOKEN`, `PB_ANTHROPIC_API_KEY` (`:490`; 503 without it), `PB_EXTRACTOR_MODEL` (optional, default `claude-sonnet-5`, `:95`; body `model` overrides per run), `PB_PIPEDRIVE_API_TOKEN`, `PB_GMAIL_*` (`:550-554`) |
| Per channel | watermark from `pb_source_watermarks` (time + id cursor) → pull newest first until past it (Pipedrive: 100 per page, max 40 pages, `:96-98`) → attribute (`record_sources.attributeAll`) → plan (`planSweep`, minimum prose length per source) → one model call per record → `verifyClaims` (whitelisted key, quote must be in the record, judgement vs observation) → decide (`mapPipedriveNotes`) → write |
| Writes | `pb_facts` (quote-backed, high, observed, no conflict with a person), `pb_fact_candidates` (everything else; fingerprint dedupes), `pb_source_watermarks`, `pb_runs` |
| Prompt versions | `notes@v4`, `site@v1` (`ingest/notes_sweep.ts:656,665`); the extractor id embeds the version and model so a prompt change re-reads deliberately |
| Model call | `extractor.ts`: raw `fetch` to `https://api.anthropic.com/v1/messages`, `anthropic-version: 2023-06-01` (`:162`), `max_tokens: 16000` (`:170`, because thinking counts inside it), no `temperature` (`:171`); refusal → `ExtractorApiError`, which halts the run; caller-supplied `AbortSignal` for deadlines (`:153`) |
| Failure | API refusal halts the run (status `failed` or `partial`) instead of burning the queue; `closeAbandonedRuns` closes runs left `running` by a killed instance |

### 6.4 pb-notes (sales-meeting reader, `meetings.ts`)

| Item | Contract |
|---|---|
| Body | `{sources: ["sales_meeting"], recording_id?, reread?, register_only?, dry_run?, budget_ms? (110000), concurrency? (≤6), model?, as_of?}` (`meetings.ts:4-7`; keys `meetings_pure.ts:90`) |
| Steps | register inbox rows past the `(received_at, id)` cursor → claim the oldest waiting meeting under an atomic lease → pass 1 (companies discussed, windows of ~40k characters) → resolve names in code against the roster → pass 2 (four agencies per call, each seeing only its own lines, up to six calls at once) → write proposals (upsert on fingerprint) → `pb_meeting_supersede` → close (`meetings.ts:13-38`) |
| Budget | `DEFAULT_BUDGET_MS = 110000`, `LEASE_MS = 150000`, `WRITE_MARGIN_MS = 30000`, `MAX_BUDGET_MS = 120000`, call deadline = start + 120 s (`meetings_pure.ts:66-322`); `MAX_CEILING_STOPS = 3` sets a meeting aside after three runs that settle nothing (`:618`) |
| Writes | only `pb_meetings`, `pb_meeting_proposals`, the `sales_meeting` watermark, `pb_runs` (`meetings.ts:38-40`; a test asserts it never writes facts, register, candidates, calls, signals or contact events, `meetings_pure_test.ts:860`) |
| Stores | no transcript outside the inbox except quoted lines on a proposal; run notes carry ids and counts only |
| Prompt version | `meeting@v1` (`notes_sweep.ts:673`) |

### 6.5 pb-verify

| Item | Contract |
|---|---|
| Method / path | `POST /functions/v1/pb-verify` |
| Auth | Bearer `PB_SYNC_TOKEN` (`pb-verify/index.ts:102`, not inside `try`) |
| Body | `{limit?, source?, dry_run?, model?}` |
| Reads | `pb_fact_candidates` where `support is null` only (never revises a verdict) |
| Writes | five columns of `pb_fact_candidates` (the `support` verdict and its audit fields), `pb_runs` (kind `ingest`, source `verify_support`, `:120`) |
| Model call | its own copy of the Messages API call (`auditBatch`, `:52-70`), same headers and `max_tokens`, default model `claude-sonnet-5` (`:49`) or `PB_EXTRACTOR_MODEL`; batches of at most 25 claims; auditor id `support@v1+<model>`. No `AbortSignal` or timeout: a hung call can outlive the gateway's limit and leave the run row `running` (this function does not call `closeAbandonedRuns`) |
| Safety | the lexicon in `verify_support.ts` may only lower the model's verdict; an unreadable reply leaves the row untouched |
| Bundling | not in `scripts/build_functions.sh`; deployable only by the pinned-commit entrypoint |

### 6.6 pb-fathom-webhook

| Item | Contract |
|---|---|
| Methods | `GET` → `{ok: true, service}`; `POST` → delivery |
| Auth | Standard Webhooks HMAC (`webhook-id`, `webhook-timestamp`, `webhook-signature`) against `PB_FATHOM_WEBHOOK_SECRET` (`whsec_…`) |
| Order | body cap 1 MB (413) → raw text → verify → **always** insert `pb_webhook_inbox` (whole body when verified or secret unset; digest only when verification failed) → if verified, `parseFathomWebhook` with known accounts → external call: upsert `pb_calls` on `fathom_recording_id` and insert identity candidates; internal-only calls are skipped and counted → mark inbox processed → `pb_runs` (kind `webhook`, source `fathom`) (`pb-fathom-webhook/index.ts:1-40`) |
| Status codes | 200 normally (including unverified, to stop retries); 413 over cap; 500 when the inbox insert fails or the secret cannot be read |
| Known accounts | `db.from("pb_accounts").select(KNOWN_COLS)` unpaged (`:142`): capped at 1000 rows by PostgREST (section 10, issue 2) |

### 6.7 pb-pipedrive-webhook

| Item | Contract |
|---|---|
| Methods | `GET` reachability; `POST` Webhooks v2 `{meta, data, previous}` |
| Auth | HTTP Basic against `PB_PIPEDRIVE_WEBHOOK_BASIC` (`user:pass`) |
| Status codes | 200 verified, or no Authorization header, or secret unset; 401 when a header is present and wrong (so it shows in Pipedrive's webhook log); 413; 500 on inbox failure or unreadable secret (`pb-pipedrive-webhook/index.ts:20-31`) |
| Reads | `PB_PIPEDRIVE_FIELD_MAP` (Vault JSON snapshot of custom fields), active rubric (signal weights), `pb_accounts` (`:168`, unpaged), `pb_deals` (`:172`, unpaged) |
| Writes | `pb_webhook_inbox`; `pb_deals` upsert on `pipedrive_deal_id` (close-date pushes appended); `pb_accounts` attach (patch) or create (insert, uncertified, §70) or review (nothing); `pb_contacts` update/insert; `pb_signals` insert; `pb_identity_candidates` insert; `pb_runs` |
| Organisation events | `ingest/pipedrive_webhook.ts:636-701`. Delete is ignored (accounts are never deleted by a webhook). A high-confidence match → `attach` with `roster_certified: true` (`:680`); resemblance → `review`, uncertified (`:691`); new → `create`, uncertified (`:700`). See section 10, issue 1 |
| Stale comment | "Cannot be exercised live until the Pipedrive token is fixed" (`:41`); the token has been set since 12 Sep 2026 per CLAUDE.md |

### 6.8 `pb_runs` bookkeeping

`startRun(db, kind, source, triggered_by)` inserts a `running` row; `finishRun` sets status, counts and
notes; `runStatus(written, errors)` decides `success`/`partial`/`failed`; `closeAbandonedRuns` closes
stale `running` rows (`_shared/log.ts:14-88`). The database watchdog (`pb-nightly-watchdog`, 07:00)
writes a `failed` row for a nightly job that left none, because a failure before `startRun` (for
example in `getSecret`) leaves no row at all.

---

## 7. Web surfaces

All four pages are single self-contained HTML files with inline script, no build step. All four
hard-code the project URL and the **publishable** key (`board.html:501-502`, `dashboard.html:175-176`,
`method.html:156-157`, `index.html:297-298`). The publishable key is designed to ship to browsers;
everything it can reach is decided by RLS and grants. Hosting: GitHub Pages from `web/`
(`.github/workflows/deploy-pages.yml`); HTML cannot be served from `*.supabase.co` (`web/README.md`).

### 7.1 `board.html`: the working surface (public)

- **Shows**: the prospect board grouped by chase cell, each row with anticipated tier, confidence,
  readiness, ceiling, flags, the live Pipedrive sales-stage chip (§70), and a dossier view per account
  (27 ordered sections per `web/CONTRACT.json`).
- **Reads (anon)**: `rpc("pb_board")` (`:938`), `rpc("pb_lift")` (`:942`, failure tolerated),
  `pb_removal_reasons` table (`:947`), `rpc("pb_dossier", {p_account_id})` (`:1104`). No table outside
  `anon`'s grant is read.
- **Auth**: optional. Magic-link sign-in written against GoTrue REST with plain `fetch` (`:540-720`;
  no CDN, no library). The session is stored under `localStorage["pb-sess"]` (`:563-576`), and the
  page will adopt the back office's supabase-js session if present (`:579`). Membership is read from
  `pb_members` (`:684`).
- **Writes (signed in, owner lane enforced by RLS)**: `pb_register` inserts for override, removal and
  reinstatement (`:1300`, `:1488`, `:1543`, `:2197`); `authRpc("pb_removal")` (`:1096`) and
  `authRpc("pb_removed")` (`:1584`), both `authenticated` only.
- **Never sorts or scores**: order is `chase_rank_key` as returned (pinned by `scripts/board_page_test.ts:75`).
- **localStorage**: `pb-sess`, `pb-lastmail` (`:719`), `pb-theme` (`:2172-2182`), every access wrapped
  in `try`.

### 7.2 `index.html`: the signed-in back office

- **Shows**: sign-in; the book list; candidate review (identity matches and merges); the fact queue
  with the automatic lanes above the manual queue (dry run before a real run, undo); fact/signal entry;
  overrides and removals; `#meetings` review (owner and rater only).
- **Library**: `@supabase/supabase-js@2` imported at runtime from jsDelivr, falling back to esm.sh
  (`:1752-1755`). Floating major version, no Subresource Integrity: a compromised CDN build runs inside
  the page that holds owner sessions.
- **Auth**: `signInWithOtp` magic link back to the current URL (`:1769`); `onAuthStateChange`
  (`:1780`); role from `pb_members` (`:1829-1838`). Lanes: owner (facts, signals, overrides, reviews,
  merges), rater (facts, signals, reviews, merges), viewer (reads, may raise a dispute or note).
  Client-side gating `canEnterFacts`, `canOverride`, `canReview` (`:1745-1747`) only decides what to
  show; RLS refuses the write.
- **Tables read** (under the signer's session): `pb_members`, `pb_rubric_versions`, `pb_accounts`
  (paged, `:1885`), `pb_current_reads` (paged, `:1886`), `pb_runs`, `pb_fact_candidates` (unpaged,
  `:1889`, `:2642`, `:4081`), `pb_fact_candidate_lanes`, `pb_fact_autoconfirm_policy`,
  `pb_autoconfirm_log`, `pb_meetings`, `pb_meeting_title_rules`, `pb_meeting_proposals`,
  `pb_removal_reasons`, `pb_current_facts`.
- **Writes**: `pb_facts.insert` (`:3109`), `pb_register.insert` (`:3135`, `:3169`, `:3234`),
  `pb_signals.insert` (`:3288`), `pb_fact_autoconfirm_policy.update` (`:2695`).
- **RPCs**: `pb_review_fact_candidate`, `pb_review_candidate`, `pb_reject_fact_candidates`,
  `pb_confirm_fact_candidates`, `pb_autoconfirm_facts`, `pb_undo_autoconfirm`, `pb_merge_accounts`,
  `pb_decide_meeting_card`, `pb_assign_meeting_mention`, `pb_meeting_include`, `pb_meeting_title_rule`,
  `pb_dismiss_meeting`, `pb_me`.
- **Stale public-view text**: an anonymous visitor is told "Anyone with this link reads the book — no
  sign-in needed" (`:1800-1803`). Since migration `20260923211125` (23 Sep 2026), anon cannot read
  `pb_accounts` or `pb_current_reads`, so the anonymous view loads empty or errors. `web/README.md`
  says the opposite ("Nothing is readable without a signed-in … session"). The public surface is now
  `board.html`.
- Pure helpers live between `@pure-start` and `@pure-end` and are tested by `scripts/page_pure_test.ts`.
- Internal domain hard-coded at `:299`.

### 7.3 `dashboard.html` and `method.html` (public)

- `dashboard.html`: "is the machinery running". `rpc("pb_board")` and `rpc("pb_dashboard")` (`:441`).
  Anon only. Theme in `localStorage["pb-theme"]`.
- `method.html`: how a prospect is graded, from the live active rubric.
  `pb_rubric_versions?select=version,activated_at,spec&status=eq.active` (anon column grant) and
  `rpc("pb_dashboard")` (`:458-459`).

### 7.4 `web/CONTRACT.json`

Version 2, approved 2026-09-16. It owns the section names of four screens: the dashboard (11
sections), the board (8), the dossier (27, `ordered: true`) and the method page (11). `index.html` is
not under the contract. `scripts/contract_test.ts` fails when a page lacks a declared section, has
them out of order where ordered, or shows a section heading the contract does not declare
(`contract_test.ts:119`). Changing a screen means editing `CONTRACT.json` first.

---

## 8. Build and deploy mechanics

### 8.1 `_shared` copies

Edge functions cannot import from outside `supabase/functions/`, so `scripts/sync_shared.sh` copies
`core/*.ts` and `ingest/*.ts` (non-test) into `_shared/core` and `_shared/ingest`, plus
`core/rubric.prospect.v0.1.json`. `npm test` ends with `sync_shared.sh --check`, so editing `core/` or
`ingest/` without re-running the sync fails the build. The copied rubric is the retired 0.1.0 and is not
read at runtime (functions load the rubric from `pb_rubric_versions`); only `helpers_test.ts` reads it.

### 8.2 `build_functions.sh`

esbuild bundles of five functions to `dist/functions/<fn>/index.js` (gitignored), with `jsr:`, `npm:`,
`https:` and `node:` external and `--charset=utf8`. Its purpose was a payload small enough to deploy
through the Supabase MCP. pb-verify is not in its list. Since October the normal route is 8.3.

### 8.3 The pinned-commit entrypoint

A deployed function is a one-line `index.ts`:

```ts
import "https://raw.githubusercontent.com/<owner>/<repo>/<commit sha>/supabase/functions/<fn>/index.ts";
```

The Supabase bundler resolves the import graph from GitHub at deploy time, so the deployed function is
exactly the commit. Consequences for a new team:
- The repository must stay **public**; a private repo breaks every deploy.
- The commit must be pushed and on the default branch (CI checks this, `ci.yml:84-88`).
- `deploy_edge_function` reports success for any valid payload, so after a deploy fetch the function
  back and confirm the pinned SHA and `verify_jwt: false`.

### 8.4 CI (`.github/workflows/ci.yml`)

| Job | Trigger | What |
|---|---|---|
| `test` | push, PR, dispatch, cron `17 */6 * * *` | `actions/setup-node` 22, `npm test` |
| `reconcile` | same | `node --experimental-strip-types scripts/reconcile.ts` against the live project (public definer RPCs, no secret) |
| `deploy` | `workflow_dispatch` with a non-empty `functions` input only (`:67`) | Refuses without `SUPABASE_ACCESS_TOKEN` (`:79-81`); requires the commit to be an ancestor of the default branch (`:84-88`); allow-lists function names (`:94`); writes a pinned entrypoint per function (`:95`); `npx --yes supabase@latest functions deploy "$fn" --project-ref … --no-verify-jwt --use-api` (`:102`). `supabase@latest` is unpinned. Per CLAUDE.md the token is not set, so deploys today happen through the MCP by hand |

### 8.5 `deploy-pages.yml`

Manual dispatch; uploads `web/` as the Pages artifact. One-time repo setup (Pages source = GitHub
Actions; the Pages URL added to Supabase Auth redirect URLs) is described in `web/README.md`.

### 8.6 Migrations

137 SQL files in `supabase/migrations/`, applied through the Supabase MCP `apply_migration`, not the
CLI. File names are not a reliable order: a September set carries invented timestamps while later
files carry real apply versions (CLAUDE.md layout note). One draft is on disk and not applied:
`20261011000100` (meeting cron). `20261117200000` (reconcile snapshot) was applied on 27 Nov under a
different version number and its file was never renamed (measured 4 Dec). The other system sharing the
database has migrations with no file here; `reconcile.ts` cannot see them.

---

## 9. Database touchpoints by component

| Component | Reads | Writes | RPCs |
|---|---|---|---|
| pb-sync | `pb_rubric_versions` (existing row), `pb_accounts` (key resolution) | `pb_accounts`, `pb_contacts`, `pb_facts`, `pb_signals`, `pb_deals`, `pb_calls`, `pb_identity_candidates`, `pb_rubric_versions`, `pb_runs` | `pb_secret` |
| pb-score | `pb_rubric_versions`, `pb_accounts`, `pb_current_facts`, `pb_signals`, `pb_deals`, `pb_register`, `pb_engagement`, `pb_current_reads` | `pb_reads`, `pb_potential_snapshots`, `pb_accounts` (listing columns), `pb_runs` | `pb_secret` |
| pb-notes (sweep) | `pb_source_watermarks`, `pb_accounts` (`index.ts:523`), `pb_calls` (`:218`), `pb_website_reads` (`:296`), `pb_account_reads` (`:291`), `pb_current_facts` (`:762`) | `pb_facts`, `pb_fact_candidates`, `pb_source_watermarks`, `pb_runs` | `pb_secret` |
| pb-notes (meetings) | `pb_webhook_inbox` (light columns, then the chosen body), `pb_meetings`, `pb_meeting_title_rules`, `pb_meeting_aliases`, `pb_mdm_aliases` / `pb_mdm_resolution` / `pb_mdm_junk` / `pb_mdm_poison_pairs` (`meetings.ts:991-997`), `pb_accounts`, `pb_current_facts`, `pb_current_reads`, `pb_removals` (`:1031-1033`), `pb_removal_reasons`, `pb_rubric_versions` (`:453`) | `pb_meetings`, `pb_meeting_proposals`, `pb_source_watermarks` (`sales_meeting`), `pb_runs` | `pb_meeting_supersede`, `pb_secret` |
| pb-verify | `pb_fact_candidates` | `pb_fact_candidates.support` (+ audit columns), `pb_runs` | `pb_secret` |
| pb-fathom-webhook | `pb_accounts` | `pb_webhook_inbox`, `pb_calls`, `pb_identity_candidates`, `pb_runs` | `pb_secret` |
| pb-pipedrive-webhook | `pb_rubric_versions`, `pb_accounts`, `pb_deals` | `pb_webhook_inbox`, `pb_deals`, `pb_accounts`, `pb_contacts`, `pb_signals`, `pb_identity_candidates`, `pb_runs` | `pb_secret` |
| web/board.html (anon) | `pb_removal_reasons` | none | `pb_board`, `pb_dossier`, `pb_lift` |
| web/board.html (signed in) | `pb_members` | `pb_register` (override, removal, reinstatement) | `pb_removal`, `pb_removed` |
| web/dashboard.html | none | none | `pb_board`, `pb_dashboard` |
| web/method.html | `pb_rubric_versions` (six anon columns) | none | `pb_dashboard` |
| web/index.html (signed in) | see 7.2 | `pb_facts`, `pb_register`, `pb_signals`, `pb_fact_autoconfirm_policy` | see 7.2 |
| scripts/reconcile.ts (anon) | none | none | `pb_reconcile_latest`, `pb_reconcile_state` |
| scripts/seed.ts | none (generates SQL files for an operator) | via operator: `pb_accounts`, `pb_facts`, `pb_signals`, `pb_deals`, `pb_contacts`, `pb_calls`, `pb_identity_candidates` | |
| Database only (cron/SQL, no TypeScript) | | `pb_roster_*`, `pb_outreach_guard`, `pb_contact_events`, `pb_engagement`, `pb_autoconfirm_log`, `pb_lift_snapshots`, watchdog rows in `pb_runs` | `pb_autoconfirm_facts`, `pb_certify_from_roster_cards`, `pb_snapshot_lift`, … |

`anon` holds (per migration `20260923211125`): select on `pb_removal_reasons`; six columns of
`pb_rubric_versions`; seven columns of `pb_runs` (pb-score successes only); execute on `pb_board`,
`pb_dossier`, `pb_lift`, `pb_dashboard`, `pb_reconcile_state` and `pb_reconcile_latest` (six; the last
arrived with the snapshot migration on 27 Nov). The grant-audit queries are in CLAUDE.md "Supabase".

---

## 10. Code health assessment

### 10.1 Overall

The engine and ingest layer are strong: pure, deterministic, rubric-driven, strictly validated, with
dense tests (about 5,000 checks, golden replay, fingerprints pinned) and unusually explicit comments
on why each rule exists. Safety-critical paths (quote verification, never overwriting a person, meeting
privacy, grant checks) have dedicated tests, several of which read migrations and pages as text.

The weaknesses are at the edges: the six handlers have no executable tests (Deno is absent; only
their pure halves are tested); some database reads in the webhooks are unpaged; rubric activation in
pb-sync skips the checks the rest of the system insists on; tenant configuration is hard-coded in
several places; and the comments, which carry a lot of history, have started to drift from the code.
File sizes are large (`index.html` 4,198 lines, `engine.ts` 1,467, `pipedrive_seed.ts` 1,417,
`meeting_mentions.ts` 1,315) and the core types use `any` for `Rubric` (`prospect_types.ts:583`) and
`DbLike` (`_shared/helpers.ts:17`).

### 10.2 Top 10 issues (ranked)

1. **The §70 certification rule is bypassed by the webhook attach path (correctness, rule-breaking).**
   `CLAUDE.md` ("Another system shares this database", rule 4; `docs/DECISIONS.md` §70) says a new Pipedrive organisation enters uncertified and is certified only by
   `pb_certify_from_roster_cards()` when its org has a Client Journey card. The create path does that
   (`ingest/pipedrive_webhook.ts:700`), but any high-confidence match takes the attach path and sets
   `roster_certified: true` (`:672-681`; written by `_shared/webhook_pure.ts:171-180`). High confidence
   includes the same `pipedrive_org_id` (`ingest/identity.ts:280-287`). So the first `change` event
   Pipedrive sends for an organisation created uncertified (any edit to the org) matches its own row
   on org id and certifies it, with no Client Journey card. A domain match with an account from another
   source is also certified, and its `roster_source` is overwritten to `pipedrive`. The test suite pins
   the domain-match certification as intended (`ingest/pipedrive_webhook_test.ts:276`) and has no test
   for a change event on an uncertified row. Effect: the `Roster source uncertified` flag
   (`core/engine.ts:1367`) disappears and the row passes for a sales-qualified lead. Fix: never set
   `roster_certified` in the attach patch (leave certification to the nightly SQL), or carry the
   existing value.
2. **Unpaged reads of `pb_accounts` and `pb_deals` in both webhooks (correctness at current size).**
   `pb-fathom-webhook/index.ts:142` and `pb-pipedrive-webhook/index.ts:168,172` call `.select()` with
   no range, so PostgREST returns at most 1000 rows, in no defined order. The book is about 1,078
   accounts (`core/prospect_types.ts:351` comment). Accounts beyond the cap are invisible to identity
   matching: a call can go unattributed, and a Pipedrive org can be treated as new (create or review)
   instead of attached. `_shared/db.ts:100` `selectAll` already solves this. `web/index.html` has the
   same pattern for proposed fact candidates (`:1889`, `:2642`, `:4081`).
3. **The test suite expires on 25 Dec 2026** (section 1.3). CI goes red on its schedule with no code
   change until the manual conformance claims are re-verified.
4. **Rubric activation through pb-sync bypasses preview and is not atomic** (`pb-sync/index.ts:52-85`).
   It activates without a preview, can overwrite a registered version's spec in place (rule 4 says a
   new version is a new file and row), runs as two statements with no single-active constraint
   (`20260909120000_prospect_book_schema.sql:228-237`), and hashes non-canonical JSON while the engine
   fingerprints canonical JSON (`core/engine.ts:91-116`). Either remove the `activate` path or route it
   through a definer function that checks a preview exists and flips status in one statement.
5. **The `when` grammar fails silently** (`core/classify.ts:184-232`, `core/engine.ts:869-872`). A
   malformed clause, misspelt path or an `OR` in an AND-only context evaluates false without error,
   and `a AND (b OR c)` is mis-parsed by the OR splitter. A rubric typo looks like a rule that did not
   fire, and preview cannot tell the difference. Validate every `when` string at rubric load
   (known paths, known operators, OR only where supported).
6. **Stale committed bundles in `pb-score/`** (five `index.js` files from 17 Sep 2026). They are not
   used, are not in CLAUDE.md's layout, contradict the "`dist/` is gitignored" intent, and invite
   someone to deploy the wrong thing. Delete.
7. **Edge handlers are untested and inconsistent in failure handling.** No test executes any
   `index.ts`. `getSecret` is outside `try` in pb-notes (`:466`) and pb-verify (`:102`) while pb-score
   and pb-sync guard it (`:77`, `:99`), so a Vault or gateway blip in those two returns a bare 500 with
   no run row. pb-verify's model call has no timeout and it does not call `closeAbandonedRuns`. The
   Messages API call is written twice (`pb-notes/extractor.ts:150-192`, `pb-verify/index.ts:52-70`).
   The Pipedrive API token travels in a URL query string (`pb-notes/index.ts:157`), where it can reach
   logs.
8. **Hard-coded tenant configuration, duplicated across TypeScript, SQL and HTML.** Pipedrive
   custom-field hashes and stage ids (`ingest/pipedrive_seed.ts:61-137`), the delivery app's URL with
   account id (`ingest/orbit_quotes.ts:62`), the internal email domain (`ingest/fathom_webhook.ts:228`,
   `supabase/functions/pb-notes/index.ts:80`, `web/index.html:299`, `ingest/meeting_mentions.ts:36`),
   the project URL and publishable key in four pages, and the Supabase project ref in `ci.yml`. A move to
   another CRM account or project means a code search. The webhook, by contrast, reads its field map
   from Vault.
9. **Front-end supply chain and session exposure.** `web/index.html:1752-1755` imports
   `@supabase/supabase-js@2` from two CDNs at runtime with a floating version and no integrity check;
   that page holds owner sessions that can write overrides and run autoconfirm. `.claude/settings.json`
   pre-approves `apply_migration`, `execute_sql`, `deploy_edge_function` and `git push origin *` with no
   prompt, against a production database shared with another system. CI deploys with
   `npx supabase@latest`.
10. **Comment and doc drift inside the code** (individually small, collectively misleading to a new
    team): `core/engine.ts:12` (thresholds "in rubric.prospect.v0.1.json"); `core/prospect_types.ts:315`
    ("One tier max"); `pb-notes/index.ts:11` ("THREE CHANNELS", four exist plus the meeting route);
    `pb-pipedrive-webhook/index.ts:41` (token "not fixed"); `supabase/functions/README.md:3` ("Four
    Supabase Edge Functions"; six exist) and `:46-49` (Pipedrive token "Not yet set"; it is set);
    `explain/generate_method.ts:4` (default `v0.1.json`); `scripts/board_page_test.ts:9` (reads
    `pb_prospect_board`); `web/index.html:1800-1803` (anonymous readers "read the book"; they cannot
    since 23 Sep); the rubric JSON cites "DECISIONS §50" for the grid ruling
    (`rubric.prospect.v0.1.7.json` `chase_rank_key.ruling`) where CLAUDE.md says §52. Rule 2 (people as
    roles only) is also broken in code: one type file and the 0.1.7 rubric's text name the owner by
    first name (locations in the confidential companion, `C0`).

Other findings, lower priority:
- Only 2 of 25 golden fixtures pin the active rubric 0.1.7 (25 pin 0.1.0). Engine unit tests cover
  0.1.7 and 0.2.1 behaviour, but a regression that only shows on real-shaped 0.1.7 rows has thin
  golden coverage.
- `scripts/seed.ts` contains three literal NUL bytes (lines 201, 231, 238); tools treat it as binary.
- `scripts/reconcile.ts --dump` writes `reconcile-state.json` into the repo root, which is not in
  `.gitignore`.
- `sync_shared.sh` ships the retired 0.1.0 rubric into `_shared/core/`; nothing at runtime reads it.
- `ChaseRankKey` is typed as a five-tuple or a loose array (`prospect_types.ts:511`); 0.1.7 produces
  seven terms.
- Engine reason text hard-codes "of 4 facts" (`engine.ts:1311`).

---

## 11. What a new developer must not break

| # | Invariant | Where it lives | Guarding test(s) |
|---|---|---|---|
| 1 | `grade()` is pure and deterministic: no clock, network, filesystem or randomness; `as_of` is an input | `core/engine.ts:1-17` | `core/engine_test.ts` (golden replay, repeat-call equality) |
| 2 | Every threshold, band, weight and lifespan comes from the rubric; a missing key throws `RubricError` naming the path, never falls back to a constant | `core/classify.ts:29-140` | `engine_test.ts` `throws(...)` cases (e.g. `:1052`) |
| 3 | Unknown is never evidence: a null input never fires a gate, adjustment or warning | `core/classify.ts:184-208` | `engine_test.ts`, golden fixtures |
| 4 | The output has no composite score; order is `chase_rank_key`, terms from `chase_rank_key.order` | `core/engine.ts:1333-1362` | `engine_test.ts:974`; `scripts/board_page_test.ts` (page never sorts) |
| 5 | Rubric fingerprints are stable; editing a registered rubric file changes its fingerprint and fails | `core/engine.ts:91-116` | `engine_test.ts:96-103`; `scripts/reconcile.ts` (file vs DB fingerprint) |
| 6 | `prospect_types.ts` changes are additive and nullable only; never rename, retype or repurpose a key | `core/prospect_types.ts` | `scripts/source_coverage_test.ts`, golden replay |
| 7 | Override discipline: reason code, written reason, expiry; `max_tiers_moved` must be a number or explicit null | `core/engine.ts:1139-1205` | `engine_test.ts:749-780` |
| 8 | Fact precedence (rule 9) is stated three times and must not drift: `SOURCE_RANK` in `ingest/resolve_features.ts:462`, the `pb_current_facts` view, and the `rule9` CTE of `pb_reconcile_state()` | resolver + newest migrations | `ingest/resolve_features_test.ts`; CI `reconcile` job |
| 9 | A claim read from prose becomes a fact only with a verbatim quote that is in the record, at high confidence, observed, and not contradicting a person | `ingest/notes_sweep.ts` (`verifyClaims`), `ingest/written_record.ts` | `ingest/notes_sweep_test.ts`, `ingest/written_record_test.ts` |
| 10 | `keysFor(source)` is the single source of a channel's key set, read by both the prompt and the verifier; the website channel never sees deal keys | `ingest/notes_sweep.ts` | `notes_sweep_test.ts`; `scripts/conformance_test.ts` |
| 11 | Meeting content never reaches `pb_facts`, `pb_fact_candidates`, `pb_register`, `pb_signals`, `pb_calls` or `pb_contact_events` from code; only `pb_decide_meeting_card` under a signed-in person | `pb-notes/meetings.ts:38-40` | `meetings_pure_test.ts:860`; `scripts/meeting_privacy_static_test.ts`; `scripts/meeting_contract_test.ts` |
| 12 | Names in a meeting are resolved in code, never by the model; quotes must be one speaker's consecutive lines of that agency's own lines | `ingest/meeting_mentions.ts`, `ingest/meeting_transcript.ts` (`quoteInLines`), `ingest/meeting_claims.ts` | `meeting_mentions_test.ts`, `meeting_transcript_test.ts`, `meeting_claims_test.ts` |
| 13 | `_shared/core` and `_shared/ingest` are generated copies; edit the originals, then run `scripts/sync_shared.sh` | `scripts/sync_shared.sh` | `sync_shared.sh --check` at the end of `npm test` |
| 14 | `docs/METHOD.md` is generated from the active rubric file; never hand-edit | `explain/generate_method.ts` | `explain/method_test.ts` (byte comparison) |
| 15 | Pages read only what `anon` may read: `pb_board()`, `pb_dossier()`, `pb_lift()`, `pb_dashboard()`, the column-granted tables; never a new anon grant | `web/*.html` | `scripts/board_page_test.ts`, `scripts/meeting_privacy_static_test.ts`; the grant queries in CLAUDE.md |
| 16 | No email address reaches a public page (contacts and call attendees by name and side only) | `pb_dossier()` (migrations `…280000` and later), `web/board.html` | `scripts/board_page_test.ts`, `scripts/meeting_privacy_static_test.ts` |
| 17 | Screen sections are owned by `web/CONTRACT.json` | `web/CONTRACT.json` | `scripts/contract_test.ts` |
| 18 | No prospect or staff name in any tracked file (the repo is public) | whole repo | `scripts/no_prospect_names.ts` (needs the roster from outside; run manually before commits that add prose), `no_prospect_names_test.ts` |
| 19 | `pb_reads` is written only by pb-score; a non-active rubric is scored only in preview, which writes nothing | `pb-score/index.ts:1-35` | `_shared/score_pure_test.ts` (pure parts only) |
| 20 | Webhooks always inbox the delivery (whole if verified or secret unset, digest if verification failed), never store the credential or signature, and answer 200 to stop pointless retries | `pb-*-webhook/index.ts` headers, `_shared/webhook_pure.ts:89` | `_shared/helpers_test.ts` (webhook_pure section), `ingest/webhook_signatures_test.ts` |
| 21 | A new Pipedrive organisation enters uncertified (§70) | `ingest/pipedrive_webhook.ts:700` | `ingest/pipedrive_webhook_test.ts:262-266` (note: the attach path still certifies, issue 1) |
| 22 | Orbit is read only; no Orbit mutation from any code or session | `ingest/orbit_quotes.ts` (read mapper only) | no automated test; a policy in CLAUDE.md rule 11 |
| 23 | Deploy with `verify_jwt = false` and the pinned commit; confirm by reading the function back | `.github/workflows/ci.yml:84-102` | none automated; RUNBOOK procedure |
| 24 | Every new `pb_` table or view needs explicit revokes for `anon` and `authenticated` (Supabase default privileges grant everything) | migrations | the two grant-audit queries in CLAUDE.md (manual), `scripts/meeting_privacy_static_test.ts` for the meeting tables |

---

## Appendix: where the code contradicts CLAUDE.md

1. **§70 rule 4** ("certified only when its org has a Client Journey card … never go back to certifying
   on create"): the webhook's attach path certifies on any high-confidence match, including a later
   update event for an organisation created uncertified (issue 1).
2. **"All six edge functions deploy with `verify_jwt = false`"** is true for the CI deploy path, but
   `scripts/build_functions.sh` builds five; pb-verify has no bundle path.
3. **Layout**: CLAUDE.md does not mention the tracked `pb-score/` bundle directory or `.review/`.
4. **Rule 4** ("A new version is a new file and a `pb_rubric_versions` row, previewed … before
   activation"): `pb-sync` can activate without preview and overwrite an existing version's spec.
5. **Rule 2** ("People appear only as roles"): one type file and the 0.1.7 rubric's text name the
   owner by first name (locations in `C0`).
6. **Rubric citations**: the 0.1.7 `chase_rank_key.ruling` and 0.2.1's note cite DECISIONS §50 for
   rulings CLAUDE.md files under §52.
7. **Secrets table / functions README**: CLAUDE.md says `PB_PIPEDRIVE_API_TOKEN` is set;
   `supabase/functions/README.md:46` says "Not yet set" and `:3` says four functions.
8. **`web/index.html` public view**: `CLAUDE.md` ("Supabase"; `docs/DECISIONS.md` §61) says anon reads only the definer functions and a
   few columns; the page still tells anonymous visitors they can read the whole book.
9. **Engine header** (`core/engine.ts:12`): "every threshold lives in rubric.prospect.v0.1.json";
   CLAUDE.md's layout names 0.1.7 as active.
