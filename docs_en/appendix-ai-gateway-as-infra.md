---
seo_title: "From API Gateway to AI Gateway: When Tokens Stretch Infra"
description: "LLM calls aren't ordinary REST APIs anymore: traffic profiles shift, old gateway assumptions break, and the network layer starts carrying reasoning."
canonical: https://caozhiyi.cc/en/articles/ai-gateway-as-infra/
---

# From API Gateway to AI Gateway: When Infrastructure Is Stretched by Tokens

Integrating LLM calls into a production service has stopped feeling like calling just another third-party API.

On the surface, everything still looks familiar: the frontend sends a request, the backend builds the payload, hits a model vendor's endpoint, and streams back a response. On an architecture diagram, that arrow looks identical to every third-party integration we've wired up over the past fifteen years: request in, response out, with an auth check and a rate limiter sitting in between.

In production, things complicate fast. Finance shows up with the invoice asking why last month's bill doubled overnight. On the exact same endpoint for the exact same user, one response returns in 400 milliseconds while the next takes twelve seconds, making latency SLOs hard to honor. Security asks whether user prompts are inspected and how sensitive data gets scrubbed before leaving the network. Meanwhile, product leadership wants to route 20% of traffic to a second model provider to compare quality and cost.

None of those issues started on the infrastructure team's radar. They surfaced piecemeal and got patched separately by different squads. Looking back, they turn out to be facets of the same structural gap: the absence of a unified governance layer.

That gap is why the **AI gateway** is emerging as a standard layer of infrastructure. The label matters less than the pattern underneath: once any engineering org puts LLMs into production at scale, these problems show up inevitably.

## 1. The anatomy of the call has changed

An LLM call uses HTTP on the wire, yet its runtime behavior looks nothing like a conventional HTTP API.

The headers still declare `Content-Type: application/json`, and the payload is still JSON. At Layer 7, it resembles any ordinary REST call. Look one layer closer, however, and three properties break traditional assumptions:

- **The input is no longer opaque.** For a standard REST API, the request body is a black box to the gateway, which has neither the need nor the context to interpret its meaning. An LLM request carries a user's prompt, which may contain PII, prompt-injection payloads, or jailbreak attempts. Deciding whether to inspect that body, and how deeply, becomes a first-order gateway problem.
- **The output is no longer deterministic.** Deterministic application code returns the same response for the same input. An LLM samples from a probability distribution: send the identical prompt twice and the output can diverge in content, vary several-fold in length, and fluctuate noticeably in quality.
- **Cost is no longer flat.** A standard API call's marginal cost tracks request volume and bandwidth predictably. An LLM call's bill scales directly with token count across system instructions, conversation history, reasoning depth, and output length. Two consecutive requests to the same endpoint from the same user can land orders of magnitude apart in cost.

Combine those three shifts and the call ceases to be a deterministic data fetch. It's a reasoning workload that infrastructure has to understand before it can govern or schedule it.

Cloud infrastructure has long rested on a clean triangle of compute, network, and storage. Each resource has a stable metering unit (vCPU-seconds, GB of egress, GB-months) with mature quota and billing tooling. Tokens are the first cloud-era resource to **cut across all three dimensions simultaneously**: they represent compute (inference burns GPU cycles), network (every call is an egress API call), and data (prompts, caches, and embeddings are all sized in tokens). Once a single billing unit straddles all three, every governance tool built around the old triangle—capacity planning, rate limiting, quotas, chargeback, and SLOs—has to be reworked around tokens.

## 2. Old gateway assumptions no longer hold

We've relied on the *API gateway* pattern for nearly twenty years. It started as a reverse proxy with shared cross-cutting concerns bolted on: routing, rate limiting, authentication, and logging. As microservices proliferated, duplicating that boilerplate inside every service became fragile and expensive, so teams pulled it into a shared ingress layer. Over time, API gateways added protocol translation, canary rollouts, circuit breakers, and telemetry, yet every feature served the same core job of managing deterministic requests and responses.

A traditional API gateway's execution loop is clean and mechanical. A request arrives; the gateway validates identity, permissions, and request quota, picks an upstream backend, enforces a fixed timeout, and handles retries or errors. Everything runs on static rules, requiring zero semantic awareness of the request body or the response text.

That simplicity depended on two premises: **behavior is deterministic and describable by rules, and payloads remain opaque to the gateway**. Those premises are why API gateways became rock-solid, general-purpose infrastructure. Because a gateway didn't need to understand your domain, it could proxy any workload; because it didn't need to inspect payloads, it could forward encrypted, compressed, or binary streams effortlessly. From SOAP to REST to gRPC, protocols evolved while both premises held firm.

