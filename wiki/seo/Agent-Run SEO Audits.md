# Agent-Run SEO Audits

> An agent can collect SEO evidence quickly. The audit is only useful if it separates what is broken from what is holding the business back, then measures whether the change worked.

## Overview

Agents are very good at producing SEO fixes. They'll trim titles, add schema and draft twenty posts in an afternoon. That creates a specific trap: the site gets steadily more correct while the business still can't be found.

I've seen both sides on small-business sites. One content site had dozens of posts and a clean crawl, yet ranked for only a few dozen keywords. On a local service site, a rebuild plus business address and hours still hadn't produced local rankings when I last checked. In both cases "fix the warnings" was the wrong level of diagnosis.

The mental model I use now has four gates, in order: **can Google reach it, does a page deserve to answer the query, is the business a credible candidate, and can we tell if anything changed?** Work on a later gate does little while an earlier one is closed.

## Key Concepts

### 1. Baseline before touching anything

Record these with a date, country and language:

- Queries the site ranks for, with the URL that ranks
- Search Console clicks, impressions and indexed pages
- Referring domains
- Business Profile state: verified, primary category, address type, pin, reviews
- Leads by source, even if that's a manual count

If analytics or Search Console isn't connected, connecting it is the first recommendation. On more than one project I found neither was in place, so nobody could have proved that earlier work helped or hurt.

### 2. Technical pass: look for blockers, not a score

Check status codes, redirects, canonicals, index directives, the sitemap, internal links and whether content exists in the served HTML. Sort findings into three piles: **blocks discovery, wastes a good page, housekeeping**.

Real defects worth finding on otherwise tidy sites included orphaned landing pages with no internal links, duplicate canonical and social tags from two components both writing the head, a sitewide share image that returned 404, and a brand suffix that pushed more than half the titles past the intended length. Each was a template problem. Fix the template once; don't edit pages one by one.

Migrations deserve their own check. A site that moved platforms without redirects has thrown away whatever its old URLs earned. Pull the old sitemap and test every address. If the server rejects the agent's fetch, use a normal browser before concluding the sitemap is gone.

### 3. Map intent before keywords

Give each query one page and each page one job. Then look at the live results: if they're all maps, lists or videos, a service page probably isn't what searchers want.

Low difficulty isn't the same as useful. A game-list keyword with thousands of searches can bring readers who never buy. In one review, a supplied list of polished "buyer intent" phrases mostly showed 0-10 searches a month. Those phrases belonged in the copy of an existing service page, not in a post each.

Check existing titles before proposing new posts. Refreshing the page that already covers a topic beats publishing a second page that competes with it.

### 4. Treat local as a separate system

Google describes local ranking in terms of relevance, distance and prominence. You can't edit distance. A city page won't make a business close to a searcher, and website changes don't fix an incomplete or unverified profile.

Check in this order: verification and eligibility, primary category, address or service-area setup, pin position, reviews, then the website link. Service-area businesses that don't see customers at their address should hide it. I found one profile with no reviews, few photos and a map pin in the wrong place, while its website was being tuned.

Measure from several points around the service area. "Not in the pack" at one coordinate says nothing about the next suburb.

### 5. Plan content around evidence you own

Agents write competent average answers. What they lack is the material that makes a page worth ranking: photos, prices the owner agrees to publish, process, local detail, real constraints. Ask for that first.

City pages are the clearest test. They hold up when each describes different work, conditions or examples. If swapping the city name leaves the page true, it's a doorway page.

Publish at a pace the owner can review, and use honest publication dates.

### 6. Measure in the right order

Look for indexing first, then impressions, then position, then clicks, then leads. Keep a change log so movement can be tied to something. I treat four weeks as a first look at new pages, not a verdict.

## When Fixes Don't Move Rankings

| What you see | Likely gate | Next check |
|---|---|---|
| Pages aren't indexed | Reach | URL inspection, sitemap, internal links, old redirects |
| Indexed, no impressions | Intent or demand | Does anyone search it? Do the results show this page type? |
| Impressions, poor position | Usefulness or credibility | Compare page substance and links with the top results |
| Good position, few clicks | Presentation | Title, snippet, ads and map results above it |
| Ranks for the brand only | Credibility | Mentions, links, reviews, distinct service pages |
| Organic is fine, map pack isn't | Local system | Profile, category, reviews, distance |
| Traffic, no leads | Offer | Page promise, contact path, wrong audience |

If none of these can be answered, the finding is "we can't tell yet." That's more honest than another round of metadata edits.

## Where Agent Output Is Weak

- **Causation.** It sees a warning beside a poor ranking and writes "because."
- **Prioritisation.** Twenty equal findings feel thorough and leave the owner with no decision.
- **Local truth.** Drafted neighbourhood details sound plausible and need checking by someone who knows the place.
- **Image and proof accuracy.** I've had to replace images whose alt text described something else, and agents will happily keep demo testimonials or invented prices from a template.
- **Absence claims.** A failed lookup turns into "not ranking" unless you forbid it.
- **Checking its own work.** Verify live URLs after deployment. A passing build proves little about production.

OpenSEO's audit skill handles this better than most prompts. It demands a shortlist of five to ten candidates, allows one to three recommendations, and makes the report explain why the runner-up lost.

## For Agents

- Save a dated baseline before editing. If a source is unavailable, name the gap.
- Check the live site, not only the repository.
- Lead with no more than three recommendations. Put everything else in a checked list with a reason.
- For each recommendation give the URL, evidence, exact change, expected mechanism and main uncertainty.
- Never say a fix "will" raise rankings. Never present search volume as expected visits.
- Search existing content for the target query before proposing a new page.
- Mark local facts, credentials, prices and testimonials for owner confirmation.
- Never recommend fake reviews, review gating or keyword-stuffed business names.
- After deployment, fetch every changed URL and confirm status, canonical and indexability.
- Set the date and the metric for the follow-up check.

## Version Notes (as of December 2026)

- Skill behaviour described here is from the OpenSEO skills installed locally in autumn 2026. Limits and tool fields change between releases.
- Google recommends keeping site-move redirects for at least a year, and says medium-sized sites can take a few weeks or more to settle.

## Connections

- [[OpenSEO Self-Hosted SEO Stack]] - the data source and its limits
- [[AI Search Visibility]] - the parallel question for AI assistants
- [[WordPress to Astro Migration]] - where redirect and metadata losses usually start
- [[Staging-to-Live Launches and Client Handoff]] - the launch checks that protect a baseline
- [[Agent Evals and Monitoring]] - the same measure-first habit applied to agents

## Open Questions

- Which changes on low-authority local sites produce measurable movement first? I don't yet have clean before-and-after data.
- How much original owner input does an agent-drafted page need before it outperforms a generic one?

## Sources

- [Google: how local ranking works](https://support.google.com/business/answer/7091)
- [Google: service-area businesses](https://support.google.com/business/answer/9157481)
- [Google: site moves with URL changes](https://developers.google.com/search/docs/crawling-indexing/site-move-with-url-changes)
- [OpenSEO repository](https://github.com/every-app/open-seo)
- First-hand project notes, May-December 2026

---
tags: [seo, ai-agents, workflow, local-seo, content]
last_updated: 2026-12-22
