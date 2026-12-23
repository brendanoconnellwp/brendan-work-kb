# Wiki Index

> Master index for Brendan's Work KB. 99 articles across 14 topic areas. Companion to [YouTube](https://www.youtube.com/@BrendanOConnellWP) and [brendan-oconnell.com](https://brendan-oconnell.com/).

## Start Here by Task

Agents: find the job, read the article, then follow its **For Agents** section. Check **Version Notes** before trusting a version, price or limit.

| Job | Read first | Then |
|---|---|---|
| Any coding task | [[Working Effectively with Coding Agents]] | [[Agent-Agnostic Workspaces]] |
| Build or edit a Bricks site | [[Bricks Builder with AI Agents]] | [[Bricks Agent Gotchas Reference]] |
| Build or edit an Elementor site | [[Elementor with AI Agents]] | [[Connecting Agents to WordPress]] |
| Build a block theme | [[Core-First Block Themes]] | [[WordPress Architecture Decision Framework]] |
| Connect an agent to WordPress | [[Connecting Agents to WordPress]] | [[WordPress MCP Troubleshooting]] |
| Clean up a hacked site | [[WordPress Malware Incident Response]] | [[Secret Rotation Tools Doppler and Infisical]] |
| Launch or hand off a site | [[Staging-to-Live Launches and Client Handoff]] | [[Agency AI Coding Standards]] |
| Choose Astro and a CMS | [[Astro for Client Sites]] | [[Choosing a CMS for Astro]] |
| Move WordPress to Astro | [[WordPress to Astro Migration]] | [[EmDash CMS]] |
| Design an agent on Cloudflare | [[Agent Architecture Patterns on Cloudflare]] | [[Cloudflare Cost Control]] |
| Automate client change requests | [[Change Desk Plan-Approve-Build Pipeline]] | [[Email-to-Pull-Request Client Intake]] |
| Run an SEO audit | [[Agent-Run SEO Audits]] | [[AI Search Visibility]] |
| Build a Figma design system | [[Building Design Systems in Figma with Agents]] | [[Figma Console MCP Design System API]] |
| Make a video | [[AI Video Production Workflow]] | [[Building a Personal Scriptwriting Skill]] |

## By Topic

### Agency AI Role
The role of embedding AI into an agency, and the systems that make it compound.
- [[What the Agency AI Role Actually Is]] — what the "AI integrator" job really is: rewiring how an agency operates, with AI as the lever
- [[First 30 Days Plan]] — week-by-week plan for landing the role: listen, map, earn trust before building
- [[Second Brain Gameplan]] — the three-layer model (strategy ↔ operational ↔ signal) that keeps a personal KB compounding
- [[Knowledge Base Permissions and Classification]] — four-tier classification for what to ingest vs. keep out of a shared brain
- [[Agency AI Coding Standards]] — working examples first, short rules in the repo, and developers who own them
- [[Staging-to-Live Launches and Client Handoff]] — launching without losing users, form entries or live-only changes

### AI Agents
Agent patterns, evaluation, e-commerce applications, and design/build workflows.
- [[AI Agent Landscape 2026]] — where agents stand at the end of 2026: what works, which platforms matter, how to choose
- [[Working Effectively with Coding Agents]] — operating rules distilled from the corrections that kept recurring
- [[Agent-Agnostic Workspaces]] — instructions, decisions and lessons in plain files any agent can pick up
- [[Autonomous Research Agents]] — queues, evidence chains and protecting the reviewer’s time
- [[Change Desk Plan-Approve-Build Pipeline]] — Notion card → AI plan → human approval → AI build → preview → a person ships it
- [[Claude Code Agent Capabilities]] — schedules, hooks, subagents, teams, workflows, worktrees and the SDK, and how to choose between them
- [[Agent Evals and Monitoring]] — how to know deployed agents are still working, and catch failures fast
- [[Agent KPI Frameworks]] — measuring whether agents actually deliver value; what to track and dashboard
- [[Human-Agent Interface Patterns]] — where and how humans should sit in the loop of agent workflows
- [[Proactive Agent Workflows]] — the workflows real practitioners run, organized by type
- [[Workflow-to-Agent Decision Framework]] — a scoring rubric for whether a workflow is a good automation candidate
- [[Notion Custom Agents]] — Notion's native agent primitive: triggers, MCP context, outputs
- [[Notion vs Obsidian for the Company Brain]] — the split-brain architecture: Notion as office, Obsidian as agent workshop
- [[Designer-in-Claude Workflow]] — designers prototype in Claude, dev themes it after; inverting the design-to-dev handoff
- [[Agentic Commerce and the Premium Brand Problem]] — AI agents shopping for consumers, and what that does to premium brands
- [[AI Agents for E-Commerce]] — how AI agents are reshaping DTC and e-commerce
- [[AI Optimization Stack for DTC]] — full-funnel AI tools, results data, and recommended stacks for DTC
- [[Luxury Brand AI ROI]] — hard, credibility-tiered ROI numbers for premium-brand AI pitches

