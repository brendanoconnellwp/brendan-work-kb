# Working Effectively with Coding Agents

> Operating rules for people and coding agents, distilled from the corrections that kept recurring across many projects.

## Overview

A coding agent rarely fails because it can't write the code. It fails at the edges: it says something is done when it isn't, sends something nobody asked it to send, or gives a tired human six steps when they can do one.

The useful model is a capable contractor with no memory, a lot of confidence and access to your keys. You manage that person through evidence, boundaries and written handoffs, not through longer prompts. Every rule below exists because its absence cost time on a real project.

## Key Concepts

### Verification comes before the claim

Three failures showed the same gap:

- An agent reported a page as "verified at desktop and mobile". The hero headline was wrapping one word per line, and the brand font had silently fallen back to Times.
- An agent said a pull request had shipped. No such pull request existed.
- An agent pushed a commit to a branch whose pull request had already merged, so the work went nowhere.

In each case the agent reported its intention as an outcome. The fix is to separate two words that get blurred: **implemented** means the code is written, and **verified** means someone looked at the result. A visual claim needs a screenshot that was just taken and actually viewed. A "shipped" claim needs the output of the command that shipped it.

The same goes for progress. Finished plumbing is not a nearly finished product, and describing it that way causes bad planning.

### Plan for site number two

The first version of an automation always contains the first site. In one pipeline, a deploy user and key had been named after the pilot site and tied to one person's inbox. Both had to be replaced at site two. Shared scripts also had hard-coded paths and exclusions that only made sense for the pilot.

Before building the second time, ask which names, accounts, paths and secrets assume there is only one. It is a five-minute question at the start and an afternoon later. [[Change Desk Plan-Approve-Build Pipeline]] is the long version of this story.

### Secrets need more than "be careful"

Specific things that went wrong:

- An agent sourced a malformed environment file. The shell printed part of a token in its error message, and the token had to be revoked.
- An empty value was piped into a secret-setting command. It overwrote a working key, and the tool reported success.
- A password was pasted into a comment. Deleting the comment doesn't help. Once a secret has been in a transcript, ticket or chat, rotate it.

So: extract one named value without printing it, check that it isn't empty before writing it, and let the human type secrets into a hidden prompt in their own terminal. [[Secret Rotation Tools Doppler and Infisical]] covers the storage side.

### One step at a time when a human is the terminal

Sometimes the agent can't reach the machine, so a person is pasting commands and output back and forth. In a long server session, anything after the first command in a message tended to be missed. A setup message with three options, six secrets and a checklist got the reply "not sure what to do".

Give one command, say what the output should look like, then wait. Recommend one path instead of listing three. If the person asks to understand something, explain the model and leave the commands out.

### Outbound messages stay drafts

"You can send them" was once read as permission to email a client. The intent was a draft. In the same family, "remind me" is not consent to set up a scheduled bot that posts in a chat channel.

Anything another human will receive is a draft until someone says send, about that specific message. The best place for this rule is the tool boundary: require approval on the send call, so nobody has to rely on the agent's reading of a sentence.

Questions need the same care. "How do I deploy this?" asks for instructions. It is not a request to deploy.

### Don't probe production

While planning a change, an agent called something that existed only on a live site so it could compare it with dev. It was read-only, and still wrong. Production requests can trigger emails, fill logs, trip security tools or hit an endpoint that does more than its name suggests. Use a dev copy. If dev doesn't match live, that mismatch is the finding to report.

### Triage beats exhaustive review

A knowledge-graph project produced about 250 suggested links for human approval. The response was, fairly, that there was no way to review them all. What worked was scoring automatically, accepting the clear cases, putting doubtful ones in a small "needs a look" bin, and allowing bulk confirmation.

A review queue nobody can finish is not a safety control. Measure the scoring on real data before trusting its thresholds.

### Autonomy depends on reversibility

"Be proactive, take the reins" and "don't touch that" came from the same person, and they don't conflict.

| Situation | What the agent should do |
|---|---|
| Reversible and in scope (local code, a branch, a draft) | Act, state the defaults it chose, verify, report |
| Small taste or naming decision | Pick one and mention it |
| Riskiest assumption in a large build | Test that first with a small spike |
| Irreversible, paid, public or outbound | Ask once, right at the action |
| Data model, access or production | Stop and ask before designing around a guess |

Asking too often is a failure too. On big builds, stopping for every micro-decision costs more than it protects. [[Workflow-to-Agent Decision Framework]] covers the same choice at process level.

### Handoff notes are part of the work

Sessions end, contexts get compacted and temporary scripts vanish. Helper scripts left in a session's scratch folder were gone when they were next needed. Two concurrent runs left contradictory plans because neither read what the other had written. An assessment of "what has shipped" was wrong because it relied on notes about six weeks old.

A good handoff says what was done, what was checked and how, what wasn't checked, which decisions the agent made alone, and what is still open. Write gotchas down when they happen. [[Agent-Agnostic Workspaces]] covers where to keep them.

### Look for the existing thing first

One styling task produced 15 new CSS classes, and three were enough once the existing ones were checked. An hour of trial and error on an integration would have been avoided by reading its documentation. A custom watchdog was built for a tool that already shipped a service installer.

## For Agents

- Say "implemented, not yet verified" unless you have looked at the result in this session.
- Quote the command output that proves a push, deploy or pull request happened.
- Check a pull request's state before pushing to its branch. If it merged, start a fresh branch from an updated main.
- Never `cat` or `source` a secrets file. Read one key, without echoing it.
- Check that a secret's value is non-empty before writing it. Treat any exposed secret as compromised and say so.
- When a human is running commands, send one step and wait for the output.
- Create drafts. Send only when told to send that message.
- Answer "how do I" with instructions, not actions.
- Don't call production to investigate, even read-only, without explicit permission.
- Turn long review lists into accepted, needs a look and rejected.
- Read the current thread, branch and handoff note before resuming.
- Search for an existing class, helper, script or native feature before adding one.
- Finish with: done, verified how, not verified, decisions made, open questions.

## Connections

- [[Agent-Agnostic Workspaces]] - where lessons and handoffs live so the next session finds them
- [[Change Desk Plan-Approve-Build Pipeline]] - these rules turned into pipeline steps and permissions
- [[Agency AI Coding Standards]] - the team version: rules about code instead of behaviour
- [[Staging-to-Live Launches and Client Handoff]] - where verification and production caution matter most
- [[Human-Agent Interface Patterns]] - approval gates and review surfaces
- [[Claude Code Agent Capabilities]] - hooks and permissions that enforce some of these rules
- [[Agent Evals and Monitoring]] - checking agent quality systematically

## Open Questions

- Which rules should be enforced by hooks, and which are fine as written guidance?
- How do you measure whether a behaviour note changed anything, beyond no longer noticing the problem?
- How much autonomy should carry over from one project to the next?

## Sources

- First-hand project notes, April-December 2026. The incidents are observed. The autonomy table is a synthesis of repeated corrections, not a tested framework.

---
tags: [ai-agents, workflow, claude-code, agency-ops, human-in-the-loop]
last_updated: 2026-12-22
