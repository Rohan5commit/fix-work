# fix-work

**A bug-fix workflow skill for AI coding agents. Self-improving via experience replay.**

> 修 bug ≠ 代码看起来合理。
> 修一个 bug 不应冒三个 bug。

---

## What is this

`fix-work` is a **10-phase systematic bug-fix workflow** designed to be invoked by AI coding agents (Claude Code, Codex, Cursor, Gemini, ChatGPT, any LLM with tool use).

It enforces:

- **Hermes experience recall** — read prior lessons before touching code
- **Harness risk-graded execution** — every action tagged 🟢 LOW / 🟡 MED / 🔴 HIGH
- **Self-evolution by recurrence** — same bug pattern N times → auto-escalate to knowledge/orchestration/gate layer
- **Cross-language grep discipline** — no silent enum/contract regressions
- **Failing + Happy dual-test rule** — prevents over-fix (破坏 happy path)
- **Ship Gate triple-check** — lint + test + shell syntax, all green before push
- **CI fail triage tree** — don't dig code when job duration < 10s (it's billing, not you)
- **Silent→Visible two-stage fix** — Tier-1 stops the bleed, Tier-2 roots it out

---

## Two forms

| File | Form | Use with |
|---|---|---|
| [`SKILL.md`](./SKILL.md) | Claude Code skill (YAML frontmatter + triggers + allowed-tools) | Drop into `~/.claude/skills/fix-work/` — `/fix-work` slash command |
| [`PROMPT.md`](./PROMPT.md) | Plain-text workflow prompt | Paste into Codex / Cursor / Gemini CLI / ChatGPT / any agent |
| [`evolution.template.md`](./evolution.template.md) | Experience log seed | Copy to `~/.memos/fix-work-evolution.md`, fill with your lessons |

Both SKILL.md and PROMPT.md share the **same 10-phase skeleton**. Only the tool-invocation layer differs.

---

## The 10 phases

```
Phase -1  Hermes recall              ← read local log + project rules + memory
Phase  0  Project entry + mode pick  ← 8 modes: diagnose/standard/tdd/browser/contract/memory/toolchain/hotfix
Phase  1  Reproduce or locate        ← evidence required, no proof no fix
Phase  2  Trace + cross-language grep ← scan ALL consumers before changing enum/API/flag
Phase  3  Evidence-based root cause  ← 2-3 hypotheses, 3-strike rule
Phase  4  Regression gate            ← 5-tier priority + failing/happy dual test
Phase  5  Minimal fix                ← + silent→visible two-stage + drift-chase guard
Phase  6  Verify + Ship Gate         ← lifeline regression + ruff+pytest+bash -n
Phase 6.5 CI fail triage             ← job<10s? billing/quota? any step finished?
Phase  7  Seven-field report
Phase  8  Experience write-back      ← log + persistent memory, dual-write
```

---

## 7 hard prohibitions (declared upfront)

1. **bug fix does NOT equal "code looks reasonable"** — evidence required
2. **NEVER modify production code without reproduction or static localization**
3. **NEVER fix unrelated issues along the way** — split PRs
4. **NEVER delete, weaken, or skip tests** (unless test itself is wrong + commit message explains)
5. **NEVER use mocks to cover real failures** — >2 core mocks → integration test
6. **NEVER silently change contracts** — API / schema / auth / routing / permission / storage / env
7. **NEVER claim "done"** without command / browser / log / test / file evidence

---

## Harness action grading

| Level | Example | Handling |
|---|---|---|
| 🟢 LOW | read file / run lint / run unit test / grep / write minimal script | auto-apply, no approval |
| 🟡 MED | modify 1-3 business files / add test / refactor helper | plan then confirm |
| 🔴 HIGH | change public API / schema migration / delete tests / force push / modify auth/hooks | per-action approval |

---

## Self-evolution: N-recurrence → layer escalation

When the same bug pattern recurs:

