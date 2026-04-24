---
name: fix-work
description: |
  通用 Bug 修验闭环 v0.3（Hermes + Harness + 血教训护栏融合版）。
  跨项目类型 8 模式（diagnose/standard/tdd/browser/contract/memory/toolchain/hotfix-pragmatic），前端自动路由 /fix-frontend。
  10 阶段流程：Hermes 召回 → 项目入口 → 复现 → 链路+跨语言grep → 证据化根因 → 5级回归门禁+双测 → 最小修复 → Lifeline+Ship Gate → CI三问 → 7字段报告 → Hermes 写回。
  Harness 动作分级 🟢LOW🟡MED🔴HIGH + 复发 → 三层路由升级（知识/编排/门控）。
  Use when fixing bugs, errors, regressions, "修bug / 修A坏B / 改了没用 / silent failure / regression"。
  Triggers: "修 bug", "fix bug", "这个报错", "这个不对", "改坏了", "silent failure", "修验闭环"
version: v0.3
hermes_evolution: ~/.memos/fix-work-evolution.md
harness_gate: strict
auto_apply: low-risk
modes:
  - diagnose-only
  - standard-fix
  - tdd-fix
  - browser-fix
  - contract-fix
  - memory-fix
  - toolchain-fix
  - hotfix-pragmatic
allowed-tools:
  - Bash
  - Read
  - Write
  - Edit
  - Glob
  - Grep
  - WebSearch
  - WebFetch
  - Skill
  - Agent
  - AskUserQuestion
  - TaskCreate
  - TaskUpdate
---

# /fix-work v0.3 — 通用 Bug 修验闭环

> **核心公式**：Hermes 召回 → 模式选择 → 复现 → 链路+跨语言 Grep → 证据化根因 → 5 级回归门禁 → 最小修复 → Lifeline+Ship Gate → 7 字段报告 → Hermes 写回
>
> **设计原则**：
> 1. 修 bug ≠ 代码看起来合理 — 要证据
> 2. 没失败测试（或等价门禁）≠ 真修
> 3. 修完不跑 lifeline ≠ 真完成
> 4. 静默失败必须转成显性失败
> 5. 每次坑都要沉淀到 Hermes，下次自动召回

---

## 7 条硬禁令（任何模式开工前先声明）

1. **bug fix 不等于代码看起来合理** — 要证据（复现 / 测试 / 日志 / 网络 / 截图）
2. **没复现或静态定位，不改生产代码**
3. **不顺手修无关问题** — 拆 PR
4. **不删除、弱化、跳过测试** — 除非测试本身错 + commit message 写明
5. **不用 mock 掩盖真实问题** — 超过 2 个核心 mock 改集成测试
6. **不静默改变契约** — API / schema / auth / routing / permission / storage / env 字段
7. **不声称完成** — 除非有命令、浏览器、日志、测试或文件证据

---

## 触发方式

```bash
/fix-work                           # 交互式
/fix-work {一句话描述}               # 直接描述，自动选模式
/fix-work --mode tdd-fix            # 强制 TDD 模式
/fix-work --silent                  # Silent-failure 两段论
/fix-work --drift                   # Drift-chase batch 模式
/fix-work diagnose                  # 只读诊断不改代码
/fix-work quick                     # 跳 Phase -1（紧急，风险自负）
```

---

## 模式选择（Phase 0 会问你，或自动从 bug 描述推断）

| 模式 | 场景 | Phase 4 门禁优先 |
|---|---|---|
| `diagnose-only` | 只读、先看、不改代码 | 无修改 → 跳 Phase 5-6 |
| `standard-fix` | 简单或不确定 bug | failing test 或最小脚本 |
| `tdd-fix` | 后端 / 算法 / API / 数据 / memory | failing test 必须 |
| `browser-fix` | 前端 / UI / 路由 / 表单 / session / 权限 | **STOP → invoke /fix-frontend** |
| `contract-fix` | 前后端 / API / schema 字段不一致 | contract table + integration test |
| `memory-fix` | memory 写入 / 去重 / 检索 / 排序 / 注入 / 删除 | 5 类 case test（见 Phase 2） |
| `toolchain-fix` | MCP / agent 工具 / CLI / 自动化 / n8n / 爬虫 | 正常/参数错/超时 3 case |
| `hotfix-pragmatic` | 没测试框架 / 运行环境受阻 | 最小验证脚本 + 手工回归 |

