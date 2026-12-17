# Engineering Portfolio and Architecture Notes

Public, sanitized deep dives into production systems I have built and operated. Most source code lives in private repositories because of client work, security boundaries and commercial reasons. This repository explains the architecture, decisions, trade-offs and failure handling, with references to the private files and small sanitized snippets where useful.

**Start here:** [SaaS Studio](docs/case-studies/saas-studio.md) for application architecture and reliability, [OpenCode Cloud](docs/case-studies/opencode-cloud.md) for Cloudflare infrastructure, [Agentiny / Hermes](docs/case-studies/agentiny-hermes.md) for agent orchestration.

## What this repository shows

| Skill area | Evidence |
| --- | --- |
| Multi-tenant SaaS architecture | [SaaS Studio](docs/case-studies/saas-studio.md): layers, tenant-bound repositories, RBAC, audit, rate limits, feature flags |
| AI runtime and metering | [SaaS Studio](docs/case-studies/saas-studio.md): one budget choke point, tool policy, durable approvals, resumable checkpoints, evals |
| Background jobs and reliability | [SaaS Studio](docs/case-studies/saas-studio.md): Queues, Cron, Durable Objects, idempotency, retries, DLQ as a row |
| Cloud infrastructure and secret boundaries | [OpenCode Cloud](docs/case-studies/opencode-cloud.md): Workers, Containers, Durable Objects, R2, Litestream, outbound token injection |
| Agent orchestration and automation | [Agentiny / Hermes](docs/case-studies/agentiny-hermes.md): shared skills, thin workers, Postgres pipeline, n8n workflows, deterministic send gates |
| Realtime product and operations UI | [SAC Developers](docs/case-studies/sac-property.md): Convex realtime, interactive SVG plot map, admin CRM, inline editing |
| Bilingual CMS and performance | [Itqan Al Amal](docs/case-studies/itqan-al-amal.md): Payload CMS, Arabic / English RTL, translation guards, static locale routes |
| Booking, dispatch and operations | [Hyderabad City Drivers](docs/case-studies/hyderabad-city-drivers.md): map picker, fare estimate, driver assignment, status lifecycle, SMS alerts |
| Testing and CI gates | [SaaS Studio](docs/case-studies/saas-studio.md): Playwright, Vitest, axe, architecture tests, security probes, gitleaks, evals |

## Case studies

| Project | What it is | Core stack | Deep dive |
| --- | --- | --- | --- |
| **SaaS Studio** | Production SaaS core and module system: multi-tenant auth, metered AI, agent runtime, REST + MCP actions and durable jobs | Next.js 16, React 19, TypeScript, Tailwind v4, Hono, Drizzle / D1, R2, Cloudflare Queues, Durable Objects, AI SDK, Playwright, Vitest | [docs/case-studies/saas-studio.md](docs/case-studies/saas-studio.md) |
| **OpenCode Cloud** | Self-hosted AI coding agent on Cloudflare Containers behind a Worker and Durable Object control plane | Cloudflare Workers, Containers, Durable Objects, R2, Litestream, TypeScript, Wrangler | [docs/case-studies/opencode-cloud.md](docs/case-studies/opencode-cloud.md) |
| **Agentiny / Hermes** | Signal-led multi-agent outbound platform with shared skills, Postgres pipeline and n8n send/reply workflows | PostgreSQL, n8n, Gmail API, OpenCode, Hermes, Telegram, Slack, Python / TypeScript | [docs/case-studies/agentiny-hermes.md](docs/case-studies/agentiny-hermes.md) |
| **SAC Developers** | Real-estate showcase and operations platform with an interactive SVG plot map and admin panel | Next.js 16, React 19, Convex, Tailwind v4, shadcn/ui, TanStack Table, Playwright, Vitest | [docs/case-studies/sac-property.md](docs/case-studies/sac-property.md) |
| **Itqan Al Amal** | Bilingual Arabic and English corporate site with Payload CMS and RTL support | Next.js, Payload CMS, MongoDB Atlas, i18n / RTL, Playwright, Docker | [docs/case-studies/itqan-al-amal.md](docs/case-studies/itqan-al-amal.md) |
| **Hyderabad City Drivers** | Driver booking and dispatch platform with live map picker, fare estimates and admin CRM | Next.js 16, React 19, TypeScript, Tailwind v4, Firestore, Maps, MSG91 SMS | [docs/case-studies/hyderabad-city-drivers.md](docs/case-studies/hyderabad-city-drivers.md) |

## Cross-project engineering decisions

See [docs/decisions.md](docs/decisions.md) for the decisions that repeat across projects: deterministic gates before model judgment, idempotency for side effects, strict types and schemas, tenant boundaries, ports and adapters, human approval, and observability.

## How to read this repository

- Start with **SaaS Studio** for application architecture, multi-tenancy, AI runtime and reliability patterns.
- Read **OpenCode Cloud** for Cloudflare infrastructure, containers, Durable Objects and secret boundaries.
- Read **Agentiny / Hermes** for agent orchestration, shared skills, workflow automation and safety gates.
- Read the client case studies for product delivery, realtime UI and bilingual CMS work.

Each case study ends with **Code references** that point to the private repository paths. I can walk through any of them in an interview and share read-only access where the client allows it.

## Sanitization

This repository contains architecture, decisions and small illustrative snippets only. It does not contain credentials, tokens, environment values, account IDs, internal hostnames, personal data, client data or proprietary business logic. See [docs/sanitization.md](docs/sanitization.md).

## Contact

- GitHub: [farooq-8627](https://github.com/farooq-8627)
- LinkedIn: [umar-farooq-sk](https://www.linkedin.com/in/umar-farooq-sk)
- Email: [farooq@reimaginy.dev](mailto:farooq@reimaginy.dev)
- Website: [reimaginy.dev](https://reimaginy.dev)
