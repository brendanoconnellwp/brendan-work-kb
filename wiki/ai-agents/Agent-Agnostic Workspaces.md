# Agent-Agnostic Workspaces

> Keep instructions, decisions and lessons in plain files the repo owns, so any coding agent can pick up the work.

## Overview

Coding agents change faster than projects do. A project might be planned in Claude Code, continued in Codex and maintained by a scheduled Hermes agent. If the important knowledge lives in one tool's private memory or old transcripts, switching tools means starting again.

The durable idea is to **put knowledge where its readers can reach it**. Business facts and project rules belong in the repo. A tool's own memory is for how you like to work with that tool. Transcripts are a temporary log, and some tools delete them.

This article describes a setup I scaffolded in November 2026 around roughly a hundred repos. It is young and hasn't had heavy daily use, so treat the structure as a considered design, not a proven system.

## Key Concepts

### One canonical instruction file

`AGENTS.md` is the shared convention. OpenAI contributed it to the Linux Foundation's Agentic AI Foundation in December 2025, and the announcement cited adoption by more than 60,000 open source projects and frameworks.

Put the real instructions there and keep tool-specific files thin. A `CLAUDE.md` can be one import line, `@AGENTS.md`, plus anything only Claude Code needs. Two full copies will drift. In one standards project, a duplicated rulebook was about 1,800 diff lines behind its original within a week.

Use a real file with an import, not a symlink, if anyone on the team uses Windows. A symlinked `CLAUDE.md` had to be replaced for that reason.

### Memory, docs and skills do different jobs

| Kind | Holds | Who can read it | Example |
|---|---|---|---|
| Instruction file | Rules needed in every session | Every agent in the repo | "Ask before adding a plugin" |
| Docs and context | Facts, architecture, status | Every agent and person | Hosting notes, project brief |
| Decision log | What was chosen and why | Every agent and person | "Chose X over Y because..." |
| Skill or playbook | Steps for a repeated job | Any agent told to open it | Launch checklist |
| Tool memory | How this person likes to work | Usually that tool only | "Give me one step at a time" |
| Transcript | What happened in a session | That tool, for a while | Debugging history |

A quick test: if a different agent would do the job worse without the fact, it belongs in the repo.

### Briefs, logs and decisions have different write rules

Mixing stable facts with running notes makes both unreliable. Splitting files by how they may be changed works better:

- **Now:** a short file about current focus. Agents can rewrite it freely. Keep it under about 60 lines.
- **Context and briefs:** curated facts. Agents propose changes and a person accepts them.
- **Logs:** append-only. Never rewrite an old entry.
- **Decisions:** append-only, in four parts: chose, over, because, revisit when.
- **Inbox:** unsorted material waiting for a home.

"Revisit when" matters most. It tells a future agent whether a decision is still binding or its condition has passed. Mark anything the agent inferred as `(unconfirmed)`, so a guess doesn't harden into a fact.

### A hub, not a warehouse

A control repo should point at projects, not copy them. Keep a registry of what exists and where, and let each project keep its own instructions. Read calendars, mail and task boards live, because a mirrored copy is stale straight away.

The same principle limits what loads. Start with the instruction file and the current-focus file, then open more only when the task needs it.

### Promote work slowly

It is tempting to scaffold skills and folders for work you imagine doing. A better ladder:

1. Do it by hand once.
2. Write a playbook the second time.
3. Turn it into a skill after about three uses.
4. Schedule it only once it runs cleanly without help.

Don't create a folder until three real files need it.

### Write permissions down, then enforce them

A plain table of what an agent may do travels between tools: free, write here only, propose, draft only, always ask. The table is guidance. Back up the important rows with each tool's permission settings, because a markdown rule can be ignored and a denied tool call can't.

Confidentiality needs the same clarity. Say which folders are employer, client, personal and public, and that nothing crosses between them without a person deciding.

### Transcripts are not an archive

Claude Code deletes local session transcripts older than `cleanupPeriodDays`, which defaults to 30 days. Anything learned in a session and never written down is on a timer. Its scratchpad files go at the same time.

You can raise the setting, but there's a trade-off: transcripts are plaintext, and anything a tool read or printed is in them, including secrets. A longer archive is also a longer exposure. The better habit is to extract lessons at the end of the work and let the transcript expire.

