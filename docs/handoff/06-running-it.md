# 06 · Running it as a person

Written 4 Dec 2026. Until now the Prospect Book was operated by AI coding sessions working through a
connector. This page says what that means for a team of people: how to connect, how to change the
database, how to deploy, what does not exist (rollback, alerts, a staging copy), what to rotate at
handoff, and what "handoff complete" should mean. Where the repository already records a procedure,
the section of `docs/RUNBOOK.md` is named.

---

## 1 · Connecting

The database and the functions are one hosted Supabase project. Its id and address are in
`CLAUDE.md` under "Supabase".

- **Getting in.** The owner adds each developer to the hosting project from its dashboard. Today
  there is one administrator login and everything has used it. Separate roles are W6.
- **Ways to work.** The dashboard's SQL editor; the vendor's command-line tool linked to the project;
  or a direct Postgres connection once you have a role of your own. The AI sessions used a connector
  (MCP) that does the same three things: run SQL, apply a migration, deploy a function.
- **Reading without any login.** `pb_reconcile_state()`, `pb_board()` and four more read functions
  can be called with the project's publishable key, which is in the public pages by design.
- **The tests need none of this.** `npm test` runs on a clean clone with Node 22.

---

## 2 · Changing the database

1. Every change is a migration file under `supabase/migrations/`. Objects are prefixed `pb_`.
   Nothing outside `pb_` is changed without the owner's go-ahead.
2. The house procedure (`docs/RUNBOOK.md` §28.6) was: apply the SQL, then file it under the version
   number the database recorded, then check that the file is byte-identical to the applied
   statement. It exists because the connector stamps the apply time as the version.
3. **Do not run a "push all migrations" command against production yet.** 90 applied migrations are
   filed under numbers that differ from the applied ones, so a tool that compares file numbers with
   the database would treat them as new and try to run them again. W9 fixes the folder. After W9,
   let the command-line tool own the numbering and drop the renaming step.
4. After any new table or view: revoke the default privileges from both API roles, then run the two
   grant checks in `CLAUDE.md`. Both must return nothing.
5. Never use `CASCADE`. Another system's views read six `pb_` objects (W10).
6. There is no staging copy. Until W6 provides one, try a change inside `begin … rollback` first
   wherever that is possible.
7. Do not apply anything between 05:00 and 07:00 UTC. The nightly chain runs then.

---

## 3 · Deploying a function

- Four of the six functions (`pb-score`, `pb-notes`, `pb-verify`, `pb-pipedrive-webhook`) are
  deployed as a one-line entry file that imports one exact commit of this repository from GitHub's
  raw file host (`docs/RUNBOOK.md` §3). To deploy: merge to `main`, then deploy an entry file that
  names the new commit.
- `.github/workflows/ci.yml` has a manual deploy job that does this. It needs the repository secret
  `SUPABASE_ACCESS_TOKEN`, which is reportedly not set (D23). Until it is, deploys are by hand.
- After every deploy, check two things. The response must show `verify_jwt: false`; the default is
  true, and a function deployed that way refuses the scheduler. Then fetch the function back and
  confirm it is the commit you meant. A deploy reports success for any valid payload.
- `pb-sync` and `pb-fathom-webhook` are bundles built in September by `scripts/build_functions.sh`.
  Their commit cannot be read from the deployed function. Redeploy them as pinned entries the next
  time either is touched.
- Deploy `pb-score` before activating a rubric that uses a feature the deployed engine lacks.
- **This matters for decision D6.** The pinned entries read public file addresses. Whether the
  platform fetches them once at deploy time or again each time a function starts was not
  established; two of the repository's own documents disagree. If it is at start, making the
  repository private or rewriting its history stops four functions. Test it on a throwaway function
  before deciding.

---

## 4 · Rolling back

Nothing automated exists. What works by hand:

| What went wrong | How to go back |
|---|---|
| A function deploy | Deploy the entry file again with the previous commit. Versions and commits are in `05-decisions-and-work.md` §4 and in the hosting dashboard. |
| A rubric activation | Activate the earlier version again. Versions are rows in `pb_rubric_versions`, and every stored scorecard carries the fingerprint of the rubric that made it. The activation path has known flaws (W11). |
| A migration | There are no down scripts. Write a new forward migration that undoes it. |
| A bad nightly score | Nothing to undo. Scorecards are append-only and the next run supersedes the last. |
| An automatic fact approval run | `pb_undo_autoconfirm()` reverses a run (`docs/DECISIONS.md` §53). |
| A removal of an agency | A `reinstatement` row in the register. Never a delete. |

---

## 5 · Backups

Not checked in this review. Production is the only copy of the data: the facts, the register and
every stored scorecard. The repository holds code, rubrics and migrations, and no data. On day one,
read the hosting plan's backup setting (what is kept, and for how long, depends on the plan) and do
one test restore into a scratch project.

---

## 6 · Who is told when it breaks

Today, nobody.

- The watchdog job (07:00 UTC) writes a `failed` row into `pb_runs` when a nightly job left no
  finished run. Nothing sends that row to a person.
- CI runs the tests and the reconcile on every push and every six hours. A failure sends GitHub's
  standard mail to the repository's owner. Check that this mail reaches someone on the team; the
  confidential companion (`C3`) notes why it may not today.
- The reconcile compares the record with what is running. It does not check freshness. It reports
  healthy today, while the book has taken in three facts in three weeks and 41 meetings sit unread.
- The model API key was refused from 13 Oct to 9 Nov and every notes run halted. Nobody noticed for
  four weeks.

The minimum to set up: an alert on a `failed` row in `pb_runs`; an alert when no fact has landed for
a set number of days; CI mail to a team address; a named person for the nightly window.

---

## 7 · Credentials to rotate at handoff

Every person and every AI session has used the same administrator access. Once the team has its own
roles, rotate:

- the database administrator password and the service-role API key (check what reads each first);
- the `PB_` vault secrets, listed by name in `CLAUDE.md` under "Supabase": the scheduler's bearer
  token, the model API key, the Pipedrive API token and webhook pair, the call recorder's webhook
  secret;
- the tokens and connector grants the AI tools hold for the database, GitHub, the CRMs, the call
  recorder, the delivery system, mail and shared files;
- GitHub repository secrets, once they exist.

Two vault entries can simply go: a rotated-out copy of the call recorder's webhook secret, and the
call recorder's API key, which no function reads.

---

## 8 · Accounts and cost

The owner holds every account. Who is billed for each was not read in this review.

| Account | Used for | Note |
|---|---|---|
| Hosting (Supabase) | Database, functions, scheduler, sign-in | Smallest compute size (D22) |
| GitHub | Code, CI, the public pages | The repository is public (D6) |
| Model API (Anthropic) | Reading notes, calls, sites and meetings | Paid per use; no budget and no alert (D25) |
| Pipedrive | The old CRM | Sales has left it (D26) |
| Call recorder (Fathom) | Sales calls and internal meetings | Webhook live |
| Enrichment vendor (Apollo) | Company size | Access expired |
| Orbit | Delivery system and the CRM sales now uses | The company's own system; read-only to this programme |

---

## 9 · What "handoff complete" means

A proposal for the owner and the project managers to confirm or change:

1. The team works with its own access, and the shared administrator access has been rotated.
2. The access findings in `C0` are closed.
3. Both December dates have passed without incident: the overrides were decided and the conformance
   rows re-verified.
4. The book learns again: a stage move, a field edit and a note made in Orbit CRM show up in the
   next day's run (W29).
5. A named person answers method questions (D1, D2) and two raters work the review queue.
6. Somebody is alerted when the nightly chain fails.
7. The Client Book has a home (D4, D5).
8. One full week of nightly runs has passed with no action from the owner.

A success measure per book, also a proposal: for Book 1, sales opens the board every week and the
first lift report has been read by someone who acts on it (W17). For Book 3, account managers have
entered partnership ratings. For Book 2, a specification exists.
