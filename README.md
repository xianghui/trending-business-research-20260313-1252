# Trending Business Research (Mar 2026): Prompt caching automation (90% token savings)

## Signal
A product pitch is circulating around **automatic prompt caching breakpoint placement** for Anthropic/Claude usage, claiming ~**90% token cost reduction** on repeated turns by detecting stable content (system prompts, tool defs, file reads, older conversation) and marking it cacheable.

Sources:
- Site: https://prompt-caching.ai/
- HN thread: https://news.ycombinator.com/item?id=47363074
- GitHub (as linked on site): https://github.com/flightlesstux/prompt-caching

## What’s actually “trending” here
Two concurrent trends are reinforcing each other:
1. **Agents & coding assistants**: long-running sessions with lots of repeated context (tools, files, style guides, repo history).
2. **Cost pressure**: as usage scales, teams look for infra-level wins like caching, batching, routing, and eval-driven model selection.

Prompt caching becomes a new “tax optimization layer” for LLM apps: you don’t change the product, you change the bill.

## Problem
Developers building on SDKs often:
- re-send large, stable context every turn (instructions, schemas, tool definitions)
- re-read the same files repeatedly
- keep long conversations “hot” without freezing older turns

This causes:
- unnecessarily high token spend
- slower latency (more tokens to process)
- noisy, hard-to-debug prompt composition

## Opportunity thesis
A **Prompt Cost Optimization Platform** can become the default for production LLM apps—similar to how:
- CDNs optimize bandwidth
- APM tools optimize and debug runtime behavior

The wedge: drop-in SDK wrapper / gateway that **automates caching** and provides **observability** (hit rate, misses, cost deltas).

## Business ideas
### 1) “LLM CDN” for enterprises
A managed layer that provides:
- automatic caching policies (ephemeral vs longer TTL)
- cache key hygiene (avoid accidental PII in cache keys)
- org-level cost guardrails and per-agent budgets
- audit trails and redaction

Charge: % of savings, or per-seat + usage tier.

### 2) Open-source library + paid observability
Open-source:
- auto breakpoint placement
- stable-content detection heuristics

Paid:
- dashboard, cost analytics, cohort comparisons
- CI tests for “cacheability regressions”
- recommendations engine (“move X into cached prefix; remove Y from prompt”)

### 3) Prompt composition linting
A “prompt linter” that flags:
- repeated blocks that should be cached
- dynamic tokens inside supposedly stable prefixes
- tool outputs being re-injected unnecessarily

This becomes a developer workflow product: PR comments + IDE extension.

## Risks / caveats
- Vendor auto-caching features reduce the need for separate tools, *but* teams still want:
  - visibility into what is cached
  - debugging cache misses
  - governance and policy
- Caching can hide bugs if prompts rely on stale assumptions.
- Data governance: cached content must be handled carefully (PII, secrets, retention).

## Next steps (validation)
- Interview 10 teams running agents in prod: how much spend is in repeated context?
- Build a minimal wrapper for Anthropic/OpenAI-style clients that emits:
  - “cacheable bytes/tokens”, “cache hit”, “cache miss cause”
- Run on 3 archetypes: customer support bot, internal ops agent, coding agent.

Captured: 2026-03-13 (UTC)
