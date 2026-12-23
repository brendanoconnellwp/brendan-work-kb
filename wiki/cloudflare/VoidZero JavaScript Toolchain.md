# VoidZero JavaScript Toolchain

> Cloudflare's open-source JavaScript toolchain (Oxc, Rolldown, Vite, Vitest, Oxlint, Oxfmt) — now unified as Vite+ 1.0, with major speed improvements for both humans and agents.

## Overview

Four months after [VoidZero joined Cloudflare](https://blog.cloudflare.com/voidzero-joins-cloudflare/), the team shipped 80+ releases, closed 1,200+ issues, and delivered significant performance improvements across the entire toolchain. Announced September 28, 2026 (Birthday Week).

The mission: make the next generation of JavaScript developers more productive. In 2026, that means making their agents faster too — type-checking, linting, and building are now the bottleneck as inference gets faster.

## What Shipped

### Oxc React Compiler — 10x faster compile times

Rewrite of the React Compiler in Rust. 10x faster than the original Babel implementation, less memory, better error handling. Enable in Vite:

```ts
// vite.config.js
import react from "@vitejs/plugin-react";
export default defineConfig({
  plugins: [react({ compiler: true })],
});
```

### Vitest 5 — up to 50% faster

Released September 2026. Key improvements:
- **Faster test runs** — shared transformed files across projects, disk caching, less IPC overhead
- **`vitest doctor`** — breaks down setup/import/transform/test time, recommends faster settings
- **Trace View** — records browser interactions, assertions, DOM snapshots; replay failures in HTML
- **`vi.when`** — conditional mocks without manual `mockImplementation`
- **Better benchmarks** — works like regular tests with fixtures, hooks, retries
- **Stricter assertions** — fails unawaited async, clears mocks between tests, `--repeats` flag

### tsgolint — type-aware linting, up to 18x faster than ESLint

Now stable. 59 of typescript-eslint's 61 type-aware rules. Runs 12-18x faster in large codebases. One-pass linting + type-checking with Oxlint.

```ts
// oxlint.config.ts
export default defineConfig({
  options: { typeAware: true, typeCheck: true },
});
```

### Oxfmt — 7x faster than Prettier

JSON, CSS, SCSS, Less, GraphQL, YAML formatters rewritten in Rust. Prettier-compatible output.

```bash
pnpm add -D oxfmt
pnpm oxfmt --migrate prettier
pnpm oxfmt
```

### Bundled Dev (experimental)

Uses Vite's production bundler during development. Significant dev server speed-ups for larger apps, reduces network overhead with remote sandboxes. Cloudflare Dashboard already uses it internally.

```ts
export default defineConfig({
  experimental: { bundledDev: true },
});
```

### Vite+ 1.0

Unified toolchain bundling Vite 8, Vitest 5, Rolldown, Oxlint, Oxfmt, and task caching with great defaults. Single installation, no decision fatigue.

### Cloudflare's Open Source Investment

- Additional $1M committed to open source (on top of the original $1M Vite ecosystem fund)
- VoidZero is a member of the Open Source Pledge
- 25+ languages in EmDash translations (VoidZero tools enabled community translation)

## What's Coming

- Oxc parser: up to 3x speedup
- Rolldown: redesigned chunking algorithm
- Open-source, self-hostable Void (Vite-native deployment platform on Cloudflare)

## What It Means

For Brendan's world: Vite is now the default for Cloudflare Workers via `cf`, Oxlint replaces ESLint in agent workflows, and Vitest 5's `doctor` and Trace View are directly useful for debugging flaky tests in CI. The speed improvements compound because VoidZero's stack is layered — faster parser → faster bundler → faster dev server → faster agent loop.

For Digital Anchor: faster Vite = faster dev feedback loops for Astro/EmDash sites. Oxfmt means no Prettier config decisions. Vite+ 1.0 is a single install for new projects.

## For Agents

- Read the project's existing lint, format and test setup before proposing a switch.
- Change one tool at a time, and keep formatter changes in their own commit.
- Leave `bundledDev` off unless asked. It was experimental at launch.
- Treat the speed figures here as vendor claims, and measure on the actual project.

## Connections

- [[cf CLI]] — Vite is the default dev server for cf; cf config uses TypeScript
- [[EmDash CMS]] — EmDash is built on Astro which uses Vite; EmDash benefits from all VoidZero toolchain improvements
- [[Forge Generation Pipeline]] — cf CLI's TypeScript generation pipeline integrates with the VoidZero toolchain
- [[Cloudflare OS]] — agent workspace benefits from faster toolchain

## Open Questions

- Do these gains matter on small client sites, or mainly in large codebases?
- Which ESLint plugins used in WordPress projects have no Oxlint equivalent?

## Sources

- Announcement: https://blog.cloudflare.com/voidzero-update/
- Vitest 5: https://vitest.dev/blog/vitest-5.html
- Vite+ 1.0: https://voidzero.dev/posts/announcing-vite-plus-1-0
- Oxc blog: https://oxc.rs/blog/

---
tags: [cloudflare, javascript, vite, toolchain, open-source, developers]
last_updated: 2026-09-28
