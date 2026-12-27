---
seo_title: "Software Ate Only Half the World: Rule-Based to Token-Based"
description: "Deterministic rules cover only half of what people need from software; tokens turn judgment into a schedulable resource for the first time."
canonical: https://caozhiyi.cc/en/articles/software-second-half/
---

# Software Ate Only Half the World: From Rule-Based to Token-Based

Have you noticed how little the apps on your phone have actually changed over the last few years?

Big tech teams are still polishing interfaces, running relentless growth campaigns, and A/B-testing every pixel of onboarding flows, yet genuinely category-defining consumer products have been rare. Most commentators chalk this up to a saturated market or assume business-model innovation has run out of steam. I don't think it's a temporary cyclical slump. Software, as an industry, has hit the structural ceiling of its original paradigm.

With the arrival of LLMs, a completely different path has opened up at the edge of that ceiling. This shift works differently from how most people first expect: rather than merely making existing apps smarter or swapping out a slice of programmers for AI, it leaves the rule-based foundation intact while branching off a second paradigm right beside it.

## 1. Software has only ever eaten half the world

Marc Andreessen published his famous essay *Why Software Is Eating the World* in 2011, and for the next decade events seemed to validate it across industry after industry. Re-read it today, though, and the thesis was only half right.

Software never ate the whole world. It ate **the half of the world that can be cleanly encoded as rules**. The other half stayed outside its reach.

Engineers feel this in their bones even when they don't phrase it that way. Every traditional system we've ever shipped depends on the same precondition: the problem has to decompose into discrete steps, finite states, and explicit conditions. The parts you can decompose, you ship. The parts you can't, you mark *handled manually by an operator* in the spec and move on.

Look back at what the last few decades of software actually absorbed:

- Bookkeeping moved into ERP systems because double-entry accounting had already broken every financial event into a finite set of well-defined rules.
- Communication moved into chat and messaging apps because delivering a string from A to B involves zero judgment: sender, timestamp, delivered, read; every piece is deterministic state.
- Information retrieval moved into search engines once relevance could be approximated through computable ranking signals.
- Urban transit moved into ride-hailing apps because dispatching a driver from point A to point B follows a highly stable structure.

Every one of those wins cleared the same gate first: **the problem could be fully expressed as deterministic rules**. Anything decomposable into steps, states, and conditionals got absorbed into software; everything else remained manual.

That constraint defines software as an engineering artifact. Debuggability, testability, auditability, and accountability all exist precisely because code follows explicit rules. You can trust a billing service because it doesn't decide one thing today and another tomorrow; it executes the logic you wrote. Deterministic rules are what allowed software to become reliable infrastructure in the first place.

Andreessen's thesis always carried an unstated qualifier: software was eating every domain that could be governed by rules. Where clean rules existed, software went deep. Where they didn't, software stopped at the door.

## 2. Deterministic rules cover only half of human demand

Once you frame it that way, the next question comes up immediately: what's sitting in the other half? You don't have to look far; it's right inside daily knowledge work.

A product manager finishes a proposal. What they really need goes beyond clean document formatting: they want someone to read it and tell them whether the argument holds up and what blind spots they missed. A lawyer receives a contract; archiving it as a searchable PDF is easy, whereas spotting which clauses conceal real business exposure takes judgment. A product owner watches a launch miss its targets; a BI dashboard shows the drop, yet someone still has to figure out *why* users aren't converting. An engineer finishes a pull request; green unit tests help, yet they still want a peer to confirm that the control flow fits the company's actual operational reality.

**Traditional software never truly solved any of those needs.**

Not for lack of market demand: consulting firms, law practices, and research groups represent massive industries built entirely around supplying human judgment. Nor was it for lack of engineering effort. Over the past few decades, we've gone through wave after wave of expert systems, rule engines, decision trees, and knowledge graphs, each trying to formalize *the moment of judgment* inside software. Every wave produced impressive vertical demos, and none of them generalized. The bottleneck never changed: real-world judgment resists encoding as fixed rules. Behind every messy situation sits a moment of *let me think this through*, and thinking doesn't compile down to an `if/else` tree.

That explains several puzzles hanging over the software industry today. Why do tech companies fight so fiercely over user acquisition, growth funnels, and incremental UX polish? Because the pool of rule-expressible demand has largely been mined out. Nearly everything easy to digitize has already been digitized; what's left requires someone to think through ambiguous context. Deterministic software can't digest that demand, so companies have little choice but to farm existing territory harder—shaving friction off funnels, tweaking retention loops, and polishing UI chrome.

It also explains why SaaS companies hit a growth wall past a certain scale. Every customer runs through the same core rule set, and whatever falls outside those rules gets pushed back onto the customer or handled by an expensive professional-services team. Each non-standard enterprise customer introduces edge-case nuance that fixed rules can't absorb.

