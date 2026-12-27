---
description: "An open-source book on the first principles of AI coding: how LLMs execute, how agents act, MCP and skills, memory, token economics, code review, and team engineering."
---

<div align="center">
  <img src="images/book-cover.svg" alt="First Principles of AI Coding" width="450" style="border-radius: 8px; box-shadow: 0 4px 20px rgba(0,0,0,0.15); margin-bottom: 2rem;" />
</div>

# Preface

You're almost certainly already writing code with AI.

Maybe you hit Tab to accept inline completions in your editor. Maybe you paste a stack trace into chat and ask a model to track down the root cause. Maybe you let an agent scaffold an entire CRUD module from scratch. Whatever workflow you use, you've already felt the productivity jump, sometimes sharp enough to feel disorienting.

You've probably felt the other side too. The model hands you confident-looking code that compiles and reads cleanly, yet fails at runtime. You ask for a fix, and it patches one spot while breaking another. You ask why it made that choice, and the explanation sounds plausible until you check it against the actual codebase. Eventually the same question comes up: does it really *understand* my code, or is this just sophisticated pattern matching?

That skepticism is healthy. An LLM doesn't "understand" code the way you do. It's a probabilistic next-token predictor conditioned on whatever sits in its context window. That's not a criticism—it's simply how the machine works, and internalizing that fact is where effective AI engineering starts.

**This book's goal is to give you a coherent mental model of AI coding systems, from underlying LLM mechanics up to team and organizational engineering.**

There's no shortage of AI coding tutorials. Most focus on *how to use* a tool: prompt templates, editor settings, and quick recipes for getting cleaner diffs. Those help in the short term, but they age fast. When a tool updates, a new agent harness launches, or you hit an edge case the tutorial skipped, you're back to trial and error, guessing why one approach works and another collapses.

This book takes a different path. Rather than cataloging tips for any single IDE, it derives how AI coding systems work from the ground up. None of the core abstractions appeared by accident: the context window reflects the physical limits of attention, agents fall naturally out of tool calling, and RAG began as an engineering workaround for finite context. Once you understand those *whys*, you can evaluate any new tool, protocol, or workflow with three concrete questions: *What problem does it solve? What cost does it introduce? Where does it break?*

## Who This Book Is For

You should have real software engineering experience. You don't need to be a staff engineer, but you should have shipped production code and know your way around APIs, Git, and code review. You're using (or about to use) tools like Cursor, Claude Code, GitHub Copilot, Windsurf, or similar LLM coding assistants, and you want to move past ad-hoc prompting into deliberate systems engineering.

If you have no coding background yet, start with a programming fundamentals resource first. If you're an ML researcher looking for Transformer proofs and training math, this isn't that book either; we focus on engineering mechanics in practice, not academic derivations.

## Structure of the Book

The book is organized into four parts and fifteen chapters along a single progressive chain.

### Part I — How LLMs Actually Work (Chapters 1–2)

Starting from the bottom: how a model encodes your input, how attention and autoregressive decoding generate output, and what the context window's physical limits mean for every multi-turn session.

- [Chapter 1 — How Large Language Models Actually Work](01.How%20Large%20Language%20Models%20Actually%20Work.md)
- [Chapter 2 — What Interaction with an LLM Really Is](02.What%20Interaction%20with%20an%20LLM%20Really%20Is.md)

### Part II — From Answering to Acting (Chapters 3–7)

How systems cross from chat to autonomous execution: the ReAct loop, function calling, MCP, packaged skills, multi-agent coordination, and the mathematical and behavioral limits of coding agents.

- [Chapter 3 — From Answering to Acting: How Agentic Systems Work](03.From%20Answering%20to%20Acting%20How%20Agentic%20Systems%20Work.md)
- [Chapter 4 — Standardizing Tool Use: How MCP Works](04.Standardizing%20Tool%20Use%20How%20MCP%20Works.md)
- [Chapter 5 — Skill as a Packaged Capability](05.Skill%20as%20a%20Packaged%20Capability.md)
- [Chapter 6 — When One Agent Is Not Enough: Multi-Agent Collaboration](06.When%20One%20Agent%20Is%20Not%20Enough.md)
- [Chapter 7 — Agent Limits and Failure Modes](07.Agent%20Limits%20and%20Failure%20Modes.md) ★

