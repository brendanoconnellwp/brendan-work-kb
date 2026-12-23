# Building a Visual Editor for Astro

> Make the source files the only truth, make every edit the smallest possible text change, and most of the hard problems turn into ordinary ones.

## Overview

I have been building a browser-based visual editor for Astro: click an element on the page, change it, and the `.astro` file changes. It is unreleased, so this is about the engineering, not the product.

Visual builders usually own your content in their own format and export code from it. A code-first editor turns that round. The repository is the document and the editor is one more tool that touches it, beside a code editor and a coding agent.

## Key Concepts

### Source mapping

To edit a clicked element, you need its exact position in a file. I parse each `.astro` file with Astro's compiler for positions, and a development-only integration adds location attributes to the rendered HTML, plus comment markers around component instances. Astro has its own source attributes, but the dev toolbar strips them, so they were not dependable.

Three cases need a decision:

- **Loops.** Ten cards come from one template node. Selecting any card edits the template, and the interface must say so.
- **Components.** Clicking a button inside a card could mean this instance or the component everywhere. Make entering a component an explicit step.
- **Code.** Some output comes from expressions the editor cannot model. Show it, label it as controlled by code, and never rewrite part of it.

Check that the instrumentation changes nothing. On one site of 11 static pages, with 2,564 elements, the HTML was identical once the markers were removed.

### Minimal diffs

An edit is a file, a position, the text expected there, and the new text. If the expected text is not there, the edit is refused, not merged. The result is parsed again before it is written, and undo is the reverse edit.

The tempting alternative is to parse the file, change the tree and print it back. A printer reformats everything it touches, and a one-word change becomes a diff across the whole file. Developers will not accept that.

The test for this is strict and cheap: edit, undo, compare bytes. Across 364 Astro files from six repositories, 4,079 edits undid byte for byte. The same test on 3,070 content files passed too.

The bugs were in the details of text:

- A byte order mark at the start of a CSS file shifted every position by one, so edits landed one character off.
- Non-breaking spaces were collapsed during inline text editing.
- An insertion and a replacement at the same position gave different results depending on their order.
- A slow style save applied to whatever element was selected by the time it finished. Bind an edit to its target when the user makes it.
- One stuck write froze every later edit. Queued work needs a timeout.

### Opening existing repositories

An editor that only works with its own starter is a template with extra steps. Conventions can make a project nicer to edit, but they must never be required. Detect what is there: plain CSS or Tailwind, which breakpoints, which package manager. Expect files to change behind your back too. Edits by an agent or another editor should become undo steps, and a branch switch should start tracking afresh.

### Let Astro do the reloading

I tried to suppress some of Astro's and Vite's hot reload handling to keep the canvas calm. It caused stale CSS and left newly added components unstyled until a restart. What worked was leaving their handling alone and showing the style change in the page at once, then letting the real one replace it. The instant version took about 70 ms and the real CSS about 130 ms locally.

### Breakpoints

People arrive with one of two mental models, so follow the project:

- Plain CSS projects: desktop as the base, with smaller sizes overriding downward.
- Tailwind projects: mobile as the base, with sizes read from the project's own breakpoints.

Link the canvas width to the active breakpoint, so what you see is what you are editing. When writing a rule, reuse the project's matching media query instead of adding another.

## Running It in Containers

A dev server needs a real filesystem and processes, so a Worker cannot host it. Each open project gets its own container.

**Containers that never slept.** The platform's idle stop would not act while a process it had started was running, and my agent process is always running. One instance stayed up for about 28 hours. The fix was to handle the idle event and stop the container myself. Memory is billed as provisioned for as long as the container is awake, so idle time matters more than CPU.

**Traffic that did not count as activity.** Preview traffic went through a tunnel that bypassed the object tracking idleness. An active user could look idle. The editor now sends an explicit keepalive with its own cut-off.

**Sleep erases the disk.** Back up on a timer when files changed, after Git actions, and before sleeping. A platform rollout can kill a container without calling your hook, so the timer matters. Two backup bugs to avoid: an exclude pattern meant for a cache folder inside `node_modules` dropped all of `node_modules`, and old backups were never deleted because the expiry was only metadata.

**Half-installed packages.** A killed install leaves folders that npm later trusts. Delete `node_modules` and start again.

### Session death and diagnosis

The worst bug was a session that dropped to "Connection lost" while the platform still reported the container as running. It happened when a coding agent ran a production build, a headless browser and a preview server beside the dev server. Memory is the suspect, but **I have not proven it**: a local replay peaked around 400 MB and did not fail.

What that taught me is to build diagnosis before you need it:

- Send a small health snapshot with each keepalive: memory, limits, out-of-memory kills, largest processes. Keep the recent ones outside the container.
- Record the exit code beside the last snapshot. Code 137 means the process was killed, often for memory.
- Ping idle WebSockets. Quiet ones were closed after about 100 seconds.
- Have one command that explains a container's state in plain language, and never wakes a sleeping one.

### Security of a hosted shell

Opening a repository means running its code: install scripts, build plugins, whatever an agent types in the terminal. Assume all of it is hostile. Everything in one container shares a trust zone, so deleting a secret from an environment variable does not hide it from other processes under the same user.

Before other people use such a tool, it needs:

- One container per project, and a low-privilege user for project code
- Short-lived Git tokens limited to one repository
- Previews on a separate domain from the editor, with the frame sandboxed and message origins checked
- Session cookies instead of tokens in URLs, and origin checks on every socket
- Resolved file paths checked against the project root, with `.git` refused
- User input never passed to Git where it could be read as an option
- No credentials inside backups

## When to Build One

Build your own only if editing the code directly is the point. If clients just need to change text and images, a form-based CMS is far less work: see [[Choosing a CMS for Astro]]. If they need free layout control and do not care about the code, a WordPress builder already does it. Study open-source editors such as Onlook first. I began with a spike on an existing MIT-licensed one.

## For Agents

- Never rewrite a whole file to make a visual edit. Change the smallest range.
- Verify the expected text at the position before writing. If it differs, stop and re-read.
- Test every edit type with edit, undo and a byte comparison, including files with CRLF and a byte order mark.
- Do not run a production build or preview server in the dev server's output folder or port.
- Treat repository code as untrusted. Keep long-lived credentials out of its container.
- When a session dies, collect exit code and memory history before guessing.

## Version Notes (as of December 2026)

- Built and tested against Astro 7. Its compiler gives positions but no way to print a file back.
- Cloudflare Containers bills memory and disk by provisioned size and CPU by active use. Instance types run from 256 MiB to 12 GiB of memory.
- `wrangler dev` could not run containers on Windows for me.

## Connections

- [[Choosing a CMS for Astro]] - the simpler answer for most clients
- [[Astro for Client Sites]] - the kind of project this editor opens
- [[Cloudflare Computer Agent Runtime]] - a related approach to giving agents a machine
- [[Cloudflare Cost Control]] - keeping idle resources from running up a bill
- [[Agent Architecture Patterns on Cloudflare]] - splitting coordination from the container
- [[Working Effectively with Coding Agents]] - agents share the same files as the editor

## Open Questions

- What actually killed the session, and would a memory cap on terminal processes have prevented it?
- How much loop and expression editing can be offered before users stop understanding what they are changing?

## Sources

- https://developers.cloudflare.com/containers/pricing/
- https://docs.astro.build/en/guides/upgrade-to/v7/
- First-hand project notes, September-December 2026

---
tags: [astro, cloudflare, ai-agents, workflow, cms]
last_updated: 2026-12-22