### Cloudflare
Cloudflare's AI platform, MCP at scale, and agents-as-infrastructure.
- [[Cloudflare OS]] — open-source agent workspace with sandboxed gadgets, async-approval Gatekeepers, and Workers-native architecture (v2, August 2026)
- [[Cloudflare AI Platform Unified Inference Layer]] — the inference layer designed for agents
- [[Cloudflare MCP Enterprise Reference Architecture]] — Code Mode and safer/cheaper enterprise MCP
- [[Project Think Agents as Infrastructure]] — next-gen Agents SDK; why serverless (not containers) is the right base
- [[EmDash CMS]] — Cloudflare’s Astro-native CMS: keeping code, schema and content in step (covers 1.8, Dec 2026)
- [[Agent Architecture Patterns on Cloudflare]] — choosing primitives, agents as config, one account per client
- [[Off-Host Agent Runtime for WordPress]] — WordPress holds permissions and output; Cloudflare holds the clock, memory and model
- [[Email-to-Pull-Request Client Intake]] — a client emails a change, an agent edits a branch, people approve a preview
- [[Cloudflare Cost Control]] — finding what was left awake, and proving the fix worked
- [[Cloudflare Project Ideas]] — 13 project ideas to build and demo on CF
- [[Support Ticket Orchestrator Template]] — composable multi-agent template with hot-swappable adapters
- [[Agents Week 2026]] — Cloudflare's annual agent infrastructure week
- [[Cloudflare Computer Agent Runtime]] — @cloudflare/computer: give every agent its own workspace VFS
- [[cf CLI]] — new agentic CLI covering the entire Cloudflare API, replaces Wrangler (Birthday Week 2026)
- [[Forge Generation Pipeline]] — open-source pipeline for generating SDKs, CLIs, docs from OpenAPI (Birthday Week 2026)
- [[VoidZero JavaScript Toolchain]] — Oxc, Vitest 5, Vite+ 1.0, Oxlint/Oxfmt — Cloudflare's JS toolchain (Birthday Week 2026)
- [[Kitesurf Browser]] — Workers-native browser for AI agents with WebMCP (Birthday Week 2026 update)

### Astro
Astro for client sites, and what to edit it with.
- [[Astro for Client Sites]] — when Astro wins, when it loses, and how to build it for handover
- [[Choosing a CMS for Astro]] — start with who edits and how they sign in
- [[Building a Visual Editor for Astro]] — source files as the only truth, edits as the smallest possible change
- [[WordPress to Astro Migration]] — treat the old site’s URLs as the specification

### SEO
Agent-run SEO research, audits and AI visibility.
- [[OpenSEO Self-Hosted SEO Stack]] — SEO data as metered API calls an agent can make, plus sign-in and spend
- [[Agent-Run SEO Audits]] — separating what is broken from what is holding the business back
- [[AI Search Visibility]] — measuring whether assistants recommend a business, not just asking once

### Digital Anchor
Public-safe positioning, buyer language, and service strategy for Digital Anchor.
- [[Digital Anchor Positioning]] — lead with the buyer’s result, prove it plainly, keep the technical depth as evidence
- [[Digital Anchor Buyer Language]] — SMB vs technical-buyer messaging, translation rules, and competitor language synthesis

### Design-to-Dev
Pipelines and audit frameworks for the design → development handoff.
- [[Figma MCP Design-to-Code Pipeline]] — connecting design tools to dev tools so handoff stops being a bottleneck
- [[Figma Console MCP Design System API]] — treating Figma design systems as queryable/writable APIs for tokens, components, audits, and parity
- [[Building Design Systems in Figma with Agents]] — tokens → components → sections, so a brand change is an edit and not a rebuild
- [[Claude-Powered Dev Workflows]] — Claude Code as part of the agency dev workflow
- [[Agency Workflow Audit Framework]] — how to run a real audit of the design-to-dev pipeline
- [[Workflow Audit Deep Dive]] — the complete audit playbook
- [[SIPOC for Agency Pipelines]] — a lightweight process-mapping tool for agency workflows
- [[Value Stream Mapping for Creative Work]] — finding where time and money leak in creative pipelines

