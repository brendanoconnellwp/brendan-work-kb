# Bricks Components and Design Systems

> Decide who owns each decision: tokens own values, classes own patterns, components own structure, and properties own what an editor may change.

## Overview

A Bricks design system goes wrong when two layers own the same thing. A card's background set by a global class and also by a component variant is a conflict waiting to happen, and CSS order picks the winner. I lost time to exactly that: the variant saved, its attribute appeared in the HTML, its CSS was emitted, and nothing changed on screen.

So design ownership first.

| Layer | Owns | Example |
|---|---|---|
| Tokens (variables) | Values | `--space-m`, `--primary`, `--radius-s` |
| Theme styles | Defaults for bare elements | Body text, headings, links |
| Global classes | Reusable patterns | `grid--3`, `btn--primary`, `stack` |
| Components | Structure plus editable parts | Card, CTA band, stat |
| Properties | Per-instance content and choices | Heading, image, "hide eyebrow" |
| Templates | Placement across the site | Header, footer, single, archive |

## Key Concepts

### Tokens in the ACSS style

Automatic.css popularized a naming approach that works well with agents: t-shirt sizes for scales and roles for color. `--space-m` and `--primary-dark` are guessable, so an agent that has seen three tokens can predict the fourth. I use the style even on sites without the plugin.

What has held up:

- **Pick one source of truth for color.** If the Bricks color manager owns the palette, let everything else alias it: `--primary-dark: var(--primary-d-7)`. My own config-driven, ACSS-style generator has a mode that emits only these aliases, so editing a color in Bricks updates buttons and overlays without a rebuild.
- **Fluid isn't mandatory.** For a one-to-one rebuild of an old fixed-width site, static pixel tokens were the honest choice. Fluid scales would have moved every measurement away from the reference.
- **Keep the site's dominant value at `m`.** When I tokenized an existing site I built the scale around its most-used spacing value, so far fewer references had to move.
- **Avoid lookalike names.** That scale ended up with both `sm` and `ms`. Don't do this.
- **Tokenize layout too.** Sidebar widths, content widths and grid templates drift like colors do.

### Check generated scales for inverted clamps

A fluid scale has a small-screen ratio and a large-screen ratio. Below the base step each size divides by its ratio, so a larger desktop ratio shrinks faster. Go far enough down and the "maximum" falls below the "minimum".

Example: 16px base with ratio 1.2 on mobile, 18px with ratio 1.333 on desktop. Two steps down, that's 11.1px on mobile and 10.1px on desktop. CSS `clamp()` with an inverted range returns the minimum, so the token stops scaling.

For the deepest step `n` below the base, you need:

`max size > min size × (max ratio ÷ min ratio)^n`

Preview without saving, and compare both ends of every step.

### The component data model

A component is one saved element tree with a single root, and the root's ID is the component's ID. A page instance stores only a reference, its property values, its chosen variant and any slot content. Three consequences:

- Editing the component changes every instance. Deleting it makes instances disappear from the front end.
- Property values are keyed by property ID. If you recreate a property under a new ID, old values are orphaned.
- An audit of page content misses hardcoded values inside component definitions. Scan both.

### Property, variant, class or slot?

| The editor needs to... | Use |
|---|---|
| Change text, image, link or icon | A property of that type |
| Show or hide a part | A toggle connected to Hide element |
| Pick a whole look (dark, featured) | A variant |
| Pick from approved style options | A global classes property |
| Change behavior (slides per view) | A select property connected to the control |
| Manage a list of similar items | A repeater property (2.5) |
| Insert arbitrary content | A slot |
| Pick any color | Nothing. Offer approved classes instead |

There's no color property type. I see that as useful pressure: editors choose from the system, not from a color wheel.

Variants only change styling. A slider with a per-variant "slides per view" value stored it and ignored it. A select property connected to the same control worked.

### Toggles

Use the **Hide element** control, not element Conditions. Conditions answer "does this content or context qualify?" A toggle answers "does this editor want this part?" Connect the property to both the builder and front-end hide settings so the canvas matches the site.

On 2.3.10, unticking deleted the value rather than saving false, and any default counted as true. So the workable design was "visible by default, tick to hide", with no default set. If you need "off by default", drive visibility with a class property and CSS.

Some parts shouldn't need a toggle. A card link with no URL or an empty media box can hide itself in CSS. For text that should vanish when blank, 2.5 adds "Hide if empty", which uses a condition on the resolved property value.

