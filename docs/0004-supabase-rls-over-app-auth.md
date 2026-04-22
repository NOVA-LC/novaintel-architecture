# ADR 0004 · Supabase Row-Level Security over application-layer authorization

**Status:** Accepted · Shipped in production · Every user-facing table has RLS policies
**Date:** Feb 2026 (build day 3)
**Author:** Tyler Brown

## Context

NovaIntel stores call transcripts. Call transcripts are among the most
sensitive artifacts an insurance agent produces — they contain PII, health
history, financial data, and (in some states) recorded voice biometrics.

Getting authorization wrong on this table is not a "ship a fix next week"
bug. It's a "talk to a lawyer today" bug.

I had two options:
1. Enforce authorization in the application layer (edge functions check
   `user_id === row.owner_id` before returning data)
2. Enforce authorization in the database layer via Postgres Row-Level
   Security (RLS) policies

## Decision

Row-Level Security, enforced at the database level, with policies written
as first-class migrations.

Every table that stores user data has an explicit RLS policy of the form:

```sql
CREATE POLICY "agents can only see their own calls"
ON calls FOR SELECT
USING (auth.uid() = agent_id);
```

Edge functions still validate incoming requests, but the database is the
second line of defense. If an edge function has a bug that skips a check,
the database refuses to return the row anyway.

## Consequences

**What I gained:**
- Defense in depth. A bug in an edge function can't exfiltrate data from
  a table whose RLS policy doesn't allow it.
- New endpoints inherit authorization correctly by default. When I wrote
  the 29th edge function on day 18, I didn't have to re-reason about
  authorization — the policy was already there.
- Audit trail is cleaner. The database logs the policy hit, not the app.
- Multi-tenant isolation is provable. I can demonstrate that tenant A's
  data is unreachable from tenant B's session without reading 29 edge
  functions.

**What I gave up:**
- RLS policies are SQL, not TypeScript. Debugging them means `EXPLAIN
  (ANALYZE, VERBOSE)` output, not console.log.
- Policies can silently drop rows. If I write a policy that's too strict,
  the user sees "no calls yet" rather than an authorization error. I
  lost a day to exactly this.
- Performance: naive RLS on a large table with complex policies can scan.
  I hit this at ~50k call_turns rows. The fix was an index on
  `(agent_id, started_at DESC)`, which I added as migration 0097.

## Alternatives rejected

1. **App-layer authorization only.** Rejected for the reason above: one
   missed check = data leak. With 29 edge functions and one engineer, the
   probability of every endpoint getting every check right forever is not 1.
2. **Middleware that wraps every query.** Ruby-on-Rails-style. Rejected
   because I'm not on Ruby and Deno doesn't have the same decorator
   ecosystem. Would have been DIY middleware, which is a new class of
   bug surface.
3. **Separate read-replica per tenant.** Overkill for 3 paying users. The
   RLS approach scales to N tenants without physical separation.

## Revisit triggers

- If a single table's RLS policy grows past ~15 lines of CASE/EXISTS
  logic, it's probably time to decompose into multiple policies.
- If policy-driven query plans start scanning where they used to index-seek,
  investigate policy structure before adding more indexes.

## Honest in hindsight

RLS is the single most-underused Postgres feature in the solo-founder stack.
Most tutorials teach "check auth in your API route" because that's language-
agnostic. But the database already has a type system for authorization —
use it.
