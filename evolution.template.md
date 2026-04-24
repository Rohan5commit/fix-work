# fix-work.skill · Hermes Evolution Log (template)

> Append-only bug-fix experience log. Every `/fix-work` call:
>   - Phase -1 reads the last 30 lines
>   - Phase 8 appends one entry here
> Format: `## <date> <time> · [HIT|MISS|PATTERN|REJECT] <one-line title>` + 7-field body.
> Archive rule: when file > 300 lines, rotate to `fix-work-evolution-archive-YYYY-MM.md`.

---

## How to use

1. Copy this file to `~/.memos/fix-work-evolution.md`
2. Keep the bootstrap seeds below (they give Phase -1 first-call something to recall)
3. Replace / extend the seeds with your own team's lessons
4. Every `/fix-work` run appends a new entry automatically via Phase 8

---

## Bootstrap seeds (replace with your team's lessons)

Each seed below is a **PATTERN** shape — a reusable mistake class seen in real codebases.
Phase -1 semantic recall will fire on any of these when a similar bug appears.

### SEED-01 [PATTERN] Cross-language enum/API one-sided rename → silent regression

- trigger: rename enum, change status string, cross-language enum, API field rename, silent regression, single-side change
- Root cause: backend changed an enum value without grep-ing the frontend / scripts / JSON callers
- Fix: Before renaming any enum / status / flag, run `rg "{old_value}" --type py --type ts --type sh --type json` across ALL consumers
- Guard: Cross-language consumer list committed together in the same PR, or introduce an alias period
- Scope risk: broad
- Evidence: post-merge review caught P1 (consumer path still using old literal)
- Reuse when: changing enum value / status string / API field name / config key / env var name
- Avoid: one-sided rename without scanning all languages
- Routing: gate layer (lint hook enforcing cross-language enum consistency)

### SEED-02 [PATTERN] Over-fix via unconditional strip → breaks happy path

- trigger: over-fix, unconditional strip, happy path broken, narrow-fix regression
- Root cause: when fixing a failing case, did not enumerate "who else is a legitimate consumer of this value / flag"
- Fix: every narrow-scope fix requires TWO tests — (1) failing case turns green, (2) happy case stays green
- Guard: run both tests before committing
- Scope risk: moderate
- Evidence: fix for env-pollution stripped env var unconditionally; broke operator's offline fallback
- Reuse when: fixing env / config / flag / default / filter issues
- Avoid: looking only at the failing case without asking "who else uses this legitimately?"
- Routing: knowledge + orchestration layer

### SEED-03 [PATTERN] Silent-failure latent bug → two-stage fix

- trigger: silent failure, latent bug, PR missed, stop-the-bleed + root-fix, visible failure, two-stage
- Root cause: bug already merged to main + must be exposed short-term + true fix requires schema migration
- Fix: Tier-1 small PR — add `logger.warning`, silent → visible, with process-level dedup to prevent log flooding; no semantic change. Tier-2 large PR — real fix (dual-write / schema / migration) + delete Tier-1 warning.
- Guard: between the two PRs, main must remain operational; each PR has its own independent tests
- Scope risk: broad
- Evidence: production backend silently returned empty on a feature-flagged path; Tier-1 exposed the issue in hours, Tier-2 root-fixed over 2-4h
- Reuse when: silent latent bug already on main, must be exposed same day but proper fix > 1h
- Avoid: going straight to a huge schema-change PR; OR only adding warning without following up with Tier-2
- Routing: orchestration layer

### SEED-04 [PATTERN] Field-level drift → batch-diff all fields, fix in one PR

- trigger: parity drift, field-level drift, column fill, rabbit hole, drift chase
- Root cause: many small column-fills each look independent; fixing one exposes the next → chain of 10 round-trips
- Fix: use `difflib.unified_diff` (or equivalent canonical diff) to enumerate ALL diverging fields, then batch them in ONE PR
- Guard: one rebuild + one parity rerun, not ten
- Scope risk: moderate
- Evidence: parity gate fixed one field → five more fields immediately diverged → 20 min pure wait
- Reuse when: parity / canonical / serialization drift spanning multiple fields
- Avoid: single-field iterate
- Routing: orchestration layer

### SEED-05 [PATTERN] Ship Gate triple-check → physical pre-push enforcement

- trigger: CI outage, billing quota, local CI, ruff pytest bash -n, push gate, pre-push hook
- Root cause: relying on remote CI as the only gate — when billing / quota / runner fails, team pushes broken code
- Fix: Before `git push`, run `scripts/local-ci.sh --fast` (or fallback: `ruff check` + `pytest -x --timeout=60` + `find . -name '*.sh' -exec bash -n {} \;`). All three green or push is blocked.
- Guard: `pre-push` hook auto-invokes `local-ci.sh --fast`
- Scope risk: narrow
- Evidence: during a remote-CI billing outage, local pre-push hook successfully shipped 3 PRs to main with zero remote green
- Reuse when: any push, especially when remote CI is flaky or unavailable
- Avoid: "just push and let CI catch it"
- Routing: gate layer (pre-push hook + install script)

### SEED-06 [PATTERN] CI fail triage tree → job<10s? don't dig code

- trigger: CI fail, job duration seconds, billing, runner quota, annotations, terminal state
- Root cause: asserting pass/fail before CI reaches terminal state; mistaking infra failures for code failures
- Fix: three-question triage — (1) job duration < 10s? → likely infra/billing. (2) `gh run view {id}` annotations contain "billing / spending limit / runner / quota"? → billing, not code. (3) any step actually finished? → no = not code.
- Guard: check billing BEFORE digging code; cross-verify `gh pr checks` (cached summary) vs `gh api repos/.../jobs/{id}` (authoritative)
- Scope risk: narrow
- Evidence: billing-out outage produced red CI on dozens of PRs; triage tree saved hours of pointless code spelunking
- Reuse when: CI red, especially on previously-green branches
- Avoid: blind code digging before ruling out infra
- Routing: knowledge layer

---

## Log (real entries append below)

<!-- Phase 8 of every /fix-work run appends here. When this file exceeds 300 lines, rotate to fix-work-evolution-archive-YYYY-MM.md. -->

<!-- Example entry shape (real entries will look like this):

## 2026-04-30 14:22 · [HIT] backend/user-service: login 500 on null email

- trigger: login 500, null email, user-service, JSON null, str(None)
- Root cause: `str(user.get("email"))` turns JSON null into string "None", bypassing the empty check
- Fix: replaced with `_optional_str(user.get("email"))` helper that treats None as ""
- Guard: pytest test_login_null_email RED before fix, GREEN after + happy-case test_login_valid_email still green
- Scope risk: narrow
- Evidence: user-service/auth.py:42, tests/test_login.py:88-102
- Reuse when: parsing optional JSON fields that may be null
- Avoid: `str(dict.get(key, default))` — default only fires when key is missing, not when value is null
- Routing: knowledge layer (added to team's JSON-parsing SOP)

-->
