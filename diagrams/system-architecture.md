# System Architecture

A live insurance sales call streams through voice intake → social/objection
pre-filters → intent classifier → one of the sales-training zones
(`warmup · permission · discovery · consequence · product · banking · hospital · goldilocks · objections`) →
methodology-gated coaching → post-call actions. Every node below is a real
component in the production topology.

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
