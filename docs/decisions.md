# Cross-project engineering decisions

These are the choices that repeat across my projects. Each one exists because the alternative caused a real failure mode or a real maintenance cost.

| Decision | Why | Where it shows up |
| --- | --- | --- |
| **Deterministic code before model judgment** | Models are for judgment, not for arithmetic, filters, state transitions or sending. Deterministic gates are cheap, testable and cannot hallucinate. | SaaS Studio request wrapper, Agentiny/Hermes send gates, OpenCode Cloud lifecycle |
| **Human approval for side effects** | Sending, publishing, spending and destructive changes stop for an explicit yes unless a named scope has autopilot. | SaaS Studio approvals, Agentiny/Hermes policy, profile and repo automation |
| **Idempotency keys on every side effect** | A retry must not create a duplicate send, charge or job. The key is written before the call and reconciled after. | SaaS Studio metering and runs, Agentiny/Hermes send queue |
| **Strict TypeScript and schema validation** | Invalid input fails at the boundary. Unknown data is rejected, not coerced. | All TypeScript projects, Zod schemas, typed action contracts |
| **Ports and adapters, dependencies point inward** | Core logic stays independent of Cloudflare, Next.js, D1 and vendors. A test can replace an adapter. | SaaS Studio `core` / `infrastructure`, OpenCode Cloud Worker / container |
| **Tenant boundary as a type** | A missing tenant argument is a compile error, not a code review miss. SQL guards back it up. | SaaS Studio repository contracts and cross-tenant tests |
| **One contract, multiple surfaces** | REST, MCP and agent tools must not drift. One Zod schema and one permission gate derive every surface. | SaaS Studio `FeatureAction` |
| **One durable row for a run** | Queues give delivery, Cron gives schedules, the row owns state, retry, checkpoint and failure class. No second broker or checkpoint store. | SaaS Studio `runs` table and job contracts |
| **Secrets at the edge, not in the image** | A container filesystem or image is easy to leak. The Worker injects secrets at egress. | OpenCode Cloud outbound interception |
| **Disposable compute, durable state** | The container can be replaced at any time. Code, session DB and files live in GitHub, R2 or Postgres. | OpenCode Cloud Litestream and R2, Agentiny/Hermes Postgres |
| **One shared skill library for agents** | Per-agent knowledge goes stale. A fix written to the shared skill is inherited by the next worker. | Agentiny/Hermes `skills/` and learnings loop |
| **Generated catalogs over hand-maintained lists** | Vendor catalogs change. Generate them from the API and check the generated file in CI. | OpenCode Cloud Workers AI model catalog, SaaS Studio generated docs and flags |
| **Observability and health probes** | A silent failure is a defect. Health and diagnostic routes prove version, config and a live model call. | OpenCode Cloud `/health` and `/diag`, SaaS Studio audit and telemetry |
| **Tests as adversarial probes** | Security and reliability rules need a test that fails when the boundary weakens. | SaaS Studio cross-tenant, route attack, mutation contract, metering property tests |
| **AI-assisted delivery with independent review** | Agents are execution capacity. A separate verifier or gate catches what the author missed. Human approval stays on side effects. | SaaS Studio model roles and gate, Agentiny/Hermes qualification pass, OpenCode/Claude Code/Codex workflow |
| **Small, reversible changes** | Forward-only migrations, feature flags and kill switches make a bad deploy recoverable. | SaaS Studio flags and migrations, OpenCode Cloud release and setup versions |
