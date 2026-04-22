# Live Call Flow — Sequence

End-to-end path of a single prospect utterance, from microphone to coaching
suggestion. Target latency budget: sub-1.2s at p99 end-to-end.

```mermaid
sequenceDiagram
    autonumber
    participant Agent as Agent<br/>(Browser)
    participant Mic as Microphone
    participant DG as Deepgram nova-2
    participant Router as Intent Classifier<br/>(Deno edge fn)
    participant Spec as Specialist<br/>(Deno edge fn)
    participant Claude as Claude API
    participant Gate as Methodology Gate
    participant PG as Postgres<br/>(call_outcomes)

    Note over Agent,PG: Prospect speaks on a live insurance call

    Mic->>DG: audio frame (WebSocket)
    DG-->>Agent: partial transcript (streaming)
    DG->>Router: final transcript frame

    Note over Router: Deterministic pre-filters first<br/>(social router + objection regex)<br/>LLM only as fallback
    Router->>Router: classify intent<br/>route to zone
    Router->>Spec: routed frame + context

    Spec->>Claude: prompt + last N turns
    Claude-->>Spec: streaming tokens
    Spec->>Gate: tokens + checkpoint state

    alt methodology preconditions met
        Gate->>Agent: stream coaching suggestion
        Gate->>PG: insert coaching event
    else preconditions violated
        Gate->>PG: insert blocked/redirected event
        Note over Gate,Agent: gate overrides LLM output with<br/>mandatory prerequisite suggestion
    end

    Note over Agent,PG: p99 budget: sub-1.2s total
```
