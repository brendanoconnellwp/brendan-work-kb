# Claude Code Agent Capabilities

> What Claude Code can do beyond a chat session: schedules, hooks, subagents, teams, workflows, worktrees and the SDK, and how to choose between them.

## Overview

Claude Code is an agent runtime with a chat interface on top. The same loop that answers you in a terminal can run on a schedule, start other agents, follow a script or sit inside your own application.

The features overlap, so the useful question isn't "what can it do?" but **who holds the plan, and what enforces the rules?** A prompt is a request. A hook or permission is a control. Knowing which one you are relying on matters more than any single feature.

This article was rebuilt in December 2026 against the official docs. The product changes often, so check the version notes before relying on a number.

## Key Concepts

### Three ways to schedule work

| | `/loop` | Desktop task | Cloud task (`/schedule`) |
|---|---|---|---|
| Runs on | Your machine | Your machine | Anthropic's cloud by default |
| Needs an open session | Yes | No, but the app must be open and the computer awake | No |
| Files it sees | Your working folder | Your local folder, or a worktree | A fresh clone of the repo |
| Shortest interval | 1 minute | 1 minute if Claude sets it, 1 hour in the forms | 1 hour |
| Permissions | From the session | Set per task | Auto mode by default |
| Best for | Watching a build or pull request | Daily work on local files | Work that must run without you |

A few behaviours to plan for:

- **`/loop` without an interval** lets Claude choose the delay, from one minute to an hour. Recurring loops expire, so don't use one as permanent automation.
- **Desktop tasks catch up once.** After sleep, the app runs only the most recently missed time. A 9am task may run at 11pm, so put time guards in the prompt.
- **Cloud tasks include all your connectors by default,** and Claude can use them to write. Remove the ones the task doesn't need. They can also start from an API call or a GitHub event.

Scheduling spends real quota. One of my daily jobs rebuilt everything from scratch in about 55 CI minutes. Making it weekly and incremental cut it to about five. Schedule a job only after it has run cleanly by hand.

### Hooks: rules that run whether or not the model remembers

Hooks run at fixed points in the lifecycle, configured in settings. The most useful are:

- **PreToolUse:** inspect a call and block it
- **PostToolUse:** react afterwards, such as formatting an edited file
- **SessionStart** with the `compact` matcher: put key context back after compaction
- **Stop:** check that work is complete before Claude finishes
- **Notification:** tell you it needs input

```json
{
  "hooks": {
    "PostToolUse": [{
      "matcher": "Edit|Write",
      "hooks": [{
        "type": "command",
        "command": "f=$(jq -r '.tool_input.file_path') && npx prettier --write --ignore-unknown \"$f\""
      }]
    }]
  }
}
```

Two details catch people out. For events that can block, exit code 2 is what blocks; exit code 1 doesn't. And a PreToolUse hook that times out lets the call through unless you set `onFailure` to `"block"`. A guard that fails open isn't a guard, so test it by trying the forbidden action.

First-hand, a headless pipeline ignored a project's allow list and guard hook until the folder had been trusted. The run looked normal. See [[Change Desk Plan-Approve-Build Pipeline]].

### Subagents, teams and workflows

| Use | When | Who decides the next step |
|---|---|---|
| Subagent | One side task would flood your context, or you want a fresh reviewer | Claude, turn by turn |
| Agent team | Several long-running peers need to talk to each other | The lead agent |
| Dynamic workflow | The same step runs over many items, or must be repeatable | A script |
| None of them | The job is a few tool calls | You and one session |

Subagents are markdown files in `.claude/agents/` or `~/.claude/agents/`:

```markdown
---
name: security-reviewer
description: Reviews a diff for security problems. Use before merging.
tools: Read, Glob, Grep
model: sonnet
---
You are a security-focused reviewer. Report findings with file and line.
```

Use a model alias, not a dated model ID. The April version of this article pinned a model that has since been retired. Leave `model` out to inherit the parent's.

Delegation has costs. A fresh agent knows only what you wrote, and you see only its summary. Give it the goal, the files and what has already been ruled out. Don't give it the answer you expect, or you'll probably get it back.

**Agent teams** remain experimental. Start with three to five teammates, because token use grows with each one. **Dynamic workflows** suit a codebase audit or large migration. Try a small slice first, since one run can use far more tokens than a conversation.

### Worktrees for parallel work

`claude --worktree feature-auth` (or `-w`) starts a session in its own checkout and branch. New worktrees start from the remote's default branch, so unpushed local commits aren't there unless you change `worktree.baseRef`. Gitignored files such as `.env` aren't copied unless you list them in `.worktreeinclude`, and they can be lost on cleanup.

