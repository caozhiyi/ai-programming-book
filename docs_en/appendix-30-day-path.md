---
seo_title: "A 30-Day Practice Path for AI-Assisted Programming"
description: "A four-week engineering plan aligned with all 15 chapters: observe model mechanics and costs, establish specs and trust boundaries, rebuild runtime judgment gates, and scale to team governance."
---

# Appendix B — A 30-Day Practice Path

Finishing this book gives you the mental model of how AI coding systems work. Turning that mental model into daily engineering habit takes deliberate practice. This 30-day path maps directly onto all four parts of the book—moving from individual observation to specs, security, runtime verification, and team-level asset governance.

---

## Week 1 — Observe the Mechanics & Cost

**Goal:** Replace intuition with direct observation of context behavior, tool traces, and token economics.

**Maps to:** Chapters 1–4 and Chapter 9.

### Day 1–2: Inspect Context Decay and Compaction

Pick a real task that takes 10+ steps (e.g., refactoring error handling across a module) in a fresh session.

- [ ] Note at which step earlier constraints start slipping or being ignored.
- [ ] Observe what your tool does as context fills: does it auto-summarize, truncate, or ask for a new chat?
- [ ] Compare running the task in one long session vs. resetting cleanly (`/clear` / new session) after each committed milestone ("progress lives in code, not in chat history").

### Day 3–4: Audit Tool Calls and Token Spend

Open your tool's trace/usage panel for one full end-to-end task.

- [ ] Log which tools are called, in what order, and how large the returned tool outputs are.
- [ ] Check your Prompt Cache hit rate: did mid-session tool list changes or frequent compaction break prefix caching?
- [ ] Identify the single largest source of wasted tokens (usually unpruned logs, oversized file reads, or bloated tool catalogs).

### Day 5–7: Measure Non-Determinism

Run the same non-trivial task three times with identical inputs on separate branches.

- [ ] Compare where the three outputs agree vs. diverge (API shape, edge-case handling, dependencies).
- [ ] List which divergences are harmless style choices and which violate real system invariants—those invariants are your candidates for Week 2 specs.

---

## Week 2 — Establish Specs & Trust Boundaries

**Goal:** Turn implicit preferences into Git-versioned specs and lock down Agent permissions before scaling autonomy.

**Maps to:** Chapters 5, 7, 11, and 12.

### Day 8–10: Separate the Three Spec Layers

Audit the corrections you repeatedly gave your Agent in Week 1 and split them cleanly instead of dumping everything into one giant file:

- [ ] **Persistent behavioral preferences** (`AGENTS.md` / `CLAUDE.md` / `.cursor/rules`): cross-cutting stack rules, error-handling norms, explicit prohibitions.
- [ ] **Change-level spec**: for your next medium feature, write a brief spec with *completion criteria*, *verifiable assertions*, and *explicit non-goals* before asking the Agent to code; archive it after merge.
- [ ] **Capability-level spec**: pick one core business capability and commit a living spec into Git alongside the code.

### Day 11–12: Extract One Real Skill

Identify one recurring multi-step workflow (e.g., writing a migration, reviewing a PR, adding an API endpoint).

- [ ] Package it as a focused Skill (`SKILL.md`) with clear trigger conditions and on-demand reference files—do not front-load everything into the always-on system prompt.
- [ ] Verify the Agent triggers it when appropriate and does not load it on unrelated tasks.

### Day 13–14: Lock Down Your Trust Boundary

Before giving an Agent more autonomy, establish the non-negotiable safety floor:

- [ ] Classify your daily Agent actions into **Reversible / Gray / Irreversible** zones (Chapter 7).
- [ ] Remove any long-lived personal PATs or production credentials from local Agent/MCP configs; replace with scoped, short-lived credentials.
- [ ] Verify sandbox boundaries (filesystem scope, network egress, dangerous shell commands requiring explicit confirmation).

---

## Week 3 — Rebuild Runtime Judgment & Retrieval

**Goal:** Shift verification from tired human eyeball review to fast, amortized deterministic gates, and optimize how the Agent finds code.

**Maps to:** Chapters 8, 10, and 13.

