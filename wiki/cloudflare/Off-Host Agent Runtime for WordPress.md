# Off-Host Agent Runtime for WordPress

> WordPress is a good place to hold an agent's permissions and output, and a poor place to run one. Put the clock, memory and model on Cloudflare, and let WordPress decide what's allowed.

## Overview

WordPress 7.0 has the Abilities API in core, and Automattic's `agents-api` plugin defines what an agent, a session and a scheduled routine are. What a normal WordPress host still lacks is somewhere for an agent to *live*.

Between May and October 2026 I built a prototype plugin that fills the gap with a Cloudflare Durable Object. I wrote up the first half [on my blog](https://brendan-oconnell.com/wordpress-7-0-shipped-agent-contracts-but-no-runtime-so-i-built-one-on-cloudflare/). This article keeps the parts that should outlast the prototype, plus what I learned after that post.

## Key Concepts

### Why PHP and WP-Cron can't host this

- **WP-Cron needs traffic.** It checks for due jobs when someone loads a page. A quiet site has an unreliable clock.
- **PHP requests end.** An agent loop with several model calls can outlast the host's limit, often 60 to 120 seconds on shared hosting.
- **Nothing stays in memory.** Every wake starts cold unless you build storage for it.

A real system cron fixes the first point only. If your job is one short model call a day, system cron is enough and you should stop there.

### Push signed jobs; don't store a WordPress login

My first spike had the Durable Object log in to WordPress over MCP with an Application Password. It worked, and it was fragile: proxies hid HTTPS from WordPress, the SDK's MCP client went looking for OAuth, and rotating the password killed the agent immediately.

A tunnel was the next idea. That needs a long-running daemon on the host, which shared hosting won't allow.

The better answer was obvious afterwards: **a WordPress site is already a public web server.**

1. The Durable Object's alarm fires.
2. It sends a signed job to a REST route the plugin registered.
3. The plugin checks the signature, the timestamp and whether it has seen that job ID.
4. It runs the job locally, as a low-privilege WordPress user.

The Worker holds a signing secret but no WordPress credential. If it's compromised, it can only ask for things the site already polices. In the test, the Worker asked to publish and the site saved a draft, because that user can't publish.

### Two layers of permission

An agent has a tool allowlist, and each ability also runs its own WordPress capability check as the agent's user. I watched the second layer work: an allowlisted ability was refused because the user lacked the capability, and the agent reported the refusal and carried on.

Block "meta" abilities that call other abilities. They turn a short allowlist into an open one.

Permission failures should also be *useful*. An early agent gave up when publishing was denied. Downgrading to a draft and saying so kept the run productive.

### An approvals inbox beats a pile of drafts

Drafts are safe for new content. They're clumsy for changing a live page, because someone has to merge the draft by hand. So the later version stores **proposals**:

- The reviewer sees a readable diff and a signed preview rendered in the real theme.
- Approving applies the change with the *reviewer's* permissions. The agent never gets publish rights.
- If someone edited the page after the proposal, approval is refused as stale.
- A revision is saved first, so undo is WordPress's own restore.

The inbox also protects you from the agent's account of itself. One run cited a proposal ID that didn't exist. Others described changes that weren't in the diff. **Review the stored change, never the agent's summary of it.**

### Conform at the seams, keep your own wire

I nearly rebuilt everything around `agents-api`, then read the code instead of the docs. The remote bridge was a set of PHP contracts, with no shipped transport. So I kept my signed push and implemented their interfaces: chat handler, scheduler backend, approval store.

That paid off twice. When a formal routine backend interface arrived, my hand-wired sync became one class. And because the inbox used their approval contracts, their own abilities could resolve items in my queue.

The cost is churn. The package moved from 0.2.1 to 0.16.1 while my prototype sat idle for three and a half months. Pin a version and keep one adapter layer between it and your code.

### Events: capture now, think later

A new comment happens inside a visitor's request. Don't run an agent there. The plugin sends a small signed event, a Durable Object batches events for about two seconds, then pushes a job back. The agent runs in that request, not the visitor's.

I tried WordPress's non-blocking HTTP option for the send. Requests were dropped when PHP exited. A blocking call with a three-second timeout was reliable and cost a few hundred milliseconds.

## Spike Findings

| Question | Result |
|---|---|
| Will an alarm fire with WP-Cron off and no traffic? | Yes. Seven runs within about 4% of target; a later plain-alarm test was 1 ms off |
| Can PHP deploy the Worker by itself? | Yes, with raw REST calls and a scoped token that isn't kept |
| Does it hold up unattended? | About 87 fires over three hours, all delivered. Later, 4 of 4 on a live VPS |
| What broke first? | Memory. With no transcript, it wrote nearly the same column again and again |
| What nearly got expensive? | A demo schedule left running. Now there's a run cap, a failure pause and a daily call budget |

Small-model lessons from the same runs:

- **Replay tool calls in the native format.** Replaying them as text taught the model to *write* fake calls.
- **Use numbered block edits, not find-and-replace.** The model paraphrased the text it was meant to match.
- **Tell the model the date and the site's WordPress and PHP versions.** It kept "updating" posts to a version older than the one running.
- **Never auto-send replies.** One drafted comment reply invented a discount.

## When to Use This

| Situation | Choice |
|---|---|
| You're at the keyboard, asking for changes | MCP or WP-CLI. See [[Connecting Agents to WordPress]] |
| One short daily job on a host you control | System cron |
| Scheduled or event-driven agents that need memory, on hosts you don't control | Off-host runtime |
| Fixed automation with no judgement | A normal plugin or n8n |

## For Agents

- Never store an admin credential off-host. Send signed jobs and execute as a low-privilege user.
- Sign the timestamp, method, path, query and body. Compare in constant time. Reject old timestamps and repeated job IDs.
- Require a signature on every Worker route except a bare health check, including status, pause and run-now. A `workers.dev` name is not a secret.
- Take a per-routine lock, so a slow run can't overlap the next one.
- Stop the tool loop before PHP's time limit, then ask for a final answer without tools.
- Set a run cap, a failure pause and a daily budget before enabling any schedule.
- Confirm results by reading the database or the inbox, not the reply.
- Build release zips with forward-slash paths. Zips from PowerShell's `Compress-Archive` failed on Linux.

## Version Notes (as of December 2026)

- `agents-api` is at 0.60.0 and its plugin header requires WordPress 7.0 and PHP 8.3. My prototype was last tested against 0.16.1, so re-check every contract before reusing it.
- It now ships a built-in approval store and resolver that hosts can replace. In October I had to write both.
- Action Scheduler is the default routine backend, and the backend remains swappable.
- Not tested: shared-host firewalls that might block requests from Workers. All my field testing was on a VPS.

## Connections

- [[Connecting Agents to WordPress]] - the interactive route, where a person is present
- [[WordPress MCP Troubleshooting]] - the auth problems this design avoids
- [[Agent Architecture Patterns on Cloudflare]] - Durable Objects and alarms in context
- [[Human-Agent Interface Patterns]] - approval design more broadly
- [[Proactive Agent Workflows]] - jobs worth scheduling
- [[Cloudflare Cost Control]] - budgets for unattended agents
- [[WordPress Architecture Decision Framework]] - when to extend WordPress at all

## Open Questions

- Should the tool loop move to the edge too? It would remove the PHP time limit but add a round trip per tool.
- Will a hosted reference runtime from Automattic make this unnecessary?
- How do you make approval quick for low-risk edits without turning it into a rubber stamp?

## Sources

- [WordPress 7.0 shipped agent contracts but no runtime](https://brendan-oconnell.com/wordpress-7-0-shipped-agent-contracts-but-no-runtime-so-i-built-one-on-cloudflare/), June 2026
- [Automattic/agents-api](https://github.com/Automattic/agents-api)
- [Durable Object alarms](https://developers.cloudflare.com/durable-objects/api/alarms/)
- First-hand project notes, May-October 2026

---
tags: [cloudflare, wordpress, ai-agents, durable-objects, mcp, workflow]
last_updated: 2026-12-22
