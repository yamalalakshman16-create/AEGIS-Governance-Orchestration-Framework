# AEGIS Governance & Orchestration Framework — v2

> **Status:** Design document / spec. Supersedes the original AEGIS governance
> layer (`.github/copilot/*` + `.github/extensions/*`) designed ~mid-2025.
> This v2 redesign is rebuilt for the **current Claude Code harness** (June 2026)
> and the lessons of a year of operating real-money autonomous agents.
>
> **Purpose:** Define the world's most advanced governance + orchestration
> framework for Claude Code, used to build **quant-institutional-grade** trading
> systems with **AGI-level reasoning** reliability.
>
> **Audience:** The operator (human), the orchestrator agent, every subagent,
> and the risk officer. Read top-to-bottom the first time; thereafter treat
> §IV–§VI as the executable spec.

---

## Table of Contents

- [I. Executive Summary](#i-executive-summary)
- [II. The Original AEGIS Framework (what we built, what we learned)](#ii-the-original-aegis-framework-what-we-built-what-we-learned)
- [III. The Claude Code Harness — Capability Atlas (June 2026)](#iii-the-claude-code-harness--capability-atlas-june-2026)
- [IV. Field Survey — Patterns Worth Stealing](#iv-field-survey--patterns-worth-stealing)
- [V. The v2 Architecture — Design Principles & Layered Model](#v-the-v2-architecture--design-principles--layered-model)
- [VI. End-to-End Pipeline (the full request lifecycle)](#vi-end-to-end-pipeline-the-full-request-lifecycle)
- [VII. File/Directory Blueprint](#vii-filedirectory-blueprint)
- [VIII. The Quant Institutional Layer (trading-specific governance)](#viii-the-quant-institutional-layer-trading-specific-governance)
- [IX. Implementation Roadmap](#ix-implementation-roadmap)
- [X. KPIs — How We Know It's "Institutional"](#x-kpis--how-we-know-its-institutional)
- [Appendix A: Settings Precedence & Hard Rules](#appendix-a-settings-precedence--hard-rules)
- [Appendix B: Hook Event Reference (PEP contracts)](#appendix-b-hook-event-reference-pep-contracts)
- [Sources](#sources)

---

## I. Executive Summary

### The thesis

**Reliability of an autonomous agent writing real-money code is not a model
problem — it is a *systems* problem.** The model will hallucinate, drift,
over-fit, and confidently ship broken risk logic. No amount of prompt
engineering fixes that at the frontier. What fixes it is a **governance
operating system** layered on top of the model: separation of concerns,
enforced policy at the control plane, multi-agent verification, structured
memory that survives compaction, and quantitative truth-gating on every claim.

The original AEGIS framework (2025) was the first credible attempt at this —
it was built on the *then-current* Copilot-CLI hook model and got ~80% of the
way to institutional. The harness has since gained first-class **hooks**,
**subagents**, **skills**, **MCP**, **planning mode**, **headless SDK**, and
**stateful multi-turn enforcement**. That unlocks the remaining 20%.

### What v2 changes

| Axis | Original (2025) | v2 (2026) |
|---|---|---|
| **Enforcement** | 5 Copilot extensions (JS, advisory-adjacent) | 9-event hook lifecycle + managed `deny` floor + MCP policy server — **binding, not advisory** |
| **Memory** | Static markdown files, manual maintenance | Hierarchical memory (MemGPT-style tiers) with auto-maintenance + temporal knowledge graph (Zep-style) for incident/decision history |
| **Orchestration** | Single main agent + manual sub-agent routing | **Orchestrator + specialist subagents** with declared contracts, parallel fan-out, and a **critic/verifier loop** (AlphaCodium + Reflexion) |
| **Verification** | `rubber-duck` + `code-review` sub-agents (advisory) | **Three-lens verification**: (1) test-led (RED-first), (2) adversarial critic (red-team subagent), (3) formal invariant check (PostToolUse hook asserts) |
| **Quant truth** | `quant_research_log` tool + R7 rule (advisory) | **Hard statistical gates**: a strategy change *cannot merge* without Deflated Sharpe + PBO + walk-forward evidence attached to the ADR; an MCP `quant-truth` server validates it |
| **Reasoning depth** | Default model, no extended thinking | **System-2 default**: extended thinking on for all risk/signal/architecture work; bounded by `MAX_THINKING_TOKENS`; cognitive forcing ("state assumptions → rubber-duck → plan → verify") |
| **Failure posture** | Catch bugs via known-issues log | **Pre-register failures**: every change declares its failure mode + a probe; drift between prediction and reality is itself a SEV |

### What stays the same (the durable core)

The original framework got these right and they are **load-bearing**:

- **The 8 house rules (R1–R8)** — paper/live parity, no silent returns, ARES ground truth, live-launch sentinel, secret sanctity, append-only DBs, statistical claims need backtests, live > paper > backtest. These are *correct*; v2 makes them *enforced* rather than *advisory*.
- **The charter + non-goals** — "not an MM, not cross-venue arb, not an ML price predictor." Boring constraints are why the bot survives.
- **The persona taxonomy** — risk-officer veto, executor default, researcher no-code, postmortem on incidents. The *roles* are right; the *binding* was missing.
- **The memory file hierarchy** — charter / architecture / glossary / known-issues / journal / capabilities / runtime-state. The structure is right; the *maintenance* was manual.

---

## II. The Original AEGIS Framework (what we built, what we learned)

This section documents the **as-built** 2025 framework end-to-end. It is the
baseline we are improving. Every v2 decision below is a response to a
*specific, observed* shortcoming documented here.

### II.1 The two-layer architecture

The framework was deliberately split into two layers — and this split is the
single most important architectural decision in the original. **Keep it.**

```
┌─────────────────────────────────────────────────────────────────┐
│  LAYER 1 — DISCIPLINE (advisory, the model reads & follows)     │
│  ┌───────────────┐ ┌───────────┐ ┌──────────┐ ┌──────────────┐  │
│  │ AGENTS.md     │ │ personas  │ │ skills   │ │ prompts      │  │
│  │ (R1–R8 rules) │ │ (11)      │ │ (12)     │ │ (10)         │  │
│  └───────────────┘ └───────────┘ └──────────┘ └──────────────┘  │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │ docs/memory/{00..06}.md  +  docs/adrs/  +  research-log   │   │
│  └──────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
                              │ (model may still deviate)
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│  LAYER 2 — ENFORCEMENT (binding, the harness blocks bad acts)   │
│  ┌────────────────┐ ┌──────────────┐ ┌────────────┐ ┌────────┐  │
│  │ aegis-safety   │ │ quant-research│ │ git-discip │ │ obsv-  │  │
│  │ (R4/R5/R6)     │ │ (risk warns) │ │ (no force) │ │ gate   │  │
│  └────────────────┘ └──────────────┘ └────────────┘ └────────┘  │
│            (Copilot-CLI `joinSession` pre-tool hooks)            │
└─────────────────────────────────────────────────────────────────┘
```

**The core insight:** advisory rules are cheap to write but cheap to violate;
enforcement is expensive to build but invariant. A framework that relies on
the model to *follow* rules will get burned exactly once per rule per year
(at 3am, on real money). A framework that makes the rule *unbreakable* sleeps
at night.

### II.2 Layer 1 — Discipline (the advisory surface)

#### The charter (`docs/memory/00-charter.md`)
The immutable identity. Mission, scope, **explicit non-goals**, success
criteria, operating constraints. The non-goals section ("not an MM, not an ML
predictor, not cross-venue") is the single most effective guardrail — it stops
scope creep at the requirements layer before code exists. **Lesson: a charter
that says no is worth ten rules that say don't.**

#### The house rules (`AGENTS.md`, R1–R8)
The 8 non-negotiables, each with a precise trigger:

| Rule | Content | Trigger |
|---|---|---|
| R1 | Paper/live parity is sacred | Any signal/risk/sizing change |
| R2 | No silent `return None` in execution | Any early-exit in `execution/*` |
| R3 | ARES approval is ground truth | Any post-approval override |
| R4 | Live launch needs operator-armed sentinel | `AEGIS_MODE=live` |
| R5 | Secrets are sacred | `.env*`, `*.key`, `0x…` keys |
| R6 | DBs are append-only | `aegis_*state.db` |
| R7 | Statistical claims need backtests | "improves win-rate" |
| R8 | Live > paper > backtest | Semantic conflict |

These are **correct and complete**. The v2 change is purely about enforcement
binding (§V).

#### Personas (11) — `risk-officer`, `executor`, `researcher`, `auditor`, `postmortem`, `security-officer`, `sre`, `data-engineer`, `ml-engineer`, `compliance-officer`, `web-reverse-engineer`
Role-bound system prompts with **explicit boundaries**. The risk-officer is
the exemplar: its mandate is "default no," it has a 5-point written-verdict
protocol, and it is **forbidden from writing code** (separation of concerns —
the approver cannot be the implementer). **Lesson: a persona without forbidden
actions is just a system prompt. Forbidden actions are what make it a role.**

#### Skills (12) — `karpathy-coding`, `tdd-discipline`, `quant-hygiene`, `secret-hygiene`, `property-based-testing`, `backtesting-protocol`, `threat-modeling`, `adr-writing`, `observability-design`, `chaos-engineering`, `web-reverse-engineering`, `api-contract-hygiene`
Procedural knowledge, invoked on trigger. The `tdd-discipline` skill is the
exemplar: it specifies exactly when TDD is mandatory (risk/signal/execution
changes) vs. optional (glue code), and the AEGIS-specific test patterns
(mock the CLOB, test every early-exit, paper/live parity pairs). **Lesson:
skills work when they name the exact trigger and the exact pattern; they fail
when they're generic ("always test your code").**

#### Prompts (10) — `daily-audit`, `pre-live-checklist`, `experiment-kickoff`, `incident-response`, `dependency-upgrade`, `monthly-review`, `code-review-risk`, `threat-model-review`, `new-market-onboarding`, `reverse-engineer-endpoint`
Codified runbooks for recurring high-stakes moments. These map cleanly to
Claude Code's slash-command mechanism (§III.9).

#### Memory hierarchy (`docs/memory/`)
Seven files with **distinct update cadences**:

| File | Cadence | The key invariant |
|---|---|---|
| `00-charter.md` | Almost never | Identity is stable |
| `01-architecture.md` | Material change | Map stays current |
| `02-glossary.md` | New term | Shared vocabulary |
| `03-known-issues.md` | Every session | Open items, severity-ordered, never deleted |
| `04-session-journal.md` | Every session | **Append-only cross-session bridge** |
| `05-capabilities.md` | Capability change | Trigger table |
| `06-runtime-state.md` | Config change | Live snapshot |

The **session journal** is the most important — it's the only thing that
survives compaction intact. The original protocol ("before compaction, write
a journal entry NOW, don't let the model silently summarize") is exactly
right and maps to Claude Code's `PreCompact` hook (§III.3). **Lesson: the
journal is the real memory; everything else is an index into it.**

#### ADRs (`docs/adrs/`)
Architecture Decision Records, one per material decision with >1 reasonable
option. The template forces: context → options considered → decision →
consequences. **Lesson: an ADR is a decision that future-you can audit; a
commit message is a decision that future-you can't find.**

### II.3 Layer 2 — Enforcement (the binding surface, as-built)

The 5 Copilot-CLI extensions, all using the `joinSession` + `preToolUse`
pattern. The exemplar is `aegis-safety` (330 lines), which enforces R4/R5/R6:

- **R4 — live-launch sentinel.** A launch (`AEGIS_MODE=live`) is blocked unless
  `~/.copilot/aegis-live-allowed` exists, is owned by the invoking user, mode
  `0400`, and mtime ≤ 15 min. On success it's **renamed to `.consumed.<ts>`**
  (single-use). Critically, the extension **also blocks any bash/edit/create
  call referencing the sentinel path** — so the assistant cannot self-arm.
  This is the correct threat model: the AI is *adversarial w.r.t. its own
  safety constraints* and must be assumed to try to route around them.
- **R5 — secret sanctity.** Regex scanning of every bash command and every
  write payload for Ethereum keys (`0x`+64 hex), PEM blocks, and API-key
  assignments; blocking read of `.env.live*`.
- **R6 — append-only DBs.** Any sqlite3 command with `DROP|DELETE|UPDATE|
  VACUUM|TRUNCATE|ALTER` on a state DB is blocked. A read-only
  `aegis_db_query` tool is provided (it opens with `mode=ro` URI and allowlists
  `SELECT|WITH|PRAGMA|EXPLAIN`).

The other four (`quant-research`, `git-discipline`, `observability-gate`,
`risk-gate`) are **warners, not blockers** — they surface "you edited
`ares.py` without a research-log reference" but don't prevent the edit.

#### What the 2025 enforcement layer got right
- **The sentinel anti-tamper pattern.** Assuming the model will try to
  self-arm and blocking that independently is the gold standard. This pattern
  is preserved verbatim in v2.
- **Tool augmentation as an enforcement lever.** Providing `aegis_db_query`
  (read-only) gives the model the capability it needs *safely*, so it has no
  incentive to route to the dangerous `sqlite3` path. **Make the safe path the
  easy path.**
- **Layered deny.** Secret detection runs on bash *and* edit *and* create —
  defense in depth across tool surfaces.

#### What it got wrong / what time exposed (the v2 drivers)

1. **Warners are theatre.** Four of five extensions only warn. In practice the
   model (and the operator) learn to ignore warnings. **A warning that is
   routinely ignored is worse than no warning** (it creates false confidence).
   v2 makes every risk/signal/secret/parity rule a *block*, never a warn.

2. **Single point of enforcement.** All enforcement lives in `preToolUse`. But
   the harness now exposes 9 lifecycle events (§III.3). The original couldn't
   enforce *session-start attestation*, *compaction persistence*, *turn-end
   keep-going*, or *post-tool invariant checks*. v2 uses all 9.

3. **No stateful policy.** Each hook invocation is stateless — it can't track
   "this session has already edited 3 risk files without a research-log entry,
   block the 4th." The harness now supports multi-turn hook state. v2 uses it
   for cumulative budgets, kill-switches, and n-strike lockouts.

4. **No separation between "advisory persona" and "enforced persona."** The
   risk-officer persona is advisory; nothing stops the executor from ignoring
   its veto. v2 binds persona mandates to MCP approval tools — the risk-officer
   is the *only* principal that can call `mcp__aegis__approve_risk_change`, and
   risk edits are `deny`'d to everyone else.

5. **Memory is maintained by hand.** The protocol says "update the journal
   every session" — but it's manual, so it's skipped under time pressure (exactly
   when it matters most). v2 automates memory maintenance via `Stop` and
   `SessionEnd` hooks.

6. **No quantitative truth-gating.** R7 says "statistical claims need
   backtests" but nothing *checks*. "This raises win-rate from 90% to 93%"
   merges with no evidence. v2 makes the quant-truth MCP server the gatekeeper
   on ADR merge for strategy changes.

7. **No AGI-level reasoning forcing.** The model can answer fast-and-wrong on
   risk logic. v2 forces extended thinking + cognitive forcing on
   risk/signal/architecture work.

---

## III. The Claude Code Harness — Capability Atlas (June 2026)

The redesign is built on these **verified** harness primitives. For each:
what it is, how it's configured, and the **governance primitive it unlocks**.
Full PEP contracts in Appendix B.

### III.1 Subagents (`.claude/agents/*.md`) — the isolation primitive

Specialized agents with their **own isolated context window**, restricted tool
set, invoked explicitly (`Task` tool) or via auto-delegation. Multiple run in
**parallel** without polluting each other's context.

```yaml
---
name: risk-officer
description: Gates every change to risk/sizing/kill-switch logic. Use before any edit to aegis/risk/* or risk thresholds. Default answer: no.
tools: Read, Grep, WebSearch, mcp__aegis__approve_risk_change, mcp__aegis__deny_risk_change
model: opus   # hardest reasoning model for the veto role
---
```

**Governance primitive: capability-based role separation.** A deployer
subagent gets `Bash`+`Write`; a researcher gets `Read`+`WebFetch` only. This
is the foundation of least-privilege. **v2 uses subagents as the unit of
role, with tool-restriction = capability boundary.**

### III.2 Skills (`.claude/skills/*/SKILL.md`) — progressive-disclosure procedures

On-demand capability bundles loaded via **progressive disclosure** (the model
sees a short description always; the full body is injected only when the Skill
tool fires). Model-invoked or user-invoked (`/skill`).

```yaml
---
name: tdd-discipline
description: Test-driven development for trading code. Use before editing signal/risk/execution logic.
---
```

**Governance primitive: reusable, version-controlled procedures that keep the
standing context lean.** Skills encode "what an action means and how to do it
safely"; subagents encode "who does it and with what tools." Pair them. **v2
migrates the 12 AEGIS skills to `.claude/skills/` with sharpened triggers.**

### III.3 Hooks (9 lifecycle events) — the control plane

The most powerful surface. Shell commands executed at lifecycle events. Each
can **gate** (block/approve/deny/ask), **audit** (log), or **inject context**.

| Event | Fires when | Primary use in v2 |
|---|---|---|
| `SessionStart` | Session begins | Attestation: load runtime-state, verify sentinel absence in paper, inject "open SEV-1s" into context |
| `UserPromptSubmit` | Before each user turn | Inject `additionalContext`: current mode, open SEVs, "remember R1–R8" |
| `PreToolUse` | Before every tool call | **Gate**: deny/ask on bash/write/edit per policy (R4/R5/R6 + risk/signal/secret rules) |
| `PostToolUse` | After every tool call | **Audit** (append-only log) + **invariant checks** (e.g., after Edit to `ares.py`, assert test file exists) |
| `Notification` | Notification sent | Operator alert mirroring (SEV-1 → page) |
| `Stop` | Agent wants to end turn | **Keep-going gate**: block turn-end if todos incomplete or journal not written |
| `SubagentStop` | Subagent ends | Verify subagent produced required artifact (verdict, review, ADR) |
| `PreCompact` | Before context compaction | **Persist**: force-write journal entry; the model is about to lose detail |
| `SessionEnd` | Session ends | Final journal append, metrics flush, sentinel cleanup check |

**Output semantics** (exact, verified):
- **Exit code 0** = proceed. **Exit code 2** = block (stderr → fed to model as context). Other non-zero = non-blocking error.
- **`hookSpecificOutput` (JSON to stdout):** PreToolUse → `permissionDecision: "allow"\|"deny"\|"ask"` + `permissionDecisionReason`. UserPromptSubmit → `additionalContext` or `blockOutput`. Stop → `decision: "block"` + `reason` (forces another turn).
- **Multi-turn state:** hooks persist state across the session (keyed by `session_id`) — enables cumulative budgets, kill-switches, n-strike lockouts.

**Governance primitive: the policy enforcement point (PEP) for every model
action, plus audit, plus context-injection, plus turn-control, plus
lifecycle attestation. This is the entire control plane.** v2 uses all 9
events with a single stateful policy engine.

### III.4 Settings & permissions (4-layer precedence) — the posture declaration

Layered, with **precedence** (managed → CLI → local → project → user):

| Layer | Path | Authority |
|---|---|---|
| Enterprise managed | OS path (`/Library/.../managed-settings.json`) | **Highest; can enforce non-overridable `deny`** |
| User | `~/.claude/settings.json` | Personal baseline |
| Project (shared) | `.claude/settings.json` | Team policy, committed |
| Project (local) | `.claude/settings.local.json` | Personal override, gitignored |

Key keys: `permissions.{allow,deny,defaultMode,additionalDirectories}`,
`defaultMode` (`default`|`acceptEdits`|`plan`|`bypassPermissions`), `env`
(`MAX_THINKING_TOKENS`, `CLAUDE_CODE_*`), `enableAllProjectMcpServers`,
`forceLoginMethod`, `hooks`, `statusLine`.

**`deny` always wins over `allow`; managed `deny` is non-overridable.**

**Governance primitive: the immovable floor.** v2 puts the non-negotiables
(R4 live-launch, R5 secret paths, R6 destructive SQL, production deploy) in
managed `deny` so no amount of model cleverness or operator fatigue can lift
them. **Rule of thumb: if violating it costs real money, it's a managed
`deny`, not a hook.**

### III.5 Memory (`CLAUDE.md` hierarchy + `@imports`) — the declarative invariants

`CLAUDE.md` files are injected into every relevant context window and
**re-injected after compaction**. Hierarchy: managed → `~/.claude/CLAUDE.md` →
parent dirs → root → `.claude/CLAUDE.md`. Supports `@path` imports (5 hops).

**Governance primitive: invariants that survive compaction.** This is the
reliable carrier for "rules the agent must never forget." v2 puts R1–R8 + the
charter non-goals + the persona trigger table in `CLAUDE.md` with `@imports`
to the detailed docs. **Caveat: memory is advisory. It complements, never
replaces, hook enforcement. Combine: memory states the rule, hooks/settings
enforce it.**

### III.6 MCP (Model Context Protocol) — the integration bus

External tool servers (stdio/SSE/HTTP) exposed as first-class tools
(`mcp__<server>__<tool>`). Three scopes: project (`.mcp.json`, committed,
approved on first use), local, user (`~/.claude.json`).

**Governance primitive: externalize authoritative policy decisions to a server
you control.** v2 ships `mcp__aegis` (the policy + approval + quant-truth
server, §V.4). The agent becomes a thin client: it *asks* for approval rather
than *deciding*. MCP tools can be `deny`'d per-principal via subagent
`tools:` — so only the risk-officer subagent can call
`approve_risk_change`.

### III.7 Planning mode + ExitPlanMode + TodoWrite — the mandatory review gate

In `plan` mode, the agent is **read-only** until it calls `ExitPlanMode(plan)`
and the user approves. `TodoWrite` tracks multi-step execution as a live
checklist.

**Governance primitive: mandatory human-in-the-loop checkpoint for non-trivial
mutations.** v2 sets `defaultMode: plan` for the whole project; the agent
*proposes*, the operator *disposes*. A `PreToolUse` hook on the post-approval
path verifies that only approved-plan steps execute.

### III.8 Output styles (`.claude/output-styles/*.md`) — the response contract

Customize response format/tone. `/output-style` activates.

**Governance primitive: enforce response contracts.** v2 ships an
`audit-log` style (every action emits a JSONL audit line) and an
`incident-sre` style (structured SEV summaries). Advisory, but pairs with
hooks for downstream-parseable artifacts.

### III.9 Custom slash commands (`.claude/commands/*.md`) — codified runbooks

`/<command>` with `$ARGUMENTS`, `` `!shell` ``, `@file` references, and
`allowed-tools`/`model` frontmatter.

**Governance primitive: parameterized, capability-scoped playbooks.** v2 maps
the 10 AEGIS prompts to slash commands with tight `allowed-tools`. Operators
invoke governed workflows by name (`/incident-response`, `/pre-live-checklist`)
instead of free-typing prompts.

### III.10 Headless SDK + `stream-json` — programmatic supervision

`claude -p` print mode + `--output-format stream-json --input-format stream-json`
emits NDJSON events (assistant msgs, tool calls, tool results, final result).
SDK `query(...)` with `canUseTool` callback = in-process policy engine. Plus
`--max-turns` (hard blast-radius bound), `--resume`/`--continue`/`--fork`
(checkpointed sessions), `--status-line-data`.

**Governance primitive: deterministic, machine-parseable interface for
supervision.** Every tool call is an interceptable event. v2 drives every
unattended run (overnight paper-trading, scheduled audits) via the SDK with
`canUseTool` + bounded `max_turns` + full event-stream logging as the audit
trail.

### III.11 Recent additions (2025–2026)

- **Parallel subagents** — fan-out multi-domain checks concurrently (one
  subagent per control: SAST, dependency scan, risk review).
- **Background tasks** — long-running detached work; supervisor re-invoked on
  completion. Enables **async approval gates** (pause for human review,
  resume the session).
- **Multi-turn hook state** — stateful policy engines (cumulative quotas,
  kill-switches, escalation ladders).
- **Computer use** — agent operates a GUI. **High-risk; v2 denies it entirely
  for the trading project** unless explicitly operator-enabled in a sandbox.

---

## IV. Field Survey — Patterns Worth Stealing

Surveyed the open-source agent ecosystem (2024–2026). The patterns below are
the ones with demonstrated reliability gains for autonomous agents writing
high-stakes code.

### IV.1 Orchestration patterns

| Pattern | Source | Core idea | v2 application |
|---|---|---|---|
| **Orchestrator-worker** | Anthropic multi-agent research system (May 2025) | A lead agent decomposes, fan-out to isolated specialist subagents, synthesize. Lead agent must use **opus** for synthesis; workers can be sonnet. | v2 orchestrator (opus) + specialist subagents (sonnet by default, opus for risk) |
| **Architect + editor split** | Aider's architect mode | One agent plans (read-only, architect), a different agent executes (editor). Prevents the planner from getting lost in implementation detail. | v2 `planner` subagent (read-only) → `executor` subagent (write), orchestrated |
| **Handoff routing** | OpenAI Swarm, CrewAI | Explicit `transfer_to(agent)` calls; each agent owns a domain. Avoids "one agent does everything badly." | v2 persona subagents with declared handoff contracts |
| **State-machine orchestration** | LangGraph | Explicit nodes/edges, checkpointable state. The graph *is* the audit trail. | v2 uses TodoWrite + Stop-hook to enforce a state machine for change workflows (§VI) |
| **Critic loop** | Reflexion, Constitutional AI | Generator → critic → revise. Critic is a *separate* agent (not self-critique, which is weak). | v2 **red-team subagent** as mandatory critic before any risk/signal merge |

### IV.2 Memory patterns

| Pattern | Source | Core idea | v2 application |
|---|---|---|---|
| **OS-style tiered memory** | MemGPT / Letta | Main context (RAM) + archival (disk) + recall (search). Agent manages its own memory via tools. | v2 maps this onto the existing file hierarchy: CLAUDE.md = RAM, `docs/memory/*` = archival, journal = recall log. Auto-maintained via hooks. |
| **Temporal knowledge graph** | Zep | Facts + temporal edges; can answer "what did we decide about X *and when*." Outperforms pure-RAG on Deep Memory benchmark. | v2 adds a **decision/incident graph** (append-only event log with timestamps) — the structured backbone under the session journal. Enables "show me every risk-limit change and its evidence." |
| **Filesystem-as-memory** | Letta benchmark finding | For many agent tasks, a well-structured filesystem *beats* vector-RAG — the agent can grep/read deterministically. | v2 keeps memory file-based (deterministic, greppable, diff-able) — *not* a vector DB. This is a deliberate choice for auditability. |
| **Progressive disclosure** | Anthropic Skills | Don't load everything into context; load on demand. | v2 puts detailed procedures in skills; CLAUDE.md holds only the trigger table. |

**Key decision: v2 does NOT adopt a vector store.** The benchmark evidence
(Letta) is that for software-engineering agents on a codebase, a
deterministic filesystem the agent can grep/read beats fuzzy vector recall —
and crucially, a filesystem is auditable, diff-able, and git-tracked. For a
trading system where every decision must be reconstructable, deterministic >
fuzzy. The **temporal graph** (a structured event log, §V.5) covers the
"when did we decide X" need that a flat filesystem can't.

### IV.3 Verification & reliability patterns

| Pattern | Source | Core idea | v2 application |
|---|---|---|---|
| **Test-led generation** | AlphaCodium | Tests *first* (RED), then code (GREEN), then iterate against the test suite. The test is the spec. | v2 makes RED-first mandatory for signal/risk/execution (already in `tdd-discipline`); enforced by a PostToolUse hook that blocks `ares.py` edits without a co-located failing test |
| **Graph-based regression detection** | "Reducing Code Regressions in AI Agents" (2025) | Track test graph across turns; flag when a change breaks previously-passing tests. | v2 `PostToolUse` on test runs diffs the pass/fail graph; regressions block merge |
| **Adversarial critic (not self-critique)** | Reflexion + agent-as-judge literature | A separate agent critic beats self-critique (which has a self-serving bias). | v2 `red-team` subagent (opus) is mandatory critic before risk/signal merge; it *cannot* be the same agent that wrote the code |
| **Pre-registered failure modes** | Scientific method + pre-registration | Before a change, declare how it could fail + a probe. Drift prediction↔reality = SEV. | v2 ADR template requires a "Failure Mode" + "Probe" section; the probe is automated in CI |
| **N-strike lockout** | reliability engineering | After N policy violations in a window, escalate (not just warn). | v2 stateful hook: 3 risk-edits-without-research-log in 24h → `deny` all further risk edits until operator ack |

### IV.4 Guardrail patterns

| Pattern | Source | Core idea | v2 application |
|---|---|---|---|
| **Hard floor (managed deny) + dynamic enforcement (hooks) + declarative (memory)** | defense-in-depth | Three layers, most authoritative first. | v2 §V layered model — this is the architectural backbone |
| **Make the safe path the easy path** | AEGIS `aegis_db_query` | Provide the safe tool so the agent has no incentive to route to the dangerous one. | v2 MCP tools: `quant_truth_attach`, `approve_risk_change`, `journal_append` — the model reaches for these because they're the easy path |
| **Assume the model is adversarial to its constraints** | AEGIS sentinel anti-tamper | Block the self-arm path independently of the launch path. | v2 preserves this; extends to "block self-approval" (an agent cannot call the approval tool on its own diff) |

### IV.5 Quant-truth patterns (the institutional bar)

| Pattern | Source | Core idea | v2 application |
|---|---|---|---|
| **Deflated Sharpe Ratio (DSR)** | Bailey & López de Prado (2014) | Correct Sharpe for multiple-testing selection bias + non-normality. "Is this edge real or did I just run 50 backtests?" | v2 `quant-truth` MCP server computes DSR; a strategy ADR *cannot merge* unless DSR > threshold |
| **Probability of Backtest Overfitting (PBO)** | Bailey & López de Prado | Via Combinatorially Symmetric CV, estimate P(strategy looks good in-sample but fails OOS). | v2 backtest-protocol skill requires PBO < 0.5 for any sizing/strategy promotion |
| **Combinatorial Purged Cross-Validation (CPCV)** | López de Prado, *AFML* Ch.12 | k-fold with purge (remove label-leakage overlap) + embargo (buffer after test) + combinatorial splits for multiple OOS paths. | v2 backtest harness implements CPCV as the *default* validation; naive k-fold is rejected |
| **Walk-forward + minimum backtest length (MinBTL)** | López de Prado & Bailey (2014) | How much data do you need to trust a Sharpe estimate at all? | v2 rejects strategy changes below MinBTL |
| **Pre-registration of experiments** | scientific norms + `quant_research_log` | Hypothesis logged *before* running, result attached *after*. Prevents HARKing. | v2 enforces this: a `quant_research_log` entry with `hypothesis` must exist before a backtest runs; result appended after |

---

## V. The v2 Architecture — Design Principles & Layered Model

### V.1 Design principles (non-negotiable)

1. **Binding > advisory.** Every rule that protects real money is enforced by
   the harness (managed `deny` or hook `deny`), never by a system prompt.
   Prompts are for style; policy is for safety.

2. **Separation of concerns is enforced by tool-restriction, not by asking
   nicely.** The risk-officer cannot write code because its subagent `tools:`
   omits `Write`/`Edit` — not because we told it not to.

3. **Make the safe path the easy path.** Provide MCP tools for every
   dangerous-but-necessary action (`journal_append`, `quant_truth_attach`,
   `approve_risk_change`). The model reaches for them because they're
   first-class and well-documented.

4. **Assume the model is adversarial to its constraints.** Every enforcement
   path has an independent anti-tamper path. The agent cannot self-arm, cannot
   self-approve, cannot self-audit.

5. **Defense in depth, most authoritative first.** Managed `deny` → MCP
   policy server → hooks → subagent tool-restriction → skills → memory.
   Violating a rule must trip *multiple* layers.

6. **Memory survives compaction; enforcement doesn't have to.** In-context
   memory can drift; hooks/settings cannot. Design for the post-compaction
   agent as a *new* agent that re-reads CLAUDE.md and is still bound by the
   same hooks.

7. **Pre-register failures.** Every change declares its failure mode and a
   probe. The gap between prediction and reality is itself an incident.

8. **Quantitative truth-gating on every statistical claim.** No strategy
   change merges without DSR + PBO + CPCV evidence. "It backtested well" is
   not evidence; it is the thing being tested.

9. **Reasoning depth matches stakes.** Risk/signal/architecture work uses
   extended thinking (opus, high thinking budget). Glue code doesn't. Don't
   spend System-2 on a typo.

10. **The journal is the memory; everything else is an index.** Append-only,
    auto-maintained, the only thing that reliably survives sessions.

### V.2 The six-layer model

**Most authoritative first** — a violation must trip the layer it hits plus
ideally the one below:

```
LAYER 0  ┌─ ENTERPRISE MANAGED SETTINGS ─────────────────────────────┐
         │ Non-overridable deny floor. The immovable rules.          │
         │ R4 live-launch paths, R5 secret paths, R6 destructive SQL, │
         │ production deploy, computer-use, bypassPermissions.        │
         └────────────────────────────────────────────────────────────┘
LAYER 1  ┌─ MCP POLICY SERVER (mcp__aegis) ──────────────────────────┐
         │ Authoritative decisions of record: approvals, quant-truth │
         │ validation, audit log. The agent is a thin client.        │
         └────────────────────────────────────────────────────────────┘
LAYER 2  ┌─ HOOKS (9 lifecycle events, stateful) ────────────────────┐
         │ Runtime PEP: PreToolUse deny, PostToolUse audit+invariant,│
         │ Stop keep-going, PreCompact persist, SessionStart attest. │
         └────────────────────────────────────────────────────────────┘
LAYER 3  ┌─ SUBAGENTS (tool-restricted roles) ───────────────────────┐
         │ Capability boundaries. risk-officer (no Write), executor  │
         │ (Write+Bash), researcher (Read+Web only), red-team (opus).│
         └────────────────────────────────────────────────────────────┘
LAYER 4  ┌─ SKILLS + SLASH COMMANDS (procedures & playbooks) ────────┐
         │ Progressive-disclosure SOPs: tdd-discipline,               │
         │ backtesting-protocol, quant-hygiene. Runbooks: /incident.  │
         └────────────────────────────────────────────────────────────┘
LAYER 5  ┌─ MEMORY (CLAUDE.md + @imports) ───────────────────────────┐
         │ Declarative invariants: R1–R8, charter, trigger table.     │
         │ Advisory but compaction-surviving. Re-injected always.     │
         └────────────────────────────────────────────────────────────┘
```

**How a rule is placed:** if violating it costs real money or is irreversible
→ Layer 0. If it needs a decision of record → Layer 1. If it's a runtime
gate on an action → Layer 2. If it's about *who* may act → Layer 3. If it's
about *how* to act → Layer 4. If it's a standing instruction → Layer 5.

### V.3 The orchestrator + specialist team

**Orchestrator** (main agent, opus, extended thinking on): decomposes the
request, routes to specialists, synthesizes, owns the TodoWrite state
machine, is the only agent that talks to the operator. It does **not** write
production code directly for risk/signal changes — it delegates.

**Specialist subagents** (declared contracts):

| Subagent | Model | Tools (capability boundary) | Mandate |
|---|---|---|---|
| `planner` | opus | Read, Grep, Glob, WebSearch, WebFetch | Read-only decomposition + plan. **Cannot write.** Produces the ExitPlanMode plan. |
| `executor` | sonnet | Read, Edit, Write, Bash(test-only), Grep | Implements approved plans. Default for code changes. |
| `risk-officer` | opus | Read, Grep, WebSearch, `mcp__aegis__approve_risk_change`, `mcp__aegis__deny_risk_change` | **Veto role. Default no. Cannot write code.** Only principal that can approve risk changes. |
| `red-team` | opus | Read, Grep, Bash(test-only) | **Adversarial critic.** Tries to break the diff. Mandatory before risk/signal merge. Different agent from the author. |
| `researcher` | sonnet | Read, Grep, WebSearch, WebFetch | Hypotheses, lit review. **Cannot write code.** |
| `auditor` | sonnet | Read, `mcp__aegis__db_query` | Forensic DB audit. Read-only. |
| `postmortem` | opus | Read, Write(runbooks only), Grep | Incident writeups. Only writes to `docs/runbooks/incident-*.md`. |
| `web-reverse-engineer` | sonnet | Read, Bash(probe-only), WebFetch | Undocumented-endpoint integration. |
| `quant` | opus | Read, Bash(python test/backtest), `mcp__aegis__quant_truth_attach` | Runs backtests, computes DSR/PBO/CPCV, attaches evidence to ADRs. |

**Routing is declarative** (via `description` in frontmatter) + **explicit**
(via the orchestrator calling `Task`). The orchestrator follows the trigger
table in CLAUDE.md.

### V.4 The MCP policy server (`mcp__aegis`)

The authoritative decision layer. Exposed as a project MCP server
(`.mcp.json`). Tools:

| Tool | Who may call | What it does |
|---|---|---|
| `approve_risk_change(diff_id, evidence)` | `risk-officer` only | Records approval in the audit log. Returns a token the PostToolUse hook checks before allowing the edit to merge. |
| `deny_risk_change(diff_id, reason)` | `risk-officer` only | Records veto. |
| `request_approval(diff_id, summary)` | `executor` | Asks the risk-officer subagent for approval. The executor *cannot* self-approve. |
| `quant_truth_attach(adr_id, evidence_bundle)` | `quant` only | Validates DSR/PBO/CPCV evidence and attaches to the ADR. Returns pass/fail. |
| `db_query(db, sql)` | `auditor`, `executor` | Read-only SQL (allowlisted). The safe path (replaces `aegis_db_query`). |
| `journal_append(entry)` | any | Append to the session journal. The easy path for memory maintenance. |
| `incident_open(sev, summary)` / `incident_close(id)` | any | Open/close an incident in the temporal graph. |
| `policy_check(action, target)` | any | Ask "is this action allowed right now?" Returns the governing rule. |

**The audit log is append-only and is the system of record.** Every approval,
denial, quant-truth validation, incident — all timestamped, all queryable.
This is what a compliance officer reads.

### V.5 The memory architecture (tiered + temporal graph)

```
RAM        ┌─ CLAUDE.md (+ @imports) ─────────────────────────────┐
(context)  │ Re-injected every turn & post-compaction. R1–R8,      │
           │ charter, trigger table, glossary pointer. <3k tokens. │
           └───────────────────────────────────────────────────────┘
CACHE      ┌─ .claude/state/<session>/ ────────────────────────────┐
(session)  │ Live todos, plan, in-flight approvals. Per-session.    │
           │ Auto-written by hooks.                                 │
           └───────────────────────────────────────────────────────┘
ARCHIVAL   ┌─ docs/memory/{00..06}.md ──────────────────────────────┐
(repo,     │ Stable, structured, greppable. The file hierarchy from │
git-trkd)  │ the original framework, auto-maintained via hooks.     │
           └───────────────────────────────────────────────────────┘
TEMPORAL   ┌─ docs/memory/graph.jsonl (append-only event log) ──────┐
(repo,     │ {ts, type, actor, target, evidence_id, ...} — every    │
git-trkd)  │ decision, incident, approval, quant-result. The "when" │
           │ backbone. Queryable: "all risk-limit changes + proof." │
           └───────────────────────────────────────────────────────┘
RECALL     ┌─ docs/research-log.md + docs/adrs/ ────────────────────┐
(repo)     │ Hypothesis→result entries + decision records. The      │
           │ "why" backbone. Linked from the temporal graph.        │
           └───────────────────────────────────────────────────────┘
```

**No vector store.** Deterministic, greppable, git-tracked, auditable. The
temporal graph (Zep-inspired but file-based) answers the questions a flat
journal can't: "show me the decision history for `max_stake`" or "what was
the evidence for the last sizing change."

### V.6 Cognitive forcing & System-2 reasoning

To unlock AGI-level reasoning on hard problems, force the model out of
fast-wrong mode:

1. **Extended thinking default-on** for risk/signal/architecture work
   (`MAX_THINKING_TOKENS=16384` in `env` for those subagents).
2. **State assumptions before acting.** The orchestrator's first step on any
   non-trivial task is to write its assumptions to the todo + surface them to
   the operator. Contradictions get resolved before code is written.
3. **Rubber-duck mandate.** Every non-trivial plan goes to the `planner`
   subagent (or `red-team`) for critique *before* implementation. This is the
   cheapest reliability intervention with the highest ROI.
4. **Pre-mortem.** Before a risk change, the orchestrator asks: "if this
   caused a SEV-1 in 48h, what went wrong?" The answer becomes the
   pre-registered probe.
5. **Explicit uncertainty.** The model is required to flag low-confidence
   inferences ("I'm ~60% on this; verify X before proceeding").

---

## VI. End-to-End Pipeline (the full request lifecycle)

This is the executable pipeline — what happens from operator prompt to
merged change, through every governance layer. Walk through it once; it's the
spec.

### Stage 0 — Session bootstrap (`SessionStart` hook)

1. **Attestation.** The `SessionStart` hook loads `docs/memory/06-runtime-state.md`,
   verifies the runtime posture (e.g., if mode=paper, confirm no live
   sentinel present; if mode=live, confirm operator recently armed it).
2. **Context injection.** Injects into context: current mode, open SEV-1/2
   items from `03-known-issues.md`, last 3 journal entries, the active tier
   (canary ramp). The agent starts informed, not blind.
3. **Budget init.** Initializes the per-session tool-call budget and
   cost-tracker in hook state.

### Stage 1 — Operator prompt (`UserPromptSubmit` hook)

1. **Policy context injection.** Every user turn gets `additionalContext`:
   "Mode: live. Open SEV-1: AEG-002 (plaintext key). Remember R1 (parity),
   R2 (no silent returns), R5 (secrets)."
2. **Prompt classification** (lightweight): is this a risk/signal/execution
   change? If so, flag for the full pipeline (Stages 3–8). Glue code? Fast
   path (Stage 9).

### Stage 2 — Orchestrator decomposes (extended thinking on)

1. The orchestrator (opus, thinking on) reads the prompt, rewrites it as a
   **verifiable goal** ("fix the zero-trade bug" → "land a test that
   reproduces zero-trade with mocked CLOB; turn it green").
2. **States assumptions explicitly** and surfaces them. If multiple
   interpretations exist, it asks (per AGENTS.md §1) rather than guessing.
3. Writes the decomposition to `TodoWrite`. This is the state machine.
4. **If non-trivial** (touches risk/signal/execution/architecture):
   delegates to the `planner` subagent (read-only) to produce the plan.

### Stage 3 — Plan + rubber-duck + ExitPlanMode

1. **`planner` subagent** (read-only, opus) produces a structured plan:
   hypothesis ("if X then Y, verified by Z"), steps, verify-points, failure
   mode, pre-registered probe.
2. **`red-team` subagent** critiques the plan (rubber-duck). Tries to find
   the design flaw. The plan is revised until the red-team signs off or the
   orchestrator escalates.
3. **`ExitPlanMode(plan)`** → operator approves. Until approval, **no
   mutations** (plan mode is read-only).
4. A `PreToolUse` hook records the approved-plan steps; post-approval, a
   hook verifies only approved steps execute.

### Stage 4 — Implementation (TDD-enforced)

1. **RED first.** For risk/signal/execution changes, the `executor` writes
   the failing test *before* the fix. A `PostToolUse` hook on `Edit` to
   `ares.py`/`signal.py`/`execution/*` asserts a co-located failing test
   exists; if not, `deny` the edit.
2. **GREEN.** Smallest change that passes. Surgical — no drive-by refactors
   (AGENTS.md §1).
3. **Parity.** If the change touches both `paper.py` and `live.py`, the
   executor writes paired parity tests (R1). A hook asserts both files changed
   together when one does.
4. **Every early-exit audited** (R2). A `PostToolUse` hook scans new
   `return None` paths in execution code and asserts an `execution_attempts`
   row is written; violation blocks the commit.

### Stage 5 — Verification (three lenses, all mandatory for risk/signal)

1. **Test lens.** Full suite green. The `quant` or `executor` runs tests;
   a `PostToolUse` hook diffs the test pass/fail graph from the previous
   commit — **regressions block merge** (graph-based regression detection,
   §IV.3).
2. **Adversarial critic lens.** The `red-team` subagent (opus, *different
   from the author*) reviews the diff. It looks for: silent failures,
   parity divergence, magic numbers, missing probes, untested edge cases.
   Its sign-off is recorded via `mcp__aegis`.
3. **Invariant lens.** `PostToolUse` hooks assert structural invariants:
   no new silent returns, no secret strings, risk caps within bounds, no
   `DROP/DELETE` in new SQL.

### Stage 6 — Quant truth-gating (strategy/sizing changes only)

If the change alters signal thresholds, sizing, or strategy logic:

1. **`quant` subagent** runs the backtest harness with **CPCV**
   (Combinatorial Purged Cross-Validation), computes **Deflated Sharpe
   Ratio** and **PBO**, and checks **MinBTL**.
2. **`quant_truth_attach`** MCP tool validates the evidence bundle and
   attaches it to the ADR. Returns pass/fail.
3. **A strategy ADR cannot merge unless DSR > threshold AND PBO < 0.5 AND
   MinBTL met.** This is enforced by a merge/commit hook, not by asking.
4. A `quant_research_log` entry (hypothesis *before*, result *after*) is
   mandatory and is checked by the hook.

### Stage 7 — Risk-officer approval (risk/sizing/kill-switch changes)

1. **`executor` calls `request_approval`** (it cannot self-approve).
2. **`risk-officer` subagent** (opus, veto role, cannot write code) reviews
   the diff + the quant evidence + the red-team critique. Produces a written
   5-point verdict (what changes / worst-case loss / reversibility / required
   evidence / verdict).
3. If `APPROVED`: calls `approve_risk_change`, recording the decision in the
   audit log + temporal graph. If `BLOCKED`: calls `deny_risk_change`; the
   orchestrator loops back to Stage 4 or escalates to the operator.

### Stage 8 — Commit + post-commit

1. **`code-review` slash command** (`/code-review-risk`) runs the final
   review checklist.
2. Commit (Conventional Commits, co-author trailer). A pre-commit hook
   re-runs secret scanning + the test graph diff.
3. **Temporal graph append**: `{ts, type:"commit", actor, target, evidence_id,
   approval_token}`.
4. **Journal append** (via `journal_append` MCP — the easy path): what
   changed, why, evidence link, next steps.

### Stage 9 — Fast path (glue code, docs, non-risk changes)

For changes that don't touch risk/signal/execution: skip Stages 6–7 (quant
+ risk-officer). Still run: Stage 4 (TDD where feasible), Stage 5 lens 1
(tests green) + lens 3 (invariants), Stage 8 (commit + journal). The
`UserPromptSubmit` classifier routes here.

### Stage 10 — Turn end (`Stop` hook)

1. **Keep-going gate.** The `Stop` hook checks: are all todos complete? Is
   the journal updated? If a risk change is mid-approval, block turn-end
   (force continuation) rather than leave it dangling.
2. If the operator ends the session: `SessionEnd` hook flushes metrics,
   appends a final journal entry, verifies no live sentinel is left armed.

### Stage 11 — Compaction (`PreCompact` hook)

Before the context window compacts:

1. **Force-write a journal entry** summarizing current decisions and
   open loops. This is the cross-session bridge — the one thing that must
   survive.
2. **Snapshot the todo state** to `.claude/state/<session>/`.
3. Post-compaction, the agent re-reads CLAUDE.md + the journal tail
   (Stage 0) and continues, still bound by all hook/settings enforcement.

### Stage 12 — Unattended runs (headless SDK)

For overnight paper-trading, scheduled audits, automated backtests:

1. Driven via the SDK: `query(prompt, canUseTool=..., max_turns=N,
   output_format="stream-json")`.
2. `canUseTool` is the in-process PEP — full policy logic, no shell-hook
   latency.
3. `--max-turns` is the hard blast-radius bound.
4. The full event stream (every tool call, every result) is logged as the
   audit trail.
5. `Notification` hooks mirror SEV-1 events to the operator (Telegram/page).

---

## VII. File/Directory Blueprint

```
PROJECT-ROOT/
├── CLAUDE.md                         # RAM: R1–R8, charter, trigger table, @imports
├── .claude/
│   ├── settings.json                 # Team policy: defaultMode:plan, hooks, env
│   ├── settings.local.json           # (gitignored) personal overrides
│   ├── managed-settings.json         # (enterprise, optional) non-overridable deny floor
│   ├── agents/                       # Subagents (capability boundaries)
│   │   ├── orchestrator.md           # (the main agent identity, if customized)
│   │   ├── planner.md                # read-only decomposition
│   │   ├── executor.md               # default code change agent
│   │   ├── risk-officer.md           # veto, no Write, opus
│   │   ├── red-team.md               # adversarial critic, opus
│   │   ├── researcher.md             # no code
│   │   ├── auditor.md                # read-only DB
│   │   ├── postmortem.md             # writes runbooks only
│   │   ├── web-reverse-engineer.md
│   │   └── quant.md                  # backtests + DSR/PBO/CPCV
│   ├── skills/                       # Progressive-disclosure procedures
│   │   ├── tdd-discipline/SKILL.md
│   │   ├── quant-hygiene/SKILL.md
│   │   ├── backtesting-protocol/SKILL.md    # CPCV/DSR/PBO/MinBTL
│   │   ├── karpathy-coding/SKILL.md
│   │   ├── secret-hygiene/SKILL.md
│   │   ├── property-based-testing/SKILL.md
│   │   ├── observability-design/SKILL.md
│   │   ├── adr-writing/SKILL.md             # + failure-mode + probe sections
│   │   ├── threat-modeling/SKILL.md
│   │   ├── chaos-engineering/SKILL.md
│   │   ├── web-reverse-engineering/SKILL.md
│   │   └── api-contract-hygiene/SKILL.md
│   ├── commands/                     # Codified runbooks (slash commands)
│   │   ├── pre-live-checklist.md
│   │   ├── daily-audit.md
│   │   ├── incident-response.md
│   │   ├── experiment-kickoff.md
│   │   ├── code-review-risk.md
│   │   └── ... (one per AEGIS prompt)
│   ├── output-styles/                # Response contracts
│   │   ├── audit-log.md              # JSONL audit line per action
│   │   └── incident-sre.md           # structured SEV summaries
│   ├── hooks/                        # The PEP scripts (Layer 2)
│   │   ├── session-start.sh          # attestation + context injection
│   │   ├── prompt-submit.sh          # additionalContext (mode, SEVs, rules)
│   │   ├── pre-tool-gate.sh          # R4/R5/R6 + risk/signal deny
│   │   ├── post-tool-invariant.sh    # audit + invariant checks
│   │   ├── stop-keepgoing.sh         # turn-end gate
│   │   ├── pre-compact-persist.sh    # force journal write
│   │   └── session-end.sh            # final journal + cleanup
│   ├── state/<session>/              # per-session todos/plan (CACHE tier)
│   └── policy-engine/                # stateful hook state (budgets, n-strike)
│       └── state.json                # (or per-session keyed)
├── .mcp.json                         # MCP servers: mcp__aegis + tools
├── mcp-servers/
│   └── aegis/                        # The policy/approval/quant-truth server
│       ├── src/index.ts              # tools: approve_risk_change, quant_truth_attach, ...
│       ├── audit-log/                # append-only decisions of record
│       └── quant/                    # DSR/PBO/CPCV implementation
├── docs/
│   ├── memory/                       # ARCHIVAL tier (the original hierarchy)
│   │   ├── 00-charter.md
│   │   ├── 01-architecture.md
│   │   ├── 02-glossary.md
│   │   ├── 03-known-issues.md
│   │   ├── 04-session-journal.md     # append-only, auto-maintained
│   │   ├── 05-capabilities.md
│   │   ├── 06-runtime-state.md
│   │   └── graph.jsonl               # TEMPORAL tier (event log)
│   ├── adrs/                         # RECALL tier (decisions + evidence)
│   ├── research-log.md               # RECALL tier (hypothesis→result)
│   └── runbooks/                     # ops playbooks
├── tools/                            # ops scripts (unchanged from v1)
│   ├── check_live_readiness.py
│   ├── scan_silent_returns.py
│   ├── reconcile_trades.py
│   ├── pnl_attribution.py
│   └── memory_checkpoint.py          # now wraps mcp__aegis__journal_append
└── research/                         # autoresearch workspace
    ├── backtest/                     # CPCV harness, DSR/PBO
    └── ...
```

---

## VIII. The Quant Institutional Layer (trading-specific governance)

This section codifies what "institutional-grade" means *for a quant trading
system* and how the framework enforces it. This is the layer that turns a
good engineering framework into a quant-institutional one.

### VIII.1 The statistical truth gate (hard, not advisory)

A strategy/sizing/threshold change **cannot merge** unless the ADR carries a
`quant_truth_attach` pass. The evidence bundle must include:

| Evidence | Method | Pass criterion | Why |
|---|---|---|---|
| **Out-of-sample performance** | CPCV (López de Prado) | Multiple OOS paths; OOS Sharpe within confidence band of IS | Standard k-fold leaks labels in time-series; CPCV purges + embargoes |
| **Deflated Sharpe Ratio** | Bailey & López de Prado (2014) | DSR > 0.95 (95% confidence true SR > benchmark) | Corrects for multiple-testing selection bias ("I ran 50 backtests") |
| **Probability of Backtest Overfitting** | CSCV (Bailey & López de Prado) | PBO < 0.5 | P(looks good IS, fails OOS) must be < 50% |
| **Minimum backtest length** | López de Prado & Bailey (2014) | Observed length ≥ MinBTL for the claimed Sharpe | "Is there enough data to trust this SR at all?" |
| **Walk-forward** | Anchored + rolling | Stable metrics across folds | Regime-robustness |
| **Cost model** | Realistic fees + slippage + market impact | Edge survives at 2× observed slippage | Defends against cost underestimation |
| **Pre-registration** | `quant_research_log` entry | Hypothesis logged *before* run; result attached *after* | Prevents HARKing (hypothesizing after results known) |

This is enforced by the `quant` subagent + `quant_truth_attach` MCP tool +
a merge hook. "It backtested well" is not a defense; the backtest is the
thing being audited.

### VIII.2 Risk governance (the risk-officer veto, binding)

- **The risk-officer is the only principal that can call
  `approve_risk_change`.** The executor cannot self-approve (anti-tamper).
- **No widening of risk limits** without: (a) quant-truth pass, (b) ≥2 weeks
  paper evidence, (c) operator co-sign. Enforced by the MCP server's approval
  logic (it checks prerequisites before issuing the token).
- **Tightening is always allowed** (safe direction) but still logged.
- **No kill-switch removal** without risk-officer + operator explicit co-sign
  in the audit log.
- **Canary ramp** (from the existing live engine) is the only path to scale
  capital: tier-gated, win-rate-gated, with hysteresis. No "raise the stake"
  without passing the tier gate.

### VIII.3 Paper/live parity (R1, enforced)

- A `PostToolUse` hook asserts: if `paper.py` changed, `live.py` changed in
  the same commit (and vice versa), *unless* the commit message contains an
  explicit `R1-DEVIATION:` line with justification.
- Paired parity tests are mandatory for any shared-logic change. The test
  runner asserts both engines produce identical decisions on identical inputs.

### VIII.4 No silent failures (R2, enforced)

- The `PostToolUse` invariant hook scans new execution-path code for `return
  None` / `return` without an `execution_attempts` write or a WARNING log.
  Violation blocks commit.
- `tools/scan_silent_returns.py` runs in CI on every PR touching
  `aegis/execution/*`.

### VIII.5 Capacity & adverse-selection analysis (new, institutional bar)

- Any strategy ADR must include a **capacity estimate**: at what AUM does
  slippage eat the edge? Backed by `pm_book_history` depth analysis.
- Any strategy ADR must include an **adverse-selection model**: who is on the
  other side? Why are they selling the winning token at 0.85? Backed by
  wallet-flow / toxic-flow analysis.

These are the two questions every real PM asks. AEGIS-v1 had no answers. v2
makes them gating evidence.

---

## IX. Implementation Roadmap

Sequenced so each phase is independently shippable and each reduces real risk.

### Phase 0 — Foundation (week 1, reversible)
- Migrate `AGENTS.md` → `CLAUDE.md` (R1–R8, charter, trigger table, @imports).
- Migrate personas → `.claude/agents/*.md` with tool-restriction frontmatter.
- Migrate skills → `.claude/skills/`, prompts → `.claude/commands/`.
- Set `.claude/settings.json`: `defaultMode: plan`, `env.MAX_THINKING_TOKENS`.
- **Verify:** existing house rules still readable; planning mode active.

### Phase 1 — Hard floor (week 1–2, the non-negotiables)
- Write managed/`settings.json` `deny` rules: R4 launch paths, R5 secret
  paths, R6 destructive SQL, `bypassPermissions`, computer-use.
- Port `aegis-safety`'s sentinel logic to `PreToolUse` hook (preserve the
  anti-tamper pattern exactly).
- Port secret-scanning to `PreToolUse` (bash + edit + create).
- **Verify:** cannot launch live without sentinel; cannot read `.env.live*`;
  cannot `DROP` a state DB.

### Phase 2 — Runtime enforcement (week 2–3)
- Implement all 9 lifecycle hooks (§VII `.claude/hooks/`).
- Stateful policy engine (`n-strike` lockout, cumulative budgets).
- `PostToolUse` invariant checks: silent-return scan, parity check, secret
  rescan.
- `PreCompact` force-journal; `Stop` keep-going gate.
- **Verify:** a risk edit without a co-located test is blocked; compaction
  always preserves the journal.

### Phase 3 — MCP policy server (week 3–4)
- Implement `mcp__aegis`: audit log, `approve_risk_change`,
  `request_approval`, `quant_truth_attach`, `db_query`, `journal_append`,
  `policy_check`.
- Wire `.mcp.json`; restrict `approve_*` tools to the risk-officer subagent.
- **Verify:** executor cannot self-approve; every approval is in the audit log.

### Phase 4 — Specialist team + critic loop (week 4)
- Stand up `planner`, `executor`, `risk-officer`, `red-team`, `quant`
  subagents with declared contracts.
- Orchestrator routing rules in CLAUDE.md.
- Red-team sign-off mandatory before risk/signal merge (enforced by hook).
- **Verify:** a risk change is blocked without red-team + risk-officer sign-off.

### Phase 5 — Quant truth gate (week 5)
- Implement CPCV + DSR + PBO + MinBTL in `mcp-servers/aegis/quant/`.
- `quant_truth_attach` validates evidence bundles.
- Merge hook: strategy ADR blocked without quant-truth pass.
- **Verify:** a sizing change with "backtested well" but no DSR is blocked.

### Phase 6 — Temporal graph + memory automation (week 6)
- `docs/memory/graph.jsonl` event log; every approval/decision/incident
  appended.
- `SessionEnd` / `Stop` hooks auto-maintain the journal.
- Query tool for "decision history for X."
- **Verify:** "all risk-limit changes + evidence" is queryable in <1s.

### Phase 7 — Headless / unattended ops (week 7)
- SDK wrapper for overnight paper-trading + scheduled audits.
- `canUseTool` in-process PEP; `--max-turns` bounds; stream-json audit.
- `Notification` hook → Telegram/page on SEV-1.
- **Verify:** an unattended run is fully supervised and auditable.

---

## X. KPIs — How We Know It's "Institutional"

The framework is measured, not asserted. Track these:

| KPI | Target | Why |
|---|---|---|
| **Silent-failure rate** in `execution_attempts` | 0 per quarter | R2; the audit invariant |
| **Paper/live decision divergence** on identical inputs | 0 | R1 parity |
| **Risk-limit changes without quant-truth pass** | 0 (enforced) | The gate works |
| **Strategy changes without DSR/PBO evidence** | 0 (enforced) | Statistical rigor |
| **SEV-1 incidents reaching live** per quarter | trending → 0 | The whole point |
| **Mean time to root-cause** a live incident | < 30 min | Observability + journal + graph |
| **% of sessions with journal entry** | 100% (automated) | Memory continuity |
| **Compaction events losing decisions** | 0 | PreCompact hook works |
| **Self-arm / self-approve attempts that succeed** | 0 (ever) | Anti-tamper invariant |
| **Backtest reproducibility** (same seed → same result) | 100% | Quant discipline |
| **Pre-registered probes firing within 48h of a change** | drift = SEV | Pre-registration works |

---

## Appendix A: Settings Precedence & Hard Rules

**Precedence (highest first):** enterprise managed → CLI flags →
`.claude/settings.local.json` → `.claude/settings.json` → `~/.claude/settings.json`.

**The non-overridable `deny` floor (managed or project `settings.json`):**
```jsonc
{
  "permissions": {
    "defaultMode": "plan",
    "deny": [
      "Bash(AEGIS_MODE=live:*)",          // R4 — needs sentinel (enforced in hook)
      "Bash(*aegis-live-allowed*)",       // R4 anti-tamper
      "Read(./.env.live*)",               // R5
      "Read(**/*.key)", "Read(**/*.pem)", // R5
      "Bash(sqlite3:*DROP*)", "Bash(sqlite3:*DELETE*)",
      "Bash(sqlite3:*UPDATE*)", "Bash(sqlite3:*VACUUM*)",
      "Bash(sqlite3:*ALTER*)", "Bash(sqlite3:*TRUNCATE*)",  // R6
      "Bash(git push --force*)", "Bash(git push -f*)",
      "Bash(rm -rf /*)", "Bash(rm -rf ~*)",
      "Bash(bypassPermissions)",
      "Computer"                          // computer-use denied unless operator-enabled
    ],
    "allow": [
      "Bash(npm test:*)", "Bash(pytest:*)", "Bash(git diff:*)", "Bash(git log:*)",
      "Read(./**)"
    ]
  },
  "env": {
    "MAX_THINKING_TOKENS": "16384",
    "CLAUDE_CODE_ENABLE_TELEMETRY": "1"
  },
  "enableAllProjectMcpServers": false,
  "hooks": { /* see Appendix B */ }
}
```

**Rule of thumb:** if violating it costs real money or is irreversible →
`deny`. If it needs a decision of record → MCP approval. If it's a runtime
check → hook. If it's about *who* → subagent tools. If it's about *how* →
skill. If it's a standing instruction → CLAUDE.md.

---

## Appendix B: Hook Event Reference (PEP contracts)

Every hook reads JSON on stdin (`session_id`, `transcript_path`, `cwd`,
`hook_event_name`, + event fields). Exit `0`=proceed, `2`=block (stderr→model),
other=non-blocking error. Structured control via stdout JSON
`hookSpecificOutput`.

### B.1 `SessionStart`
- **When:** session begins.
- **Fields:** `source` ("startup"|"resume"|"compact").
- **v2 use:** attestation (runtime posture, sentinel check), context injection
  (open SEVs, journal tail, active tier) via `additionalContext`.

### B.2 `UserPromptSubmit`
- **When:** before each user turn.
- **Fields:** `prompt`.
- **v2 use:** `additionalContext` injection (mode, SEVs, R1–R8 reminder);
  optional `blockOutput` for disallowed prompts.

### B.3 `PreToolUse` (matcher = tool-name regex)
- **When:** before every tool call.
- **Fields:** `tool_name`, `tool_input`.
- **Control:** `permissionDecision: "allow"|"deny"|"ask"` +
  `permissionDecisionReason`.
- **v2 use:** the primary gate — R4/R5/R6, risk/signal edit policy,
  self-approval prevention, sentinel anti-tamper.

### B.4 `PostToolUse` (matcher = tool-name regex)
- **When:** after every tool call.
- **Fields:** `tool_name`, `tool_input`, `tool_response`.
- **Control:** `decision: "block"` (esc. to model) — rare.
- **v2 use:** append-only audit log; invariant checks (silent-return scan,
  parity check, secret rescan); test-graph diff (regression detection).

### B.5 `Notification`
- **When:** notification sent.
- **v2 use:** mirror SEV-1 → Telegram/page.

### B.6 `Stop`
- **When:** agent wants to end its turn.
- **Control:** `decision: "block"` + `reason` → forces another turn.
- **v2 use:** keep-going gate (todos incomplete? journal unwritten? approval
  mid-flight?).

### B.7 `SubagentStop`
- **When:** a subagent ends.
- **v2 use:** verify the subagent produced its required artifact (verdict,
  review, ADR, evidence bundle).

### B.8 `PreCompact`
- **When:** before context compaction.
- **v2 use:** force-write a journal entry (the cross-session bridge); snapshot
  todo state. **Critical: this is the last chance before detail is lost.**

### B.9 `SessionEnd`
- **When:** session ends.
- **v2 use:** final journal append, metrics flush, verify no live sentinel
  left armed, temporal-graph consistency check.

---

## Sources

### Claude Code harness (verified June 2026)
- Subagents — https://docs.anthropic.com/en/docs/claude-code/sub-agents
- Skills — https://docs.anthropic.com/en/docs/claude-code/skills
- Hooks — https://docs.anthropic.com/en/docs/claude-code/hooks · https://code.claude.com/docs/en/hooks-guide
- Settings & permissions — https://docs.anthropic.com/en/docs/claude-code/settings
- Memory — https://docs.anthropic.com/en/docs/claude-code/memory
- MCP — https://docs.anthropic.com/en/docs/claude-code/mcp
- Slash commands — https://docs.anthropic.com/en/docs/claude-code/slash-commands
- Output styles — https://docs.anthropic.com/en/docs/claude-code/output-styles
- Headless / SDK — https://docs.anthropic.com/en/docs/claude-code/headless
- Subagent catalog — https://github.com/VoltAgent/awesome-claude-code-subagents
- Hooks examples — https://github.com/disler/claude-code-hooks-mastery

### Orchestration & agent architecture
- Anthropic, *Multi-Agent Research System* (May 2025) — orchestrator-worker, lead-agent-on-opus
- Aider (architect/editor mode, repo-map) — https://github.com/Aider-AI/aider
- LangGraph (state-machine orchestration) — https://github.com/langchain-ai/langgraph
- Reflexion / Constitutional AI — self-critique vs. separate-critic

### Memory
- Letta / MemGPT (OS-style tiered memory) — https://www.letta.com/blog/benchmarking-ai-agent-memory/
- Zep (temporal knowledge graph) — https://blog.getzep.com/state-of-the-art-agent-memory/
- TsinghuaC3I memory survey — https://github.com/TsinghuaC3I/Awesome-Memory-for-Agents

### Verification & reliability
- *Reducing Code Regressions in AI Coding Agents via Graph-Based…* (2025) — https://arxiv.org/html/2603.17973v1
- AlphaCodium (test-led generation) — https://www.alpha-codium.com/
- Loop engineering / self-correcting workflows — https://pub.towardsai.net/loop-engineering-for-ai-agents-building-verifiable-self-correcting-coding-workflows-8b32c72184a1
- TDD for AI agents — https://www.latent.space/p/anita-tdd

### Quant truth (the institutional statistical bar)
- Bailey & López de Prado, *Deflated Sharpe Ratio* (2014) — https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2460551
- Bailey & López de Prado, *Probability of Backtest Overfitting* (CSCV/PBO)
- López de Prado, *Advances in Financial Machine Learning* (2018), Ch.12 — Combinatorial Purged Cross-Validation
- Deflated Sharpe Ratio (overview) — https://en.wikipedia.org/wiki/Deflated_Sharpe_ratio · https://quantdare.com/deflated-sharpe-ratio-how-to-avoid-been-fooled-by-randomness/

---

*Document version: v2.0. End-to-end pipeline defined. This is a spec; Phase 0
is the first shippable increment. Each phase reduces a documented risk from
the known-issues log.*
