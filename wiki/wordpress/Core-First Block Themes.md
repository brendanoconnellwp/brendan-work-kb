# Core-First Block Themes

> Let theme.json and core blocks do everything they can, name colours by role, and treat every custom block as something you now have to maintain.

## Overview

A core-first block theme puts the design system where WordPress already looks for it. Tokens and element styles live in `theme.json`. Repeated looks become style variations. Sections are patterns made of core blocks. Custom code appears only where core has no answer.

I rebuilt this approach twice in late 2026: once as a reusable starter for client sites, and once as a single marketing site pushed as far into Global Styles as it would go. The second ended with no theme stylesheet at all. The layouts were the easy part. Most of the learning came from colour and from deciding what deserved a custom block.

It also suits agents. JSON with known keys and markup that can be validated is much easier to check than a folder of bespoke CSS.

## Key Concepts

### The styling ladder

Use the first rung that works:

1. A block setting: colour, spacing, type, border, layout.
2. A block style variation, such as "Card" or "Eyebrow", in `styles/blocks/`.
3. A `css` string for that block in `theme.json`.
4. A small theme stylesheet for what `theme.json` can't express.
5. A custom class, only as a hook for JavaScript or a custom block, and documented.

My rule of thumb: a look used more than twice becomes a variation. That keeps it visible in the editor, where a client can apply it without knowing a class name.

### Three things called "variations"

- **Theme style variations** (`styles/*.json`) reskin the whole site.
- **Block style variations** (`styles/blocks/*.json`, with `blockTypes`) restyle one block. Applied to a Group, one works as a section style.
- **Block variations** are preset versions of a block in the inserter.

Agents mix these up constantly. Name the folder you mean.

### Tokens describe roles, not colours

Use `base`, `surface`, `border`, `muted`, `contrast`, `primary`, `on-primary`. A palette swap then works, because "muted" still means muted. A slug like `light-gray` becomes a lie as soon as someone picks a dark palette.

Name sizes in words. A slug that mixes digits and letters, such as `4xl`, becomes `4-xl` in the generated CSS variable, so a reference to `4xl` quietly resolves to nothing. No warning, just the wrong size. Use `x-large`, `huge`, `display`.

### Section styles and the contrast trap

This caught me on both themes. You give a dark section style a dark background and light text, and it looks finished. Then someone drops in an eyebrow using `primary`, a paragraph using `muted`, or a card using `base`. Those tokens still hold their light-mode values, so you get dark grey on black or white on white. The section changed. Its children didn't.

Fix it once, at the token level. Inside a dark section, redefine the semantic variables for the descendants:

```css
:where([class*="is-style-section-dark"]) {
  --wp--preset--color--base: var(--wp--preset--color--night);
  --wp--preset--color--contrast: var(--wp--preset--color--paper);
  --wp--preset--color--muted: var(--wp--preset--color--night-muted);
}
```

Now any block that uses semantic tokens adapts, including ones added next year. Four rules keep it working:

- A section's background and text come only from its style. If the Group also has its own colour attribute, switching styles leaves the old one behind.
- Don't hand-pick dark twins such as `night-muted` inside a section. Use `muted` and let the remap work.
- Match with `[class*=...]`, because WordPress prints numbered instance classes.
- Don't define a variable from itself. If the remap needs the original value, save it under another name on `:root` first.

### Test contrast by swapping, not by looking

Screenshots of the approved design only prove the approved design. Build a hidden QA page that renders every pattern twice, once as designed and once with its light or dark style swapped, then run a script that checks each text node against its background in every palette. That page found failures I had looked straight past.

Know the checker's limits. Mine read solid background colours only, so text on gradients and photos still needed a person. Plant one known failure to prove the script can fail.

## When a Custom Block Earns Its Place

| Need | Use |
|---|---|
| Accordion, tabs, breadcrumbs, icon | Core has these. Style them |
| A repeated look | Block style variation |
| A repeated arrangement | Pattern |
| Same structure, different text per use | Synced pattern with overrides |
| A field value in a heading, image or button | Block Bindings |
| Server-rendered output with a few settings | PHP-only block (`supports.autoRegister`) |
| Front-end behaviour core lacks, such as a slider, modal or mega menu | Custom block with the Interactivity API |
| Custom editing UI or nested blocks | Full custom block with editor JavaScript |

Before building, say in one sentence what core can't do. If the sentence is about appearance, it isn't a block.

PHP-only blocks lowered the cost of the middle rows. WordPress generates sidebar controls for simple attributes and there is no build step. They can't hold inner blocks, so they suit a statistic or a billing toggle, not a container.

Put custom blocks in a plugin if content should survive a theme change. For a one-off site, the theme's `blocks/` folder is acceptable, as long as you've accepted that trade.

