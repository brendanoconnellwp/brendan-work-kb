# Building a Personal Scriptwriting Skill

> Your transcripts teach an agent how you talk. Your analytics teach it what works. Keep those separate, then add a third thing neither source contains: the habits you want to lose.

## Overview

Ask a model to "write in my voice" from a few samples and you get a caricature. It repeats your catchphrases, copies your verbal tics and still sounds like a model.

I built a scriptwriting skill from my own YouTube channel: 101 transcripts and about 244,000 words, plus a Studio export. The skill is useful because each file answers one question:

- **Voice:** how do I sound?
- **Playbook:** which topics, titles and openings do well?
- **Target:** which of my habits should a good take leave out?

I missed the third one at first. A voice profile is descriptive. A script is aspirational. If you don't tell the model the difference, it writes your worst habits into every video.

## Key Concepts

### The pieces

| File | Contains | Who controls it |
|---|---|---|
| `creator.md` | Audience, topics, proof you can claim, preferences | You, by hand |
| `voice.md` | Sentence rhythm, openings, transitions, phrases, humour, habits to break | Generated, then edited by hand |
| `catalog.md` | What you've covered and where you stand | Generated from transcripts |
| `playbook.md` | Patterns from views, click rate and retention | Generated from analytics |
| `exemplars/` | A few of your best passages | Chosen by you |
| `SKILL.md` | The procedure and output format | You |

Hand edits beat regenerated text. If you rerun the voice step, carry your corrections forward, because those corrections are the most accurate part of the file.

### Get the voice right first

Start with real speech, not blog posts or cleaned scripts. Automatic captions are good enough for rhythm and word choice. Weight recent videos more heavily when your style has changed, and expect some captions to be missing or unusable.

Ask for evidence with every claim: a frequency, a short quote, a note about when the pattern appears. "Casual and friendly" is useless. "States the plan once at the top, then follows the tool's interface instead of numbered steps" can shape a script.

One trick helped more than another page of adjectives: a **calibration pair**. Put a paragraph of generic AI script beside the same content in your voice. The contrast shows the model what to remove as well as what to add.

### Use analytics for choices, not delivery

My channel data changed where I spend effort. The top fifth of videos had a median click-through rate of 7.6%, against 3.0% for the bottom third. Average percentage viewed ran the other way: 16% for the top group and 23% for the bottom.

So the winners weren't holding a larger share of each video. They were earning more clicks and reaching far more people. For this channel, topic and packaging deserve more work than polishing every sentence.

That's a correlation from one channel. Longer videos also tend to have lower percentage viewed. Run your own numbers before borrowing the conclusion.

### Break habits without flattening the voice

I split my patterns into three groups:

- **Limit:** fillers such as "you know" and "kind of." One per section at most, none in the hook.
- **Replace:** "pretty cool" and "super useful" become the specific thing that was cool or useful.
- **Keep:** honest hedges, one-word reactions, dry humour and run-on rhythm.

The Keep list matters as much as the bans. "I'm not sure" can be the most truthful line in a tutorial. Remove every imperfection and you're back to generic narration.

### Give the reader and the editor different pages

My first script format put `[SCREEN]`, `[B-ROLL]` and `[VERIFY]` tags inside the spoken text. It was thorough and hard to read aloud. My feedback was that the tags got in the way.

Make two views from one script:

1. **Read version:** section headings and spoken lines only. Use a visible blank such as `___` for a number I must supply.
2. **Production sheet:** shots, clicks, on-screen text, sources and unresolved facts, in the same section order.

If a claim isn't verified, the spoken line must also change. Either soften it honestly or leave a blank. Moving a warning to page two while the confident claim stays on page one is worse than the inline tag.

My public kit still uses inline tags by default. The split is a preference from use, so ask for it explicitly or change the format rule.

### Decide the angle before drafting

A full script is an expensive way to discover a dull idea. The skill offers a few angles with different promises, checks the catalog for overlap, and waits for a choice. Then it writes hooks, then the script.

This also prevents a common failure: a polished draft about something the channel already covered last year.

## Publish a Version Without Publishing Yourself

The skill's method is worth sharing. Its inputs often aren't. Transcripts can mention clients, analytics are private, and research files may profile other creators.

My release script follows a safer pattern than "delete the sensitive files":

- Copy from an **allowlist**. Unknown files stay private by default.
- Remove marked private blocks from shared instructions.
- Replace researched creators with neutral labels.
- Refuse to continue if transcripts, analytics, drafts or known names appear in the output.
- Show a diff and stop. A person commits and pushes.

Name checks need a maintained list, and they can't recognise an identifying story with the name removed. Read the diff as a stranger would. Rewrite anything specific enough to point at one person.

People who use the public template should keep their own copy private once they add transcripts and analytics.

## When a Skill Is Worth It

**Build one** when you publish regularly, have enough real speech to find patterns, and keep making the same corrections.

**Use a short prompt instead** for a one-off video or when your style is still changing every week. With few transcripts, write the creator file by hand and add three samples. A generated profile will overstate accidents.

## For Agents

- Read `creator.md`, `voice.md`, the catalog and the playbook before proposing ideas.
- Treat observed habits as data. Apply the "break" list before the phrase list.
- Offer angles, then stop until one is chosen.
- Never invent a result, personal story, number, client or opinion for the speaker.
- Return a clean read version and a separate production sheet.
- Check version, price and feature claims against current sources. Soften or blank anything unresolved in the spoken line.
- Don't use a signature phrase just because it appears in the profile. Match its natural frequency.
- When the same correction arrives twice, propose an edit to the rule file, not only to the draft.
- Before public release, copy from an allowlist, scan the result, show the diff and wait for approval.

## Version Notes (as of December 2026)

- The transcript set covers October 2022 to August 2026; 94 of 101 videos had usable captions.
- The public kit estimates one to two hours for setup and suggests refreshing the voice file about twice a year.
- Its template code is MIT licensed. The bundled example based on my channel is excluded from that licence.

## Connections

- [[AI Video Production Workflow]] - what happens after the script is approved
- [[HyperFrames]] - turning a storyboard into designed motion
- [[06-anti-slop-design-taste]] - the visual version of banning generic defaults
- [[Digital Anchor Positioning]] - how videos feed written notes and service pages
- [[Agent-Agnostic Workspaces]] - keeping instructions portable between agents

## Open Questions

- Do scripts written this way improve clicks or retention? I don't have enough published videos to say.
- How often should the voice file change before it starts chasing recent drafts instead of real speech?

## Sources

- [YouTube Scriptwriter Kit](https://github.com/brendanoconnellwp/youtube-scriptwriter-kit)
- First-hand project notes, August-December 2026

---
tags: [tooling, youtube, writing, ai-agents, workflow]
last_updated: 2026-12-22
