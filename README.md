# Brendan's Work KB

A personal knowledge base I've been building while working at the intersection of AI, WordPress, and web agency ops. This is the research and thinking behind what I cover on [YouTube](https://www.youtube.com/@BrendanOConnellWP) and [my site](https://brendan-oconnell.com/).

Not a course. Not a tutorial series. A living wiki that compounds over time — frameworks I actually use, workflows I've actually built, patterns that come from being inside a real agency trying to make this stuff work.

## What's in here

```
wiki/
  ai-agents/        # Agent patterns, evals, design-to-code workflows,
                    # Notion vs Obsidian architecture, agentic commerce
  agency-ai-role/   # What the AI integrator role actually is, first 30 days,
                    # second brain gameplan, coding standards, launches and handoff
  astro/            # Astro for client sites, CMS choice, visual editing, migration
  cloudflare/       # Cloudflare AI platform, agent architecture, EmDash, cost control
  digital-anchor/   # Digital Anchor positioning, buyer language, offer strategy
  design-to-dev/    # Figma-to-code pipelines, Figma design systems, workflow audits, SIPOC, value stream mapping
  forecasts/        # AI scenario forecasts
  interests/        # Case studies worth studying
  reading-logs/     # Longer research briefs for offline reading
  seo/              # Agent-run SEO audits, self-hosted SEO tools, AI search visibility
  team-adoption/    # Getting non-technical teams to actually use AI
  team-rag/         # RAG architecture, access control, ingestion pipelines
  tooling/          # n8n, video production, scriptwriting, agent tools
  wordpress/        # Agents in WordPress: Bricks, Elementor, block themes,
                    # abilities and MCP, malware response
```

**Start here:** the [wiki index](wiki/_meta/_index.md) has a table that maps common jobs to the right article.

## How I use it

Articles are written in Obsidian-compatible Markdown with `[[wikilinks]]` between related topics. The goal is density — every article should teach something, not just summarize it.

Newer articles also have a **For Agents** section with rules a coding agent can follow directly, and **Version Notes** that keep fast-changing facts apart from the lasting ideas.

When I cover a topic on YouTube, the relevant article(s) are usually already in here or get added after. Think of it as the unedited version of the video.

## How the system works

The repo is both a GitHub-backed Obsidian vault and an LLM-readable wiki. The basic loop is:

1. **Research** — collect useful sources, docs, transcripts, or messy notes into `raw/`.
2. **Compile** — turn that raw material into focused wiki articles under `wiki/`.
3. **Connect** — use `[[wikilinks]]` and `wiki/_meta/_index.md` so the knowledge stays navigable.
4. **Query** — ask the agent to consult the wiki first, then do new research only where there are gaps.
5. **Output** — save reusable deliverables, diagrams, drafts, or demos in `output/` when they are useful beyond one session.

![Second brain architecture diagram](output/second-brain-architecture.svg)

## Links

- YouTube: [youtube.com/@BrendanOConnellWP](https://www.youtube.com/@BrendanOConnellWP)
- Site: [brendan-oconnell.com](https://brendan-oconnell.com/)
