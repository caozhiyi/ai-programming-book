<div align="center">

<img src="docs_en/images/book-cover.svg" alt="First Principles of AI Coding" width="320" style="border-radius: 8px; margin-bottom: 12px;" />

# First Principles of AI Coding

**Not a guide to any specific AI coding tool — a systems architect's derivation of AI coding, from LLM mechanics to team & org engineering**

<p>
  <a href="https://caozhiyi.cc/ai-programming-book/en/"><img src="https://img.shields.io/badge/Read_Online_(EN)-mkdocs-2196F3?style=for-the-badge" alt="Read Online"></a>
  <a href="https://caozhiyi.cc/ai-programming-book/"><img src="https://img.shields.io/badge/在线阅读_(中文)-mkdocs-1565C0?style=for-the-badge" alt="中文在线阅读"></a>
  <a href="README.md"><img src="https://img.shields.io/badge/中文版-README-4CAF50?style=for-the-badge" alt="中文版 README"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-CC_BY--NC--SA_4.0-lightgrey?style=for-the-badge" alt="License"></a>
</p>

<p>
  <strong>4 Parts · 15 Chapters · 6 Appendices · 20+ Original SVG Diagrams · Free & Open Source</strong><br />
  <a href="README.md">阅读中文版 README</a> · <a href="https://caozhiyi.cc/ai-programming-book/">中文在线版</a> · <a href="https://caozhiyi.cc/ai-programming-book/en/">English Online Edition</a>
</p>

</div>

---

## Why This Book Exists

If you already use AI coding tools or coding agents on real codebases, you have likely run into the same structural frustrations:

- The AI delivers clean, compiling code with a confident explanation — and **it silently breaks on an edge case in production**;
- You ask it to fix a bug; it locks onto its first wrong hypothesis and **keeps digging deeper into the wrong file on every retry**;
- Every engineer on the team feels faster individually, yet **quarterly team delivery barely moves**;
- Context windows, RAG, MCP, Skills, multi-agent frameworks, Specs — new abstractions appear every month, and **tool tutorials age out almost immediately**.

This book is not a guide to configuring any specific IDE or copying prompts. It takes a slower-aging path: **starting from the physical mechanics of LLMs and deriving the architecture, failure modes, economics, verification layers, and organizational shifts of AI coding systems.**

| Typical tutorials teach | This book derives |
|---|---|
| How to tweak prompts & context windows | Why context windows are a physical constraint of $O(n^2)$ attention and stateless multi-turn calls — and why Prompt Caching forces a specific layout |
| How to wire up MCP & multi-agent flows | Why multi-step agents fail multiplicatively, and how external deterministic feedback & reversibility boundaries cap the blast radius |
| How to build a vector RAG pipeline | Why classic RAG breaks on codebases, and how retrieval decisions are moving from the system side to the model side |
| How to generate more code faster | How to **rebuild code review under Goodhart's Law, align a team of agents, and stop hundreds of Skills from silently rotting** |

---

## Selected Core Theses

