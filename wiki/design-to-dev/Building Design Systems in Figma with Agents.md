# Building Design Systems in Figma with Agents

> Build relationships before screens: tokens point to tokens, components use those tokens, and sections use component instances. Then a brand change is an edit, not a rebuild.

## Overview

An agent can draw a convincing Figma page in minutes. That's also the easiest way to end up with hundreds of layers carrying loose hex values and one-off spacing.

I used agents to build a section library with about 206 variables and roughly 52 section patterns on a free Figma plan. The work that paid off was invisible in screenshots: a semantic colour layer, consistent sizing rules and real instances. The time went into Plugin API layout behaviour that looked wrong for no obvious reason.

The mental model is a dependency chain:

**source values → palette → semantic tokens → components → sections → pages**

Each layer should reference the one before it. If a section uses a raw colour, the chain is broken there.

## Key Concepts

### Variables: name the job, not the shade

I used separate collections for colour source, palette, semantic colour, spacing and type. Every semantic colour is an alias. A card uses `surface` or `text-muted`; it doesn't know which blue or grey sits underneath.

That layer earns its keep when modes are unavailable. On my free-plan file, adding a second mode failed with `Limited to 1 modes only`. I kept one light mode and wrote the intended dark value into each semantic variable's description. If the file later moves to a plan with modes, dark mode becomes a set of alias changes. Components stay put.

Two practical notes:

- Numbers can be variables too. Bind the four individual corner-radius fields, since a single `cornerRadius` binding isn't available.
- A failed setup can leave an empty collection behind. Check for debris before retrying, or you'll build duplicates.

### OKLCH ramps are generated, not live

OKLCH is a good way to plan a colour ramp because lightness is easier to control across hues. My script stores hue, chroma and lightness inputs, calculates each step, then writes ordinary colours to Figma.

There are three limits to understand:

1. **Figma won't recalculate them.** Changing the source numbers does nothing until the script runs again. In CSS, `oklch()` and relative colours can keep that relationship live.
2. **Chroma is a ceiling.** Some hue and lightness combinations fall outside sRGB. My script reduces chroma until the colour fits, preserving hue and lightness.
3. **Fixed stops can cross a dark base colour.** My "semi-dark" stop sits at 0.48 lightness. A brand colour darker than that ends up darker than its own semi-dark step.

So inspect the ramp with real brand colours, and test text contrast separately. Printed hex captions are just text and go stale after a regeneration.

### Component sets need a budget

Variants multiply. My button set has eight styles, three sizes and four states, which makes 96 components. That's manageable when generated and miserable to repair by hand.

Use variants for differences a designer selects. Use properties for text, icon and visibility. Keep links and ghost buttons separate if their layout behaviour differs, even when they look similar.

Make atoms and repeated molecules into components. I kept full sections as **frames built from component instances**. A designer needs to remove a card or add a row, and Figma won't let them add or remove children inside an instance. A section locked inside a component gets detached at once.

If a section already exists as a component, create an instance and detach that. It unwraps one level and preserves nested instances and bindings.

### Auto-layout traps

| Symptom | Cause | Fix |
|---|---|---|
| Frame stops growing with its content | `resize()` switched sizing to fixed (observed) | Set the relevant sizing mode back to `AUTO` after resizing |
| Fill-width child collapses | Parent hugs content while the child tries to grow | Give the parent a fixed main-axis size |
| Fill sizing throws an error | Node isn't inside auto-layout yet | Append first, then set `layoutSizingHorizontal` |
| Item appears far from its section | Children of a Figma section use local coordinates | Position relative to the section |
| Rotated icon shifts out of place | Rotation changes its layout box | Wrap it, or draw the rotated version |
| Text property won't update | Instance property keys include an ID suffix | Read `componentProperties` and match the key by prefix |
| Component lands on the wrong page | Creation uses the current page | Set the page explicitly, then verify the parent |

Order matters: create, append, set layout mode, set sizing, then add content. Read the properties back. Two nodes can look identical in a screenshot while one is fixed and will break with longer text.

### Official MCP or console MCP?

