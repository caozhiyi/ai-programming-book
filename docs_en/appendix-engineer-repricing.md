---
seo_title: "The Repriced Engineer in the AI Era: Falling and Rising Skills"
description: "The scarcity of implementation is structurally falling; judgment assets are pushed to the front. How engineering capabilities get reclassified in the token era."
canonical: https://caozhiyi.cc/en/articles/engineer-repricing/
---

# The Repriced Engineer

Talking with peers lately, everyone shares a quiet anxiety: they know plenty of tech stacks and write code fast, yet the technical premium they once took for granted is slipping away. The reshuffling we are living through is fundamentally different from the familiar industry booms and busts of the past decades. Earlier cyclical swings were simply tides in demand: when the market was hot, salaries rose together; when the tide went out, everyone weathered the winter together. Regardless of the water level, the core items on the engineer's capability list never budged.

This time, it is the list itself that is being shaken. Once the new trajectory from rule-based coding to token-based generation opens up, the shockwave hits neither the product surface nor the infrastructure first—it hits the foundational supply side of the entire system: the people who write software.

Infrastructure evolution like the AI Gateway will move gradually alongside system architecture and take years to settle. The repricing of software engineers is much faster. It does not wait for long architectural cycles; it shows up directly in every new JD, every hesitant comp review, and the industry's reassessment of what developers are actually hired for.

## 1. The essence of a profession: a market-priced bundle of capabilities

Most of the discussion over the last two years on *will AI replace programmers?* has ended up venting emotion—about dignity, status, or whether someone who has written code for fifteen years will become useless overnight. Debates of that shape rarely go anywhere because the framing is too vague. Whether a profession survives is never decided by sentiment; it is settled by the market's ledger.

At bottom, a profession is simply the market putting a stable price on a specific bundle of capabilities.

A profession lasts when the core bundle of capabilities it owns satisfies three conditions at once: **scarce, identifiable, and purchasable**. Scarcity sustains the price; identifiability lets it clear standard hiring processes; purchasability maintains a stable loop of supply and demand. When electric typewriters were new, *typist* was a solid profession supporting tens of thousands of people because typing satisfied all three. Today the profession is gone—not because typing disappeared, but because all three conditions evaporated.

For decades, software engineers enjoyed a steadily rising premium because the wave of digitization reinforced all three conditions. People who could write code stayed scarce, coding ability was highly identifiable in technical interviews, and industry-wide digitization created a seemingly bottomless appetite to buy implementation capacity.

Yet what sits on that capability list is never fixed by nature; it is always shaped by the technological foundation of the era.

People who can write assembly are far scarcer today than in its heyday, yet assembly no longer commands its old price. Scarcity remains, but the situations that need it have narrowed sharply into kernels, embedded systems, and extreme-performance niches—pricing power ultimately sits on the demand side. Likewise, designing high-concurrency systems commanded a steep premium a decade ago, and that premium is now shrinking rapidly because cloud providers have packaged those complex architectures into managed, out-of-the-box services; most companies no longer need every team to reinvent them. Routine front-end page layout was once scarce too, yet on the supply side its barrier has dropped until it is practically universal.

Every engineer with more than ten years in the industry can name core skills they once took pride in that no longer earn what they used to. That is not personal decline; it is a shift in how scarce those capabilities are within the market's overall supply.

Changes in job descriptions are the delayed readout of this pricing mechanism.

When a capability appears in a JD, it means the gap has sat unfilled inside the company for some time, and hiring managers and HR have aligned around it as a hard requirement. Conversely, when a capability quietly disappears from JDs, it means the company has realized it is no longer a decisive bottleneck—supply at the same price is now abundant. A JD cannot predict the future, but it tells you with brutal honesty which combinations of capability the market has already settled on.

That is why *will AI replace programmers?* is too broad and too fuzzy a question. The sharper question is: in the token-based generative era, how will the capability list of software engineering be reshuffled? What is gaining a premium, what is losing one, and which implicit intuitions that used to live quietly inside engineers' heads are being pulled out into standalone, high-premium assets?