The practical limit is usually review. Ten parallel branches are only useful if someone can read ten diffs.

### The Agent SDK

The SDK runs Claude Code's agent loop from Python or TypeScript:

```python
import asyncio
from claude_agent_sdk import query, ClaudeAgentOptions

async def main():
    async for message in query(
        prompt="Review utils.py for bugs that would cause crashes.",
        options=ClaudeAgentOptions(tools=["Read", "Glob", "Grep"]),
    ):
        print(message)

asyncio.run(main())
```

Note the difference between `tools`, which limits what the agent has, and `allowed_tools`, which only pre-approves. Mixing them up leaves an agent with more reach than you intended.

Use the SDK inside your own process, the CLI with `-p` for scripts and CI, and Managed Agents when you want Anthropic to host the runtime.

### MCP and skills

MCP connects outside systems. Skills hold instructions for a repeated job and load when needed. A connector gives the agent reach, and a skill gives it a method. Add connectors sparingly, and require approval on anything that sends, publishes or deletes.

## What to Set Up First

1. A short `AGENTS.md` or `CLAUDE.md` ([[Agent-Agnostic Workspaces]])
2. Permission rules that deny reading secrets and ask before pushing
3. A notification hook
4. A formatting or lint hook
5. One read-only reviewer subagent
6. A scheduled task, once the job is reliable by hand

## For Agents

- Do small jobs yourself. Delegate only independent or context-heavy work.
- Brief a subagent with goal, files, exclusions and expected output.
- Put must-never rules in hooks or permissions, not only in prose.
- Prove a guard works by triggering it once in a safe place.
- Use model aliases in agent files.
- In scheduled prompts, state the time window and what to do when there is nothing to report.
- Remove unneeded connectors from unattended runs.
- Check for uncommitted work before removing a worktree.
- Look up current docs before quoting limits from this page.

## Version Notes (as of December 2026)

- `/loop` tasks expire after 30 days (7 before v2.1.330). A session holds up to 50 scheduled tasks.
- Cloud scheduled tasks were formerly called routines, and are in research preview in Claude Code.
- The hooks docs list more than 30 events and five handler types: `command`, `http`, `mcp_tool`, `prompt` and `agent` (experimental).
- Subagents run in the background by default and can nest three layers deep. Edited agent files are picked up without a restart.
- Agent teams need `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` and aren't available in `-p` or the SDK.
- Dynamic workflows allow up to 16 concurrent agents by default and 1,000 agent calls per run. On Pro they must be turned on.
- Claude Code reads `AGENTS.md` directly from v2.1.277 when no `CLAUDE.md` is present.
- Local transcripts are deleted after 30 days by default.

## Connections

- [[Working Effectively with Coding Agents]] - the habits that make these features safe
- [[Agent-Agnostic Workspaces]] - keeping knowledge portable beyond Claude Code
- [[AI Agent Landscape 2026]] - where Claude Code sits among other platforms
- [[Proactive Agent Workflows]] - workflows to build with schedules and hooks
- [[Claude-Powered Dev Workflows]] - day-to-day development patterns
- [[Designer-in-Claude Workflow]] - non-developers using Claude as a prototyping surface
- [[Codex Goal Command for WordPress]] - a parallel approach in Codex
- [[n8n for Agency Ops]] - deterministic automation alongside agents

## Open Questions

- When will agent teams leave experimental status?
- Will teams adopt saved workflows as shared assets, or treat them as one-offs?
- What is a sensible default permission set for unattended runs in an agency?

## Sources

- Claude Code docs: [scheduled tasks](https://code.claude.com/docs/en/scheduled-tasks), [Desktop tasks](https://code.claude.com/docs/en/desktop-scheduled-tasks), [cloud tasks](https://code.claude.com/docs/en/routines), [hooks](https://code.claude.com/docs/en/hooks), [subagents](https://code.claude.com/docs/en/sub-agents), [agent teams](https://code.claude.com/docs/en/agent-teams), [workflows](https://code.claude.com/docs/en/workflows), [worktrees](https://code.claude.com/docs/en/worktrees), [memory](https://code.claude.com/docs/en/memory), [retention](https://code.claude.com/docs/en/claude-directory)
- Agent SDK: [overview](https://code.claude.com/docs/en/agent-sdk/overview), [quickstart](https://code.claude.com/docs/en/agent-sdk/quickstart)
- First-hand project notes, April-December 2026

---
tags: [claude-code, ai-agents, scheduling, hooks, sdk, subagents]
last_updated: 2026-12-22