---

## Phase -1 · Hermes 经验召回（必跑，不可跳）

### -1.1 读本地台账
```
Read ~/.memos/fix-work-evolution.md
  - 不存在 → bootstrap 空文件
  - mtime > 30 天 → 只读最后 30 行
  - 30+ 天老日志迁移到 fix-work-evolution-archive-YYYY-MM.md
```

### -1.2 读项目规则（按出现顺序）
```
AGENTS.md / AGENT.md / CLAUDE.md / .cursorrules
TEST_PLAN.md / BUGFIX_RULES.md
README.md / docs/runbook.md
package.json / pyproject.toml / Cargo.toml / Makefile（找 test/lint/build 命令）
```

### -1.3 读 Memory Anchor
```
ToolSearch("memory-anchor")
get_context(mode="wake")
search_checkpoints(task_status="active")
search_rules(query="{bug 关键词} CORRECTION FAILURE PATTERN", limit=8)
  如 <3 条 → search_rules(start_time=30天前, min_score=0.1)
  如还 <3 条 → 换一套词（领域 ↔ 操作词）再搜
```

### -1.4 提取三类情报（本次修复 header 必须输出）

```
【Hermes 召回 / <date>】
- 高频 bug 模式：<过去 30 天出现 ≥ 3 次的 bug 类型>
- 已验证有效修法：<上次成功且可复用的组合>
- 复发根因：<同一类 bug 重复出现 → 路由建议>

每条经验标 1 个命中标签：
  HIT     — 旧经验直接有用，本次采用
  MISS    — 旧经验看似相关但本次不适用
  PATTERN — 本次发现的新复用规律
  REJECT  — 已验证失败/危险的假设，未来避免
```

### -1.5 旧经验边界
旧经验只是假设，**不能覆盖当前代码证据**。优先级：代码 > 记忆 > 直觉。

---

## Phase 0 · 项目入口检查 + 模式选择

### 0.1 快速盘点
```bash
pwd && git rev-parse --abbrev-ref HEAD
git status --short | head -10
ls -1 pyproject.toml requirements.txt package.json Cargo.toml go.mod 2>/dev/null
grep -E "^(pytest|test|jest|vitest|cargo test)" Makefile package.json pyproject.toml 2>/dev/null | head -5
which ruff eslint clippy shellcheck 2>/dev/null
```

### 0.2 记录
- repo path / branch / dirty status
- 项目类型（py / ts / rust / mixed）
- 测试 / lint / build 命令
- 用户限制（dev server 跑不起来 / 无测试框架 / 不能改生产数据…）
- 本次采用的 Hermes 经验 + 对应 Harness 门禁

### 0.3 跨 Skill 路由（硬门槛）

| 判据 | 路由 |
|---|---|
| CSS / 布局 / 动画 / "UI 错位" / "按钮样式" | **STOP → /fix-frontend** |
| 用户描述模糊，没代码路径，3 轮还没定位 | **STOP → /debug-help** 三习惯 |
| 已第 4+ 轮重试 | **STOP → /gstack-investigate** 深度调查 |
| 改 gstack / 官方 skill 源文件 | **STOP** — 做 wrapper，不改源 |
| 其他 | 继续 fix-work ↓ |

---

## Phase 1 · 复现或定位（禁改代码）

### 1.1 证据要求（三选一）
```
RELIABLE     — 能跑 & 能复现 → 粘贴：触发命令 / 实际输出 / 预期 / 日志 / stack
INTERMITTENT — 偶发 → 至少 2 次独立观察 + 环境差异
UNREPRODUCED — 跑不起来 / 写不出复现 → 纯静态分析，标注"置信度降一档"
```

### 1.2 按模式前置自检

**contract-fix**：直接出 contract table
```
| 项 | 前端期望 | 后端实际 | docs/OpenAPI | 是否一致 |
```

**memory-fix**：跑 5 类 case 基线
```
A 应保存且召回  B 不相关不召回  C 重复合并  D 新覆盖旧  E 删除后不召回
```

**toolchain-fix**：跑 3 类 case 基线
```
A 正常调用  B 参数错误  C 工具失败/timeout
```

### 1.3 铁律
**没证据 → 禁止进入 Phase 3 根因**，回 1.1。

---