## 2. The rule-based era: seventy years of paying for implementation

To judge where the industry is heading, we first have to be clear about what the market actually paid for over the last seventy years.

Counting from the assembly era, software engineering is seventy years old. Its surface has transformed countless times—from punch cards and time-sharing to the PC internet, mobile internet, and cloud-native systems. Each transition lifted the market value of engineers who mastered the new wave. Strip away the changing terminology, though, and one unbroken line runs underneath: the market has consistently paid a steep premium for coding and implementation.

That implementation capability was not an abstract concept. It rested on three concrete axes of depth.

At the base sat language fluency. When C emerged, fluent C programmers were scarce; during Java's dominance of enterprise development, Java engineers captured a steady dividend; when Go became the main battleground of cloud-native infrastructure, Go fluency became the new source of premium.

Above language fluency sat engineering depth at scale. Plenty of people know syntax, but few can architect code that holds up under tens of millions of concurrent users. Handling complex system evolution and major production incidents cannot be crammed from a textbook; it is earned through real, large-scale projects.

At the top sat domain depth. Two backend engineers—one who built payment systems, the other recommendation systems—represent two completely different supply pools. The first must know reconciliation, idempotency, risk control, and compliance inside out; the second must master feature engineering, retrieval, ranking, and A/B testing. Neither body of knowledge substitutes for the other, so the market prices each separately.

Together, these three axes of depth formed the pillars of engineer pricing for seventy years.

The underlying assumption was straightforward: tech-stack barriers were high enough that mastering a complex stack made you scarce. Invest several years deeply in a stack, and the market would pay a stable dividend over the years that followed. That stability produced a clear growth curve for the rule-based era—go deep on a stack, build at scale, learn a domain, step by step. It also defined what *senior* meant: a senior engineer was essentially someone who had shipped many projects and solved many complex implementation problems.

In a software world that could be decomposed into steps, defined as states, and written as rules, the market paid for implementation because there was no other way to supply it. The mechanism ran so stably for so long that those of us inside it came to treat it as an iron law of the profession.

## 3. The token-based era: the scarcity of implementation is structurally falling

Claiming that programmers are about to be replaced by AI oversimplifies a complex structural shift in productivity. Still, one trend is unmistakable: the scarcity threshold of concrete coding implementation is being fundamentally reshaped.

**For the first time in history, getting code written is no longer scarce.**

In the past, mastering a new tech stack demanded substantial time and engineering scars. You had to read documentation, grind through debugging traps, and practice on real projects before you could use it fluently. That scarcity was rigid—anchored to human learning curves and experience cycles. High salaries for programmers were, at bottom, compensation for that accumulation period.

LLMs have fundamentally altered how implementation is supplied. They can generate clean, idiomatic code across most mainstream languages and frameworks. An engineer who has never written Go can, with an LLM, ship solid Go code in a short window; a developer who has never touched a complex framework can get its common endpoints running in an afternoon. Implementation capabilities that once required years of accumulation can now be bypassed by spending tokens.

Generated code still requires engineering verification and refinement, yet it has dramatically flattened the supply curve of implementation. When paying for tokens immediately buys working implementation logic across most mainstream stacks, the scarcity of pure coding drops accordingly.

The impact is not uniform.

The more general the stack and the richer its open-source documentation, the deeper the impact—because that is where models have the densest training signal. Conversely, the more niche, closed-source, and reliant on internal institutional knowledge a stack is, the lighter the impact. This shift will propagate along that gradient over several years, working its way steadily toward the core.

That introduces a more subtle reality: **the act of writing code can be outsourced to tokens, but the authority to judge the quality of what was produced cannot.**

A drop in the scarcity of implementation does not mean engineers themselves are losing value. It means the pure-coding line in an engineer's capability mix is shrinking while other implicit capabilities are appreciating at the same time. Market feedback simply lags. Moving from real shifts in capability, to updated JD wording, to revised interview rubrics, to reweighted compensation structures takes time.

