# ADR 0007 · Methodology gates as hard overrides on LLM output

**Status:** Accepted · Shipped in production · Gates block or redirect LLM output when methodology order is violated
**Date:** March 2026
**Author:** Tyler Brown

## Context

The whole point of the coaching product is to teach a specific insurance
sales methodology. The methodology has **order dependencies**: certain
questions must be asked before certain moves are allowed. Examples:

- **Identity question must be asked early** (establishing whether the
  prospect is a fast-decider or a detail-processor). If this doesn't
  happen, every downstream coaching suggestion misfires.
- **Discovery depth must be met before tiers or close** are presented.
  Presenting options to a prospect who hasn't shared their situation is
  a guaranteed lost deal.
- **Consequence must be established before price is revealed.** Price
  before consequence is the #1 cause of objection generation.

LLMs don't enforce methodology order natively. If I ask Claude "what
should the agent say next," Claude will confidently suggest a close move
even when the prospect has shared zero context — because Claude is
answering "what's a reasonable next thing to say" not "what does the
methodology allow right now."

## Decision

Run a **checkpoint gate layer** between the LLM output and the agent's
UI. Each call carries a lightweight checkpoint state object:

```
{
  identityQuestionAsked: boolean,
  discoveryDepthMet: boolean,
  consequenceEstablished: boolean,
  priceRevealed: boolean,
  ...
}
```

Before the coaching output surfaces, the gate runs a rule set against
the current zone + checkpoint state. If a violation is detected, the gate
either **blocks** the LLM's suggestion and substitutes a mandatory one,
or **redirects** the agent back to the missing prerequisite zone.

Concrete examples (distilled from the live-coach code):

- `identityQuestionAsked === false` → gate forces the next coaching
  suggestion to be the identity question, regardless of what the LLM
  recommended
- `discoveryDepthMet === false && currentZone === "close"` → gate blocks
  the close coaching and routes back to discovery
- `consequenceEstablished === false && currentZone === "tiers" || "price"`
  → gate surfaces a mandatory consequence question before any pricing
  discussion
- `priceRevealed === true && consequenceEstablished === false` → gate
  triggers a recovery mode (redirect to emotional impact before
  continuing)

## Consequences

**What I gained:**
- Methodology order is enforced at the system level, not the prompt level.
  The LLM doesn't have to remember the rules — the rules are external
  and deterministic.
- Checkpoint state becomes a first-class observability signal. I can
  query "at what point did coaches stop firing the identity question
  first?" and get a clean answer.
- Methodology teaching transfers cleanly to new zones. When I add a new
  zone, I define its prerequisites once and the gate enforces them.
- Agent trust in the coaching increased. When coaching is gated on
  methodology order, agents stop getting suggestions that feel like
  they came from Claude's guess about a generic sales call — the
  suggestions follow the structure the agent was trained in.

**What I gave up:**
- Cold-start cost: I had to articulate the methodology as code, not just
  as prompts. That took thinking time I hadn't budgeted.
- Gate logic is now a thing to maintain. When methodology evolves, the
  gate must evolve with it. The alternative would have been cheaper
  day-to-day but strictly worse at enforcing the product.
- False positives happen. If the checkpoint extractor misclassifies a
  turn (says "identity question asked" when it wasn't), the gate lets
  bad coaching through. This is a downstream problem I've treated with
  explicit extractor tests.

## Alternatives rejected

1. **Put the methodology rules inside the zone prompts.** Rejected.
   Prompts drift. Same gate logic would have to be duplicated across
   9 zones, and any divergence would create inconsistent behavior.
2. **Let the LLM decide.** Rejected. Tried it. Claude confidently
   suggests closes to prospects who've said three words. The LLM is
   helpful; it is not methodology-aware.
3. **Block coaching entirely when state is wrong, no fallback.**
   Rejected as too brittle. The gate should always have something
   constructive to surface — either the LLM's output, a mandatory
   override, or a redirect — never dead silence on a state error.

## Revisit triggers

- If the methodology evolves (new required phases, new prerequisites),
  the gate's rule set updates. Gate code is meant to be read and edited,
  not buried.
- If a new class of gate-triggered override emerges from data (e.g.,
  "recovery" paths for common methodology violations), formalize it as
  its own rule.

## Honest in hindsight

Most production LLM systems enforce domain rules in the prompt and hope
for the best. That works until it doesn't. For any product where **order
matters** — sales methodology, medical intake, legal workflows, onboarding
sequences — the order has to live outside the LLM. The LLM generates.
The gate enforces. That separation is what makes the system predictable
enough to ship to agents whose commission depends on it.
