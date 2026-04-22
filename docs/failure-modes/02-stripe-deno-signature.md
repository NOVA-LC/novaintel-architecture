# Failure mode 02 · The Stripe Deno signature bug

**Time to fix:** ~4 hours (3 of confusion, 1 of actual fix)
**Blast radius:** 3 paid subscriptions in "pending forever" state until caught

## Symptom

Three users completed Stripe checkout. Their cards were charged. Their
subscriptions sat "pending forever" in the database. No error in the app
logs. No alert. No customer complaint (yet — they would have come).

## Root cause

Stripe's `constructEvent()` function works fine in Node. On Deno edge
functions, it throws opaquely because Deno ships a different crypto
runtime with different synchronous-vs-async semantics for HMAC
verification. The signature verification step failed silently from the
app's perspective — the function returned a 400, Stripe's retry policy
kicked in, retried 3 times, then gave up and stopped sending the event.

From my side: the `checkout.session.completed` webhook never arrived
successfully. The subscription insert never ran. The user was charged.
The user's account had no subscription record. Silent failure in a money
path.

## Fix

Two changes:

1. **Swap to `constructEventAsync()`** — the Deno-compatible variant of
   Stripe's signature verifier. It uses the async crypto APIs Deno
   supports natively. No more opaque throw.

2. **Add a dead-letter queue for webhook failures.** Any webhook event
   that fails signature verification OR fails handler execution now
   lands in a DLQ table with full payload, headers, error, and
   timestamp. A daily cron surfaces anything in the DLQ to a loud alert
   channel so I see money-path failures the same day they happen.

## Lesson

**Silent failures in money paths are existential.** When a customer
has been charged and your DB doesn't know it, you are in a customer-
support and legal problem, not an engineering problem. The default for
runtime compatibility issues is "throws loudly." Defaults aren't
always what you get across runtimes. Verify.

## Prevention

- Every webhook handler now has an explicit DLQ path.
- Every money-path integration has a "did this customer get what they
  paid for?" reconciliation job that runs daily.
- Runtime-specific API variants (Node-only vs universal vs Deno-native)
  are called out in the code with a comment explaining why the
  specific variant was chosen.
- Test checkout flow end-to-end on the prod runtime, not just in
  dev-mode mocks. Dev Stripe tests passed; only the Deno runtime path
  exposed the bug.