And it explains why consulting, law, therapy, and clinical medicine have stayed largely insulated from pure software disruption. A consultant's value lies in forming a context-specific judgment about your company in real time, not in the slide deck software used to present it. You can't pre-write that judgment because it has to be reasoned out on the spot.

Rule-based software hits a structural wall here. Everything on the other side of that wall requires real-time judgment, and until recently, judgment couldn't be supplied on demand at software scale.

## 3. Tokens make "thinking" a schedulable resource for the first time

This is the actual break introduced by LLMs. Bigger parameter counts and rising benchmark scores are real technical milestones, yet the defining variable in this shift is simpler: for the first time, software has a mechanism for handling **problems that can't be encoded as deterministic rules**.

It's easy to treat a *token* as just a billing unit, like vCPU-seconds or gigabytes of egress. Its architectural role goes deeper. Behind each token sits an inference step: the model reads the full context, performs a piece of non-rule-based processing, and emits an output that can represent prose, a classification, a judgment, or a routing decision.

In practical terms, a token is **thinking sliced into small, measurable, purchasable units**.

Before LLMs, embedding judgment inside a digital workflow meant hiring a person. People come with shifts, salaries, ramp-up time, and hiring overhead; you couldn't meter human judgment on demand the way you meter electricity or compute. The smallest schedulable unit of thinking was a full-time headcount.

Tokens change that unit completely. Need a single classification? Make one API call. Need ten thousand contract pre-screens overnight? Make ten thousand API calls. Need a quick judgment inside a sub-second request path or inside a long-running background pipeline? Both are now straightforward. The quality of a single model pass may not match a twenty-year domain expert, yet its *schedulability* is something human judgment never had.

Over the last couple of years, Jensen Huang has sketched a layered AI stack on stage: power, data centers, models, and applications on top. The supply story (cheaper compute, stronger models) is already familiar. What matters more is the stack's output: **on-demand judgment, callable from anywhere in code**.

That gives the *software eats the world* story a second path. Instead of encoding every scenario upfront as deterministic rules, software can now treat judgment itself as a callable resource and begin reaching into demand that rule-based systems couldn't touch.

The two paradigms complement rather than replace each other. Anything well served by deterministic rules will stay deterministic; there's zero reason to use an LLM where SQL or an `if` statement already works. Meanwhile, **the half of human demand that resisted rules** is finally opening up in three concrete ways:

- **Filling in manual judgment gaps.** Many products used to stop right before the decision step. An applicant tracking system stored resumes and ran keyword filters, leaving human recruiters to judge actual fit. Now software can generate an initial fit assessment so the recruiter focuses on the final call. The same pattern is spreading through contract pre-review, report synthesis, support triage, and content moderation.
- **Eliminating user translation overhead.** Historically, users had to translate messy intent into the software's rigid grammar: pick the right search keywords, map a business question onto dropdown filters, or fill out structured forms. Tokens absorb that translation layer. Users express intent in natural language, and the model converts it into structured actions—unlocking demand that used to be dropped whenever users couldn't bridge the translation gap.
- **Reaching the long tail.** Shipping traditional software meant ruthlessly cutting long-tail requirements, because maintaining fixed rules for every edge case wasn't economically viable. Tokens can evaluate a specific situation on the fly rather than forcing engineers to enumerate every permutation upfront. That won't absorb the entire long tail overnight, but it makes it reachable for the first time.

## 4. Every AI product right now uses the LLM to simulate a person

Once you accept that this second paradigm exists, the natural follow-up is: what should software built on it look like?

Scan the current market and the answer looks almost unanimous: an **agent**.

Whether marketed as an *AI assistant*, *agent*, *copilot*, or *digital employee*, the design pattern is identical. Give the model a role, a job description, and a set of tools, then ask it to behave like a human in that seat—picking up tasks, reasoning, calling tools, and handing back work. AI support plays the support rep; AI coding agents play the developer; AI SDRs play the sales rep; AI research tools play the analyst. The industry is instinctively pouring this new capability into the mold of a virtual person.

When one or two teams make that choice, it's a product bet. When the entire industry converges on it independently, it's worth asking: **why a person?**

Mostly because before LLMs, we only knew one container for thinking: a human being. We had no other mental model. So the moment schedulable thinking appeared, we reached for the most familiar abstraction we had—a virtual teammate with a role, a task queue, and an inbox.

That's a sensible starting point, and it already delivers real value in plenty of workflows. Still, it's almost certainly not the end state. Today's wave of agent products looks like an early transitional form shaped by our existing organizational habits. History offers a sharp parallel for why early form factors rarely survive unchanged.

## 5. It took electric motors forty years to stop being just a better steam engine

