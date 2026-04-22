# Failure mode 03 · The OAuth silent user drop

**Time to fix:** ~6 hours (4 of hunting, 2 of reconciliation work)
**Blast radius:** Several new signups over ~48 hours where the user existed in auth but not in the app's agent_profiles table

## Symptom

Users completed Google OAuth. Session tokens came back. They landed on
the app dashboard. Then nothing worked — their profile didn't load,
their calls table was empty, features behaved as if they weren't
signed in. A few users tweeted at me that signup "worked" but nothing
happened after.

Invisible in every log except the database itself.

## Root cause

Two Supabase projects in play:
- **Auth project** — handles Google OAuth, `auth.users` table
- **App project** — handles the product's data, including `agent_profiles`

A Postgres trigger mirrored rows from `auth.users` into
`app_data.agent_profiles` on insert. Standard pattern.

The `agent_profiles` table evolved. A `NOT NULL` column was added as
part of a later migration. The trigger didn't know about it — the
trigger had been written against an earlier schema version. When the
trigger tried to insert a mirrored profile row, the insert failed
because the new column wasn't populated. The trigger swallowed the
error (because triggers are transactional in ways that don't always
surface to app logs). Result: the user's auth row existed; their
profile row did not.

## Fix

Two changes:

1. **Server-side reconciliation job on session creation.** Every
   authenticated request now checks that the user has an
   `agent_profiles` row with a sane default shape. If they don't,
   reconcile on the spot.

2. **Loud UI surface for profile-write failures.** Any error on the
   profile path surfaces a red banner in the UI — the opposite of
   the silent failure that caused this bug.

## Lesson

**Database triggers that mirror data are not fire-and-forget.** When
the downstream schema evolves, the upstream trigger needs to evolve
with it — or the mirror breaks and you find out from users, not from
your monitoring.

The deeper lesson: **silent failures on user onboarding are worse than
any other silent failure** because the affected user has no context
to describe what went wrong. They just leave.

## Prevention

- Schema changes to any table with a mirror trigger now require
  updating the trigger in the same migration.
- Every authenticated route validates the user's row shape on entry.
  If anything is missing, reconcile before serving.
- Signup funnel is instrumented end-to-end: auth event → profile
  create → first-action event. Any drop between stages fires an alert.
