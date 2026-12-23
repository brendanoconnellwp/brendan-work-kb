# Agent Architecture Patterns on Cloudflare

> Pick the primitive by what the job needs to survive, treat an agent as a row of config instead of a deployment, and give each client their own account.

## Overview

Cloudflare gives you a dozen ways to run an agent, and most of them half-work for any given job. The useful question isn't "which product is for agents?" It's **what has to survive, and for how long?** A conversation, a ten-step pipeline and a Python script fail in different ways, so they belong in different places.

This article comes from building [Agent Studio](https://github.com/brendanoconnellwp/cloudflare-agent-studio), my open-source (MIT) config-driven agent builder, plus an email pipeline, a research agent, and demos on the Agents SDK and the Flue framework. For why Durable Objects suit agents economically, read [[Project Think Agents as Infrastructure]]. This one is about wiring.

## Key Concepts

### Which primitive for which job

| The job needs | Use | Why, and the catch |
|---|---|---|
| Identity and memory: a chat, a mailbox, one site's scheduler | **Durable Object** | One named instance with its own SQLite. Survives redeploys, though open sockets drop briefly. One alarm at a time per object |
| Many steps that must finish | **Workflow** | Each `step.do` result is saved, so a crash resumes at the first incomplete step. Can wait days for a human |
| Buffering between producer and worker | **Queue** | Delivery is at least once, so consumers must be idempotent |
| Records you query across agents: configs, versions, runs | **D1** | A Durable Object can't answer "show me every failed run this week" across thousands of siblings |
| Files, captures, PDFs | **R2** | Keep the bytes here and the index in D1 |
| Any model call | **AI Gateway** | Logs, metadata tags, budgets and provider switching in one place |
| Real binaries, `npm test`, untrusted code | **Container / Sandbox** | Slowest to start, and billed while awake. See [[Cloudflare Cost Control]] |
| Staff login | **Access** | Good in front of dashboards. Webhooks need a bypass and their own token |

The split I'd defend hardest is **Durable Object for the conversation, Workflow for the pipeline**. A chat has no natural end and is mostly idle. A pipeline has a beginning, an end, and steps you don't want to pay for twice. My email-to-PR system is a Workflow per request; Agent Studio is a Durable Object per session.

### An agent is a versioned row, not a Worker

In Agent Studio, prompt, model, tools and limits live in D1. One generic runtime reads them. Editing an agent takes no deploy.

That only stays sane with three rules:

1. **Every save writes an immutable version.** Restoring an old one creates a new version.
2. **A session pins the version it started on.** Otherwise a prompt edit changes a live conversation halfway through, and you can't explain the transcript.
3. **Triggers run the *published* version**, so unattended jobs don't pick up your experiments.

Use config when agents differ by prompt, model and tool list. Write code when they differ by control flow.

### Frameworks change the syntax, not the architecture

[Flue](https://flueframework.com/docs/ecosystem/deploy/cloudflare/) writes an agent as a TypeScript function with hooks: `useModel`, `useTool`, `useSubagent`, `usePersistentState`. On Cloudflare, each agent becomes its own Durable Object class.

Two lessons carried over from Flue to everything else:

- **Conversation state and filesystem state are separate.** The trip brief in a workshop build survived a redeploy because it was persistent state. The `itinerary.md` in its container didn't.
- **Open the sandbox lazily.** The first version started a container on every conversation, including "hi". Putting it behind an `open_workspace` tool meant only turns that needed files paid the cold start.

### Single-tenant per client account

Each Agent Studio install runs in one Cloudflare account. For client work, that's the client's account. Model usage lands on their bill, their secrets stay in their account, and offboarding is handing over something they already own.

The price is upgrades: N clients means N deployments. I kept a `tenant_id` column on every table anyway, because adding one later is miserable.

| Choose | When |
|---|---|
| One install per client account | Clients pay for their own usage, data is sensitive, or you may hand it over |
| One shared multi-tenant Worker | You operate the service, tenants are small, and per-tenant behaviour is just rows |

My [[Email-to-Pull-Request Client Intake]] system uses the second pattern on purpose.

### Triggers should all end in one function

Agent Studio has four triggers: schedule, webhook, email and queue. All four render a prompt template and call the same `fireTrigger` path, so run history, limits and memory behave the same everywhere.

Schedules live in D1 rather than in Wrangler config. One cron ticks each minute and claims due rows atomically. Users can add a schedule without a deploy, and overlapping ticks can't claim the same row twice.

Each trigger also has to choose its **memory**: a new conversation every run, or one continuing conversation. A scheduled writer with no memory writes the same article every time. See [[Off-Host Agent Runtime for WordPress]].

### Secrets and egress

- Stored API keys are AES-GCM encrypted in D1 with a key held as a Worker secret, and the UI can write them but never read them back. Changing that master key makes every stored secret unreadable, so say so loudly at setup.
- Tool templates expand `{{secret.NAME}}`, but **model-supplied arguments are never re-expanded**. Otherwise a model could ask for a secret by typing its placeholder into an argument.
- Private and loopback addresses are always refused, whatever the allowlist says.
- Code sandboxes start with no internet. If one needs GitHub or npm, send traffic through a Worker that allows only those hosts, and keep credentials in the Worker.

### Observability is two different things

Traces tell you what the platform did. A `runs` table tells you what the *agent* did: input, output, tools called, tokens, estimated cost, version. You want both, and only the second is something you can show a client.

Tag every model call with tenant, agent, version and session through AI Gateway metadata from the first day. You can't tag last month's calls.

Verify tool calls by looking for a real tool event, never by reading the reply. Some models write `save_trip_brief(city="Lisbon")` as prose, and nothing runs.

## Decision Aid

1. Does one request answer it? Plain Worker.
2. Does it need to remember a specific person, thread or site? Durable Object.
3. Does it have ordered steps, retries or a human wait? Workflow, started from the Worker or the object.
4. Does it need a real operating system? Add a container for that step only.
5. Will non-developers edit it? Put prompt, model and tools in D1 with versions.

## For Agents

- Name what must survive a restart before choosing a primitive. Write it in the README.
- Don't put pipeline steps in a Durable Object when a Workflow fits.
- Make every queue consumer and alarm handler safe to run twice.
- Pin the config version to the session on its first turn.
- Route all model calls through one gateway, with metadata.
- Keep account IDs and resource IDs out of a public repo's config and history.
- Append Durable Object migrations. Never rewrite a deployed one.
- Protect dashboards, then check webhook routes separately with their own tokens.
- Before blaming the model, ask it to list its tool names. A missing tool often means you're talking to an old build or the wrong dev server.

## Version Notes (as of December 2026)

- Agent Studio needs Workers Paid, because code execution runs on Containers. It pins `@cloudflare/vite-plugin` to 1.x, since 2.x moves to `cf` config.
- After its December move to a single Worker, I hadn't yet tested the email trigger, queue consumer, live cron, MCP OAuth or code execution end to end. Treat those as built, not proven.
- Sandbox SDK 1.0 replaces the 0.x `Sandbox` class with a Durable Object you write yourself. Flue 2.0.0 needed the 0.x package in my workshop build, so check compatibility before upgrading either.
- The workshop build pinned Flue 2.0.0 because 2.1.x traces stopped after the first model call.
- Workflow steps default to a 10-minute timeout per attempt and a 1 MiB result limit. Store large outputs elsewhere and return a key.

## Connections

- [[Project Think Agents as Infrastructure]] - the economics and SDK primitives underneath these patterns
- [[Cloudflare Computer Agent Runtime]] - a workspace layer that avoids containers for most file work
- [[Cloudflare AI Platform Unified Inference Layer]] - what the gateway does beyond logging
- [[Email-to-Pull-Request Client Intake]] - the Workflow-shaped, multi-tenant example
- [[Off-Host Agent Runtime for WordPress]] - Durable Object alarms as a scheduler
- [[Autonomous Research Agents]] - Workflows, D1 and R2 working as a research pipeline
- [[Cloudflare Cost Control]] - what each choice does to the bill
- [[Human-Agent Interface Patterns]] - where approvals belong

## Open Questions

- What's the least painful way to upgrade many single-tenant installs? An operator console is planned, not built.
- When does a config-driven agent need so many options that code would have been simpler?

## Sources

- [Agent Studio repository](https://github.com/brendanoconnellwp/cloudflare-agent-studio)
- [Flue on Cloudflare](https://flueframework.com/docs/ecosystem/deploy/cloudflare/)
- [Durable Object alarms](https://developers.cloudflare.com/durable-objects/api/alarms/)
- [Workflows: sleeping and retrying](https://developers.cloudflare.com/workflows/build/sleeping-and-retrying/) and [limits](https://developers.cloudflare.com/workflows/reference/limits/)
- [Queues delivery guarantees](https://developers.cloudflare.com/queues/reference/delivery-guarantees/)
- [AI Gateway custom metadata](https://developers.cloudflare.com/ai-gateway/observability/custom-metadata/)
- First-hand project notes, August-December 2026

---
tags: [cloudflare, ai-agents, durable-objects, workflow, ai-gateway, agency-ops]
last_updated: 2026-12-22
