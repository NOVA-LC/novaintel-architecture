# Failure mode 01 · The counter-vs-signal bug

**Date caught:** ~Day 9 of build · **Time to fix:** ~2 days · **Related ADR:** [0003 · Confidence-gated handoff](../0003-confidence-not-counter.md)

## Symptom

On live calls, the coaching AI went silent too early for fast-talking
prospects and wouldn't shut up for slow ones. Both failure modes were
invisible in dev — my test calls averaged out. Production calls don't
average. Every real call is at one of the extremes.

## Root cause

The first version of the coaching trigger used a counter: "after 5
coaching suggestions, go quiet until the call ends or a state change
occurs." This is a conversation-independent proxy for a
conversation-dependent signal.

- **Fast prospects** blew through the counter in the first 90 seconds.
  The AI went silent before the real close moment arrived. Agent had
  no support at the critical phase.
- **Slow prospects** never triggered the counter. The AI kept
  interrupting for 20 minutes. Agent got buried in coaching noise
  and tuned out.

The counter was a shortcut around understanding the conversation.

## Fix

Replace the counter with a **confidence gate** that reads the
conversation itself:
1. Intent-classifier margin (how confident is the zone routing?)
2. Conversational phase (is this frame in a phase the zone typically
   fires in, or an edge case?)
3. Engagement signal (is the prospect actively speaking or passive?)

If confidence falls below a per-zone threshold, the coaching is logged
but suppressed. Silence becomes a first-class response, not the
absence of one.

See [ADR 0003](../0003-confidence-not-counter.md) for the full
design.

## Lesson

When your product operates inside a conversation, your triggers have
to speak conversation, not arithmetic. Counters encode "the AI should
say something every N turns." Confidence gates encode "the AI should
say something only when it has something worth saying." The second
model is closer to how good human mentors behave.

## Prevention

- Every trigger that decides "speak or stay silent" must now consume
  conversational state, not time or count.
- Suppression rate is a first-class metric. If it stabilizes above
  70% the threshold is too tight; below 10% it's too loose.
- New zones ship with explicit confidence thresholds, defended by
  data from recorded calls.