The change will unfold gradually, reshaping what the hiring market ultimately values in software engineering talent.

## 4. The new scarcity: judgment assets pushed to the front

The barrier to implementation has fallen, yet the market's total budget for strong engineers has not shrunk—it is being structurally redistributed. The slipping premium is concentrating around several implicit capabilities that used to live scattered inside engineers' heads without ever being explicitly named.

### Making task definition explicit

The first capability is defining an ambiguous piece of work clearly.

In the past, this lived implicitly as shared understanding between engineers and product managers. A vague, loosely bounded business request arrived, and an experienced engineer quietly filled in the gaps. They knew what the request was actually trying to solve, which edge cases were left unstated, which exceptions required confirmation, and which could follow convention. None of that gap-filling showed up in time logs or static metrics; it ran silently inside a senior engineer's daily intuition.

In the token-based era, that silent completion breaks down. Feed a vague task directly to an LLM and it will neither push back nor pause to clarify—it will follow the ambiguity straight through to neatly formatted code that misses the real intent. Drift in LLM-generated code is more deceptive than drift from a junior developer: the formatting looks professional and the local logic reads cleanly, so without careful scrutiny, you miss that the overall direction is off.

Task definition therefore has to move from implicit to explicit. Writing precise specifications (Specs) and execution contracts has, for the first time, become a core engineering practice. When the executor on the other end is a generative system that does not push back and lacks business common sense, everything once held together by team rapport must be crystallized into documents, contracts, and engineering specs an Agent can read. Turning fuzzy requirements into airtight contracts—anticipating edge cases and defining clear acceptance criteria—is becoming a new scarce supply.

### From code review to reasoning review

The second capability is deep review of AI output.

This is fundamentally different from traditional code review. Traditional code review inspects an implementation that a human developer has already thought through; you assume the author understands the business and the logic, and you look for cleaner patterns, missed edge cases, or refactoring opportunities.

When reviewing LLM-generated output, that assumption no longer holds. The model does not know your company's tangled business history, the undocumented pitfalls upstream and downstream, or why your team abandoned Option A for Option B three years ago. It simply generates the statistically smoothest sequence of code.

Reviewers therefore need far stronger judgment: they must be able to look at a change where every test passes and still spot whether the design holds up architecturally, because tests can only falsify and cannot prove the AI did not drift in uncovered gray zones; they must locate the root cause of non-reproducible drift quickly, recognizing that LLM bugs are rarely a single mistyped line and more often a skewed understanding of business semantics; and they must catch polished, well-structured output that fails to solve the actual business problem. This review capability cannot be outsourced back to the same model—if writing and reviewing run on the same probabilistic system, it will never surface its own blind spots. It has to be done by an experienced human mind.

### Rebuilding engineering discipline under non-determinism

The third capability is the engineering discipline required to backstop non-deterministic systems.

This is also where the meaning of *senior* begins to be reshaped. In rule-based systems, logic failures are deterministic and traceable. When something breaks, you check the logs, inspect the stack trace, reproduce it locally, and usually pinpoint the fault. A senior developer's value lived across those familiar debugging and refactoring moves, tightly coupled to implementation.

In non-deterministic systems involving LLMs, failures become far more subtle and diffuse. Facing stochastic drift and unpredictable generation, the nature of debugging changes completely. You are no longer hunting for which line was written wrong; you are building an intuition, inside a probabilistic fog, for the direction in which the system tilted.

That calls for backstopping discipline that holds firm under non-determinism: knowing how to protect system state quickly when it drifts, how to capture a debuggable scene for a non-deterministic reasoning chain, and where to place thresholds that hand control smoothly back to humans. Backstopping is shifting from quiet firefighting intuition into a core asset the market explicitly hires and pays for.

### Supply-side workflow orchestration

