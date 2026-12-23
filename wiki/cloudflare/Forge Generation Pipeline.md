# Forge Generation Pipeline

> Cloudflare's open-source, pluggable pipeline for generating SDKs, CLIs, docs, and more directly from OpenAPI schemas — powers the cf CLI and will expand to all Cloudflare API surfaces.

## Overview

Announced September 28, 2026 (Birthday Week), Forge is an open-source (Apache 2.0) code generation pipeline that Cloudflare built because existing tools couldn't handle the scale of their 3,500+ API operations across hundreds of services in multiple languages (Rust, Go, TypeScript, Python).

The core insight: if every API has an OpenAPI schema, and you annotate it with minimal extra info, you can generate CLIs, SDKs, docs, MCP servers, and more from a single source of truth — then preview, lint, and verify every change in CI before it ships.

## How It Works

Forge runs as a CI pipeline on each team's API repository, alongside existing AI code review and test pipelines. On every pull request it:

1. **Lints** the API schema changes
2. **Generates** preview builds of CLI, docs, and SDKs with only your changes highlighted
3. **Deploys** preview artifacts you can install and test — same pattern as Workers Previews

This replaces the old model where one team would merge a change that broke the generation pipeline, another would discover it at release time, and upstream coordination between teams and vendors was slow.

### Chained Transformers

Forge transformers can generate outputs from other outputs. Example chain:

```
OpenAPI → TypeScript SDK → cf CLI + Cap'n Web spec
```

This chaining means handwritten CLI commands (like `cf dev` and `cf build` that call Vite APIs, not API endpoints) can be fed back into docs generation alongside generated commands.

### Supported Targets (current and planned)

- **CLI** — cf CLI (launched)
- **SDKs** — TypeScript, Rust, Python, Go, PHP, Terraform (coming soon)
- **Docs** — auto-generated API documentation
- **Cap'n Web** — Cloudflare's RPC system (TypeScript calls remote API like local methods)
- **MCP servers** — generate MCP tools from OpenAPI specs
- **TanStack Query, Zod/Valibot schemas** — community patterns

### Future API Versioning

Forge enables a new approach to API versioning: release new major API versions without breaking old clients or SDKs. Cloudflare's v4 API has been the same major version for 10 years despite many SemVer-worthy changes. Forge's artifact-based approach avoids a disruptive v5 that would leave customers behind.

## Open Source

Forge is available on GitHub under Apache 2.0. It can be run:
- On your own infrastructure for any purpose
- With custom modifications
- In private repos
- For free — no SaaS dependency

## What It Means

For Brendan's World: Forge is the machinery behind `cf`, but its real significance is the pattern — treating API surfaces as generation inputs rather than hand-coding CLIs and SDKs. For agencies building on Cloudflare, Forge means:
- The `cf` CLI stays up to date with every API change
- New Cloudflare products get CLI/SDK coverage immediately
- No more Wrangler-style lag between API release and tool support

For agencies building their own APIs: Forge is a template for how to generate MCP servers, CLIs, and SDKs from OpenAPI specs — which is becoming table stakes for any product that wants to be agent-operable.

## For Agents

- Check the repo for which targets have shipped. Several SDK targets were listed as coming soon at launch.
- Treat the OpenAPI schema as the source of truth. Fix the schema, not the generated output.
- Review generated commands and MCP tools before exposing them. Generated does not mean safe to call.

## Connections

- [[cf CLI]] — cf is the first consumer of Forge's generation pipeline
- [[VoidZero JavaScript Toolchain]] — VoidZero/Vite integration for cf's dev/build commands
- [[Cloudflare MCP Enterprise Reference Architecture]] — MCP server generation fits here
- [[Agents Week 2026]] — part of Cloudflare's broader agent infrastructure push

## Open Questions

- How much annotation does a small agency API need before the generated output is worth using?
- Does a generated MCP server stay usable when an API has hundreds of operations, or does it need curating first?

## Sources

- Announcement: https://blog.cloudflare.com/forge-open-source-generation-pipeline/
- GitHub: https://github.com/cloudflare/forge
- cf CLI post: https://blog.cloudflare.com/cloudflare-cf-cli-launch/

---
tags: [cloudflare, open-source, api, sdk, cli, developers]
last_updated: 2026-09-28
