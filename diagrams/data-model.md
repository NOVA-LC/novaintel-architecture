# Core Data Model

Simplified public version of the stable core schema. The production database
has 157 migrations worth of evolution behind it; this shows the 8 tables that
matter. RLS (Row-Level Security) is enforced at the table level — every row
has an owner, and every query passes through the policy layer.

```mermaid
erDiagram
    agent_profiles ||--o{ calls : "owns"
    agent_profiles ||--o{ subscriptions : "has"
    calls ||--o{ call_turns : "contains"
    calls ||--o{ coaching_events : "emits"
    calls ||--o{ call_outcomes : "resolves to"
    zone_specialists ||--o{ coaching_events : "produced by"
    knowledge_base ||--o{ coaching_events : "grounded in"

    agent_profiles {
        uuid id PK
        text email UK
        text full_name
        text carrier_code "nullable — for multi-carrier support"
        timestamptz created_at
        timestamptz last_active_at
    }

    calls {
        uuid id PK
        uuid agent_id FK
        text lead_type
        timestamptz started_at
        timestamptz ended_at
        interval duration
        text deepgram_session_id
    }

    call_turns {
        uuid id PK
        uuid call_id FK
        text speaker "agent | prospect"
        text transcript
        timestamptz ts
        float confidence
        jsonb diarization_metadata
    }

    coaching_events {
        uuid id PK
        uuid call_id FK
        uuid zone_specialist_id FK
        text intent_classified
        text coaching_text
        float model_confidence
        boolean suppressed "gate blocked delivery"
        jsonb checkpoint_state "methodology gate inputs"
        timestamptz emitted_at
    }

    zone_specialists {
        uuid id PK
        text zone "warmup | permission | discovery | consequence | product | banking | hospital | goldilocks | objections"
        text system_prompt
        text model "claude-sonnet-4-20250514 | claude-haiku-4-5-20251001"
        jsonb config
    }

    knowledge_base {
        uuid id PK
        text concept
        text teaching
        text category
        vector embedding "pgvector"
    }

    call_outcomes {
        uuid id PK
        uuid call_id FK
        text outcome "sold | callback | not_qualified | no_answer | declined"
        numeric premium_amount
        jsonb post_call_actions_fired
        timestamptz resolved_at
    }

    subscriptions {
        uuid id PK
        uuid agent_id FK
        text stripe_customer_id
        text stripe_subscription_id
        text status "active | past_due | canceled"
        timestamptz current_period_end
    }
```
