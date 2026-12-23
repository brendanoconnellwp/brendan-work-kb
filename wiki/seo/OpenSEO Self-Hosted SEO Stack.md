# OpenSEO Self-Hosted SEO Stack

> OpenSEO turns SEO research into metered API calls an agent can make for itself. The hard parts are sign-in, spend and knowing what the data can't tell you.

## Overview

OpenSEO is an MIT-licensed SEO tool covering keyword research, rank tracking, competitor research, backlinks, site audits and AI visibility. It doesn't own a search index. It sits on DataForSEO, a pay-as-you-go data API, and adds a UI, project storage, an MCP server and a set of agent skills.

The useful way to think about it is as three separable layers:

1. **Data:** DataForSEO, billed per request.
2. **State:** projects, saved keywords, reports and a research log, stored in your own deployment.
3. **Judgment:** you, or an agent following a skill.

A subscription suite bundles all three. Splitting them suits someone who checks a handful of sites now and then, because idle months cost almost nothing in data. It also means the agent can pull its own evidence instead of you exporting CSVs into a chat. I've run it on Cloudflare since August 2026 and used it over MCP for audits and content planning on several small-business sites.

## Key Concepts

### Which way to run it

| Situation | Choose |
|---|---|
| Testing, or no wish to run infrastructure | Hosted version |
| One machine, private use | Docker, kept off the public internet unless sign-in is on |
| Several devices or teammates, already on Cloudflare | Cloudflare self-host |
| Full-time link building or deep history work | A suite with its own large index; OpenSEO is intentionally smaller |

Self-hosting saves the hosted version's 28% markup on each data request. That is a weak reason on its own at low volume. Better reasons are owning the project data, controlling sign-in, and being able to change the code.

### What the Cloudflare deploy does

The current route is clone, `pnpm install`, log in through Alchemy, fill in one env file, then `pnpm deploy:selfhost --yes`. That provisions the database, key-value storage and object storage, runs migrations and deploys the Workers.

Four things tripped me up or are easy to miss:

- **`corepack enable` failed with `EPERM` on Windows.** It tries to write into the Node install folder under Program Files. Corepack only exists here to supply pnpm, so run that one command from an elevated terminal or install pnpm another way.
- **R2 needs a payment method on file**, even if you stay in the free tier.
- **The app deployed, but every keyword search returned "An unexpected error occurred."** The cause wasn't the deploy. My DataForSEO account had a verified email and an unverified phone number. Check the data provider before debugging the Worker.
- **The API key is the long Base64 value**, which encodes the login and API password together. The bare password won't work.

### Connecting an agent

The endpoint is your deployment's hostname plus `/mcp`. Clients register themselves, open a browser and receive a token. That gives you two layers that can fail separately: the gate in front of the Worker, and OpenSEO behind it.

| Symptom | Likely cause | What to do |
|---|---|---|
| Client logs in but shows no tools | Access is in front and the client's redirect address isn't allowed | Turn on Managed OAuth; allow localhost and loopback for CLI agents |
| Web connector says it couldn't register | The web client's HTTPS callback isn't on the allowed list | Add that callback; localhost permission doesn't cover it |
| Works in the terminal, fails in the web app | Same as above; they use different callbacks | Test each client type separately |
| Sign-in needed again every session | Short grant, or an older version | Review the Access grant duration, then update OpenSEO |
| 404 or odd auth failure | Malformed URL, such as a double slash before `mcp` | Fix the URL first; it's the cheapest check |

I hit the registration failure, the repeated sign-ins and the pasted double slash. The first two rows' explanation comes from the OpenSEO and Cloudflare docs. I didn't isolate which setting caused my own repeated sign-ins.

When the localhost callback can't reach the client, some agents let you paste the callback URL back by hand. Do it promptly, because the pending sign-in expires.

### Credits are a design constraint

Every research call spends real money, so the workflow should avoid buying the same answer twice. OpenSEO's project context is the best feature for this. It stores the business overview, goal, competitors, key pages and a dated research log, and reading it is free. The bundled skills reuse research that is under 30 days old.

In practice:

- **Metrics on a list you wrote are the best value.** `get_keyword_metrics` accepts up to 700 terms. On one project the broad "related keywords" mode came back noisy, off topic and very large.
- **Grids multiply.** A 3x3 local rank grid is nine paid searches, and a 5x5 is 25.
- **Save the verdict, not just the rows.** "These buyer phrases have almost no volume, don't write posts for them" is worth more next month than the raw export.

### Where it stops

- **Volumes and traffic are estimates.** They rank opportunities. They don't report visits.
- **First-party data can be missing.** On my older version the Search Console tool failed with an output-schema error on several projects. That is a gap in evidence, never evidence of zero traffic.
- **The crawler can be blocked.** Cloud crawlers run from datacenter addresses, and firewalls challenge them. A page that returns 403 to a crawler may be fine for people and for Google.
- **Crawl warnings aren't causes.** See [[Agent-Run SEO Audits]] for what to do with them.

A nice detail for anyone building a checker: the same repo ships badseo.dev, a site where each page breaks one SEO rule on purpose and declares which issue it should trigger. A test harness compares the audit engine against that list. Point any crawler at it before trusting the crawler on a real site.

## For Agents

- Call `whoami` and `list_projects` before anything paid. Reuse the matching project; never create a duplicate.
- Read `get_project_context` first. If the log covers the question within 30 days, reuse it and say so.
- State the number of paid calls before running a grid, a multi-keyword batch or a repeated prompt check.
- Record country, language, device and date with every ranking.
- Write `unknown` for a failed or missing value. Never convert an error to zero.
- If tools are missing after sign-in, report an auth problem. Don't conclude the product lacks the feature.
- Ask before saving keywords or changing project settings.
- Finish by writing the verdict to the research log.

## Version Notes (as of December 2026)

- Hands-on notes come from a **v0.1.6** checkout (August 2026). The latest release is **v0.1.37** (21 December 2026), so check the changelog before copying an old fix.
- v0.1.17 made email and password accounts the default for new self-hosts. Existing installs keep their sign-in. The two modes hold separate user records, so choose before the first deploy.
- v0.1.19 and v0.1.20 fixed MCP sign-in for password accounts and the new Docker setup. v0.1.25 stopped Access-protected installs from dropping MCP clients on redeploy. v0.1.13 made Search Console errors clearer.
- With password accounts, the first visitor becomes admin. Register immediately after deploying.
- v0.1.33 renamed fields in `get_serp_results`: `position` replaces `rank`. Older skills may read the wrong key.
- The README now recommends a managed install through EveryApp, on a $5/month plan in your own Cloudflare account. Docker and direct Cloudflare remain supported.
- On Workers Free, the docs say audits stop at about 40 pages and some rank, local and AI checks can fail with "Too many subrequests." Use Workers Paid or Docker for full audits.
- The checked-out docs list $1 of trial credit and a $50 minimum top-up at DataForSEO. The hosted pricing page estimates about $0.05 per keyword search and $0.08 per backlink overview.

## Connections

- [[Agent-Run SEO Audits]] - the workflow that uses this data
- [[AI Search Visibility]] - why prompt checks need a different method from rank checks
- [[Cloudflare Cost Control]] - Workers limits and spend around self-hosted tools
- [[Cloudflare MCP Enterprise Reference Architecture]] - the wider pattern of putting MCP behind Access

## Open Questions

- Does upgrading resolve both the Search Console schema error and the repeated sign-ins? I haven't retested on a current version.
- At what monthly volume does the hosted plan beat the time spent maintaining a self-host?

## Sources

- [OpenSEO repository](https://github.com/every-app/open-seo) and [releases](https://github.com/every-app/open-seo/releases)
- [Cloudflare self-hosting guide](https://raw.githubusercontent.com/every-app/open-seo/main/docs/SELF_HOSTING_CLOUDFLARE.md) and [operations guide](https://raw.githubusercontent.com/every-app/open-seo/main/docs/SELF_HOSTING_CLOUDFLARE_OPERATIONS.md)
- [OpenSEO MCP docs](https://openseo.so/docs/mcp) and [pricing](https://openseo.so/pricing)
- [Cloudflare Access Managed OAuth](https://developers.cloudflare.com/cloudflare-one/access-controls/applications/http-apps/managed-oauth/)
- First-hand project notes, August-December 2026

---
tags: [seo, cloudflare, mcp, self-hosting, tooling]
last_updated: 2026-12-22