Choose by the job:

- **Official Figma MCP:** hosted sign-in, design context for code, Code Connect and supported write tools. Best default for turning a finished design into code.
- **Figma Console MCP:** a community server using a desktop bridge. In my work it was better for bulk variables, repeated Plugin API operations and inspecting the open file.

They can coexist, but use one writer at a time. For the full comparison, see [[Figma Console MCP Design System API]].

The free-plan decision is mostly about read limits. Figma documents 20 official MCP calls a month for Starter and for View or Collab seats, though several write tools are exempt. An agent that reads after each edit can burn through that quickly. The console server's local bridge uses the Plugin API instead.

### Verify data before pixels

One screenshot method returned stale or missing results for new nodes, while plugin capture worked. If an image contradicts the edit, inspect the node before changing the design again.

Images were another bottleneck. In my setup, JPEG payloads over roughly 26 KB timed out through the bridge. Upload a small set, reuse the image hash, and change the crop. Don't build a pattern library around dozens of large image uploads.

## Building a Section Library

1. Agree on the rendered direction. Two visual options produce better decisions than a paragraph about "modern."
2. Create tokens and a specimen page.
3. Build and test atoms with short, long and missing content.
4. Make three different sections. Fix the system gaps they reveal.
5. Expand to the full library.
6. Assemble one real page, then replace the brand colours as a test.

Step six finds missing states. Mine exposed an absent outline button for dark backgrounds, something a sheet of isolated buttons hadn't made obvious.

**Don't build this for a single landing page.** A small token set and a few components will do. A section library makes sense when several people or projects will reuse it.

## For Agents

- Read existing collections, styles and components before creating any.
- Never bind components directly to palette colours. Use semantic variables.
- Test whether the file accepts another mode before planning around modes.
- Rerun generated ramps after changing their inputs, then update specimen labels.
- Append a node before assigning fill sizing. Recheck sizing after every `resize()`.
- Filter searches by node type and parent. A matching name isn't enough.
- Build sections from instances. Report raw fills, detached copies and unbound spacing.
- Verify properties, then capture the node. Limit visual repair loops to three before reassessing.
- Work in small batches and return created node IDs within the session. Never reuse them in a later session without checking.
- Don't delete collections or pages you didn't create.

## Version Notes (as of December 2026)

- The mode error is a first-hand observation from August 2026. Figma's plan page lists up to 10 modes on Professional, 20 on Organization and unlimited on Enterprise.
- The same page describes Starter as one team with three files and no shared libraries. Keep foundations and sections in one file.
- Official MCP daily limits for Dev and Full seats vary by plan and may change. Check the current limits page before a long run.
- Console MCP docs list 158 local tools. Its plugin import is separate for each Figma account, and multiple running servers can leave the plugin attached to an old one.

## Connections

- [[Figma Console MCP Design System API]] - tool comparison and token API details
- [[Figma MCP Design-to-Code Pipeline]] - moving finished designs into code
- [[Bricks Components and Design Systems]] - the same hierarchy inside a page builder
- [[Core-First Block Themes]] - mapping tokens to WordPress
- [[Claude-Powered Dev Workflows]] - the wider design and build process

## Open Questions

- What's the cleanest way to keep OKLCH source values synced between Figma and CSS?
- At what library size should sections become published components despite the editing cost?

## Sources

- [Figma MCP rate limits and access](https://developers.figma.com/docs/figma-mcp-server/rate-limits-access/)
- [Figma plans and features](https://help.figma.com/hc/en-us/articles/360040328273-Figma-plans-and-features)
- [Plugin API: primaryAxisSizingMode](https://developers.figma.com/docs/plugins/api/properties/nodes-primaryaxissizingmode/)
- [Figma Console MCP comparison](https://docs.figma-console-mcp.southleft.com/figma-mcp-vs-figma-console-mcp) and [setup](https://docs.figma-console-mcp.southleft.com/setup)
- First-hand project notes, August-December 2026

---
tags: [figma, mcp, design-systems, ai-agents, workflow]
last_updated: 2026-12-22