### Section libraries

For a personal section library, each entry is a real Bricks section template plus a small browsing post with its category, a summary and what makes it distinct. The template is the asset; the post is the catalog card. Rules that keep it useful:

- Number entries and keep the number in the class name. Descriptions can change; numbers are never reused.
- Use design tokens only, so a section takes on the brand of the site it lands on.
- Keep whole sections as templates, and make the repeated parts inside them components. Section content varies structurally almost every time, so a locked section component mostly gets unlinked.
- Record what's distinct about each layout. Otherwise you collect nine split heroes.

Slots soften the third rule. A section shell with a slot can work as a component when only the padding, background and header are shared.

### Moving a design system from Figma or Pencil

Move it in dependency order: colors, type and spacing, theme styles, utility classes, components, then pages.

1. **Read variables, not screenshots.** Use the design tool's MCP server to pull actual tokens.
2. **Write a mapping table first.** Source name, source value, Bricks token, resulting value. Choose the target naming deliberately instead of inheriting `--spacing-md` by accident.
3. **Accept or reject differences explicitly.** A generated scale won't hit every designed value. In one migration a 56px display size landed near 51px. That's a decision to show someone, not a rounding error to hide.
4. **Remember what the design tool can't express.** Figma variables have no `clamp()`, so its values usually represent the desktop end. Mobile values need their own decision.
5. **Translate sizing intent.** "Hug contents" maps to a Bricks `div`, "fill container" to a full-width element. Bricks blocks default to full width.
6. **Build components from a candidates board.** Asking which patterns repeat before building pages gave one site its nine core components up front.

## For Agents

- List existing variables, classes and components before creating any.
- Use one source of truth per value. Alias; don't duplicate.
- Generate scales with saving off, check that min is not above max at every step, then save.
- Confirm the browser's computed root font size before doing rem math.
- Never put the same property in both a global class and a variant without checking which wins.
- Wire toggles to Hide element, on both builder and front end.
- Name properties for editors ("Button link"), group them, and set defaults deliberately.
- After building a component, test an instance with nothing filled in and one with everything overridden.
- Verify slots and nested sliders on a real page, not only in an ability preview.
- Audit classes, theme styles and components for raw pixels, not just pages.

## Version Notes (as of December 2026)

- **2.2 (February 2026):** Style Manager, scale generators, slots, style variants and nested property binding.
- **2.4 (September 2026):** Component Manager, plus remote components between sites, including the classes and variables they reference.
- **2.5 (December 2026):** Repeater properties, properties as dynamic data (`{prop.key}`), "Create properties from content", and variants that can restyle a global class. That last one should resolve the ownership conflict in the Overview, but I haven't tested it.
- 2.5 also adds a "Numeric (reverse)" scale that generates `--h6` through `--h1`. On 2.4 I generated a t-shirt scale and aliased heading names to it.
- The 2.5 docs describe toggle false as an explicit value, so the 2.3.10 toggle behavior may no longer apply. Test before designing around it.
- Bricks sets the root font size to 62.5%, so 1rem is 10px.

## Connections

- [[Bricks Builder with AI Agents]] - where this fits in a build
- [[Bricks Agent Gotchas Reference]] - exact symptoms and fixes
- [[Building Design Systems in Figma with Agents]] - the upstream half
- [[Figma Console MCP Design System API]] - reading and writing Figma variables at scale
- [[WordPress Figma Design-to-Dev]] - the broader handoff
- [[Agency AI Coding Standards]] - making these rules a team default

## Open Questions

- With repeaters and slots, how much of a section library should move from templates to components?
- Is a two-way token sync between Figma and Bricks worth maintaining, or is a one-time mapping enough for most client sites?

## Sources

- [Components, Bricks Academy](https://academy.bricksbuilder.io/builder/features/components/)
- [Style Manager, Bricks Academy](https://academy.bricksbuilder.io/builder/features/style-manager/)
- [Bricks 2.2](https://bricksbuilder.io/release/bricks-2-2/), [2.4](https://bricksbuilder.io/release/bricks-2-4/) and [2.5](https://bricksbuilder.io/release/bricks-2-5/) changelogs
- [Main Colors, Automatic.css docs](https://docs.automaticcss.com/colors/main-colors)
- First-hand project notes, June-November 2026

---
tags: [wordpress, bricks, design-systems, components, figma]
last_updated: 2026-12-22