When steam engines became widespread, factory owners kept building factories next to rivers, even though freeing power from river flow was the steam engine's biggest advantage. For centuries, factories had followed a single physical architecture built around a waterwheel: one central drive shaft pulled power from the river, and overhead belts distributed that power to each machine. When steam arrived, owners didn't redesign the factory layout. They dropped the steam engine where the waterwheel sat, spun the same central shaft, and ran the same belts. **They used the steam engine as a better waterwheel.**

Then electric motors arrived. Physically, an electric motor has almost nothing in common with a steam engine: it can be built small, wired anywhere, and run independently on each workstation. And what did factory owners do first? They bolted one giant electric motor into the center of the factory to turn the exact same overhead drive shaft and belts. **They used the electric motor as a better steam engine.**

Those factory owners weren't foolish; they'd simply never seen a factory organized any other way than *central power source plus belt distribution*. Dropping a new energy source into an old layout produced only modest productivity gains.

The real breakthrough took roughly forty years, when engineers began mounting small individual motors directly onto each machine tool. That single change eliminated the central drive shaft altogether: **power could sit directly where work happened**. Suddenly machines no longer had to line up along overhead belts; they could be arranged according to the manufacturing workflow itself. That physical freedom made Henry Ford's assembly line and modern industrial production possible. The true revolution of electrification came from distributing power to the point of need, not from replacing steam with a cleaner central engine.

What we're doing with agents today mirrors central-motor factories. One agent per seat, one role per job description, tasks coming in one side and outputs leaving the other—mapped nearly one-to-one onto a human org chart. It works, yet it hides the most distinctive property of tokens: **thinking that can be sliced into tiny units, embedded at any point in a system, and invoked on demand**. Packaging tokens back into a simulated person recreates the old container.

Agents are genuinely useful today and will remain useful for years, just as central-motor factories ran profitably for decades. They're just unlikely to be the final architecture.

## 6. Further out, software may stop looking like a person

If virtual-employee agents aren't the destination, what replaces them? Nobody can sketch the exact blueprint yet, just as nobody in 1890 could picture a modern assembly line. Pushing the electrification analogy forward, though, three architectural shifts start coming into view.

**First, judgment moves from packaged roles to distributed nodes.** Right now we wrap tokens inside an agent because organizations already know how to plug a role into an existing job. As engineering patterns mature, tokens can sit directly where fractional-horsepower motors sit—at every individual decision point inside a system. Behind an `if/else`, or at any branch that previously fell through to *manual review*, software can embed a scoped, in-the-moment judgment call. Instead of deterministic code in the core with an agent bolted onto the side, rules and probabilistic judgments interleave throughout the architecture.

**Second, the sharp boundary between mainstream flows and the long tail starts dissolving.** Product teams used to prune edge cases aggressively because maintaining explicit rules for rare scenarios didn't pay for itself. Agents soften that trade-off by acting as a fallback when deterministic rules miss, though that still leaves a two-tier design: *rules for the common path, agent for exceptions*. Once lightweight judgment nodes are woven directly into the workflow, the engineering cost gap between mainstream paths and edge cases shrinks, letting a single product handle far wider customer variation without bespoke code.

**Third, deterministic infrastructure stays essential while its role shifts.** Databases, message queues, configuration systems, and rule engines aren't going anywhere; they remain the foundation that keeps software reliable and auditable. Rather than carrying the entire end-to-end flow by themselves, they form the **deterministic skeleton**, while distributed judgment units handle the ambiguous layers above. Rules anchor correctness and invariants; tokens reason through ambiguity. The resulting architecture doesn't have a clean label yet, though pieces of it are already taking shape in production systems.

These are directional bets, not rigid predictions. The real mistake right now is mistaking today's agent UI for the end state of the technology.

## 7. How software evolves next

Return to where we started. Andreessen's 2011 claim that *software is eating the world* held true for the half of human activity expressible as explicit rules. The other half—every task requiring situational judgment—remained outside software's reach because deterministic rules are both the source of software's reliability and its natural boundary.

LLMs move that boundary. By turning judgment into a metered, callable resource via tokens, software gains a second path alongside deterministic code. The two paths will run side by side, each handling what it does best, while software's addressable territory expands beyond fixed rules for the first time.

That expansion won't happen overnight. Traditional software took decades to earn trust—moving step by step from digitization to daily adoption, then to mission-critical delegation, and finally to full auditability. Token-based software will walk a similar road, and we're still near the starting line. Every AI product on the market today, however impressive its demo, is an early prototype of what's coming. Getting from here to trustworthy production systems takes far more than stronger base models; it demands the full engineering discipline around them—evaluations, guardrails, observability, audit trails, and clear accountability. Every constraint, architecture, and workflow covered in this book is part of laying that groundwork.
