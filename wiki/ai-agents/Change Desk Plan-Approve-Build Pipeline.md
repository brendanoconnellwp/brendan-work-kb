---
aliases: [Change Desk, Change Desk Pattern]
---
# Change Desk Plan-Approve-Build Pipeline

> Non-technical staff request a website change on a Notion card. AI plans it, a person approves, AI builds a preview, and a person decides when it ships.

## Overview

Change Desk is an agency system that turns plain-language requests into reviewed code changes on client WordPress sites. It started in October 2026 as a pilot on one site, grew to three, and made its first production release at the end of that month.

The principle hasn't changed: **the AI does the labour, scripts do anything risky, and people make every decision.** The agent only reads and edits files. Separate scripts handle git, deployment and Notion. Nobody has to clone a repo or open a terminal, which was the point.

## Key Concepts

### The flow

| Card is set to | What runs | Card ends as |
|---|---|---|
| Plan it | Agent reads the request, site notes and code | Plan ready, Needs info or Needs developer |
| Build it | Agent edits a `change/` branch, checks run, code deploys to dev | Preview ready or Failed |
| Build it (again) | Same branch, revised from feedback on the card | Preview ready or Failed |
| Ship it | Scripts merge and deploy the previewed commit | Live, or stopped with a reason |

A Notion automation calls n8n, n8n starts a CI pipeline with only the card ID, and the pipeline reads the rest. Plans are about ten lines, written for a project manager, with developer details collapsed. The first plans were far too long to be read by the people approving them.

Early changes cost about $0.20 to $0.31 in AI usage and took roughly four minutes to plan and build. That is a handful of small changes, not a benchmark.

### Who ships

Earlier notes disagreed on this, because it changed. At first the pipeline stopped at the preview and a developer always took the change live. Since late October 2026:

- **On sites with production enabled,** a person sets Ship it. That person is the approval. Scripts merge through a pull request and deploy the theme folder. The AI takes no part.
- **On every other site,** a developer still ships in the usual way.
- **Developers can always deploy normally,** but must pull the live branch first.

Production is switched on per site in its config file, so it is a deliberate decision each time.

### Use one central repo

The pilot put scripts and secrets in the site's own repo. Copying that to a second site exposed the problem: five secrets per site, script copies drifting apart, and setup tied to one laptop. Some differences weren't even real. Ten files looked changed, and most of that was Windows line endings.

The better shape is one orchestrator repo with the scripts, the agent rules and a folder per site containing a config file and site notes. Client repos receive only change branches. The third site was easy by comparison.

### Per-site cost is access, not code

Centralising solved secrets. It didn't solve access. Every site still needs:

- Write access to its repo for the bot account
- Access to the dev install, and to production if Ship it is wanted
- A dev install that is a genuine copy of production
- Someone who can grant those, sometimes in a hosting account the client owns

Ask for dev and production access together, in plain language. Use a company-owned identity from day one. The pilot's keys were named after one site and tied to a personal inbox, and had to be replaced at site two.

### Limit what the agent can do

- Planning is read-only. Building adds file edits and a PHP syntax check. It has no git, no web access and no deploy tools.
- Each run has turn and spending caps.
- It starts with an empty environment and only its own AI key.
- Its result begins with a fixed outcome line, so scripts don't have to interpret prose.

One surprise: the headless agent ignored the project's permission settings and guard hook until the folder was trusted. The fix was a dedicated home folder that trusts only that checkout. The guard now blocks everything if its settings are missing. Test that guardrails fire, because a missing one fails silently.

### Follow the theme's own conventions

An early plan proposed setting a colour inline in PHP, because the pipeline couldn't run the site's stylesheet build. It was rejected as technical debt.

The rule now is that a change must read as if one of the site's own developers wrote it. Styles are edited in source. The site's own build runs in a separate checkout without secrets, and only the expected output files are kept.

### When the build rules a site out

Before touching anything, the pipeline builds the unchanged code and compares it with the committed files, byte for byte. If they differ, it stops, because it would otherwise ship unrelated changes along with the request.