LLM traffic breaks both premises simultaneously. Hitting the exact same `/v1/chat/completions` endpoint, choosing which vendor and model tier should serve a request depends entirely on the *intent* inside the prompt—forcing the gateway to crack open the payload. Meanwhile, wildly varying output lengths, quality, and token costs invalidate fixed timeout thresholds, request-count quotas, and simple weighted traffic splits.

When a workload breaks payload opacity and behavioral determinism at the same time, bolting a few extra plugins onto a traditional proxy stops working cleanly. You need a dedicated governance mechanism layered on top.

## 3. New infrastructure grows on top of old infrastructure

Infrastructure history repeats this layering pattern reliably. Virtual machines didn't eliminate physical servers; they added a virtualization layer. Containers didn't eliminate VMs; they added an orchestration layer. Each generation addressed a new unit of granularity by stacking new abstractions onto proven foundations.

The AI gateway sits in that exact relationship to the traditional API gateway.

None of the classic gateway responsibilities disappear: TLS termination, auth, baseline rate limiting, and access logs stay right where they are. On top of them, an AI gateway adds LLM-specific controls: semantic multi-model routing, token-level budgets and quotas, prompt-injection defense and PII redaction, semantic caching, and unified observability tying together token spend, provider uptime, and output quality.

Right now, established gateway vendors and open-source projects are rapidly adding AI modules (such as Kong AI Gateway, Envoy AI Gateway, LiteLLM, and Cloudflare AI Gateway), alongside specialized startups focused exclusively on LLM governance (such as Portkey). Their origins differ, yet they're converging on the exact same set of production pain points.

We've seen this lifecycle before whenever a new call pattern matures into production scale: HTTP's rise produced WAFs and CDNs, and microservice east-west traffic produced service meshes. The rapid adoption of AI gateways follows the same trajectory.

## 4. The network layer starts carrying reasoning

So far, an AI gateway might still sound like a conventional proxy with a handful of extra plugins. What really separates the two generations is what happens inside the data path on every single request.

A traditional gateway operates on isolated request metadata: rate limiting counts calls, auth inspects headers, routing matches URL paths, and logs capture status codes. The body stays untouched.

An AI gateway shifts its unit of operation to **context**, driving two structural changes.

First, **the gateway has to unpack and parse the request body**. Nearly every core AI gateway feature depends on this. Semantic caching matches vector similarity rather than URL strings, so two differently phrased prompts with the same meaning can reuse a cached answer—requiring the gateway to embed incoming text and run similarity lookups. Token quota enforcement can't simply increment a counter; it has to run a tokenizer across the prompt, calculate context length, and estimate cost before forwarding. Security enforcement can't stop at IP allowlists or JWTs; it has to inspect prompt text via rules or lightweight classifiers to catch prompt injections, jailbreaks, or system-prompt extraction attempts.

Second, **the gateway itself has to run inference before deciding how to route traffic**. You see this most clearly in *intent routing*. Production systems rarely rely on a single model: teams send simple chat to small, cheap models, complex reasoning to frontier models, coding queries to code-specialized models, and narrow domain tasks to fine-tuned checkpoints.

HTTP headers and keyword regexes can't make that routing call accurately; the gateway has to classify the prompt's intent first, which usually requires running a lightweight model of its own in the hot path.

In classical networking, that idea feels almost backwards: a load balancer pausing to run inference before forwarding a packet sounds as strange as an Ethernet switch reading application prose before switching a frame. In an AI gateway, it's routine. Network infrastructure stops being a passive pipe and becomes an active link in the inference chain.

Across decades of networking, the inspection boundary has kept moving upward: from packet headers, to transport protocols, to application metadata, and now to semantic intent inside the payload itself.

## 5. Becoming the unified entry point for all token traffic

An AI gateway won't stay limited to proxying single `/chat/completions` calls. Inside enterprises, it's consolidating into the single control plane through which all token-consuming traffic flows.

Production AI traffic today splits across three streams:

1. **Direct model calls:** application code assembles a prompt and calls a model provider's API directly. Most early deployments start here.
2. **MCP (Model Context Protocol) traffic:** once agents start acting on real systems, they invoke external tools, query databases, and mount structured resources. Instead of every product team writing bespoke RPC glue, MCP standardizes how tools, resources, and context are exposed, and underneath, it's still token traffic flowing back and forth.
3. **Internal multi-step agent loops:** when an agent works through a complex task, a single user request fans out into dozens of internal model calls, self-corrections, and tool invocations. Historically, that fan-out stayed buried inside application frameworks like LangChain or LlamaIndex, completely invisible to platform infrastructure.

Early on, these three streams ran down separate pipes: SDKs for direct calls, stdio or HTTP for MCP, and in-process loops inside agent frameworks, leaving telemetry and cost tracking fragmented.

