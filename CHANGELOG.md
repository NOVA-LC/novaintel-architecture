# Changelog — The 18-day build

Real commit data pulled from the production repo. First commit to last: March 20,
2026 → April 10, 2026 = 21 calendar days. Five of those were off days; **17
active work days** shipped 1,263 commits. Average ~74 commits per active day.

This isn't curated. It's what actually happened, in the order it happened.

---

## Week 1 — Foundation (Mar 20 – Mar 25)

Started from a Remix template on Mar 20 and spent the first day **cutting down**
rather than adding — ripping out routes, stripping to two core pages, removing
guest flows, simplifying the Vite config. Ruthless trimming on day 0 was the
single highest-leverage decision of the whole build.

| Date | Active commits | Focus |
|---|---|---|
| Mar 20 (Thu) | **450** | Template strip → two-page scaffold → SaaS onboarding architected → tutorial walkthrough |
| Mar 21 (Fri) | 15 | Onboarding polish, auth flow stabilization |
| Mar 22 (Sat) | 3 | Quiet day |
| Mar 23 (Sun) | 88 | Vault teaching corpus, drill sessions MVP |
| Mar 24 (Mon) | 71 | Live coach first pass, call transcript pipeline |
| Mar 25 (Tue) | **136** | Zone specialist scaffolding, Deepgram WebSocket integration |

**Week 1 totals:** 763 commits · Core product skeleton running end-to-end.

---

## Week 2 — Zones + Methodology (Mar 26 – Apr 1)

Three off days (Mar 26-28) — first real break after the opening sprint.

| Date | Active commits | Focus |
|---|---|---|
| Mar 29 (Sun) | 48 | Objection detection regex, social turn router |
| Mar 30 (Mon) | 62 | Zone system prompts, warmup + permission + discovery |
| Mar 31 (Tue) | 36 | Consequence + product + banking zones |
| Apr 1 (Wed) | 18 | Hospital + goldilocks + objections zones |

**Week 2 totals:** 164 commits · All 9 zones live. Methodology checkpoint system in place.

---

## Week 3 — Payments + Polish (Apr 2 – Apr 10)

Stripe integration, the Deno signature bug (see
[failure-modes/02](docs/failure-modes/02-stripe-deno-signature.md)), the
OAuth silent drop (see
[failure-modes/03](docs/failure-modes/03-oauth-silent-drop.md)), schema
drift recovery (see
[failure-modes/04](docs/failure-modes/04-schema-mismatch.md)), and final
production hardening.

| Date | Active commits | Focus |
|---|---|---|
| Apr 2 (Thu) | 7 | Light day — writing docs |
| Apr 4 (Sat) | 78 | Stripe subscriptions, webhook handler |
| Apr 5 (Sun) | **89** | Stripe DLQ after the signature bug surfaced |
| Apr 6 (Mon) | **103** | Billing portal, paywall chat, subscription state |
| Apr 7 (Tue) | 19 | Observability pass, schema drift detection |
| Apr 8 (Wed) | 26 | Final polish, Lighthouse gate tuning |
| Apr 10 (Fri) | 14 | Security hardening — removing hardcoded master password bypass |

**Week 3 totals:** 336 commits · Payments live, first paying user onboarded, schema drift tooling in place.

---

## By the numbers

- **1,263** total commits
- **17** active work days (5 off days in the 21-calendar-day window)
- **74** commits per active day, average
- **450** commits on the single biggest day (Day 1 — aggressive template strip and scaffold)
- **29** edge functions shipped
- **157** SQL migrations written
- **67,809** lines of TypeScript + TSX
- **72,623** total source lines across all languages

## Biggest single-day pushes (ranked)

1. **Mar 20 — 450 commits** — opening sprint, template strip, full SaaS scaffold
2. **Mar 25 — 136 commits** — zone specialist scaffolding, Deepgram integration
3. **Apr 6 — 103 commits** — billing portal + subscription state
4. **Apr 5 — 89 commits** — Stripe DLQ after the signature bug
5. **Mar 23 — 88 commits** — vault corpus + drill sessions MVP
6. **Apr 4 — 78 commits** — Stripe subscriptions + webhook handler
7. **Mar 24 — 71 commits** — live coach first pass + transcript pipeline

---

*This file is generated from real `git log` output. The commit hashes and
full messages are not included here — the prod repo is private — but every
count on this page can be independently verified by running
`git rev-list --count HEAD` against the repo.*
