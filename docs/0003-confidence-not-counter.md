# ADR 0003 · Confidence-gated handoff over counter-based suppression

**Status:** Accepted · Shipped in production · Replaced the original counter after 4 days in prod
**Date:** Feb 2026 (build day 9)
**Author:** Tyler Brown

## Context

On a live call, the coaching AI cannot interrupt the agent constantly. The
agent is trying to close a sale. They need support, not narration. The
question is: **when does the AI speak, and when does it hold?**

My first answer was a counter: "after 5 coaching suggestions, go quiet until
the call ends or a state change occurs."

This was the wrong shape of answer.

## What broke in production

- **Fast-talking prospects** blew through the count in the first 90 seconds.
  The AI went silent before the real close moment arrived.
- **Slow prospects** never triggered the count. The AI kept interrupting
  for 20 minutes.
- Neither failure was detectable in development, because my dev calls
  averaged out. Production calls don't average out — every call is one of
  the extremes.

See `failure-modes/01-counter-vs-signal.md` for the full post-mortem.

## Decision

Replace the counter with a **confidence gate**. The specialist emits its
output alongside a confidence score on the routing decision (how sure am I
that this is the right moment for this kind of coaching?). If the score
falls below a threshold, the output is logged but suppressed — it does not
surface to the agent's UI.

The threshold is per-specialist. Objection runs a higher bar than Rapport,
because a wrong objection handle is more damaging than a wrong rapport
note.

Confidence is computed from three signals:
1. **Intent classifier margin** — how far above the second-best intent did
   the top intent score?
2. **Conversational phase** — is this frame in a phase the specialist
   typically fires in, or an edge case?
3. **Engagement signal** — is the prospect actively in the conversation
   (speaking, asking questions) or passive? Low engagement → higher bar.

## Consequences

**What I gained:**
- Coaching surface naturally scales to call length. Short calls get fewer,
  higher-confidence suggestions. Long calls get more, still gated.
- Silent moments became first-class. The gate *choosing not to speak* is a
  measurable event in `coaching_events.suppressed = true`. I can audit
  whether the gate is too tight or too loose.
- Per-specialist threshold tuning is a loop I can run nightly against a
  holdout set of recorded calls.

**What I gave up:**
- More complex observability. I have to track both what the AI said and
  what it chose not to say. That doubled my logging surface.
- Harder to explain to new users. "The AI is gated by confidence" is a
  subtler mental model than "the AI speaks 5 times per call."

## Alternatives rejected

1. **Rate limit by time** (e.g., max one suggestion per 90 seconds).
   Rejected because it has the same shape as the counter — it's a
   conversation-independent proxy for a conversation-dependent signal.
2. **Agent explicitly requests coaching.** Rejected because the point of
   live coaching is catching moments the agent doesn't notice. Opt-in
   defeats the product.
3. **Always speak, let the agent mute.** Rejected because bad interrupts
   damage the live call in real time. Suppression is asymmetric — quiet
   is recoverable, bad interrupts are not.

## Revisit triggers

- If the suppression rate stabilizes above 70% for weeks, the threshold
  is too tight.
- If users manually silence the AI on >20% of calls, the threshold is
  too loose.
- If a new specialist ships with a threshold that differs dramatically
  from its neighbors, investigate why.

## Honest in hindsight

The right mental model: **silence is a response, not the absence of one.**
Counters encode "the AI should say something every N turns." Confidence
gates encode "the AI should say something only when it has something worth
saying." The second model is closer to how good human mentors behave. I
should have started there.