From a governance standpoint, however, all three streams are the same resource: every one spends tokens to obtain reasoning, and every one needs auditing, quotas, cost attribution, and security policy enforcement. No platform team wants to maintain separate quota and audit stacks for direct LLM calls, MCP servers, and internal agent loops. Naturally, they converge at the choke point every call passes through: the AI gateway.

MCP plays a critical enabling role here. Beyond wiring up tools, MCP standardizes the *contract* of an AI interaction: how context attaches, how tools declare schemas, how resources get exposed, and how an agent pauses to request user clarification (Elicitation). Once that contract is standardized at the protocol layer, an AI gateway has structured fields to govern—seeing exactly which tools were called, which resources were touched, and how context was assembled. MCP structures context cleanly on the application side; the AI gateway enforces policy on that structured context on the infrastructure side.

## 6. Why this layer has to live inside the enterprise

A reasonable objection comes up quickly: why can't Model-as-a-Service (MaaS) providers handle all of this governance on their side?

Vendors already offer basic rate limits, workspace budgets, and content filters. Still, they can't replace an enterprise-owned AI gateway for three structural reasons:

- **Cross-vendor routing is a blind spot for any single provider.** No model vendor's API is going to tell you to route a request to a rival because the competitor is 40% cheaper or stronger on SQL generation. Real enterprise workloads are inherently multi-model—pairing open-weights models for high-volume tasks, frontier APIs for hard reasoning, and fine-tuned models for specialized workflows. Routing across providers has to sit in an independent layer outside every vendor.
- **Compliance and budgets are internal boundaries you can't delegate.** When finance caps an engineering org's monthly LLM spend, external vendors have no visibility into your org chart or departmental chargebacks. More importantly, compliance policies barring customer PII—SSNs, government IDs, or payment details—from leaving your environment must intercept and redact payloads *before* the request leaves the corporate network and hits an external API.
- **Avoiding vendor lock-in.** Model leaderboards shift every quarter; the provider you rely on this year may not be your primary choice next year. If quotas, audit trails, and observability are hard-wired to one vendor's control plane, switching providers means rebuilding your entire governance stack.

We've watched this exact pattern play out in previous waves. As public clouds matured, enterprises built multi-cloud management platforms to avoid total lock-in to AWS, GCP, or Azure; as SaaS multiplied, they built centralized integration and identity layers. Whenever critical capabilities come from a handful of external suppliers, enterprises build a decoupling layer on their own side of the boundary. The AI gateway is **the enterprise control plane for the multi-provider LLM era**, driven as much by vendor economics and compliance as by technical architecture.

## 7. The defining trait of this generation: non-determinism moving down the stack

The AI gateway didn't appear out of nowhere. It grew out of recurring context-engineering patterns being absorbed into shared infrastructure, the governance layer enabled once protocols like MCP stabilized, and the decoupling boundary enterprises need in a multi-vendor model market.

If you take one core idea from this essay, make it this: **the defining trait of this generation of infrastructure is non-determinism moving down the stack.**

Traditional infrastructure was built to execute deterministic operations reliably. Which upstream node receives a request is deterministic; which disk block gets written is deterministic; whether a health check returns `200 OK` is deterministic. Rate limiting, routing, caching, and monitoring all rested on an implicit assumption that we know the exact right answer upfront, and infrastructure just has to execute it fast and cheaply.

An AI gateway is the first infrastructure layer forced to treat non-determinism as a first-class property:

- **Routing** is non-deterministic: you classify intent before deciding where a request belongs.
- **Output** is non-deterministic: quality and policy compliance can only be evaluated after generation finishes.
- **Cost** is non-deterministic: you don't know the exact token bill until the final token streams back.
- **Latency** is non-deterministic: streaming responses and variable reasoning lengths make fixed timeouts obsolete.
- **Correctness** itself can be non-deterministic: checking whether a response meets quality standards often requires a secondary evaluator model.

Until recently, teams hid all of that non-determinism in the application layer, burying it inside `try/except` blocks in application code or shrugging off flaky behavior as *"that's just how models are."* The AI gateway absorbs those concerns directly into the infrastructure layer where they can be observed, budgeted, and governed consistently.

Zoomed out, the AI gateway is only the first stage of infrastructure evolving for token-based software. In the rule-based era, we spent decades building a deterministic stack: reverse proxies, load balancers, service discovery, config centers, and APM tooling. In the token era, we're assembling a parallel stack designed for non-deterministic workloads. The AI gateway is its first foothold at the ingress layer; right behind it, deeper infrastructure for automated evaluation, adversarial defense, traffic replay, and real-time quality monitoring is already taking shape—bringing familiar infrastructure questions right back to the table: who owns it, what standards govern it, and where accountability sits.