A fourth site was ruled out this way. Its build wouldn't run as needed, and the request needed styles, so a developer made the change by hand. Don't modernise a client's build system to fit a pipeline for one small change.

### Dry-run production

The first release was run by hand after a dry run. The dry run compared the live theme with the live branch and found three things only on production: a page template, a block and re-saved field definitions. They were committed to the branch first, then the release went out.

Ship it now refuses if the newest commit isn't the one that passed preview, or if live doesn't match its branch. [[Staging-to-Live Launches and Client Handoff]] covers drift in more detail.

### The database is out of scope

Code ships. Categories, posts, settings, uploaded icons and field sync don't. Anything created on dev in the admin has to be recreated on live, so the ship note lists those steps. Never copy an environment into live instead.

### Smaller gotchas

- **Check that the text is in the code.** Two test cards asked for wording that was already editable in WordPress. The right answer was "no code needed".
- **Multilingual sites:** changing source text in code can drop its existing translation. Plan the translation step.
- **Password-protected dev sites** block the automated checks. One shared login works until two sites have different passwords. The practical answer was to switch protection off during the work and back on afterwards.
- **Don't poll.** Checking Notion every two minutes used 2,000 of 2,500 monthly n8n executions in three days. Use a webhook.
- **One preview slot per site.** Lock the dev install, or two changes overwrite each other.

## When to Use It

**Good fit:** small, well-described code changes to an established site, with a real dev copy, a reproducible build and someone able to judge the preview.

**Poor fit:** new builds, architecture changes, content edits, plugin or database work, sites with no dev install, or teams with no reviewer.

## For Agents

- Confirm the requested text or element exists in code before planning a code change.
- Return needs info or needs developer when unsure. Don't guess.
- Write the plan for the requester in about ten lines. Put file details last.
- Match the theme's naming, structure and styling source. Never patch compiled files.
- Keep existing field keys. Give new fields new unique keys, and make new options default to off.
- Don't touch content, plugins, settings, the database, redirects or tracking.
- State visible text the checks can look for on the preview.
- List every manual step needed on live.
- Don't call production while planning, even read-only.
- Never deploy, merge or change the card's approval state yourself.

## Version Notes (as of December 2026)

The working stack is Notion automations, n8n, a hosted CI pipeline, Claude Code in headless mode and a managed WordPress host. The pattern doesn't depend on any of them. Agent rules live in `AGENTS.md`, and the agent call sits in one script so it can be swapped. Workspace-level tokens and variables can need a higher plan, so check first.

## Connections

- [[Human-Agent Interface Patterns]] - approval gates between plan, build and ship
- [[Workflow-to-Agent Decision Framework]] - scoring whether a request type suits automation
- [[Staging-to-Live Launches and Client Handoff]] - drift, dry runs and bigger releases
- [[Agency AI Coding Standards]] - matching the team's code conventions
- [[Working Effectively with Coding Agents]] - the behaviour rules behind the guardrails
- [[Email-to-Pull-Request Client Intake]] - a related intake route through email
- [[n8n for Agency Ops]] - the webhook layer
- [[Notion Custom Agents]] - an alternative for the Notion side
- [[Claude Code for WordPress]] - the supervised version of this loop
- [[WordPress Agency Tech Stack]] - the hosting and git setup it depends on
- [[Agent KPI Frameworks]] - measuring cost and time per card
- [[Getting Agency Teams to Actually Use AI]] - meeting people in a tool they already use
- [[Secret Rotation Tools Doppler and Infisical]] - managing the shared keys

## Open Questions

- At what number of changes per year does onboarding a site pay for itself?
- Can translation on multilingual sites be handled safely in the same flow?
- Should dev logins be stored per site before more protected sites join?
- How well does it hold up when several people request changes to one site in the same week?

## Sources

- First-hand project notes, October-December 2026

---
tags: [ai-agents, workflow, wordpress, n8n, notion, agency-ops, claude-code, human-in-the-loop, deployment]
last_updated: 2026-12-22