The fourth capability is designing and orchestrating multi-Agent workflows.

Before long, simply knowing how to use a few AI coding tools will stop being a plus on a JD—it will quickly become the baseline floor for everyone. What commands a real premium is knowing how to architect a complex multi-Agent collaboration graph and knowing exactly which checkpoints must hand decision authority back to humans.

This follows a very different training path from writing deterministic logic correctly. It requires the judgment to decompose tasks, pick the right models, anticipate how Agents will drift, and build defensive, fault-tolerant architectures around that drift. Traditional engineers were trained to execute rules; workflow-orchestration engineers are trained to keep a dynamic, probabilistically deciding system running smoothly inside sane logical rails.

Look across all four capabilities and one direction stands out: the market is putting a fresh premium on every judgment step an LLM cannot perform for you. Judgment never lost value—it has simply been separated from pure implementation for the first time and moved to center stage.

## 5. Reorganizing and reclassifying seniority

Driven by this shift, the once-unified label of *senior engineer* is splitting into two distinct categories.

The first is the senior who **has done a lot**. Their resume is packed with mastered tech stacks, high-concurrency projects, and familiar domains. Yet the moat around those credentials is being filled in: LLMs recall mainstream tech stacks more accurately than humans; managed cloud services have flattened the engineering bar for hundred-million-scale concurrency; and vertical-domain knowledge is steadily being absorbed into open and closed models alike. The premium on this kind of seniority is narrowing rapidly.

The second is the senior who **has judged a lot**. They have decided when to walk away from an existing approach, when to tear down and rewrite, when to trust automated tests, and when to stay skeptical. That trade-off intuition under complex constraints cannot be learned from documentation or outsourced to tokens. It is forged step by step in real postmortems, late-night production rollbacks, and living with the actual cost of decisions. It is not static knowledge; it is judgment.

With AI assistance, junior engineers can encounter in a short time the volume of code and frameworks that once took years to see—they are catching up fast on *having done a lot*. What they still have not experienced is carrying responsibility when a system goes down. Making decisions under real stakes is still something only time can provide. As systems grow more non-deterministic, the judgment that stands behind real consequences will only grow more valuable.

Senior engineers are not being eliminated; they are being **reclassified**.

Recognizing which layer your own capital sits in has never mattered more. Those who see it clearly can step onto a higher rung in this repricing; those who cling strictly to rule-era credentials risk watching their premium erode faster than expected. Engineering judgment in the AI era does not appear out of thin air—it grows directly out of solid rule-era engineering experience. Without years of debugging hard bugs and resolving messy production failures, you cannot even tell where an LLM's output went wrong. Deep classic engineering experience is not dead weight; it is your strongest chip in the new era.

The challenge is not that experience has gone stale. It is whether we can isolate the parts of our experience built on judgment, trade-offs, and accountability, and bring them back to the market for repricing.

## 6. The engineer's self-calibration

For engineers on the ground, the most rational response to this shift is neither anxiety nor blindly chasing every new AI tool. It is calmly taking stock of your own capability list and recalibrating it against the market's new scale.

Ask yourself: which of my skills are forms of technical fluency that the next model release can immediately replicate? You do not need to abandon them tomorrow, but recognize clearly that their premium is falling—they can no longer be the sole pillar supporting your career.

Then ask yourself: which of my skills are judgment assets—defining ambiguous tasks clearly, reviewing complex output, backstopping non-deterministic systems, and orchestrating collaborative workflows? Capabilities once treated as side products of daily coding are now becoming the most visible premium lines, and they deserve deliberate cultivation.

This does not mean reinventing yourself overnight or discarding years of hard-won accumulation. What needs to change is how you define "done." When you ship a piece of code, do you stop at *it runs*, or do you stop only when you have also built an architectural contract that others can audit clearly, that fails safely under anomalies, and that encodes explicit engineering intent?

Over a span of a few years, that single shift in focus will quietly open a wide divide between engineers who started from the very same background.