### Part III — Memory and Context Engineering (Chapters 8–10)

How an AI system carries state across sessions, how to manage token budgets and Prompt Caching inside a finite window, and how codebase retrieval has shifted from classic vector RAG to model-driven code search.

- [Chapter 8 — Building Memory for AI Systems](08.Building%20Memory%20for%20AI%20Systems.md)
- [Chapter 9 — Token Economics and the Art of Context Engineering](09.Token%20Economics%20and%20the%20Art%20of%20Context%20Engineering.md) ★
- [Chapter 10 — From RAG to Code-Native Retrieval](10.From%20RAG%20to%20Code-Native%20Retrieval.md) ★

### Part IV — Engineering and Organization (Chapters 11–15)

Turning individual AI fluency into something a codebase, a team, and an organization can sustain over time: versioned specs in Git, security trust boundaries, runtime verification gates under Goodhart's Law, team coordination, and organizational asset governance.

- [Chapter 11 — Spec-Driven Development: When Requirements Become Engineering Artifacts](11.From%20Prompts%20to%20OpenSpec.md)
- [Chapter 12 — Security and Alignment: Trust Boundaries in AI Systems](12.Security%20and%20Alignment.md)
- [Chapter 13 — Rebuilding Judgment: How AI-Written Code Should Be Reviewed](13.Rebuilding%20Judgment.md) ★
- [Chapter 14 — When AI Enters the Team: Reordering Coordination](14.When%20AI%20Enters%20the%20Team.md) ★
- [Chapter 15 — When AI Enters the Organization: From Tooling to Organizational Capability](15.When%20AI%20Enters%20the%20Organization.md) ★

Each part builds on the one before it. Without model mechanics, agent architectures look arbitrary. Without agent mechanics, context engineering feels like prompt trivia. Without context engineering, you can't make sound architecture calls. And without engineering and team discipline, individual gains evaporate as soon as code hits a shared repository.

## How to Read This Book

If you have the time, read straight through. Each chapter ends by exposing the exact bottleneck the next chapter solves.

If you're pressed for time, jump directly to the problem you're fighting today. Every chapter stands on its own and links back to earlier sections whenever a dependency matters.

Specific product features, model behaviors, and pricing figures reflect 2026 conditions; time-sensitive passages are dated, and each chapter closes with its references.

One promise up front: the core material here ages slowly. Today's editors and agent harnesses will evolve or get replaced, but tokenization, attention constraints, compounding multi-step error rates, and verifying non-deterministic code are baked into how LLMs work. The point of this book is to hand you those durable mechanics rather than a list of perishable tricks.

## Appendices

The appendices fall into two groups. The **essay appendices** step back from day-to-day coding to examine the same shift at three broader scales (industry, infrastructure, and engineering careers), plus an essay on what LLM intelligence actually is. The **reference appendices** are practical desk companions: one-page decision frameworks across all fifteen chapters, and a thirty-day rollout path.

### Essay Appendices

- [Appendix I — Not a Lesser Human: Notes on What LLMs Actually Are](appendix-llm-intelligence-blackbox.md)
- [Appendix II — Software Ate Only Half the World: From Rule-Based to Token-Based](appendix-software-second-half.md)
- [Appendix III — From API Gateway to AI Gateway: When Infrastructure Is Stretched by Tokens](appendix-ai-gateway-as-infra.md)
- [Appendix IV — The Repriced Engineer: The Second Half of Software Engineering](appendix-engineer-repricing.md)

### Reference Appendices

- [Appendix A — Quick Reference Cards](appendix-quick-reference.md)
- [Appendix B — A 30-Day Practice Path](appendix-30-day-path.md)

---

## About the Author

**Zhiyi Cao** (caozhiyi) is a systems architect with 10+ years of experience in distributed systems, high-performance networking, low-level infrastructure, and AI engineering at a major cloud provider. This book grew out of the systems problems that only surface when LLMs meet real production codebases and teams.

- **Website**: [caozhiyi.cc](https://caozhiyi.cc)
- **GitHub**: [github.com/caozhiyi](https://github.com/caozhiyi)
- **Email**: [caozhiyi5@gmail.com](mailto:caozhiyi5@gmail.com)

> If this book sharpened how you think about AI coding systems, consider starring the [GitHub repository](https://github.com/caozhiyi/ai-programming-book). It's the clearest signal an author can get.