Exports aren't a safety net either. One chat export arrived as a manifest plus several separate archives, and some conversations inside newer projects appeared to be missing.

## Moving Between Agents

1. Finish or park the task, then write a handoff: state, checks run, decisions, open questions.
2. Move durable facts from the old tool's memory into the repo.
3. Confirm which instruction file the new tool loads. Ask it to list the rules it sees.
4. Check size limits. Oversized files can be cut without an obvious failure.
5. Recreate permissions, hooks and MCP connections. They don't travel with markdown.
6. Read inherited rules critically. In one hard fork, an upstream "do not rename" rule would have led agents to undo intentional work.

**When not to bother:** a throwaway prototype, or a repo with one person and one tool, needs an `AGENTS.md` and nothing more.

## For Agents

- Read `AGENTS.md` first, then only the files it points to for this task.
- Put project facts in the repo. Put personal working preferences in tool memory.
- Never keep a second full copy of the rules. Import or link.
- Append to logs and decisions. Don't edit past entries.
- Mark inferred facts `(unconfirmed)`.
- Treat `last_updated` as a staleness signal, and verify old status claims against the code.
- Keep scripts worth reusing in the project, not in a temp or scratch folder.
- Before ending, write down lessons that exist only in this conversation.
- If your harness doesn't load skills natively, open the `SKILL.md` and follow it.

## Version Notes (as of December 2026)

- **Claude Code** reads `AGENTS.md` directly from v2.1.277, but by default only when there is no `CLAUDE.md` or `CLAUDE.local.md` in the working directory or above. With both present it reads `CLAUDE.md` only, unless that imports `AGENTS.md` or the Project instructions setting is changed. It does not read `AGENTS.override.md`. Some session types can't read `AGENTS.md`, so the import is still the safest option.
- **Claude Code auto memory** is stored per repository, and the first 200 lines or 25 KB of `MEMORY.md` load at session start. The transcript cleanup doesn't delete it. The docs suggest under 200 lines per `CLAUDE.md`.
- **Claude Code retention:** the minimum for `cleanupPeriodDays` is 1. Sessions started or last continued in Claude Desktop or Cowork are kept at any age by default, under a separate setting. Typed prompts in `history.jsonl` are normally kept until you delete them.
- **Codex** walks from the project root to the working directory and takes one file per directory, checking `AGENTS.override.md` before `AGENTS.md`. It stops adding files at 32 KiB combined by default.
- **Hermes Agent** loads the first project context type it finds: its own `.hermes.md`, then `AGENTS.override.md`, `AGENTS.md`, `CLAUDE.md` and `.cursorrules`. `SOUL.md` loads separately, from the Hermes home folder only.

## Connections

- [[Working Effectively with Coding Agents]] - the behaviour rules worth carrying between tools
- [[Agency AI Coding Standards]] - the same structure applied to a team's code rules
- [[Claude Code Agent Capabilities]] - hooks, skills and memory in one specific tool
- [[hermes-agent-features]] - what Hermes adds as a persistent agent
- [[Second Brain Gameplan]] - the wider knowledge system this fits into
- [[Knowledge Base Permissions and Classification]] - deciding what may cross between spaces
- [[Notion vs Obsidian for the Company Brain]] - choosing where shared knowledge lives

## Open Questions

- Does the propose-only rule for context files survive daily use, or do edits pile up unreviewed?
- Can the permission table generate each tool's settings, so the two can't drift?
- Will Claude Code, Codex and Hermes converge on override files and size limits?

## Sources

- [Claude Code: memory and AGENTS.md](https://code.claude.com/docs/en/memory)
- [Claude Code: the .claude directory and retention](https://code.claude.com/docs/en/claude-directory)
- [Codex: AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md?surface=app)
- [Hermes Agent: context files](https://hermesagent.com/docs/user-guide/features/context-files)
- [Linux Foundation: Agentic AI Foundation announcement](https://www.linuxfoundation.org/press/linux-foundation-announces-the-formation-of-the-agentic-ai-foundation)
- First-hand project notes, April-December 2026

---
tags: [ai-agents, workflow, claude-code, codex, second-brain]
last_updated: 2026-12-22