### WordPress
AI-assisted WordPress development patterns.
- [[Claude Code for WordPress]] — standards, a real site to test on and a narrow way in, then review like a pull request
- [[Connecting Agents to WordPress]] — choosing abilities, MCP, WP-CLI or raw access by worst-case damage
- [[WordPress MCP Troubleshooting]] — a step-by-step ladder for “connected, but no tools”
- [[meta-box-abilities]] — Meta Box’s Abilities API support for posts, fields and taxonomies
- [[Bricks Builder with AI Agents]] — getting the structure right, not just the look
- [[Bricks Agent Gotchas Reference]] — symptom lookup for silent Bricks failures
- [[Bricks Components and Design Systems]] — who owns each decision: tokens, classes, components, properties
- [[Bricks API Query Loops]] — looping over a remote JSON API with no plugin
- [[Elementor with AI Agents]] — Elementor builds a client can still edit next month
- [[Core-First Block Themes]] — theme.json and core blocks first; when a custom block earns its place
- [[Codex Goal Command for WordPress]] — `/goal`-driven autonomous dev: write the spec, walk away
- [[WordPress Agency Tech Stack]] — every layer from local dev to monitoring, and where agents plug in
- [[WordPress Architecture Decision Framework]] — when to use what in WordPress builds
- [[WordPress Figma Design-to-Dev]] — taking Figma designs into WordPress themes
- [[WordPress Malware Incident Response]] — defensive runbook: scope, persistence, eviction, rotation, proof

### Team RAG
Architecture for team-shared retrieval over a knowledge base.
- [[Team RAG Architecture Overview]] — the decision space for a team RAG system
- [[Team RAG Tooling Comparison]] — the components of a RAG stack and how to choose
- [[Team RAG Ingestion Pipelines]] — getting content into a RAG system reliably
- [[Team RAG Access Control]] — permissioning retrieval so people only see what they should

### Tooling
Automation platforms and concrete workflows.
- [[hermes-agent-features]] — Hermes Agent capabilities: memory, MCP, computer use, scheduling, multi-agent
- [[composio-mcp-hermes]] — Composio MCP: 500+ SaaS integrations with managed auth in Hermes
- [[TanStack AI Agent Ecosystem]] — TanStack's AI SDK, MCP CLI, Intent skill-shipping tool, and Workflow durable execution engine
- [[Pi Coding Agent]] — the #1 open-source coding agent (★87K): multi-model, extensible, with Convex-driven model comparison
- [[RepoPrompt Context Engineering]] — native macOS app for building focused, reviewable prompts for AI coding agents
- [[n8n for Agency Ops]] — n8n as the automation layer for agency operations
- [[Cold Email Workflow n8n]] — an AI cold-email pipeline, and the open-tracking lesson that makes it work
- [[Composio Tool Integration Platform]] — 500+ tool integrations with managed auth, MCP-native execution, no .env files
- [[Secret Rotation Tools Doppler and Infisical]] — Doppler vs Infisical for secrets management, rotation, dynamic secrets, and agency/client workflows
- [[HyperFrames]] — render video from HTML with GSAP timelines, driven by agent prompts
- [[AI Video Production Workflow]] — picking a tool by what drives the timeline, then checking the rendered file
- [[Building a Personal Scriptwriting Skill]] — transcripts for voice, analytics for what works, a list of habits to lose

### Team Adoption
- [[Getting Agency Teams to Actually Use AI]] — the human side: getting non-technical teams to change how they work

### Forecasts
- [[AI 2027 Scenario Forecast]] — the AI 2027 scenario, and how to calibrate strategy against it

### Interests
- [[YOYOYO Nano Banana Pro Case Study]] — PORTO ROCHA × Google DeepMind's brand-launch stress-test of Nano Banana Pro

### AI Services Sales Playbook
> Third-party source notes and transcripts from one creator’s public videos. Input for ideas, not verified advice.

- [[method-synthesis]] — the method pulled together across the videos
- [[audit-template-checklist]] — an AI audit deliverable, adapted as a checklist

### Reading Logs (added 2026-06-17)
> Deep-dive research briefs for offline reading. Opinionated, practice-focused essays on the mid-2026 landscape across 6 topics.

- [[01-mcp-and-agent-patterns]] — MCP vs ACP, production agent patterns, server ecosystem, code examples
- [[02-cloudflare-agent-stack]] — Durable Objects, Workflows, AI Gateway, Code Mode's 94% token reduction
- [[03-rag-company-brain-architecture]] — Vector DB showdown, hybrid retrieval, Notion+Obsidian dual brain
- [[04-design-to-dev-workflows]] — Figma MCP, token extraction, Designer-in-Claude, WordPress patterns
- [[05-agent-commerce-premium-brands]] — ACP vs UCP, Perplexity/Operator/Rabbit R1, premium brand defense
- [[06-anti-slop-design-taste]] — Structural constraints, the Third Pass, editorial principles, anti-slop techniques
- [[07-agency-ai-services-pricing-2026]] — Agency AI pricing models, team adoption playbook, and design-to-dev pipeline benchmarks (Aug 2026)

---
last_updated: 2026-12-22
