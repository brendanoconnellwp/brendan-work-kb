# Composio MCP in Hermes

> How Hermes uses Composio to connect 500+ SaaS apps via MCP with managed OAuth — third-party integrations without .env files.

## Overview

[Composio](https://composio.dev/) is a tool integration platform that wraps SaaS APIs and exposes them as MCP tools. In Hermes, you configure Composio as an MCP server and get access to apps like Gmail, Google Calendar, Slack, Notion, Linear, Salesforce, HubSpot, and 500+ more — each with managed auth so you never handle OAuth tokens.

This is the primary way Hermes connects to third-party services without manual API setup.

## How It Works

### Configuration
Composio is set up as an MCP server in `config.yaml`. The `composio-mcp-workflows` Hermes skill covers the exact setup commands.

### Managed Auth
- You authenticate once per app via Composio's OAuth flow
- Tokens are stored and refreshed by Composio — no .env files, no expiry headaches
- Multiple accounts per app are supported

### Tool Discovery
- Once connected, each app's tools appear in Hermes' unified tool list
- The agent picks the right tool based on the task, same as any built-in tool
- No glue code needed between apps

## What You Can Do

### Multi-App Workflows
One conversation can chain across apps:
1. **Gmail MCP** → read an email
2. **Notion MCP** → log the action item
3. **Linear MCP** → create a ticket
4. **Slack MCP** → notify the team

All without switching tabs or writing integration code.

### No-Zapier Pattern
This is the core sell for a video: "Why you don't need Zapier anymore." Hermes + Composio MCP replaces multi-step zaps with a single conversation.

## Composio vs Native MCP

| Aspect | Native MCP | Composio MCP |
|---|---|---|
| Auth setup | Manual (.env, tokens) | Managed OAuth |
| Apps available | Any MCP server | 500+ pre-built integrations |
| Control | Full | Wrapped by Composio |
| Best for | Custom/internal tools | SaaS tools with complex auth |

## For Agents

- Connect only the apps the task needs. Every connected app widens what a mistake can reach.
- Confirm which account is active when an app has more than one.
- Draft outbound messages, and send only when told to.

## Connections
- [[hermes-agent-features]] — full Hermes overview
- [[Composio Tool Integration Platform]] — what Composio is, independent of Hermes
- [[01-mcp-and-agent-patterns]] — the Model Context Protocol itself

## Open Questions

- Which jobs still suit a deterministic workflow better than a conversation? See [[n8n for Agency Ops]].
- What is the plan if the managed-auth provider has an outage or a breach?

## Sources

- [Composio](https://composio.dev/)
- The original August 2026 notes didn't record page-level sources, so check app counts and features before quoting them.

---
tags: [hermes, mcp, composio, ai-agents, tooling]
last_updated: 2026-08-24
