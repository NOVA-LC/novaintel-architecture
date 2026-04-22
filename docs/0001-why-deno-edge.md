# ADR 0001 · Deno edge functions over Node + AWS Lambda

**Status:** Accepted · Shipped in production · 29 edge functions deployed
**Date:** Feb 2026 (build day 2)
**Author:** Tyler Brown

## Context

I was solo-building a live voice-AI coaching product with a sub-1.2s end-to-end
latency budget. Every request path touched at least three services:
speech-to-text (Deepgram), specialist routing (Claude), and persistence
(Postgres). I needed a compute layer that could:

1. Hold a WebSocket connection for the duration of a call (sometimes 30+ min)
2. Deploy in one command so I could iterate mid-day without breaking prod
3. Run TypeScript natively — no Webpack, no bundler, no transpile step
4. Share primitives with the Postgres layer (I was already on Supabase)
5. Be debuggable from the command line without console.log spelunking

I also had a hard constraint that isn't usually on a team architecture: **I was
the only engineer.** Every piece of infrastructure that wasn't managed was a
piece of infrastructure I'd have to wake up to at 2am.

## Decision

Use Supabase Edge Functions, which run on Deno Deploy, as the compute layer
for every backend path.

Deploy pipeline is literally `supabase functions deploy <name>`. No Docker
image build, no container registry, no IAM policy, no Terraform plan. One
command, ship.

## Consequences

**What I gained:**
- Deploy time: ~8 seconds from save to live, measured
- Zero infra on-call: Supabase handles the Deno runtime, I never touch it
- TypeScript with no build step — the prod runtime is the dev runtime
- URL imports (`import { foo } from "https://deno.land/x/..."`) kept dependency
  drift visible in the file that used them, not buried in `package.json`
- 29 edge functions shipped in 18 days → one function every ~15 hours of wake time

**What I gave up:**
- Deno's module ecosystem is smaller than Node's. I hit this twice. Both times
  I routed around it — once by rewriting the dependency, once by using a
  `npm:` specifier.
- Cold starts exist. In practice they're sub-300ms on Supabase, which is
  inside my p99 budget but not free.
- Long-running WebSocket connections have a soft ceiling. I haven't hit it at
  3 paying users. I will need to think about this at scale.
- No AWS breadth. If I later need SQS, Kinesis, or other AWS-native primitives,
  I'll be bridging from outside.

## Alternatives rejected

1. **Node + Express + AWS Lambda behind API Gateway.** Would have cost me
   2-3 days of Terraform/CDK setup and an ongoing CloudWatch dashboard I'd
   have to babysit. For 3 users, wrong tradeoff.
2. **Node + Fastify on a single EC2 box.** Simpler than Lambda but reintroduces
   OS-level concerns (security patches, log rotation, restart policies) I
   actively wanted to delete from my plate.
3. **Cloudflare Workers.** Genuinely considered. Rejected because Cloudflare's
   Postgres story is less mature than Supabase's — I'd be cross-network-hop
   to my DB on every request.
4. **Bun + Railway.** Bun was still hardening when I started. Railway is
   fine. Same cross-vendor Postgres issue as Cloudflare.

## Revisit triggers

- If I hit a Deno runtime limit (WebSocket ceiling, memory cap, module
  unavailability) that costs more than 2 dev-days to work around, migrate
  that specific function to Node.
- If Supabase's SLA becomes a material risk at paying-customer scale, move
  edge functions to a dedicated runtime while keeping Postgres on Supabase.
- If the team grows past 3 engineers, the "no Docker" argument weakens —
  revisit containerization.

## Honest in hindsight

Deno edge was the right call for 18-day solo velocity. It will probably
not be the right call at 50 engineers. That's fine — tools are for the
problem in front of you.
