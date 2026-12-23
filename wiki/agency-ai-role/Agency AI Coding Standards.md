# Agency AI Coding Standards

> How to get coding agents to produce code an agency's developers will accept: working examples first, short rules in the repo, and developers who own them.

## Overview

When designers and developers start building with coding agents, the code usually works and still gets rewritten. It invents a data model, adds a second way to do something the team already does, or styles a component in a way nobody can maintain. The agent wasn't wrong in general. It was wrong for this team.

The obvious answer is a rulebook. The better answer, after trying a few versions, is **a starter project the agent can copy from**, with a small set of rules beside the code. Rules describe what you want. Working code shows it.

## Key Concepts

### What prevents invention, in order

1. **Working code to copy.** If the starter has a card component, a media helper and a form pattern, the agent extends them. One comparison found about 15 helpers named in the standards but missing from the starter. An agent told to use a helper that doesn't exist will write its own, slightly differently on each project.
2. **Written rules.** These cover what an example can't show, such as when to stop and ask.
3. **Fixed steps for common jobs.** "Add a component" and "write the handoff" as short workflows.
4. **Machine checks.** Linting, missing part references, duplicate field keys, a clean build. They catch what the agent forgot and give it something concrete to fix.

Most teams start at step two. If you can only do one thing, do step one.

### Rules in the starter repo versus a plugin

A shared plugin looks attractive: install once, update everywhere. In practice it had two problems. The plugin's copy of the rules fell about 1,800 diff lines behind the original within a week, and automatic updates could fail silently when a person's git sign-in had expired.

| Put it in | When | Watch out for |
|---|---|---|
| Starter repo | Rules describe the code beside them | Improvements don't reach old projects automatically |
| Project `AGENTS.md` | The project has its own facts or exceptions | It fills up with general rules that belong in the starter |
| Plugin or shared skill | The workflow applies whatever the codebase, such as writing a handoff | Silent update failures, a second copy of the rules |
| Lint or validation script | The rule can be checked mechanically | False alarms teach people to ignore it |

The conclusion was that coding rules live in the starter. Each project gets a frozen copy, and that is a feature: the rules always match the code built with them. A two-year-old site shouldn't be judged by this month's conventions.

### What belongs in AGENTS.md

An early version made the entire standards document the always-loaded instruction file, at well over a thousand lines. That spends context on every task, including ones that need none of it. The replacement was about 2 KB and pointed to the long document.

A useful `AGENTS.md` holds:

- What to read, and in which order, for which kind of task
- "Copy the nearest existing piece before writing a new one"
- The ask-don't-decide list
- Links to the workflows
- The checks that define done
- Project notes and deliberate exceptions

The **ask-don't-decide list** does the most work. Agents fill gaps with plausible decisions, so name the ones they don't get to make: content fields and post types, plugins and libraries, folder structure, secrets, and anything touching a live site.

### Evidence from real handoffs

Reviewing AI-assisted front ends that developers had to pick up showed the same causes of rework:

- **A data model invented by the agent.** Fields were created before a developer had decided how content should work.
- **Overrides in place of variants.** Styles were patched further down the file, not written as a named variation.
- **Absolute positioning around text.** It matched the design until an editor wrote a longer headline.
- **Markup built in JavaScript,** duplicating a template that already existed.
- **Media queries collected at the end of a file,** away from the rule they change.
- **Starter leftovers and debug output** left in place.
- **Open questions quietly settled.** The agent picked an answer because a call transcript seemed to imply one.

Few of these are visible in a screenshot. The page looks finished, and the cost appears later, on someone else's desk.

An earlier comparison of several existing themes was just as useful. A pattern shared by all of them is probably the standard. A pattern in one is probably drift. A bad pattern in all of them is a habit to break, not a convention to record. [[Agency Workflow Audit Framework]] applies the same thinking to process.

### Developers have to own the rules

The first set of standards was drafted by AI from call notes and existing code. When the developer who sets front-end conventions wrote their own version, it disagreed with the draft on too many points to reconcile. The draft was deleted and the skills were cut down to pointers.

That was the right outcome. A few practices follow from it:

- Keep the owner's wording. An AI rewrite that "tidies" a rule can change it.
- Label unconfirmed sections **DRAFT** inside the file.
- Agree on a source map or checklist before generating code from it.
- Let the owner's real components replace anything an agent reconstructed.
- Send small changes. Two branches with many commits each was a lot to ask someone to review alongside client work.

The AI lead's job is the plumbing: structure, checks and making the rules easy for an agent to find. [[Getting Agency Teams to Actually Use AI]] covers the adoption side.

### Avoiding rule bloat

Add a rule when an agent repeats a mistake, not when you can imagine one. For each proposed rule, ask:

1. Can an example in the starter show it? Add the example.
2. Can a script check it? Add the check.
3. Does it apply only to certain work? Put it in the long document or a workflow.
4. Has it gone wrong more than once? Then it has earned a line in `AGENTS.md`.

Remove rules when the thing they guard against disappears.

### The handoff note

Every AI-assisted build should end with a short note in the pull request: what was built, which components were added, what should probably be editable (as a suggestion), checks run and not run, decisions the AI made, and open questions. Keep the last two separate. A reviewer needs to see what was decided for them.

## Where This Stands

The analysis, the failed first draft and the plugin drift are first-hand. The current structure, with a short `AGENTS.md`, a standards document, workflows and a validation script inside the starter, was still under developer review in December 2026. Whether it cuts rework on a full client project is untested.

## For Agents

- Read the project's `AGENTS.md` before writing code. Project exceptions beat general standards.
- Find the nearest existing component and copy its structure and naming.
- If a rule names a helper that doesn't exist, stop and report it. Don't invent one.
- Don't create fields, post types, plugins, libraries or folders without being asked.
- In an older codebase, follow its conventions. Don't restructure it.
- Use placeholder content where the data model is undecided, and list what might be editable.
- Run the project's checks and build, and report what you couldn't run.
- Remove starter examples and debug output.
- List your own decisions and the open questions separately in the handoff.
- Don't reword a standards document unless its owner asks.

## Connections

- [[Working Effectively with Coding Agents]] - behaviour rules that apply whatever the codebase
- [[Agent-Agnostic Workspaces]] - AGENTS.md, memory, docs and skills in general
- [[Change Desk Plan-Approve-Build Pipeline]] - the same "match this theme" rule in an automated pipeline
- [[Staging-to-Live Launches and Client Handoff]] - what happens after the build
- [[Designer-in-Claude Workflow]] - where many of these handoffs begin
- [[Figma MCP Design-to-Code Pipeline]] - getting designs into code in the first place
- [[What the Agency AI Role Actually Is]] - who does this work and why

## Open Questions

- What is a fair measure of success: review comments, rewrite time, or developers choosing to use it?
- How should an improvement made on a client project get back into the starter?
- How many rules can an always-loaded file hold before agents start missing them?

## Sources

- [Claude Code: memory and instruction file guidance](https://code.claude.com/docs/en/memory)
- First-hand project notes, October-December 2026

---
tags: [agency-ops, ai-agents, workflow, wordpress, claude-code, team-adoption]
last_updated: 2026-12-22