- **Smart in one step, brittle in twenty is a math problem**: 95% per-step reliability drops to 36% over 20 steps. You don't break the error chain by asking the model to "reflect again" — you break it with deterministic external checks (compilers, type systems, tests). *(Ch. 7)*
- **Don't just review what the agent gave you — review what it left out**: An agent's entire universe is its context window. It has no awareness of implicit coupling outside it; stronger models produce more persuasive plans that make blind spots harder to notice. *(Ch. 7)*
- **Prompt Caching and attention mechanics converge on the exact same layout**: Caching demands a token-identical prefix; attention favors constraints at the start and instructions at the end. Economics and model mechanics dictate the same context structure. *(Ch. 9)*
- **Test trustworthiness matters far more than coverage**: Agents tend to assert current buggy behavior, over-mock, and test only happy paths. Once a gate becomes the optimization target (Goodhart's Law), your defense layer is in a permanent race. *(Ch. 13)*
- **Individual velocity ≠ team velocity**: Individual fluency relies on tacit mental models; team leverage requires translating that tacit knowledge into explicit Git artifacts — and giving stale Skills and Specs a clean retirement path. *(Ch. 14–15)*

---

## Diagram Previews (20+ Original SVGs Included)

<p align="center">
  <img src="docs_en/images/07-fault-tolerance.svg" alt="Agent Autonomy Zones by Reversibility" width="48%" />
  &nbsp;
  <img src="docs_en/images/10-code-native-retrieval.svg" alt="Code-Native Retrieval and Agentic Search Loop" width="48%" />
</p>

<p align="center">
  <sub>Left: Ch. 7 — Agent Autonomy Zones by Reversibility &nbsp;|&nbsp; Right: Ch. 10 — Code-Native Retrieval & Agentic Search Loop</sub>
</p>

---

## Read Online

> **Recommended: [Online Edition (MkDocs)](https://caozhiyi.cc/ai-programming-book/en/)** — full sidebar navigation, dark mode, syntax highlighting, search, and all SVG diagrams.

Or browse the Markdown source directly via the table of contents below.

---

## Table of Contents

Organized into **4 parts and 15 chapters** along a strictly progressive chain — each part is the prerequisite for the next.

### Part I — How Large Language Models Actually Work
> [Part I Guide](docs_en/00a.Part%20I%20%E2%80%94%20How%20LLMs%20actually%20work.md) · Without understanding the engine, higher-level architecture floats in thin air.

- **Chapter 1** — [How Large Language Models Actually Work](docs_en/01.How%20Large%20Language%20Models%20Actually%20Work.md) — tokenization, attention, autoregressive generation, sampling, and the shape of LLM capability
- **Chapter 2** — [What Interaction with an LLM Really Is](docs_en/02.What%20Interaction%20with%20an%20LLM%20Really%20Is.md) — stateless multi-turn $N^2$ costs, "lost in the middle", and why the Chat paradigm won

### Part II — From Answering to Acting
> [Part II Guide](docs_en/00b.Part%20II%20%E2%80%94%20From%20answering%20to%20acting.md) · What actually changes when a model crosses from answering questions to executing tasks?

- **Chapter 3** — [From Answering to Acting: How Agentic Systems Work](docs_en/03.From%20Answering%20to%20Acting%20How%20Agentic%20Systems%20Work.md) — ReAct loops, function calling, task decomposition, and structural bottlenecks
- **Chapter 4** — [Standardizing Tool Use: How MCP Works](docs_en/04.Standardizing%20Tool%20Use%20How%20MCP%20Works.md) — dynamic discovery, three-layer architecture, text-driven tool descriptions, and MCP's boundaries
- **Chapter 5** — [Skill as a Packaged Capability](docs_en/05.Skill%20as%20a%20Packaged%20Capability.md) — why not every capability is a tool, and progressive disclosure as a design pattern
- **Chapter 6** — [When One Agent Is Not Enough: Multi-Agent Collaboration](docs_en/06.When%20One%20Agent%20Is%20Not%20Enough.md) — single-agent limits, orchestration topologies, context isolation, and when *not* to use multi-agent
- **Chapter 7** — [Agent Limits and Failure Modes](docs_en/07.Agent%20Limits%20and%20Failure%20Modes.md) ★ — compounding errors, attention anchoring, implicit-coupling blind spots, and reversibility zones

### Part III — Memory and Context Engineering
> [Part III Guide](docs_en/00c.Part%20III%20%E2%80%94%20Memory%20and%20context%20engineering.md) · How do you construct an agent's view of the world — and manage the economics of tokens?

- **Chapter 8** — [Building Memory for AI Systems](docs_en/08.Building%20Memory%20for%20AI%20Systems.md) — extract/store/retrieve/forget pipelines, and separating project rules from personal memory
- **Chapter 9** — [Token Economics and the Art of Context Engineering](docs_en/09.Token%20Economics%20and%20the%20Art%20of%20Context%20Engineering.md) ★ — where token bills go, read/write/compute optimization, attention budgets, and Prompt Caching
- **Chapter 10** — [From RAG to Code-Native Retrieval](docs_en/10.From%20RAG%20to%20Code-Native%20Retrieval.md) ★ — why classic vector RAG fails on code, and how retrieval control shifts to the model

### Part IV — Engineering and Organization
> [Part IV Guide](docs_en/00d.Part%20IV%20%E2%80%94%20Engineering%20and%20Organization.md) · Turning individual AI coding fluency into durable engineering, team, and organizational capability.

- **Chapter 11** — [From Prompts to OpenSpec: When Requirements Become Engineering Artifacts](docs_en/11.From%20Prompts%20to%20OpenSpec.md) — separating global rules, change specs, and living module specs in Git
- **Chapter 12** — [Security and Alignment: The Trust Boundary of AI Systems](docs_en/12.Security%20and%20Alignment.md) — four-layer defense across identity, tool risk, data classification, and sandbox egress
- **Chapter 13** — [Rebuilding Judgment: How AI-Written Code Should Be Reviewed](docs_en/13.Rebuilding%20Judgment.md) ★ — cost divergence between production and judgment, five-layer runtime gates, mutation testing, and Goodhart's Law
- **Chapter 14** — [When AI Enters the Team: Reordering Coordination](docs_en/14.When%20AI%20Enters%20the%20Team.md) ★ — individual vs. team loops, Conway's Law compressed to weeks, and aligning a fleet of agents
- **Chapter 15** — [When AI Enters the Organization: From Tool to Capability Foundation](docs_en/15.When%20AI%20Enters%20the%20Organization.md) ★ — silent asset rot, paired metrics, middle-management compression, and learning organizations

### Appendices

**Essay Appendices** (extending the thesis across intelligence, industry, infrastructure, and engineering careers)
- **Appendix I** — [It Is Not a Lesser Human: Notes on What LLMs Actually Are](docs_en/appendix-llm-intelligence-blackbox.md)
- **Appendix II** — [Software Ate Only Half the World: From Rule-Based to Token-Based](docs_en/appendix-software-second-half.md)
- **Appendix III** — [From API Gateway to AI Gateway: When Infrastructure Is Stretched by Tokens](docs_en/appendix-ai-gateway-as-infra.md)
- **Appendix IV** — [The Repriced Engineer: The Second Half of Software Engineering](docs_en/appendix-engineer-repricing.md)

**Reference Appendices** (practical companions for daily work)
- [Appendix A — Quick Reference Cards](docs_en/appendix-quick-reference.md) — one-page decision frameworks covering all 15 chapters
- [Appendix B — A 30-Day Practice Path](docs_en/appendix-30-day-path.md) — a four-week implementation plan from telemetry to org governance

---

## Who It's For & Where to Jump In

- **Best for**: practicing software engineers, tech leads, systems architects, and engineering managers using AI coding tools in production.
- **Not for**: complete beginners with no coding experience, ML researchers seeking Transformer math proofs, or readers looking for copy-paste prompt lists.

**Jump-in guide by problem**:
- Long agent tasks keep derailing, or unclear where to draw autonomy lines → **[Chapter 7](docs_en/07.Agent%20Limits%20and%20Failure%20Modes.md)**
- Token costs exploding or quality degrading over long sessions → **[Chapter 9](docs_en/09.Token%20Economics%20and%20the%20Art%20of%20Context%20Engineering.md)**
- Struggling to make AI navigate large codebases cleanly → **[Chapter 10](docs_en/10.From%20RAG%20to%20Code-Native%20Retrieval.md)**
- PR volume surging, review bandwidth collapsing, or suspecting fake AI tests → **[Chapter 13](docs_en/13.Rebuilding%20Judgment.md)**
- Everyone writes code faster with AI, yet team delivery isn't speeding up → **[Chapter 14](docs_en/14.When%20AI%20Enters%20the%20Team.md)** & **[Chapter 15](docs_en/15.When%20AI%20Enters%20the%20Organization.md)**

---

## Local Build (Optional)

```bash
pip install -r requirements.txt
mkdocs serve -f mkdocs.en.yml   # http://127.0.0.1:8000
mkdocs build -f mkdocs.en.yml
```

---

## About the Author

**Zhiyi Cao** (caozhiyi) is a systems architect with 10+ years of experience in distributed systems, high-performance networking, low-level infrastructure, and AI engineering at a major cloud provider. This book grew out of the systems problems that only surface when LLMs meet real production codebases and teams.

- Website: [caozhiyi.cc](https://caozhiyi.cc/)
- Email: [caozhiyi5@gmail.com](mailto:caozhiyi5@gmail.com)

---

## Feedback & License

- Found a typo, broken link, or a derivation that could be sharper? Open an [Issue](https://github.com/caozhiyi/ai-programming-book/issues) or send a [PR](https://github.com/caozhiyi/ai-programming-book/pulls).
- Released under [**CC BY-NC-SA 4.0**](https://creativecommons.org/licenses/by-nc-sa/4.0/) — free to read, share, and adapt with attribution for non-commercial use.
- If this book sharpened how you think about AI coding systems, a **Star** is the most encouraging signal an author can get.
