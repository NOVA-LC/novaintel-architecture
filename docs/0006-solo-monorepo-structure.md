# ADR 0006 · Solo monorepo, no service boundary

**Status:** Accepted · Shipped in production · Single repo, no package splits
**Date:** Feb 2026 (build day 1)
**Author:** Tyler Brown

## Context

At the start of the 18-day build, I had to decide how to structure the
code. The usual candidates:
- Monorepo with shared packages (a `packages/` layout)
- Multi-repo (frontend repo + backend repo + shared-types repo)
- Monolith single-package repo with directories as module boundaries

Industry instinct for a voice-AI platform with real-time components, an
edge-function backend, a React client, and a Postgres schema is "you'll
want packages for the types at least."

## Decision

One repo. No packages. No service split. Directory layout as the only
module boundary. Everything lives in `src/`.

```
novaintel/
├── src/
│   ├── app/            # React frontend
│   ├── edge/           # 29 Deno edge functions
│   ├── shared/         # types, utils — imported by both sides
│   └── scripts/        # one-off ops scripts
├── supabase/
│   ├── migrations/     # 157 SQL migrations
│   └── functions/      # deployed edge function entry points
└── tests/
```

Types are shared via a single `src/shared/types.ts` file, imported by
both the React app and the edge functions. No codegen. No build step for
types. No `@novaintel/types` package.

## Consequences

**What I gained:**
- Zero build infrastructure. `pnpm install` and `supabase functions
  deploy` are the whole pipeline.
- Refactors that cross frontend/backend are one atomic commit instead of
  a coordinated dance across 3 repos.
- New engineers (if/when) can clone one thing and have the whole product
  on their machine.
- No versioning problems. There's no "which version of @novaintel/types
  is the edge function using vs the frontend." It's literally one file.

**What I gave up:**
- Some dependencies get installed on the frontend that the edge functions
  don't need, and vice versa. In practice this costs ~8MB of node_modules
  that I'll never notice.
- When the company has 10 engineers, the lack of service boundary will
  hurt. I'll need to decompose. That's a good problem, and I'll revisit
  then.
- CI test parallelism is coarser. I run the whole test suite on every
  push rather than targeting the changed subtree.

## Alternatives rejected

1. **Turborepo / Nx with separate packages.** Rejected as infrastructure
   premature. The cost is real (build graph, cache config, workspace
   protocol) and the benefit (parallel caching) only matters at
   multi-engineer scale.
2. **Separate frontend and backend repos.** Rejected for the atomic-commit
   reason. 18 days of solo velocity cannot afford coordination overhead.
3. **Micro-edge-functions as separate packages.** Rejected because 29
   edge functions that share ~80% of their utility code don't benefit
   from forced boundaries.

## Revisit triggers

- When the repo hits 3+ full-time engineers who are stepping on each
  other's changes.
- When a natural service boundary emerges (e.g., a billing service that
  should obviously be its own deployable).
- When CI test time exceeds 4 minutes on the default branch.

## Honest in hindsight

Monorepo is free at 1 engineer. It's cheap at 3. It starts to cost real
money at 10. Every additional abstraction I added early would have been
paid for out of shipping speed. I chose shipping speed, and I'd choose
it again.
