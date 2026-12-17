# OpenCode Cloud: self-hosted AI coding agent on Cloudflare

**Status:** private repository, deployed and verified  
**Role:** architecture, implementation, deployment and operations  
**Stack:** Cloudflare Workers, Cloudflare Containers, Durable Objects, R2, Litestream, TypeScript, Wrangler

## Problem

I wanted a hosted OpenCode environment that I could reach from anywhere, keep alive without a self-managed server, and connect to Workers AI without putting a long-lived AI token inside the container image or filesystem.

The environment also had to survive container restarts, preserve session state, and expose enough diagnostics to prove the model path was working.

## Architecture

```text
Browser
  | Basic auth
  v
Cloudflare Worker (route: opencode.<domain>/*)
  | Durable Object = control plane (start, keepalive, proxy)
  v
Cloudflare Container (standard-4, Debian image)
  | opencode serve --hostname 0.0.0.0 --port 4096
  v
provider: workers-ai (OpenAI-compatible endpoint)

Worker outbound interception for api.cloudflare.com
  -> injects the real Workers AI token
  -> container only sees a placeholder
```

### Components

- **Worker:** terminates TLS, checks Basic auth, routes requests and proxies to the Durable Object.
- **Durable Object:** owns the container lifecycle, keepalive alarm, request proxy and pause/resume state. It stores a snapshot reference and setup version in Durable Object storage.
- **Container:** runs OpenCode 2.5.1 on a `standard-4` instance. The disk is disposable.
- **R2 + Litestream:** replicates the OpenCode session database to R2 and restores it before OpenCode starts.
- **Workers AI:** OpenAI-compatible endpoint. The model catalog is generated from the Cloudflare API, not hand-maintained.

## Secret boundary

The AI token never enters the container image or the VM filesystem. The Worker intercepts outbound HTTPS calls to the Cloudflare API and injects the real token at egress. The container holds only a placeholder value.

The Worker itself requires Basic auth before proxying anything. The OpenCode server also has a password because it binds to `0.0.0.0`. The Worker injects that password upstream.

## Keepalive and lifecycle

Three layers keep the container available without a self-managed server:

1. A Cloudflare Cron Trigger every 5 minutes makes a real request to the Durable Object.
2. A Durable Object alarm every 60 seconds resets the inactivity timer.
3. `setInactivityTimeout` is the last resort if both fail.

A release string forces a new Durable Object and container when the runtime changes. A separate setup version re-runs in-VM setup when packages or config change without recreating the container.

A stale snapshot from a different setup version is ignored. If a snapshot restore fails and the container is provably stopped, the code destroys it, deletes the snapshot and boots from a clean image. It never kills a running container because a probe failed.

## Persistence

- Code and context are restored from private GitHub repositories on boot.
- The OpenCode session database is replicated continuously to R2 with Litestream.
- Snapshots refresh before their 30-day TTL.
- Large files and exports go to R2, never to the disposable container disk.

## Model catalog

The Workers AI provider catalog is generated from the Cloudflare API by `scripts/sync-cloudflare-models.mjs`. The script filters Text Generation models and writes context limits, output limits, tool and vision support, reasoning efforts and prices into `src/models.ts`. The same script can update the local Mac config.

The default model is DeepSeek V4.1 Flash through Workers AI. The `/health` endpoint reports the OpenCode version and generated model count. `/diag` checks config, CA certificates, Chromium, Browse, Playwright and a live model call.

## Pause and resume

Containers bill per second while running. The Worker exposes pause and resume endpoints:

- Pause stops the container and turns off the Durable Object alarm.
- While paused, `/health` reports paused and every other route returns 503.
- Resume starts a cold start.

This keeps idle cost near zero without deleting state.

## Trade-offs and decisions

- **Cloudflare Containers, not a self-managed VM.** The container is disposable and controlled by a Durable Object. There is no server to patch.
- **Secrets at the edge.** Egress interception is more moving parts than an environment variable, but it keeps the AI token out of the image and filesystem.
- **Litestream over periodic JSON export.** Continuous replication gives a smaller recovery window and avoids a scheduled export job.
- **Generated model catalog.** The Cloudflare catalog changes. Generating the file removes hand-maintained drift.

## Code references

Private repository paths:

- `src/index.ts`: Worker, Durable Object, container lifecycle, outbound interception, auth, pause/resume
- `src/models.ts`: generated Workers AI catalog
- `scripts/sync-cloudflare-models.mjs`: catalog generator and local config merge
- `wrangler.jsonc`: Worker route, container class, Durable Object binding, R2 bucket, Cron trigger
- `README.md`: deployment, verification, secrets and operations