## Compared with Classic Plus ACF

| Question | Core-first block theme | Classic theme with ACF |
|---|---|---|
| Who controls layout? | The editor, within limits you set | The developer |
| Structured, repeated records | Workable with post meta, bindings and Query Loop | Strong, with mature field UI |
| Repeaters | Awkward. Use a post type or synced patterns | Native in ACF Pro |
| Client restyling | Global Styles | Usually a developer task |
| Design tokens | Built in | You invent the convention |
| Complex conditional PHP views | Fights you | Natural |
| Risk of client layout damage | Real, needs locking | Low |

Choose core-first for marketing and content sites where people compose pages. Choose classic plus ACF when the site is really a set of records with fixed templates, or when a team already maintains that codebase well. Mixing is fine: a block theme can use ACF or Meta Box for the data model. The mistake is using page layout as a database.

If you go core-first for clients, add guard rails: presets only for non-designers, no code editor, a shorter inserter, and content-only editing on page patterns.

## Gotchas Worth Remembering

- Text alignment moved to `style.typography.textAlign` in WordPress 7.x. The old attribute was silently dropped in my builds.
- Unknown `theme.json` keys are ignored without an error. I tried `textWrap`; it doesn't exist.
- With a column-count grid, use a string `blockGap`. An object gap collapsed my grid to one column.
- Constrained layout forces automatic side margins on children, which breaks elements like `<dialog>`.
- New pattern files may not appear until the theme's pattern cache is cleared. Web and command-line runs can hold different caches.
- Performance plugins that strip "unused" CSS can remove styles for modals and lightboxes, because that markup isn't there on first render. Safelist them.

## For Agents

- Read `theme.json` and list existing tokens and variations before adding any.
- Use presets only. No hex values or pixel spacing in patterns or templates.
- Before writing markup for an unfamiliar core block, read its `block.json` and save output, then match it exactly.
- Justify every custom block in one sentence about behaviour.
- Never set a background or text colour directly on a section that has a section style.
- Parse every JSON file and lint every PHP file after editing.
- Validate all patterns and templates in the block editor. If you can't log in, report that as unverified.
- Check 390px and 1440px widths for overflow and console errors.
- Run the contrast check for every palette, with section styles swapped, and report the failure count.

## Version Notes (as of December 2026)

- WordPress 7.2 is current. My two themes were built and tested on 7.1.4, not 7.2.
- PHP-only blocks and the Breadcrumbs block arrived in 7.0.
- 7.1 added responsive block styles, configurable viewports and more style states, which removes many reasons for custom CSS.
- 7.2 adds text shadow presets to `theme.json` and swaps admin Dashicons for inline SVG.
- The Underscores starter theme is archived, and its repository points people to block themes.

## Connections

- [[WordPress Architecture Decision Framework]] - whether a block theme is the right architecture at all
- [[WordPress Figma Design-to-Dev]] - getting design tokens into theme.json
- [[Building Design Systems in Figma with Agents]] - naming tokens by role on the design side
- [[Claude Code for WordPress]] - project rules that keep generated themes consistent
- [[Elementor with AI Agents]] - the same token-first idea in a page builder
- [[meta-box-abilities]] - an alternative field layer for agents

## Open Questions

- Is content-only locking comfortable enough for real clients, or do they ask for the lock to come off?
- When will core field UI be good enough to replace ACF for simple content models?
- I haven't confirmed editor validity for every hand-written pattern in the single-site theme. Front-end rendering alone doesn't prove it.

## Sources

- [Style variations, Theme Handbook](https://developer.wordpress.org/themes/global-settings-and-styles/style-variations/)
- [Block style variations, Theme Handbook](https://developer.wordpress.org/themes/features/block-style-variations/)
- [PHP-only block registration](https://make.wordpress.org/core/2026/03/03/php-only-block-registration/)
- [Block Bindings reference](https://developer.wordpress.org/block-editor/reference-guides/block-api/block-bindings/)
- [Core blocks reference](https://developer.wordpress.org/block-editor/reference-guides/core-blocks/)
- [WordPress 7.0](https://make.wordpress.org/core/2026/05/14/wordpress-7-0-field-guide/), [7.1](https://make.wordpress.org/core/2026/08/05/wordpress-7-1-field-guide) and [7.2](https://make.wordpress.org/core/wordpress-7-2-field-guide/) field guides
- [WP Rocket: Remove Unused CSS](https://docs.wp-rocket.me/article/1529-remove-unused-css)
- [Underscores repository](https://github.com/Automattic/_s)
- First-hand project notes, July-November 2026

---
tags: [wordpress, block-theme, design-systems, theme-development, acf]
last_updated: 2026-12-22
