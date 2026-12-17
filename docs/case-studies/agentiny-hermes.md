# Agentiny / Hermes: signal-led multi-agent outbound platform

**Status:** private repositories  
**Role:** architecture, agent design, implementation, operations  
**Stack:** PostgreSQL, n8n, Gmail API, OpenCode, Hermes, Telegram, Slack, Python, TypeScript

## Problem

Outbound work is repetitive but not uniform. Research, qualification, copy, scheduling, replies and follow-ups each need different rules. A single prompt that tries to do everything becomes stale and hard to audit. A separate agent per task with its own private knowledge becomes impossible to keep consistent.

The platform needed one shared brain, thin workers, durable business data and deterministic safety gates.

## Architecture

```text
Hermes agent runtime
  | main agent
  | thin specialist children: research, email, qualify, followup, reply, warm, audit
  |
  | reads shared skill library from disk
  | writes working files and queue rows
  v
PostgreSQL (durable business store)
  campaigns, leads, emails, send_queue, replies, suppression, campaign history
  |
  v
n8n workflows
  | scheduled sends (Gmail API)
  | Gmail watches and reply relay
  | mailbox rotation and pacing
  v
Gmail mailboxes

Notifications -> Telegram and Slack
```

### One brain, many workers

All rules and knowledge live in one git-tracked `skills/` library. A sub-agent is a thin router: it is told which work skill to load, reads the skill and signal file from disk, does the work, returns a result and exits.

Children have isolated chat context but shared knowledge. There are no per-agent folders and no per-agent copies of rules. A fix written to a skill is inherited by the next worker.

### Work skills

Each work has a skill folder with rules, instructions, checklists and a learnings file:

- research: source, enrich, verify, self-score
- email: one grounded email per lead, signal first
- qualify: independent re-score and blocking copy checks
- followup: due follow-ups only, dead leads cleaned up
- reply: classify inbound, suppress negatives, draft genuine replies
- warm: classify buyer-intent posts
- audit: periodic system checks

Lessons go into the work's `LEARNINGS.md`. A lesson that repeats across runs is promoted into a rule in the skill itself. The next delegation reads the patched file. Nothing stays in chat.

### Data flow

Prompts stay clean. The main agent passes pointers, not payloads:

```text
{ work, signal_file_path, leads_file_path, campaign_id, step }
```

Children read the skill, signal file, leads file and Postgres by ID. Working files are handoff files and are gitignored. Postgres is the durable store. The main agent is the only writer for leads, emails and the send queue.

## Deterministic gates

Agents decide. Scripts execute. Sending is n8n's job, not the model's job. Before a row reaches the send queue, deterministic checks run:

- signal is still open
- budget is above the floor
- country and compliance rules pass
- email is verified or buyer-published
- contact is not suppressed
- mailbox routing matches the campaign type
- pacing is at least 10 minutes between sends
- provider keys rotate on failure, with a single retry then provider switch

Genuine inbound replies and buyer-intent posts trigger Telegram or Slack notifications. Non-genuine replies are handled silently.

## Operations

- Postgres holds campaigns, leads, sends, replies, suppression and campaign history.
- n8n holds scheduled send, Gmail watch renewal, reply relay and mailbox workflows.
- Provider key rotation is script-only. Agents never loop on a failed provider.
- The system has its own backup repository and a scheduled backup script.
- The hosted OpenCode Cloud environment is the runtime for agent work.

## Trade-offs and decisions

- **One shared skill library over per-agent knowledge.** A fix must propagate to every future worker.
- **Postgres as the durable store, files as handoff.** Files are cheap for agents to read and write. Postgres is the source of truth for state and audit.
- **n8n for sends, not agents.** Sending is a side effect. It belongs in a deterministic workflow with caps, pacing and bookkeeping.
- **Independent qualification pass.** The model that writes copy does not approve it. A separate pass re-scores and checks blocking rules.
- **Human approval where policy requires it.** Deterministic gates always run, and side effects that need a human decision stop for approval.

## Code references

Private repository paths:

- `ARCHITECTURE.md`: layout, profiles, principles
- `AGENTS.md`: operating rules, works, data flow, gates
- `skills/`: shared skill library and work skills
- `scripts/`: key vault and sender helpers
- `NOTIFICATIONS.md`: Telegram and Slack notification contract
- `N8N_MIGRATION.md`: workflow migration notes
- `n8n-outbound/workflows.json`: n8n workflows for sends, watches and reply relay
