# Hermes Agent Features

> Overview of Hermes Agent's capabilities, architecture, and workflows. Reference for the Hermes video series.

## Overview

[Hermes Agent](https://hermes-agent.nousresearch.com/) is an open-source AI assistant developed by Nous Research. It combines an LLM-driven agent with persistent memory, computer-use automation, MCP integration, scheduled jobs (cron), subagent delegation, and a plugin system — all configurable via a CLI and TUI.

## Core Features

### Agent Loop & Memory
- Multi-turn conversation with persistent memory (user profile + agent notes)
- Session persistence with FTS5 search across past conversations
- Skills system for procedural memory (reusable workflows)

### Tool Ecosystem
- Built-in: terminal, file ops, web search/extract, code execution, image analysis
- **MCP (Model Context Protocol)** — connect external tools and data sources via stdio or HTTP
- Composio integration for 500+ third-party app connections
- Desktop plugins (Hermes Desktop) for custom UI panes

### Computer Use (cua-driver)
- Background desktop automation without stealing focus
- Accessibility-tree-driven element targeting (not fragile pixel coords)
- Supports Windows, macOS, Linux
- Multi-rung escalation: background → page → foreground

### Scheduling & Automation
- `cronjob` — scheduled recurring agent runs and watchdogs
- Background processes with lifecycle management
- Webhook subscriptions for event-driven runs

### Multi-Agent
- `delegate_task` — spawn isolated subagents with their own tools and context
- Parallel batch tasks (up to 10 concurrent)
- Live orchestration: steer, stop, list running children

### Integrations
- Discord, Slack, Telegram, WhatsApp — full read/write
- Email (IMAP/SMTP)
- Notion, Linear, Box, Airtable via MCP/Composio
- GitHub (via gh CLI and terminal)

### Customization
- Config.yaml driven (models, providers, tools, features)
- Skills — markdown files that define workflows
- Color themes for the TUI
- Plugins for the Hermes Desktop app

## Key Concepts for Video Series

### MCP in Hermes
- Native MCP client: configure servers in config.yaml → automatic tool discovery
- Supports both stdio and HTTP transports
- Composio MCP bridge for 500+ SaaS tools with managed auth
- Every MCP server's tools appear as regular Hermes tool calls

### Composio MCP
- [[composio-mcp-hermes]] — 500+ SaaS integrations with managed auth, no .env files

## For Agents

- Check the installed version's docs before relying on a feature or limit listed here.
- Keep project facts in the repo, not only in Hermes memory.
- Give scheduled jobs a clear stop condition and somewhere to report failure.

## Connections
- [[01-mcp-and-agent-patterns]] — Model Context Protocol and agent patterns
- [[Composio Tool Integration Platform]] — the platform behind the Composio bridge
- [[Agent-Agnostic Workspaces]] — keeping context portable between Hermes and other agents

## Open Questions

- Which Hermes features are stable enough for client work?
- What belongs in Hermes memory, and what belongs in the project repo?

## Sources

- [Hermes Agent](https://hermes-agent.nousresearch.com/)
- The original August 2026 notes didn't record page-level sources, so check limits before quoting them.

---
tags: [hermes, ai-agents, tooling, mcp]
last_updated: 2026-08-24
