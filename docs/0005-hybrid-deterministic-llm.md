# ADR 0005 · Hybrid deterministic + LLM routing (pre-filters + fallback)

**Status:** Accepted · Shipped in production · A meaningful share of frames resolve with zero LLM calls
**Date:** March 2026 (mid-build)
**Author:** Tyler Brown

## Context

Every inbound utterance on a live call has to be routed to a zone specialist
(see ADR 0002). The obvious implementation is: send the transcript frame to
Claude Haiku, ask "what zone is this?", parse the answer, route accordingly.

At ~50 turns per call × hundreds of calls/day × real Haiku cost, the math
stops working. Also: every LLM call adds ~150ms on top of the specialist
call that follows. In a sub-1.2s budget, that's ~12% of the budget spent
on *routing*, before any coaching happens.

Worse — routing Claude through every frame means Claude becomes the
bottleneck when Claude's API latency fluctuates. Any upstream hiccup in the
coaching path starts in the routing step.

## Decision

Two deterministic pre-filters sit in front of the Claude router. Only frames
that survive both pre-filters fall through to Haiku.

### Pre-filter 1: Social turn router

A short regex + word-set check. If the utterance is ≤4 words and matches a
social-pleasantry set (`hi`, `hello`, `hey`, `thanks`, `sure`, `sounds good`,
`alright`, `yeah`, `yes`, `no problem`, `got it`, `cool`, `great`...), it
short-circuits:
- No zone routing
- No Claude call
- A canned social response (or silence) surfaces directly

This runs ~5ms. It handles the long tail of "yeah" / "okay" / "sounds good"
turns that don't need reasoning and would otherwise burn a Haiku call.

### Pre-filter 2: Objection keyword detector

A regex classifier that pre-tags frames into one of 7 objection categories
before any LLM touches them:

| Category | Match pattern (simplified) |
|---|---|
| **price** | `can't afford`, `too expensive`, `too much`, `broke`, `no money`, `budget` |
| **think_about_it** | `think about it`, `sleep on it`, `need to think` |
| **spouse** | `talk to my wife/husband/partner`, `run it by`, `check with` |
| **has_coverage** | `already have`, `already covered`, `have insurance` |
| **not_interested** | `not interested`, `don't need`, `don't want` |
| **send_info** | `send me info`, `email me something` |
| **timing** | `no time`, `too busy`, `bad time`, `call me back` |

When a keyword match lands, the frame routes directly to the Objections
specialist with the pre-classified type. No Claude routing call needed.

### LLM fallback: Claude Haiku for everything else

If the frame survives both pre-filters, Haiku classifies into one of the
zones. The Haiku response is cached against the frame shape so similar
utterances don't re-pay the routing cost.

## Consequences

**What I gained:**
- Median routing latency dropped sharply. Social turns resolve in ~5ms.
  Objection-keyword matches resolve in ~5ms + specialist latency, no
  routing LLM in between.
- Cost per call dropped. I am not citing a specific percentage without
  a fresh query, but the direction is clear — most frames don't need an
  LLM to be routed correctly.
- Debuggability improved. When Discovery fires where Objection belonged,
  I can grep the objection regex set for the offending pattern. Regex
  bugs are fixable in seconds. Prompt bugs take a day.

**What I gave up:**
- Pre-filter maintenance. The regex patterns have to evolve as I hear
  new phrasings in prod transcripts. A weekly job surfaces high-volume
  phrasings that fell through to Haiku, so I can decide whether to
  promote them into the deterministic tier.
- The deterministic tier will never cover the full long tail. Every call
  has novel phrasing. Haiku handles those, and that's fine.
- False positives are real. The regex could match a phrase like "I
  can't afford to get this wrong" and classify it as price when the
  prospect was talking about decision stakes. I mitigate this with
  narrow patterns (note: "cost" alone is NOT a price objection — it's
  a logistics question, handled by the active specialist in context).

## Alternatives rejected

1. **Claude Haiku for 100% of routing.** Rejected for latency and cost.
   Works at 3 users, not at 300.
2. **Fine-tuned small classifier.** Rejected for the complexity of
   maintaining an ML pipeline as a solo dev. The infrastructure cost
   exceeds the value at this scale.
3. **Regex only, no LLM fallback.** Rejected — regex covers the common
   case well and the long tail poorly. Rules at 60% accuracy beat nothing
   but lose to rules+LLM at 92%.

## Revisit triggers

- If the Haiku fallback rate climbs above 35%, the rules tier has fallen
  behind user phrasing. Refresh the rules.
- If the fallback rate drops below 10%, the rules have probably overfit.
  Spot-check for false positives on ambiguous utterances.

## Honest in hindsight

**LLMs are a fallback, not a default.** For any classification where the
input space is finite-ish and the outputs are enumerable, a deterministic
tier wins on latency, cost, and debuggability. LLMs earn their slot on
the long tail — meaningful but not the majority.