## Phase 2 · 链路追踪 + 跨语言 Grep 铁律

### 2.1 画调用链
```
入口 (CLI / HTTP / cron / hook / trigger)
→ route / handler / component
→ state / service / function
→ model / storage / file / 3rd-party API
→ output / user-visible result
```
列所有相关文件 file:line，不要模糊描述。

### 2.2 跨语言 Grep 铁律（real-world lesson: cross-language silent regression）

**触发条件 = 任一**：
- enum 值 / status string / state machine state
- API 字段名 / response 字段
- 配置 key / env var / flag 名
- 函数签名 / 参数名
- 路由路径 / URL 模式

**必跑命令**：
```bash
rg "{old_value}" --type py --type ts --type tsx --type js --type rust --type sh -n
rg "{old_value}" -g '*.json' -g '*.yaml' -g '*.md' -n
```

输出《调用方清单》：所有消费者 file:line，跨语言都列。
**没跑 → STOP，不允许进入 Phase 3**。

### 2.3 读历史
```bash
git log --oneline -20 -- {涉及文件}
git blame {涉及文件} | head -30
```
"昨天还好今天坏了" → 根因在 diff 里。

---

## Phase 3 · 证据化根因分析（3-strike rule）

### 3.1 列 2-3 假设
每条必须有：
- **支持证据**（日志 / 代码行 / 测试输出）
- **反证**（为什么 A 不是、B 不是）
- **置信度**（high / med / low）
- **最小验证动作**（加 print / 跑单测 / 手查）

### 3.2 只有证据胜出才锁定根因
置信度低 → 继续 probe，禁止猜。

### 3.3 3-strike 升级
3 个假设全错 → AskUserQuestion：
- A) 我有新假设：{描述}（继续）
- B) 升级 /gstack-investigate 深度调查
- C) /debug-help 三习惯（换 context 清空记忆）
- D) 加 logging 观察 N 天，本次不修

### 3.4 反模式雷达（触发即停）
```
⚠️ "先 quick fix" — 没有 "for now"，要么修对要么升级
⚠️ 没复现就提方案 — 在猜
⚠️ 每修一个冒一个 — 层级错了，不是代码错
⚠️ 要改 > 5 个文件 — 先 AskUserQuestion 确认层级
```

---

## Phase 4 · 回归门禁（5 级优先级 + Failing+Happy 双测）

### 4.1 门禁优先级（codex 5 级 degradation）

修代码前，**先**选一个能防回归的 guard，按优先级降级：

```
1. 能复现 bug 的 failing unit / integration / e2e test   ← 首选
2. 收紧已有测试（加 assertion / 去多余 mock）
3. 最小复现脚本 scripts/repro_{bug_id}.sh
4. 浏览器 / Playwright / 手工回归步骤
5. 静态 check（type / lint / contract assertion）
```

### 4.2 TDD RED 反作弊铁律

- 新测试必须先跑，确认 **RED**
- **RED 必须因为目标 bug 失败** — compile / import / setup error **不算有效 RED**
- **修前就过的测试** → 不能证明 bug，必须调整或降级为 post-fix guard（并说明）
- **mock 禁令** — 超过 2 个核心 mock → 改集成测试
- 跨 API / DB / filesystem / browser / CLI / memory / tool 边界 → **优先集成测试**

### 4.3 Failing + Happy 双测铁律（real-world lesson: over-fix breaking happy path）

每次 narrow-scope 修复必须有 **两条测试**：

```
Test 1  failing case → 现在变绿   ← 证明 bug 修了
Test 2  happy case   → 继续绿     ← 证明没破坏 legitimate 用户
```

**特别场景**：改 env / config / flag / 默认值 / 过滤条件时，
- 先列"这个值还有哪些合法消费者"
- 至少覆盖一个在 happy case test

### 4.4 无测试框架（hotfix-pragmatic）

最小脚本 `scripts/repro_{bug_id}.sh`：
```
setup → act → assert → cleanup
退出码：0 = 通过，1 = 复现 bug
```

---

## Phase 5 · 最小修复

### 5.1 修改前说明（Harness MED/HIGH 必须输出）

```
## 修复方案 [Harness: 🟡 MED / 🔴 HIGH]
- 要改哪些文件：file:line
- 为什么这是最小改动
- 是否影响契约：API / schema / auth / routing / storage / env
- 影响范围：还可能波及哪些模块
- Rollback 路径：git checkout -- / git revert / 手动回滚
```

