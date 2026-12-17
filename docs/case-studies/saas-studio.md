# SaaS Studio: production SaaS core and module system

**Status:** private repository  
**Role:** architecture, implementation, tests, CI gates and operations  
**Stack:** Next.js 16, React 19, TypeScript, Tailwind CSS v4, Hono, Drizzle, Cloudflare D1, R2, Cloudflare Queues, Durable Objects, Cron Triggers, AI SDK, MCP, better-auth, Playwright, Vitest, Biome

## Problem

Building each SaaS product from scratch repeats the same hard parts: multi-tenant auth, role checks, tenant-scoped data access, billing and metering, background jobs, AI calls, approvals, audit logs, feature flags, REST and MCP surfaces. Every repetition creates a new place for a tenant leak, a double charge or an unsafe model call.

SaaS Studio is a frozen production core that a product clones and extends as a module. The core owns the trust boundaries. A product owns its domain tables, actions, agents and UI.

## Constraints

- One person plus AI must be able to ship a product module without editing the core.
- Tenant isolation must be enforced by types and SQL guards, not code review.
- Money and AI usage must have one choke point. A model call cannot bypass metering.
- Every entry surface must be authenticated, role-checked, rate-limited, tenant-scoped and audited.
- Background work must survive retries, duplicate delivery and worker restarts.
- The repository must prove these properties with tests and a single gate.

## Architecture

The codebase uses layers with dependencies pointing inward:

```text
src/app             routes: parse, authorize, read, render
src/features        optional SaaS slices (billing, blog, growth, admin, settings, abuse)
src/modules         product modules (the only folder a clone writes)
src/core            engine: contracts and pure logic, imports nothing outward
src/infrastructure  adapters: D1, R2, Durable Objects, Queues, providers
src/registry        composition: flags, settings, search, agent catalog, exports
src/product         product declarations: nav, pages, agents, prompts, tables
src/ui              design system: tokens, kit, blocks, layouts, shell
migrations          flat, forward-only SQL migrations
```

`core` knows nothing about Cloudflare or Next.js. `infrastructure` knows `core` and the platform. `app` knows everything and decides nothing. Architecture tests enforce the allowed imports, including a cross-tenant test and a mutation-contract test.

### The five trust boundaries

| Boundary | Rule | Enforcement |
| --- | --- | --- |
| **Tenant** | No read or write may cross a tenant. The tenant comes from the request edge, never from the body. | Tenant-bound repository signatures, SQL `WHERE tenant_id = ?`, cross-tenant security tests |
| **Money** | No model call or settlement bypasses the metered path. The database refuses overspend and double settlement. | Append-only ledger, reservations, materialised balance with D1 `CHECK`, property tests |
| **Model** | Guardrails and tool policy compose in code at the model boundary. Prompt text cannot authorize a tool. | Tool policy tests, evals, fail-closed unknown tools |
| **Exposure** | Every entry surface is flag-gated, authenticated, rate-limited, tenant-scoped and audited. Actions opt in per surface. | `defineMutation` wrapper, mutation-contract test, wiring audit |
| **Config** | Every tunable value is Zod-typed and co-located. Bad config fails at boot. | Import-time config tests, typecheck |

Migrations are forward-only. An applied migration is never edited.

## Request lifecycle

A write route does not call adapters directly. It declares policy as data and goes through one wrapper:

```text
origin -> flag -> config gate -> container -> auth/tenant -> role -> guard
-> rate limit -> body/idempotency -> handler -> success audit -> response
```

The route declares its capability, feature flag, role, audit spec, body schema and rate-limit bucket. The wrapper injects the platform resolvers. The container is lazy and per request. The tenant is written into the request context at the edge. A denied request returns a typed error, not a 500.

A raw write route that skips the wrapper fails the test suite unless it is explicitly exempt with a reason.

## FeatureAction: one contract, four surfaces

A `FeatureAction` is the convergence primitive. One Zod input schema and one Zod output schema derive:

- a server action
- a REST endpoint
- an MCP tool
- an AI agent tool

