# ADR 0002 · Zone specialists over one giant prompt

**Status:** Accepted · Shipped in production · 9 conversation zones, each with its own system prompt
**Date:** March 2026 (early build)
**Author:** Tyler Brown

## Context

The first version was a single Claude prompt that received the last N turns
of a live sales call and output coaching. It worked in demos.

It collapsed in production.

By ~30 seconds into a real call, the agent was hallucinating objections the
prospect hadn't raised and missing the ones they had. The prompt had tried
to teach Claude the full shape of an insurance sales conversation in one
monolith, and the result was that no single conversational moment got the
full attention the moment required.

I needed to:
1. Give each conversational phase its own dedicated reasoning context
2. Make the routing decision debuggable — which zone fired, on what frame
3. Control prompt size per call (cost + latency compound with token count)
4. Upgrade one zone without regressing the others

## Decision

Split the coaching surface into **9 conversation zones**, each with its
own system prompt, its own model selection (Haiku vs Sonnet), and its
own context window. The zones are insurance-sales-specific, not generic
sales-methodology categories:

| Zone | What it coaches |
|---|---|
| **warmup** | Rapport before any business talk. Emergency-contact frame, matching energy. |
| **permission** | Framing the call, time pre-commitment, permission to continue. |
| **discovery** | Two-bucket question, finding coverage gaps, identifying decision dynamics. |
| **consequence** | Reframing cost-of-inaction. Family-impact questions. |
| **product** | The actual product fit. Translating needs into coverage structure. |
| **banking** | Affordability conversation without triggering price objection early. |
| **hospital** | Hospitalization / claim-event scenarios — the proof-point moment. |
| **goldilocks** | Three-tier pricing presentation structure. |
| **objections** | Active pushback: price, spouse, think-about-it, has-coverage, not-interested, send-info, timing. |

The zones are domain-specific because the insurance call has phases that
generic sales methodology doesn't name cleanly. "Banking" and "Hospital"
are not abstract categories — they are the exact conversational moments
where the top producers hand off from discovery to commitment.

## Consequences

**What I gained:**
- Per-zone prompt sizes dropped from ~2,800 tokens (monolith) to
  ~400-800 tokens (zones). Latency dropped proportionally.
- Hallucination rate on objection handling dropped meaningfully.
- Zones became independently debuggable. When close-rate on a specific
  objection pattern dipped, I could regenerate that zone's system prompt
  without touching the other eight.
- Haiku handles cheap zones (warmup, permission). Sonnet handles high-leverage
  ones (objections). Cost per minute dropped while quality on hard surfaces held.
- Eval-driven regression testing is tractable — one zone at a time.

**What I gave up:**
- Cross-zone context is harder. When Objection needs to know what Discovery
  heard, I pass compressed state rather than raw history. Compression is lossy.
- Routing bugs are now a new failure surface. See
  `failure-modes/01-counter-vs-signal.md` for the first routing bug I shipped.
- Total surface area is bigger — 9 prompts to maintain vs 1.

## Alternatives rejected

1. **Keep the monolith, make the prompt better.** Tried three iterations.
   Each made one phase better and another phase worse. The monolith was
   fundamentally trying to be 9 things at once.
2. **Merge warmup + permission.** They're both "early call." Rejected
   because warmup optimizes for rapport depth and permission optimizes
   for time commitment — different success metrics, merged prompts compromise.
3. **Dynamic specialist generation** (agent spawns sub-agents as needed).
   Rejected for debuggability. I need to answer "which zone fired at minute
   3:42 and why" without replaying the whole call.

## Revisit triggers

- If two zones consistently route to each other for the same frame pattern,
  consider merging.
- If a new conversational phase emerges from the data (e.g., "renewal"
  as distinct from "close"), add a zone rather than stretching an existing one.

## Honest in hindsight

The zone count is specific to **this** sales motion (referral-based life
and supplemental insurance). If I were coaching a different product
(SaaS enterprise, mortgage, auto), the zone count and names would be
different. What generalizes is the **pattern**: narrow specialists +
debuggable routing + per-zone eval + model selection per zone.