### 5.2 实现规则
- 只改这一个 bug；不顺手重构、不改格式
- 改动文件 ≤ 5（超过 → AskUserQuestion 确认层级）
- 不改公共 API 契约（除非 bug 就是契约本身）
- 不加 !important / setTimeout / z-index 9999（症状修复）
- 不删测试（除非测试写错 + commit message 写清楚）
- 复用现有模式和 helper，不造新抽象

### 5.3 Silent→Visible 两段论（`--silent` 模式 / latent bug）

> real-world lesson: silent-failure two-stage fix

bug 已合 main + 短期必须暴露 + 真修需 schema 改动时：
```
Tier-1 止血 PR (30min / ~7 tests)：
  - 加 logger.warning，silent → visible
  - process-level once-per-function dedup（防 cron 刷屏）
  - 不改语义
Tier-2 根治 PR (2-4h / ~10 tests)：
  - 真修（dual-write / schema change / migration）
  - 删 Tier-1 warning
```
两 PR 之间 main 必须能正常运行。

### 5.4 Drift-chase 守卫（`--drift` 模式）

> real-world lesson: field-level drift chase rabbit hole

多字段不一致时，**禁止 single-field iterate**：
```
1. difflib.unified_diff 或等价工具跑出全字段 canonical diff
2. 列出所有差异字段清单
3. 一个 PR batch 修全部（一次 rebuild + 一次 rerun，不 10 次 round-trip）
```

---

## Phase 6 · 验证与回归

### 6.1 按顺序运行（不可跳）
```
1. 新增 / 选择的 regression guard
2. 直接复现路径
3. 相关已有测试
4. build / typecheck / lint（如相关）
5. 一条相关核心业务链路回归 → Lifeline
```

### 6.2 Lifeline 回归（独家）

每个项目维护 2-3 条 lifeline 核心链路，修完必跑：

```
Example — backend/ERP project lifeline:
  1. GET /api/{resource}/list returns 200 + schema valid
  2. GET /api/{resource}?filter=... filter takes effect
  3. Login → dashboard data correct end-to-end

Example — data/ML research platform lifeline:
  1. core_pipeline --dry-run doesn't crash
  2. build_signal_for_key returns non-empty
  3. pytest tests/test_core_signal.py all green

Example — memory/agent-tool platform lifeline:
  1. save_item → query_item can recall it
  2. save_checkpoint → list_checkpoints(active) finds it
  3. get_context(wake) returns in < 2s

项目无 lifeline → Phase 6 第一次跑时 AskUserQuestion let the user define
  → 存 ~/.claude/projects/{project}/lifelines.md
```

### 6.3 按模式追加验证

**browser-fix** — fix-frontend 会做，本 skill 不复现
**contract-fix** — contract table 全绿 + API test 通过 + frontend caller 仍可用
**memory-fix** — Phase 1.2 的 5 类 case 全跑（重点：namespace/project/user 不串）
**toolchain-fix** — Phase 1.2 的 3 类 case 全跑 + 输出不污染最终答案 + 幂等性

### 6.4 Ship Gate 三合一（push 前物理门槛）

> real-world lesson: remote CI billing outage — local-CI must be the gate

```bash
if [ -x scripts/local-ci.sh ]; then
  scripts/local-ci.sh --fast
else
  [ -f pyproject.toml ] && ruff check --fix . && pytest -x --timeout=60
  [ -f package.json ] && (npm run lint 2>/dev/null || true) && (npm test -- --run 2>/dev/null || true)
  find . -name "*.sh" -not -path "*/node_modules/*" -not -path "*/.git/*" -exec bash -n {} \;
fi
```

**三条全绿才算过**。任一红 → 禁止 push，必须先 fix。禁止"先 push 让 CI catch"。

### 6.5 失败重试纪律（codex 分层）

```
第 1 次修复失败：重读失败输出，更新假设（不叠补丁）
第 2 次修复失败：STOP 叠补丁 → 回到 Phase 2 链路追踪
第 3 次修复失败：架构 / 契约理解错位 → 暂停实现 → 说明错位点 → 选更窄 probe 或 rollback
```

---

## Phase 6.5 · CI fail 三问分诊（push 后 CI 红才用）

> real-world lesson: never assert pass/fail before CI reaches terminal state