The `surfaces` flags are type-level enforcement. An action is never exposed to a surface unless it opts in. A write-capable action carries cost, required role and optional human confirmation. The shared `runFeatureAction` gate enforces those rules, not the caller and not the model.

This removes drift between REST and MCP. Both surfaces call the same action and the same permission checks.

## Metered AI and agent runtime

Every model call goes through one choke point (`generateWithBudget` for a single call, `budgetModel` for an agent step). The budget is enforced in code. A tenant cannot overspend because the ledger and balance guard are in the database.

The agent runtime is built on the AI SDK tool loop with six contracts: `Agent`, `Tool`, `Runner`, `Manager`, `RunStore` and `Policy`. A run is a turn in a conversation. A paused run is a live status, not a failure:

```text
IDLE -> RUNNING -> (AWAITING_APPROVAL -> RUNNING)* -> DONE | FAILED | CANCELLED
                  RETRY_WAIT -> RUNNING while attempts remain
```

Approval and question are inline parts of the thread. The durable approval row is separate from the run row. The agent loop pauses on an approval and resumes with the decision. A REST or MCP caller gets a typed conflict with the approval ID and can re-execute with the decision.

## Durable jobs

Jobs run on Cloudflare Queues with Cron Triggers for schedules. The durable state is one `runs` row per run:

- `attempt`, `nextRunAt` and `checkpoint` live on the row.
- Large checkpoints spill to R2 and keep the key in `checkpoint_ref`.
- At-least-once delivery is handled with idempotency keys and a stable lease on the row.
- Retries use backoff. A terminal failure is recorded with a failure class (DLQ as a row).
- A worker eviction cannot replay a completed attempt into a second charge.

## Testing and gates

One command runs the canonical gate. It includes:

- Biome check
- TypeScript typecheck
- Vitest unit, property and integration tests
- Playwright end-to-end tests across desktop and mobile viewports
- axe accessibility checks
- architecture and import-boundary tests
- cross-tenant and route-attack security tests
- migration idempotency tests
- Worker build and Next.js build
- performance budget
- gitleaks secret scan
- evals for AI and agent behaviour

The gate is the source of truth. A green local run does not override a red clean-sandbox run.

## Trade-offs and decisions

- **Frozen core, cloned products.** A product is a clone in its own folder, never built inside the studio. This keeps distribution simple and prevents one product from poisoning the next clone.
- **Ports and adapters, not a second platform.** Cloudflare-only for v1. A port keeps a future migration cheap without building for a platform that does not exist.
- **One durable row, not a broker abstraction.** Queues provide delivery, Cron provides schedules, and the run row owns state, retries, checkpoint and failure class.
- **No run wall clock.** A run settles when it finishes, is cancelled or the worker disappears. Progress-based crash rescue is the time guard. Elapsed time is not a correctness boundary.
- **Tenant isolation as a signature.** Repository methods take `tenantId` first and filter on it. The type system and SQL guards do the work that review misses.

## What I would improve next

- Publish a sanitized core package with the contracts and pure logic so other teams can inspect the patterns.
- Add more property tests around queue redelivery and approval races.
- Add a load test profile that exercises the agent loop and ledger under concurrency.

## Code references

Private repository paths:

- `docs/ARCHITECTURE.md`: layers, request lifecycle, run model
- `docs/rules/invariants.md`: trust boundaries and adversarial probes
- `DECISIONS.md`: dated decision log
- `src/core/feature-action.ts`: action contract and surfaces
- `src/core/jobs/contracts.ts`: run state machine, lease, checkpoint
- `src/core/metering/contracts.ts`: ledger, grants, reservations, balances
- `src/core/tenants/contracts.ts`: tenant-bound repository contracts
- `src/core/mcp/contracts.ts`: MCP server and tool policy contracts
- `src/core/server/mutation.ts`: write wrapper order
- `src/infrastructure/container.ts`: lazy composition root
- `tests/security/cross-tenant.security.test.ts`: tenant attack probe
- `tests/security/mutation-contract.test.ts`: write route contract
- `package.json`: `gate`, `core:gate`, `test:e2e`, `eval` scripts