| Count | Layer | Action |
|---|---|---|
| 1 | **Knowledge** | Add a rule to SKILL.md / PROMPT.md |
| 2 | **Orchestration** | Add a phase check / reorder workflow |
| ≥ 3 | **Gate** | Add a hook / lint / pre-commit — physical enforcement |

When Phase -1 recall finds `PATTERN ≥ 3` in your log, **this run MUST push to the gate layer**.

---

## Experience tags

Each recall and write-back is tagged:

- `HIT`     — prior experience directly useful, applied this run
- `MISS`    — prior experience seemed relevant but didn't fit
- `PATTERN` — new reusable pattern discovered this run
- `REJECT`  — hypothesis/fix proven failed or dangerous, avoid in future

---

## Mode selection (Phase 0)

| Mode | When |
|---|---|
| `diagnose-only` | Read-only, no code changes |
| `standard-fix` | Default |
| `tdd-fix` | Backend / algorithm / API / data / memory — RED before GREEN |
| `browser-fix` | Frontend / UI / routing / forms / session / permission — real browser verify |
| `contract-fix` | Frontend↔backend / API / schema field mismatch — contract table first |
| `memory-fix` | Memory write / dedupe / retrieve / rank / inject / delete — 5-case matrix |
| `toolchain-fix` | MCP / agent tool / CLI / automation / scraper — 3-case matrix |
| `hotfix-pragmatic` | No test framework or runtime blocked — minimal script + manual regression |

---

## Why this design

Most "bug fix" AI prompts treat the job as: *read code → propose fix → done*.

That produces **"fix A, break B, break C"** — because:

- No reproduction → guessing
- No failing test → can't prove the fix
- No happy-case test → over-fix breaks legitimate users
- No cross-language grep → enum/contract silently diverges
- No experience write-back → same mistake next week

`fix-work` adds **four architectural layers** most AI bug workflows miss:

1. **Recall layer** (Phase -1) — read lessons before acting
2. **Gate layer** (Phase 4, 6) — failing RED + happy GREEN + Ship Gate + Lifeline
3. **Triage layer** (Phase 6.5) — don't mistake infra for code
4. **Write-back layer** (Phase 8) — dual-write to local log + persistent memory, with recurrence tracking

---

## Installation

### Claude Code (skill form)

```bash
mkdir -p ~/.claude/skills/fix-work
curl -sL https://raw.githubusercontent.com/<owner>/fix-work/main/SKILL.md \
  -o ~/.claude/skills/fix-work/SKILL.md
curl -sL https://raw.githubusercontent.com/<owner>/fix-work/main/evolution.template.md \
  -o ~/.memos/fix-work-evolution.md
```

Then in Claude Code: `/fix-work <describe the bug>`

### Codex / Cursor / Gemini / ChatGPT (prompt form)

Paste `PROMPT.md` into your system prompt or long-term context. Start with:

> 你现在使用 fix-work 工作流。（Now using the fix-work workflow.）
> Bug: <describe>

---

## Credits & inspiration

- Seven hard prohibitions + mode selection + TDD RED discipline: shape adapted from field-tested team conventions.
- HIT/MISS/PATTERN/REJECT four-tag model: borrowed from [NOUS Hermes](https://nousresearch.com) experience-replay patterns.
- Harness LOW/MED/HIGH grading + N-recurrence layer escalation: original to this skill, forged from 20+ real-world regressions.
- Companion skills this references: `fix-frontend` (CSS/layout), `debug-help` (stuck-loop break), `gstack-investigate` (4-phase root cause).

---

## License

MIT. Use it, fork it, improve it. If you discover a new PATTERN worth adding to the seed log, PRs welcome.

---

## Roadmap

- [ ] English version of evolution.template.md (current has Chinese seeds)
- [ ] Pre-push hook generator (Phase 6 Ship Gate auto-install)
- [ ] Session-capture hook for auto Phase-8 write-back (inspired by haddock-development/claude-reflect-system)
- [ ] Metrics exporter — how many HIT vs MISS over 30 days = skill intelligence curve
