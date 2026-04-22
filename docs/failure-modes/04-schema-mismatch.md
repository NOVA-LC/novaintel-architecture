# Failure mode 04 · The schema-mismatch silent write

**Time to fix:** ~3 hours (most of it spent confused about why analytics looked weird)
**Blast radius:** Half of coaching events not persisting for several hours before it was caught

## Symptom

The `call_outcomes` table was dropping writes without raising. Edge
functions returned 200s. The UI looked fine. But when I checked the
analytics dashboard the next morning, the numbers were wrong — roughly
half the coaching events from the prior day weren't there.

Three confused sessions of "why does the data look weird" before I
traced it to the database.

## Root cause

A `NOT NULL` constraint existed on a column in `call_outcomes` that
was **not present in the migration history I had deployed**. The prod
schema had drifted from my local schema because of a manual hotfix I'd
applied directly to the Supabase dashboard at 11pm one night and then
forgotten to codify as a migration.

The edge function wrote events without the constrained column. Postgres
rejected the row. The edge function's DB client swallowed the constraint
error because of how the insert was batched. The function returned 200
(its own work had succeeded from its perspective). Prod silently ate
half the writes.

## Fix

Three changes:

1. **Every edge function that writes to Postgres now logs schema
   validation failures explicitly** — with the row payload, the
   column that failed, and the constraint that fired.

2. **A loud error surface in the UI** for any persistence failure.
   If the system can't save the coaching event, the agent sees a red
   banner and can escalate. Not polite, not pretty, but visible.

3. **Schema drift detection.** A daily job compares prod schema
   against the migration history. Any drift fails the job and alerts
   me. I never touch prod schema manually again. If it's not in a
   migration, it doesn't exist.

## Lesson

For regulated categories — insurance, finance, health, anything with
audit requirements — **silent DB failures are existential.** I'd rather
see a red banner than trust a green tick.

The other lesson: **manual prod changes are technical debt with
compound interest.** Every hotfix that doesn't make it back into code
is a landmine waiting to go off.

## Prevention

- All schema changes via migration. No manual dashboard edits, ever.
- DB clients in edge functions configured to throw on constraint
  violations, not swallow them.
- Nightly schema-drift check runs against prod and fails loud if
  anything diverges from the migration history.
- Coaching-event persistence is now treated as a first-class user-
  facing path — failures are observable to the agent, not just to me
  the next morning.
