# Autonomous Research Agents

> An agent that researches while you sleep is easy to start and hard to trust. The work is in the queue, the evidence chain and the reviewer's time, not the writing.

## Overview

In August 2026 I built a research agent for historiography, in a field I know well enough to catch it out. Each night it picks topics from an agenda, searches open scholarly sources, saves the evidence, writes linked notes, and opens a pull request for review.

The first notes were good. The problems came afterwards: the queue grew faster than anyone could read, the wiki had plenty of pages and few working links, and "more notes" turned out not to be what a historian needs.

The durable idea: **generation is cheap, so design around the scarce thing, which is expert attention.**

## Key Concepts

### The shape that worked

Each run is one durable pipeline: plan the searches, gather sources, save evidence, triage for relevance, extract each source's argument, write notes, open a PR, propose follow-ups. It runs as a Cloudflare Workflow, so a failure resumes at the broken step.

I ran the whole thing locally first, with one topic and a real review, before deploying anything. If the writing hadn't been good enough, no infrastructure would have saved it.

### Agenda and queue

The agenda is a table of topics from three sources: my starting questions, ones I add, and ones the agent proposes. Each has a **lens** that changes how the topic is researched: the scholarly debate, primary sources, or a broad survey. Lenses came from noticing that every run looked alike, whatever the topic.

Three rules keep the queue healthy:

- Claim items explicitly, and return them if the run fails. Otherwise failures sit in "running" forever.
- Cap topics per night and model calls per run.
- Show what will run next, and why. The first interface left me unsure which topics it had picked.

### The pending list will grow without limit

Every run proposed three to five follow-ups. Three runs a night means up to 15 topics in and three out. By early September the agenda held 258 topics against 85 runs. That isn't curiosity, it's a leak.

The fix was a **janitor** step before each night's claim. When more than 12 topics are waiting, a model sees the queue *and* the list of existing notes. It merges near-duplicates, shelves what's already covered or too narrow, ranks the rest, and keeps at most 20. Shelved topics stay on record, so you can disagree later.

I also gave the writing step the note inventory and the queue, so it proposes fewer things that already exist. Matching on exact slugs had missed topics that were the same idea in different words.

### Retrieval decides what the agent can think

Bad retrieval produces confident notes about the wrong sources. What I found:

- **Ranking by popularity hides the interesting material.** Sorting by citation count or downloads favours the canon and buries obscure primary sources.
- **An abstract isn't the paper.** The agent mostly analysed metadata and abstracts, even when it had saved a PDF. Record what was actually read: metadata, abstract, partial text or full text.
- **Cloud requests share a reputation.** A scholarly API that worked from my laptop refused requests from Workers, because its free quota was pooled by IP address. It asked for a wait of nearly 23 hours. Cap any `retry-after`, use an API key, and have a second source.
- **Start with exact search.** Names, titles, identifiers and accents matter more to a historian than semantic similarity. Add embeddings when a real query set shows the need.

### Provenance is a chain, not a footnote

The rule: no claim without a citation, and no citation without captured evidence.

claim → citation → catalog record → saved copy with retrieval date → original URL

Captures are stored by content hash and never edited. The wiki lives in Git as plain Markdown, so it outlives the software. The agent works on a branch and never commits to `main`.

When the model leans on background knowledge, it must flag the sentence as unverified. A later pass can earn the flag's removal with evidence, correct the sentence, or leave it. **Flags are a work list. A page with none isn't proven; it may just be overconfident.**

This proves a source *exists*, not that it *supports the claim*. That still takes a reader.

### Library or wiki?

I built a wiki and learned I also needed a library.

| | Wiki | Library |
|---|---|---|
| Holds | The agent's synthesis | The sources |
| Answers | "What's the debate?" | "Where's the document that says this?" |
| Main risk | Plausible but wrong | Incomplete coverage |
| Trust | Needs review | Trust the source, check the text extraction |

Keep them visibly separate. Generated prose must never look like a source, or the agent will end up citing itself.