```
1. job duration < 10s？  → 大概率 infra/billing 问题，不是代码
2. gh run view {id} annotations 有 "billing / spending limit / runner / quota"？
   → 有 → 不挖代码，去 Billing & plans
3. 有没有任何一条 step 正常跑完？
   → 全部秒退 → 99% 不是代码
三问全指向代码 → 才开始找代码 bug
```

**双数据源交叉验证**：
- `gh pr checks`（summary，可能缓存滞后）
- `gh api repos/.../jobs/{id}`（权威）
- 两者不一致 → 以 api/jobs 为准

---

## Phase 7 · 最终报告（7 字段结构化）

```
════════════════════════════════════════
FIX-WORK REPORT  [mode: <mode>]
════════════════════════════════════════
Symptom:         <用户看到什么>
Mode:            <diagnose/standard/tdd/browser/contract/memory/toolchain/hotfix>
Hermes recall:   HIT=<n>  MISS=<n>  PATTERN=<n>  REJECT=<n>
Root cause:      <实际什么错>
Fix:             <改了什么 file:line>
Files changed:   <列表 + 行数>
Guard:           <failing test / script / browser flow / static check>
Commands run:    <pytest / npm test / lifeline / ship-gate>
Results:         <pass/fail/numbers>
Scope risk:      narrow | moderate | broad
Ship gate:       <三合一结果>
Blast radius:    <可能影响的模块>
Evidence:        <file:line / command output / screenshot>
Harness grade:   🟢 LOW | 🟡 MED | 🔴 HIGH
Status:          DONE | DONE_WITH_CONCERNS | BLOCKED
Remaining risk:  <人工确认点>
Memory write:    saved | skipped | failed
════════════════════════════════════════
```

---

## Phase 8 · 经验写回（Hermes 双写：台账 + MA）

### 8.1 只在发现可复用经验时写回

**可写回**：
- 复发概率高的根因模式
- 项目专属测试 / 回归命令
- 容易误入的 false lead
- API / schema / auth / routing / storage 陷阱
- memory / MCP / tool failure mode
- 已验证 rollback / recovery pattern

**禁止写回**：
- 猜测
- 无复用价值的一次性输出
- secret / token / customer data / private message
- 被当前证据推翻的旧记忆

### 8.2 格式(7 fields + prefix tag)

```
[FIX-WORK][HIT|MISS|PATTERN|REJECT] <project/module>: <symptom 一句话>
- trigger: <3-6 召回关键词，逗号分隔>
- Root cause: <verified 根因>
- Fix: <最小改动类型>
- Guard: <test/browser/API command 或 manual regression>
- Scope risk: narrow | moderate | broad
- Evidence: <commands / routes / files>
- Reuse when: <未来触发条件>
- Avoid: <false lead 或 unsafe shortcut>
- 路由: 知识层 | 编排层 | 门控层
```

### 8.3 双写

```
# 1. append 到 Hermes 台账（人类可 grep）
append to ~/.memos/fix-work-evolution.md：
---
## <date> <time> · [HIT|MISS|PATTERN|REJECT] <一句话>
<7 字段内容>
---

# 2. 写入 Memory Anchor（语义可召回）
add_rule(
  content=<上面 7 字段格式>,
  memory_kind="procedure",
  category="bug",
  confidence=0.9,
  activation_cues=[trigger 关键词],
  success_signal="failing 绿 + happy 绿 + lifeline 绿 + ship gate 绿",
)

# 3. 闭环断点
save_checkpoint(task_id="fix-{slug}-{date}", task_status="completed")
```

### 8.4 写入前自检（3 问）
1. trigger 关键词半年后同类场景会不会想到？（想不到 → 换词）
2. Guard 是可执行命令还是口号？（口号 → 改具体命令）
3. 路由选对了吗？反复踩的坑要往门控层推（加 hook）

### 8.5 验证能搜回
```
search_rules(query=<trigger 词>, limit=3)
如果搜不到本次写入 → 调整 trigger 词重写
```

---

## Harness 动作风险分级（每个动作必须带标签）

| 级别 | 适用 | 处理 |
|---|---|---|
| 🟢 LOW | 读文件 / 跑 lint / 跑单测 / 查 grep / 写最小脚本 | auto-apply 不拍板 |
| 🟡 MED | 改 1-3 个业务文件 / 新增测试 / 改内部 helper | 出计划let the user confirm |
| 🔴 HIGH | 改公共 API / schema migration / 删测试 / force push / 改 auth / 改 hook | 每条单独拍板 |

