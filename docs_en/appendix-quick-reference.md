---
seo_title: "Quick Reference: Core Frameworks of AI Coding"
description: "A desk reference covering all 4 parts and 15 chapters: LLM constraints, tool/MCP/skill choices, autonomy tiers, memory, context economics, specs, trust boundaries, verification gates, and org governance."
---

# Appendix A — Quick Reference

This appendix distills the core engineering judgment frameworks across all four parts and fifteen chapters into scannable lookup tables for daily work.

---

## Part I — Underlying Model Constraints (Chapters 1–2)

| Constraint | Underlying Mechanism | Practical Consequence |
|---|---|---|
| **Probabilistic next-token prediction** | Autoregressive sampling (<code>P(next &#124; prev)</code>) | Never assume determinism; even `temperature=0` varies under Continuous Batching / MoE routing |
| **Causal attention & KV Cache** | Prefill attention scales as O(n²) (TTFT); Decode reads KV Cache at O(n) and is memory-bandwidth bound (TPOT) | Reading is cheap and parallel; generating output tokens is serial and expensive; KV Cache is the physical basis of Prompt Caching |
| **Stateless multi-turn calls** | Full history is re-sent every turn | Without caching, N-turn input grows quadratically; progress belongs in code/files, not inside chat history |
| **Attention dilution & Context Rot** | Effective recall degrades as context grows and distractors pile up | Keep constraints up front, instructions at the end, and prune irrelevant tool output aggressively |

---

## Part II — From Answering to Acting (Chapters 3–7)

### 1. Choosing Between Function Calling, MCP, and Skill (Chapters 3–5)

| Mechanism | Who decides to invoke? | What it standardizes | Best fit |
|---|---|---|---|
| **Native Tool / Function Calling** | Model (per-request `tools` schema) | Local runtime tools | Tightly integrated built-in primitives (`read`, `edit`, `bash`) |
| **MCP Tools** | Model | Cross-app tool discovery & lifecycle | External systems, DBs, SaaS APIs shared across clients |
| **MCP Resources** | Application / host | Read-only structured context | Attaching logs, schemas, or docs without tool-call overhead |
| **MCP Prompts** | User | Reusable prompt templates | Explicit slash-command workflows |
| **Skill (`SKILL.md`)** | Model (via progressive disclosure) | Packaged domain workflow & rules | Task-specific engineering SOPs loaded on demand (remember: append-only, no explicit unload) |

### 2. When to Reach for Multi-Agent (Chapter 6)

| Signal | Use Multi-Agent? | Engineering Note |
|---|:---:|---|
| Independent subtasks (parallel tests, isolated modules) | Yes | Isolate parallel writers with `git worktree` or separate sandboxes |
| Clean context boundary needed (e.g., author vs. reviewer, heavy exploration) | Yes | Subagents are currently the cleanest way to isolate skill/tool bloat |
| Single tightly coupled refactor or small bug fix | No | Coordination and lossy handoff overhead outweigh gains |
| Weak observability / no deterministic tests | No | Multi-agent amplifies single-agent failure modes |

**Rule of thumb:** *if you're unsure whether you need multi-agent, start with a single agent and clean context resets.*

### 3. Agent Autonomy Boundaries by Reversibility (Chapter 7)

| Zone | Criteria | Examples | Default Policy |
|---|---|---|---|
| **Reversible** | Easily undone, local blast radius | Read code, run unit tests, edit local branch | Full autonomy |
| **Gray zone** | Reversible with friction, or wide blast radius | Refactor shared modules, change dependencies, push PR | Autonomy + deterministic gate / review |
| **Irreversible** | Cannot be cleanly undone or touches external state | Production deploy, DB migration, delete data, send external comms | Explicit human approval + hard policy block |

---

## Part III — Memory, Context, and Retrieval (Chapters 8–10)

### 1. Memory Pipeline & Rule Containers (Chapter 8)

| Layer | What lives here | Maintenance rule |
|---|---|---|
| **Project rules (`CLAUDE.md` / `AGENTS.md`)** | Shared stack norms, architecture invariants, crystallized team decisions | Versioned in Git; pruned on causal obsolescence (not calendar age) |
| **Personal / long-term memory** | Individual preferences, cross-session episodic notes | Extractor must be allowed to emit `null`; supersede conflicts instead of blind append |
| **Skill (`SKILL.md`)** | Task-scoped procedural capability packs | Complementary to project rules; loaded on demand |

### 2. Context Layout & Prompt Caching Trade-Offs (Chapter 9)

| Region | Placement | Caching & Compression Rule |
|---|---|---|
| **System prompt + stable rules** | Front (prefix) | Keep byte-identical across turns to preserve Prompt Cache; never compress |
| **Tool schemas** | Front (prefix) | Avoid mutating tool lists mid-session; use Tool Search / deferred loading for large catalogs |
| **Conversation history & tool results** | Middle | Compress tool results aggressively; **watch the Compaction vs. Cache paradox**—mid-session history rewrites bust the prefix cache, so compact at high-water thresholds rather than every few turns |
| **Current task instruction** | End | Highest recency attention; keep crisp and verifiable |

**Prompt Caching breakeven checklist[1][2]:** (1) exact token-for-token prefix match; (2) prefix meets provider minimum length; (3) repeated hits before TTL expires to amortize cache-write premium.

### 3. Codebase Retrieval Strategy (Chapter 10)

| Strategy | Best fit | Primary trade-off |
|---|---|---|
| **Classic RAG (vector chunks)** | Unstructured prose docs, design wikis | Breaks on code symbols, call chains, and rapid edits |
| **Code-Native Index (Repo Map + AST/LSP + incremental hash/Merkle sync)** | Large monorepos, fast global navigation | Index maintenance complexity |
| **Agentic Search (`grep`/`glob`/`read` loop)** | High-freshness, zero-index, deep multi-hop code tracing | Higher per-turn latency & tool-result token spend (cache-friendly when append-only) |

---

## Part IV — Engineering and Organization (Chapters 11–15)

### 1. Three Kinds of Specs (Chapter 11)

| Dimension | Persistent Behavioral Preferences | Change-Level Spec | Capability-Level Spec |
|---|---|---|---|
| **Scope** | Cross-cutting across all tasks | Single vertical change | Long-lived system capability |
| **Lifecycle** | Stable, updated occasionally | Frozen/archived once merged | Lives and evolves with the code |
| **Key elements** | Style, conventions, hard don'ts | Proposal, design, verifiable tasks | Completion criteria, invariants, explicit non-goals |
| **Typical form** | `.cursor/rules`, `AGENTS.md` | Archived change folder (e.g., `changes/`) | Living spec folder (e.g., `specs/`) |

### 2. Four-Layer Trust Boundary Architecture (Chapter 12)

| Layer | Enforcement Point | Core Control |
|---|---|---|
| **1. Identity** | Caller / workload | Short-lived scoped credentials (STS / workload identity), never personal PATs |
| **2. Tool policy** | Policy engine before execution | `risk_level`, `requires_confirmation`, `audit_required`, MCP description pinning |
| **3. Data trust level** | Cross-tier gateway / Dual-LLM | Separate untrusted external inputs from privileged action planners |
| **4. Sandbox exits** | OS / container / network boundary | Restrict filesystem, network egress, subprocesses, and secrets via `sandbox_profile` |

**Design principle:** *treat security as a continuous regression problem, not a one-time checklist; heterogeneous layers exist to prevent single-point failure, not to multiply independent probabilities.*

### 3. Five-Layer Runtime Judgment Gates & Anti-Goodhart Defense (Chapter 13)

Shift code verification away from tired human line-by-line reading and model self-evaluation back to **deterministic-first, engineerable runtime gates**:

| Layer | Mechanism | What It Catches | Determinism | Role |
|---|---|---|---|---|
| **L1 — Static** | Compiler, type-checker, linter, SAST | Syntax errors, type mismatches, hallucinated calls, swallowed exceptions | Highest | Zero-marginal-cost foundation |
| **L2 — Automated Tests** | Unit, integration, and regression suites | Runtime behavior and boundary conditions | High | PR blocking floor; full run, no skipping |
| **L3 — Behavior Diff** | Contract tests, performance baselines, snapshot diffs | Unintended side effects ("fix A, break B") | High | Covers unit-test blind spots |
| **L4 — Canary Rollout & Fast Rollback** | Staged production traffic with rapid rollback | Real-world production regressions | Medium-High | Widen observation windows and sampling rates in the AI era |
| **L5 — LLM-as-Judge + Human Review** | Semantic review of readability, style consistency, architecture | Architectural fit and unspoken invariants | Low | **Safety net and second opinion—never the primary gate** |

**Defending against lying tests and Goodhart's Law:**
- Watch for agents writing tests that lock in existing bugs, over-mocking real logic, or testing only the happy path.
- Use **mutation testing** to verify that your test suite actually catches logic regressions, and pair branch coverage with **maintainability gates** (complexity, file/function size, duplication)—never optimize for a single coverage number.

### 4. Team & Organization Governance (Chapters 14–15)

- **Team alignment (Ch 14):** Aligning humans ≠ aligning their agents' contexts. Translate implicit individual judgment into shared Git-versioned contracts (`AGENTS.md`, shared skills, regression sets). Keep platform foundations centralized, but embed AI workflows inside product teams.
- **Asset hygiene (Ch 15):** Code fails loud; skills and specs suffer **silent rot** from causal obsolescence. Governance means **retiring stale assets cleanly** (invocation telemetry, code-change staleness alerts, Owner + TTL).
- **Paired metrics & accountability (Ch 15):** Pair every speed metric with a quality/rework counter-metric to resist Goodhart's Law; move accountability from blaming individuals to hardening the deterministic safety net.

## References

- [1] Anthropic. *Prompt caching*. Claude Platform Docs. <https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching>
- [2] OpenAI. *Prompt caching*. OpenAI API Docs. <https://platform.openai.com/docs/guides/prompt-caching>

Official documentation entries were accessed in November 2026; refer to each vendor's latest documentation for current parameters and pricing details.