Links need their own upkeep too. Three days in, only 23% of the wiki's links resolved. Some of that was naming: links used titles while files used slugs, which aliases fixed. The rest was structural. Every note linked to the big shared topics and no run ever chose to write them. A nightly pass now creates a short, flagged stub for any missing page with two or more inbound links. Broken links turned out to be a ranked list of what to write next.

### Expert review by exception

I enjoyed reviewing the first PR closely. That doesn't scale, and pretending it does produces rubber stamps.

On a related history project, automatic matching produced about 250 entity links to check. Nobody wants to do that one at a time. What works:

1. Score everything automatically.
2. Bulk-accept the confident group.
3. Send people only the doubtful ones, and the places where **two independent methods disagree**.
4. Bring back accepted items if later scoring doubts them.

In that project, comparing a rule-based tagger with a model over 984 records left 146 disagreements to review.

Batch the output too. One rolling PR a week beats one per topic. And capture the expert's offhand reactions: a passing remark about a pattern in the notes became one of the better research questions.

### Evaluation

Counting notes measures activity. Better questions:

- **Known-item search:** does a document you know is there appear in the top five? Mine found 16 of 16.
- **Coverage:** four exploratory Spanish queries exposed gaps, and one returned nothing. That was the more useful test, because it showed the gap.
- **Citation support:** sample claims and check them against the saved source.
- **Usefulness:** did someone open a relevant document they wouldn't have found?

I wrote those 16 queries myself, from records I knew were there. That makes them a regression test, not evidence that historians would find it useful.

## When to Build One

**Yes, if** the subject has open sources, the questions keep evolving, someone can judge the output, and a weekly review will really happen.

**No, if** you need one answer (run a one-off deep research task), nobody on hand can spot errors, or the key sources are paywalled. For living people, legal matters or medical claims, require a named document for every statement and human review of all of it.

## For Agents

- Check existing notes and the pending queue before proposing a topic. Propose fewer, better ones.
- Never cite a source you haven't captured. State whether you read metadata, an abstract or the full text.
- Mark background knowledge as unverified. Never remove a flag without evidence.
- Write to a branch. Never merge your own research.
- Never use generated notes as evidence for new notes.
- Reuse existing page titles and aliases when linking.
- Cap topics, model calls and waits. Return failed work to the queue.
- Tell the reviewer what to doubt first.

## Version Notes (as of December 2026)

- Workflow steps default to a 10-minute timeout per attempt. One big "gather" step exceeded it. Four smaller steps, with PDF downloads optional, didn't.
- Reasoning models spend output tokens on thinking. With an 8,192-token limit, one returned an empty answer. Raising the synthesis limit to 32,000 fixed it.
- The library rebuild was tested locally against a copy of the real catalog. My notes don't show it live, so treat it as a tested design.

## Connections

- [[Agent Architecture Patterns on Cloudflare]] - the Workflow, D1 and R2 pieces behind the pipeline
- [[Cloudflare Cost Control]] - budgets for agents that create their own work
- [[Agent Evals and Monitoring]] - checking quality after launch
- [[Human-Agent Interface Patterns]] - more on review by exception
- [[Team RAG Architecture Overview]] - retrieval choices for a shared library
- [[Second Brain Gameplan]] - where a research wiki fits in a personal system
- [[Workflow-to-Agent Decision Framework]] - deciding whether it should be autonomous at all

## Open Questions

- Can an agent tell when a topic is *finished*, and stop proposing neighbours?
- What sample size makes citation checking meaningful without wearing out the expert?
- Would historians use the library without the generated notes?

## Sources

- [Workflows: sleeping and retrying](https://developers.cloudflare.com/workflows/build/sleeping-and-retrying/)
- [Workflows limits](https://developers.cloudflare.com/workflows/reference/limits/)
- First-hand project notes, August-November 2026

---
tags: [ai-agents, research, workflow, knowledge-base, evals, cloudflare]
last_updated: 2026-12-22