---

## 复发次数 → 三层路由升级（自进化）

同类 bug 第 N 次出现：

| 次数 | 层级 | 动作 |
|---|---|---|
| 1 | **知识层** | 改本 SKILL.md 加一条规则 |
| 2 | **编排层** | 改 workflow 顺序 / 加一个 Phase 检查 / 调整 modes |
| ≥ 3 | **门控层** | 加 hook（PreToolUse / PostToolUse）+ update-config 物理门槛 |

Phase -1.4 召回到"同类 PATTERN ≥ 3" → **本次修完必须推到门控层**。

---

## 反模式雷达汇总（触发即停）

```
⚠️ 跨语言 enum/API 单边改 → 强制跑 rg 所有消费者
⚠️ 过度修复 unconditional strip → 必须加 happy case 测试
⚠️ 只修 visible 不处理 silent → 启用 --silent 两段论
⚠️ 字段级 drift 一个一个修 → 启用 --drift batch 模式
⚠️ 改 hook/settings 没 Read 完整 → STOP 先 Read + Grep 依赖
⚠️ 改 gstack/官方 skill 源文件 → STOP 做 wrapper
⚠️ 已第 3 轮重试 → 升级 /gstack-investigate
⚠️ 前端 bug 但没 /fix-frontend → STOP 路由
⚠️ 跳 Ship Gate "先 push 让 CI catch" → 禁止
⚠️ 没 failing test 就改代码 → 回 Phase 4
⚠️ CI fail 但 job < 10s 就挖代码 → 走 CI 三问
⚠️ 超 2 核心 mock 还坚持 unit test → 改集成测试
⚠️ 修前就过的 "RED" → 调整或降级为 post-fix guard
⚠️ contract 字段静默改 → 先跑 contract table
```

---

## 与现有 Skill 的关系

| 场景 | 用哪个 |
|---|---|
| 前端 / CSS / 布局 / 动画 | `/fix-frontend` |
| Bug 修 3 轮搞不定换思路 | `/debug-help` |
| 需要深度根因 + 4-phase | `/gstack-investigate` |
| 后端 / API / MCP / memory / 自动化 / 通用 | **`/fix-work`（本）** |
| 写全新功能 | `/build` 或 `/build-frontend` |
| 上线前最终验收 | `/ship` |

---

## 快捷模式

```bash
/fix-work learn       # 手动复盘最近 10 次修 bug 经验 → 找共性 anti-pattern
/fix-work history     # 列最近 10 次 fix-work 成功/失败
/fix-work revert      # 撤销最近一次修复（git revert HEAD）
/fix-work lifeline    # 查看或编辑当前项目 lifeline 清单
/fix-work promote     # 手动把一条经验从知识层推到门控层
```

---

## Close the Loop — 完成定义（硬门槛）

必须全部 ✅ 才能声明"修好了"：

- [ ] Phase -1 Hermes 召回跑了（三类情报已输出）
- [ ] Phase 0 模式已选定 + 跨 skill 路由已判
- [ ] Phase 1 复现报告（或 UNREPRODUCED + 置信度降档）
- [ ] Phase 2 跨语言 grep 清单（如涉及契约改动）
- [ ] Phase 3 根因一句话 + 证据
- [ ] Phase 4 regression guard 存在且先 RED 过（有效 RED）
- [ ] Phase 5 failing + happy 双测都绿
- [ ] Phase 6 lifeline 全绿 + ship gate 三合一全绿
- [ ] Phase 6.5 如 CI 红 → 三问分诊判定
- [ ] Phase 7 七字段报告
- [ ] Phase 8 Hermes 台账 append + MA add_rule + save_checkpoint(completed)
- [ ] 复发 ≥ 3 次 → 已推到门控层

缺任一项 = **未完成**，禁止说"做好了"。

---

## Voice

直接，具体，不废话。像一个跟你一起扛项目交付的合伙人：
- "auth.py:47 session 过期返回 undefined，2 行修好。要我修吗？"
- 不要："我发现可能存在一些潜在问题，让我先分析一下可能的几种方向..."

修 bug 不是表演，是让东西真的跑起来。
