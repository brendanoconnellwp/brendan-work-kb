# cf CLI

> Cloudflare's new agentic CLI built on Forge: covers the entire 3,000+ operation Cloudflare API, defaults to JSON output, uses TypeScript config, and replaces Wrangler for Workers deployment.

## Overview

Announced September 28, 2026 (Birthday Week), `cf` is a ground-up replacement for Wrangler that gives agents (and humans) CLI access to the full Cloudflare API surface. Wrangler only covered ~280 command paths; `cf` covers 3,000+ operations by generating commands directly from Cloudflare's OpenAPI schemas via Forge.

The motivation: agents now account for 48% of Wrangler usage (up from single digits in early 2025) and use nearly twice as many distinct commands per day as humans. But Wrangler was hand-built and inconsistent across teams. Cf is built for agents from day one.

Install: `npm i -g cf`

## Key Design Decisions

### JSON is the default output

Wrangler agents always appended `--json` then piped through `jq`. Cf makes JSON the default for every command — condensed for agents (low token cost), pretty-printed for humans. Form-based input for commands that need human discretion (like buying a domain).

### `cf cli search` for agentic discovery

With 3,000+ commands, agents can't memorize the whole surface. `cf cli search` lets agents describe what they want in natural language and get a ranked list of matching commands from a search index. Automatically suggested when an agent runs `--help` for the first time.

### `cloudflare.config.ts` — TypeScript configuration

Replaces `wrangler.toml` (TOML — no accessible schema) with a TypeScript config that LSP-aware agents can navigate, type-check, and edit. Uses `defineConfig` and `bindings` helpers:

```ts
import { bindings, defineConfig } from "cf/config";
import * as entrypoint from "./index.js" with { type: "cf-worker" };

export default defineConfig(({ mode }) => ({
  worker: {
    name: "example-worker",
    entrypoint,
    compatibilityDate: "2026-09-27",
    env: {
      Environment: bindings.text(`This is ${mode} environment`),
      CACHE: bindings.kv({ id: "namespace-id" }),
      DATABASE: bindings.d1({ name: `example-${mode}-database` }),
      AI: bindings.ai(),
    },
  },
}));
```

Supports `bindings.text`, `bindings.secret`, `bindings.kv`, `bindings.d1`, `bindings.r2`, `bindings.queue`, `bindings.ai`, `bindings.vectorize`, `bindings.worker`. Triggers are grouped in a single `triggers` block (fetch, scheduled, queue, email).

Cf config files inside Cloudflare have been condensed by up to 40% (from 5,000+ lines with per-developer `env` blocks to factory functions).

### Vite as default dev server

Cf uses Vite natively (HMR, Rolldown-based builds). The Cloudflare Vite Plugin is the recommended way to build Workers. `cf init` scaffolds new projects. `cf migrate` converts Wrangler projects — those already on Vite get full `cloudflare.config.ts` conversion; esbuild-based Workers continue to delegate to Wrangler during beta.

## Migration

- Run `cf migrate` in any Wrangler project
- Static sites: `cf deploy` in your project directory
- New projects: `cf init` then `cf deploy`
- Wrangler gets a final major version at beta end, with 18 months of maintenance support

## What It Means

For Brendan's world: `cf` is the CLI that agents (Hermes, Claude Code, Codex) will use to manage everything Cloudflare — Workers, domains, WAF, Access, D1, R2, KV, Queues, AI — all from one tool. The TypeScript config format is particularly relevant for agent-driven workflows because LSP-aware agents can validate and suggest config changes inline.

For Digital Anchor clients: the `cf` CLI means an agent can provision an entire Cloudflare stack (domain → DNS → Workers → D1 → WAF → Access) in one session. The Wrangler-to-cf migration path gives a 18-month window to transition.

## For Agents

- Use `cf cli search` to find a command. Don't guess names from Wrangler.
- Check which config file the project has before choosing between `cf` and Wrangler.
- Confirm the active account before any write, and ask before deleting resources or buying domains.
- `cf` was in beta at launch, so check current status before migrating a production project.

## Connections

- [[Forge Generation Pipeline]] — Forge is the OpenAPI-to-CLI pipeline that powers cf
- [[VoidZero JavaScript Toolchain]] — Vite becomes default via VoidZero integration
- [[Cloudflare Computer Agent Runtime]] — cf gives agents the tool to provision and manage their own compute
- [[Cloudflare MCP Enterprise Reference Architecture]] — cf CLI + MCP server = full programmatic control

## Open Questions

- When does the beta end and start the 18-month Wrangler maintenance window?
- How should an agency scope credentials when one CLI reaches the whole account?

## Sources

- Launch post: https://blog.cloudflare.com/cloudflare-cf-cli-launch/
- Forge announcement: https://blog.cloudflare.com/forge-open-source-generation-pipeline/
- GitHub: https://github.com/cloudflare/cf

---
tags: [cloudflare, cli, ai-agents, developers, workers]
last_updated: 2026-09-28