### Day 15–16: Tune Codebase Retrieval & Project Memory

- [ ] Observe how your Agent locates symbols across your repo: is it thrashing with blind `grep` loops or missing cross-file references?
- [ ] Add a concise repo map / module index to your project rules so the Agent reaches the right files in fewer hops.
- [ ] Audit existing memory/rule entries: prune anything causally obsolete due to recent refactors.

### Day 17–19: Harden Your Runtime Judgment Pipeline

Build or tighten your layered deterministic gates following Chapter 13's ladder:

- [ ] **L1 (Static):** strict type-checking, linter, formatting, and SAST in local pre-checks and CI—block hallucinated calls and trivial defects, with zero warnings silenced via inline disable comments.
- [ ] **L2 (Automated Tests):** require every AI-generated PR to pass the full relevant unit, integration, and regression suite—no skipping.
- [ ] **L3 (Behavior Diff):** add contract tests, performance baselines, or behavior snapshot diffs on core interfaces to catch unintended side effects ("fix A, quietly break B").
- [ ] **L4 (Canary Rollout & Fast Rollback):** ensure production releases have staged rollout and fast rollback configured, with wider observation windows for AI-heavy changes; keep **L5 (LLM-as-Judge)** scoped to style, readability, and second opinions rather than replacing deterministic gates.

### Day 20–21: Catch Lying Tests & Prevent Goodhart's Law

Review 3–5 recent AI-generated PRs or core modules with a skeptical lens:

- [ ] Check for "lying tests": did the Agent over-mock real logic, test only the happy path, lock in an existing bug's behavior, or add `// eslint-disable` just to make CI green?
- [ ] Run **mutation testing** (automated or manual fault injection) on one core module to verify the test suite actually fails when logic degrades rather than merely inflating coverage numbers.
- [ ] Add a **maintainability gate** (cyclomatic complexity, code duplication, or oversized diff alerts) and tighten your specs and CI rules to block the shortcut patterns you found.

---

## Week 4 — Team Alignment & Asset Metabolism

**Goal:** Move from individual productivity to a team and organizational loop that stays healthy over months.

**Maps to:** Chapters 14 and 15.

### Day 22–24: Align Team & Agent Contexts

- [ ] Commit shared `AGENTS.md` / specs and team Skills into the repository so every teammate's Agent operates on the same public contract.
- [ ] Establish a lightweight norm: when an API or domain term changes, update the capability spec in the same PR so teammates' Agents don't stay stuck on stale assumptions.

### Day 25–27: Set Up Asset Metabolism & Paired Metrics

- [ ] Assign an explicit Owner and review/staleness trigger to every shared Skill and capability spec—define how stale assets get **retired**, not just added.
- [ ] Introduce **paired metrics** for your team: pair any throughput indicator (PRs merged, cycle time) with a quality/rework counter-metric (revert rate, escaped defects, 30-day churn).

### Day 28–30: Retrospective & Backstop Upgrade

- [ ] Review one incident or near-miss from the past month: instead of asking "who didn't catch it in review?", ask **"which deterministic gate, spec, or trust boundary should have stopped it automatically?"**
- [ ] Implement that backstop upgrade and set a recurring bi-weekly cadence to prune stale rules and Skills.

---

## Sustainable Cadence After Day 30

| Cadence | Action |
|---|---|
| **Per PR** | Spec updated alongside code; L1–L3 runtime gates run automatically, with explicit human confirmation for irreversible actions (and L4 canary rollout on release) |
| **Weekly** | Spot-check the validity of AI-added tests and log newly discovered shortcuts or failure modes |
| **Bi-weekly** | 15-minute spec and Skill metabolism review: update what works and cleanly retire causally obsolete assets |
| **Monthly** | Review paired metric trends and audit security credentials and sandbox boundaries to catch silent drift |
| **On model/tool upgrade** | Run security and judgment regression suites on real tasks before rolling out team-wide |

**Remember:** The reliability of an AI coding system is never configured once and forgotten. Like a production service, it stays reliable through continuous observation, deterministic quality gates, and regular cleanup and maintenance.
