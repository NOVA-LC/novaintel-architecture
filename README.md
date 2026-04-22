# NovaIntel — Architecture

Insurance voice-AI coaching platform. Solo-built. Running in production with paying users.

This repo is the public architecture writeup — how it works and why I made the
decisions I made — without exposing the prod codebase. Jump to
[the numbers](#the-numbers), [the architecture diagrams](#the-diagrams),
[the decision records](#decision-records), or [the failure modes](#failure-modes).

**Live product:** [novaintel.io](https://novaintel.io)
**Author:** Tyler Brown · [tyler@gonenova.com](mailto:tyler@gonenova.com) · [LinkedIn](https://linkedin.com/in/tylerbrown-2aa0352a0) · Atlanta, GA · open to SF relocate, 48-hr availability

---

## The numbers

All of the following are measured, pulled from the production repo, not estimated.

| Metric | Value |
|---|---|
| Calendar days, first commit to last | **21** (Mar 20 – Apr 10, 2026) |
| Total source lines (TS · TSX · JS · SQL) | **72,623** |
| TypeScript lines only | **67,809** |
| Deno edge functions | **29** |
| SQL migrations | **157** |
| Git commits | **1,263** |
| Paying users at $20/mo | **3** |
| Marketing spend | **$0** |
| Team size | **1** |
| Anthropic models in use | Claude Sonnet 4 · Claude Haiku 4.5 |
| Telephony / STT | Deepgram nova-2 (WebSocket) |
| Infra | Supabase (Postgres + Edge Functions + Realtime + Auth + RLS) · Vercel · Stripe · Resend |

---

## The architecture, in one paragraph

A live insurance sales call streams audio into Deepgram nova-2 over WebSocket.
Each transcript frame passes through two deterministic pre-filters — a social
turn router and an objection keyword detector — before ever touching Claude.
Frames that survive the pre-filters get routed by Claude Haiku to one of
**9 conversation zones**, each a dedicated specialist with its own system
prompt and its own model selection. Zone output passes through a
**methodology gate layer** that enforces order dependencies (identity question
before discovery, consequence before price, discovery depth before close)
and blocks or redirects coaching that would violate the methodology. Surviving
coaching surfaces to the agent UI inside the latency budget. After the call,
a post-call action layer runs outcome detection, scores the call across 10
categories, and fires CRM updates, SMS receipts, and task creation.

```mermaid
graph TB
    subgraph Client["Browser"]
        UI[Agent UI<br/>React + Vite + Tailwind + shadcn/ui]
        MIC[Microphone<br/>WebRTC capture]
    end

    subgraph Voice["Voice Layer"]
        DG[Deepgram nova-2<br/>WebSocket<br/>live transcription]
    end

    subgraph PreFilter["Pre-Filter Layer — deterministic, no LLM call"]
        SOCIAL[Social Turn Router<br/>regex · short-circuits<br/>hi / thanks / okay]
        OBJDET[Objection Keyword Detector<br/>regex · 7 categories:<br/>price · spouse · think · has_coverage<br/>not_interested · send_info · timing]
    end

    subgraph Zones["Zone Specialists — Deno edge functions"]
        Z1[warmup]
        Z2[permission<br/>/framing]
        Z3[discovery]
        Z4[consequence]
        Z5[product]
        Z6[banking]
        Z7[hospital]
        Z8[goldilocks<br/>/tiers]
        Z9[objections]
    end

    subgraph Gates["Methodology Gate Layer"]
        GATE[Checkpoint-based hard overrides:<br/>• identity question must be asked<br/>• discovery depth gate before close<br/>• consequence must land before price<br/>• price-before-consequence triggers recovery]
    end

    subgraph AI["Anthropic"]
        HAIKU[Claude Haiku 4.5<br/>classification · routing<br/>social+objection fallback]
        SONNET[Claude Sonnet 4<br/>high-stakes coaching<br/>objection handling]
    end

    subgraph Data["Supabase"]
        AGENTDB[(agent DB<br/>separate project<br/>vault / training corpus)]
        APPDB[(app DB<br/>calls · turns · events<br/>subscriptions · outcomes)]
        RLS[RLS policies<br/>every user-facing table]
    end

    subgraph PostCall["Post-Call"]
        AUTOPSY[Call Autopsy<br/>10-category scorecard]
        ACTIONS[Action Triggers<br/>CRM / SMS / tasks]
    end

    subgraph Payments["Stripe"]
        WH[Webhooks<br/>constructEventAsync Deno-safe]
        DLQ[Dead-Letter Queue]
    end

    MIC -->|audio stream| DG
    DG -->|transcript frame| SOCIAL
    SOCIAL -->|social only<br/>direct response| UI
    SOCIAL -->|non-social| OBJDET
    OBJDET -->|pre-classified objection| Z9
    OBJDET -->|non-objection| Z1 & Z2 & Z3 & Z4 & Z5 & Z6 & Z7 & Z8
    Z1 & Z2 & Z3 & Z4 & Z5 & Z6 & Z7 & Z8 & Z9 --> HAIKU
    Z9 --> SONNET
    HAIKU & SONNET --> GATE
    GATE -->|coaching approved| UI
    GATE -->|blocked / rerouted| UI
    Z1 & Z2 & Z3 & Z4 & Z5 & Z6 & Z7 & Z8 & Z9 -.->|teaching retrieval| AGENTDB
    DG --> APPDB
    GATE --> APPDB
    APPDB --> AUTOPSY
    AUTOPSY --> ACTIONS
    WH --> DLQ
    APPDB -.-> RLS

    classDef edge fill:#1e3a8a,stroke:#0f172a,color:#fff
    classDef data fill:#065f46,stroke:#064e3b,color:#fff
    classDef ai fill:#7c2d12,stroke:#431407,color:#fff
    classDef gate fill:#7e22ce,stroke:#581c87,color:#fff
    class Z1,Z2,Z3,Z4,Z5,Z6,Z7,Z8,Z9,SOCIAL,OBJDET,AUTOPSY,ACTIONS edge
    class AGENTDB,APPDB,RLS data
    class HAIKU,SONNET,DG ai
    class GATE gate
```

## The 9 conversation zones

Insurance-specific, not generic sales-methodology abstractions. Each zone is
its own edge function with its own system prompt and model selection:

`warmup` · `permission` · `discovery` · `consequence` · `product` · `banking` · `hospital` · `goldilocks` · `objections`

"Banking," "Hospital," and "Goldilocks" are not abstract categories — they're
the specific conversational moments where top producers hand off from
discovery to commitment in this particular sales motion.

---

## The diagrams

Full renderings live in the `/diagrams/` folder. The system architecture
above is the master view; the two below go deeper on specific paths.

- **[System architecture](./diagrams/system-architecture.md)** — full production topology (same as embedded above)
- **[Call flow sequence](./diagrams/call-flow-sequence.md)** — end-to-end path of a single prospect utterance, mic to coaching surface
- **[Data model](./diagrams/data-model.md)** — core ER of the 8 tables that matter

---

## Decision records

Architecture Decision Records (ADRs) — why I made the calls I made, what I rejected, when I'd revisit.

- **[0001 · Deno edge functions over Node + Lambda](./docs/0001-why-deno-edge.md)** — deployment simplicity for solo velocity
- **[0002 · Zone specialists over a monolithic prompt](./docs/0002-why-zone-specialists.md)** — 9 insurance-specific zones, debuggable routing, per-zone model selection
- **[0003 · Confidence-gated handoff over counter-based suppression](./docs/0003-confidence-not-counter.md)** — silence is a first-class response
- **[0004 · Supabase RLS over application-layer auth](./docs/0004-supabase-rls-over-app-auth.md)** — defense in depth for PII-heavy data
- **[0005 · Hybrid deterministic + LLM routing](./docs/0005-hybrid-deterministic-llm.md)** — social + objection pre-filters, LLM as fallback
- **[0006 · Solo monorepo, no service boundary](./docs/0006-solo-monorepo-structure.md)** — one repo, one deploy command
- **[0007 · Methodology gates as hard overrides](./docs/0007-methodology-gates.md)** — checkpoint-based enforcement of sales-methodology order

---

## Failure modes

Real bugs that shipped to production, and what I did about them. Each file is
a post-mortem: symptom, root cause, fix, lesson, prevention.

- **[01 · The counter-vs-signal bug](./docs/failure-modes/01-counter-vs-signal.md)** — coaching triggers based on a tick count instead of conversation state
- **[02 · The Stripe Deno signature bug](./docs/failure-modes/02-stripe-deno-signature.md)** — `constructEvent` vs `constructEventAsync` on Deno edge, silent webhook drops
- **[03 · The OAuth silent user drop](./docs/failure-modes/03-oauth-silent-drop.md)** — two Supabase projects, a mirror trigger, a NOT NULL column that didn't exist
- **[04 · The schema-mismatch silent write](./docs/failure-modes/04-schema-mismatch.md)** — edge functions returning 200s while half the coaching events didn't persist
- **[05 · The speaker diarization drift](./docs/failure-modes/05-diarization-drift.md)** — emotional state of the prospect computed against the agent's voice

---

## What this repo is, and what it isn't

**It is:** a public, honest account of a real production system — the
architectural decisions, the tradeoffs, and the bugs I shipped and then fixed.

**It isn't:** the prod codebase. The production repo is private because there
are paying users on it and I'm protective of their data. If you want to dig
into the code itself, I'm happy to screenshare the repo live — you drive,
pick any file, any commit, any schema. I'll explain what's there and what
I'd change.

---

## Who I am, and why this might be useful to you

I'm Tyler Brown. I ship production software. I also happen to be the #1
national Plus Lead insurance producer at Globe Life for 50 consecutive weeks
— 84.62% close rate, 3,500+ personally closed calls, $40,007 in a single
month, company record for Plus Lead sales in a calendar year.

That combination is unusual for a reason: most engineers haven't sat in the
seat their software is automating, and most top-producing salespeople can't
ship edge functions in Deno. I've been on both sides of the phone.

I also spent three weeks as a BDR at a YC-backed insurance carrier's Atlanta
office before it shut down, which is how I know the insurance operations
problem from inside a carrier's sales org, not from a pitch deck.

If you run an insurance-adjacent product and you need a forward-deployed
engineer or full-stack engineer who understands both the stack and the seat
the stack is serving — reach out.

- **Email:** [tyler@gonenova.com](mailto:tyler@gonenova.com)
- **Phone:** (229) 507-2264
- **Location:** Atlanta, GA · US citizen · open to SF relocation · 48-hour availability
- **Live product:** [novaintel.io](https://novaintel.io)

---

*This file is a living document. If you read something here and think I got
it wrong, tell me — that's the conversation I want.*
