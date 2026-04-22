# Failure mode 05 · The speaker diarization drift

**Time to fix:** ~3 hours of debugging · fix was a pre-profiling step in the first 30 seconds
**Blast radius:** Every call with similar-cadence voices had wrong-speaker coaching until caught

## Symptom

The AI told me to slow down mid-call.

I was speaking at normal pace. The prospect was speaking fast. That
meant one of two things: the coaching was wrong, or the diarization
was reading the prospect's pace as mine.

I checked the transcript. The transcript looked clean — prospect turns
were labeled "prospect," agent turns were labeled "agent." But every
routing decision had been computed against the wrong speaker's
emotional state for roughly the last 10 minutes of the call.

## Root cause

Deepgram's default diarization is good but not perfect. When the
prospect and the agent have similar cadence, pitch, and rhythm — common
enough in southern US calling into southern US — diarization can assign
words to the wrong speaker. The labels in the transcript looked correct
because they're computed at the transcript level, but the underlying
speaker IDs were drifting mid-call.

Downstream, the engagement signal (speaking pace, filler-word rate,
emotional tone) was being computed on whichever voice was currently
tagged as the prospect. When tags drift, every signal drifts with them.

## Fix

**Pre-profile each voice in the first 30 seconds and lock speaker IDs.**
Instead of trusting Deepgram's ongoing diarization, I capture voice
embeddings of both speakers in the first 30 seconds of the call and
use those as a reference for the rest of the session. Any ambiguous
turn routes to the closer embedding rather than to whatever Deepgram's
current best-guess label is.

If neither embedding is close (e.g., a third party joins the call),
the system flags "unknown speaker" and routes to a fallback handler.

## Lesson

**Trust your primitives only up to their error rates.** Deepgram's
diarization is excellent. It is not perfect. For any downstream
decision that depends on "who is speaking," the diarization has to
be locked early and held, not re-derived turn by turn.

The deeper lesson: **the kind of silent-failure bug that only surfaces
in prod, compounds fast, and isn't in any textbook.** It's only
discoverable because I run the product on my own calls every day. I
heard the AI tell me to slow down and I knew I wasn't the one who was
fast.

## Prevention

- Speaker pre-profiling in first 30 seconds is now a baseline
  requirement for every call.
- Diarization confidence is logged per turn. Any call with average
  confidence below a threshold triggers a post-call review.
- I still run the product on my own calls weekly. Eating my own
  dogfood is the single most reliable bug-finding tool I have.
