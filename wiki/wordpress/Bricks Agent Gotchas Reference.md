# Bricks Agent Gotchas Reference

> Bricks rarely throws an error when an agent gets something wrong. It saves the data and renders nothing. Look up the symptom here.

## Overview

Most of these failures share one shape: the write succeeds, the builder looks plausible, and the front end is wrong. Bricks stores settings it doesn't recognize, and the builder canvas loads assets and styles the front end may not.

Three checks catch most of them:

1. **Emitted CSS.** Run `bricks/render-elements` and read the compiled CSS for the class or element.
2. **Read-back.** Fetch the saved data and diff it against what you sent.
3. **Computed style.** Ask a real browser with `getComputedStyle`. Don't grep the HTML.

Everything below was observed first-hand on Bricks 2.3 to 2.4.4 unless marked otherwise. Entries are version-sensitive, so check Version Notes and re-test before relying on a workaround.

## Key Concepts

### Data shapes

| Symptom | Cause | Fix |
|---|---|---|
| Flex or grid gap doesn't render | `_gap` is stored but emits no CSS on layout elements | Use `_columnGap` and `_rowGap`, or `_gridGap` |
| Row direction ignored | `_flexDirection` isn't the key on section, block or div | Use `_direction` |
| Body background ignored | Theme style key `general.background` does nothing | Use `general.siteBackground` |
| Font falls back to serif | `font-family` is quoted verbatim, so `var()`, `inherit` or a comma list breaks | One family name, plus the separate `fallback` key |
| Webfont request malformed | `var()` in a theme style `font-weight` is copied into the Google Fonts URL | Literal weights (`"400"`) in theme styles; variables elsewhere |
| Max width ignored | `_maxWidth` with a `var()` emitted nothing (seen on 2.3.5) | Set `max-width` in custom CSS |
| Theme style stops applying everywhere | `update-theme-style` with `replace: true` drops its conditions | Always resend `conditions` |
| Removed class setting survives | `update-global-class` merges | Send the key as `null`, then set it again |
| Variable categories disappear | In `set-global-variables`, `categories` replaces the full list while `variables` merges | Resend every category |
| Palette color rejected as duplicate | Palette colors and global variables share one namespace | Define each color in one place only |
| Child elements in the wrong order | A flat element array didn't match each parent's `children` order (2.4.1) | Send a nested tree built from the `children` arrays |

### Writing data

| Symptom | Cause | Fix |
|---|---|---|
| WP-CLI write to page content does nothing | Bricks blocks content meta writes when no capable user is set; no error is logged | Add `--user=<admin>` |
| Earlier edits revert | An ability rewrote the whole tree from an older read, or an object cache served a stale copy | One write path per post; flush the object cache; do final patches after bulk inserts |
| `stale_baseline` on class commits | The baseline covers all global classes, so parallel commits collide | Re-resolve and commit one at a time |
| Global setting vanishes | A direct option write was dropped | Use `bricks/set-global-settings` |
| Element rejected as forbidden | A third-party element is switched off in its own plugin | Enable it there, not in Bricks permissions |
| Setting key rejected on import | The installed version, or a missing custom breakpoint, doesn't register that key | Create the breakpoint first; strip unknown keys |
| `{echo:...}` tag rejected | Abilities treat it as code | Register a custom dynamic tag |

### Layout

| Symptom | Cause | Fix |
|---|---|---|
| Same class is a row on one element and a column on another | `block` and `section` default to column; `div` doesn't | Every row class declares `_direction: "row"` |
| Buttons and badges stretch full width | `block` defaults to 100% width | Use `div` for content that should hug |
| Grid span ignored | Column and row span controls render only on layout elements | Wrap the heading, text or image in a block |
| Two-column layout overflows by a few pixels | Two fixed widths plus a real gap exceed the container | One fixed column, one fluid |
| Wide child breaks a grid track | `1fr` has an automatic minimum width | `minmax(0, 1fr)` |
| Builder canvas collapses but the site is fine | A body-level layout rule also hits the canvas, which lacks the front-end wrappers | Scope structure to `.bricks-is-frontend` |
| Every token is about 62% of the expected size | Bricks sets the root font size to 62.5% inside a cascade layer, and someone "corrected" the scale to 16px | Read the root size from the browser before touching the basis |

That last one is mine. I grepped the HTML, found no root font size, assumed 16px and regenerated every token. The screenshots still looked plausible.

### Mobile

| Symptom | Cause | Fix |
|---|---|---|
| Icon sits alone above its label | Under 768px Bricks sets blocks to `flex-wrap: wrap`, and long text moves to its own line | `_flexWrap: "nowrap"` on the class, `min-width: 0` on the text child |
| Responsive layer does nothing | A single-class rule loses to the emitted `.my-class.brxe-block`; media queries add no specificity | Native breakpoint keys such as `_display:tablet_portrait`, or a stronger selector |
| Mobile nav items show inline and open | Hand-authored nested nav lacks its wrapper classes | Items inside `brx-nav-nested-items`; dropdown children inside `brx-dropdown-content` |
| Per-breakpoint slider setting rejected | It isn't a CSS control | Set it in the builder through the element's own options |
| Screenshot shows blank sections | Lazy-loaded elements haven't been scrolled into view | Scroll the full page first |

### Custom CSS

| Symptom | Cause | Fix |
|---|---|---|
| Custom CSS differs after saving | Bricks moves recognized declarations into native controls and may hoist media queries above base rules | Read it back; prefer native controls; raise override specificity |
| Border disappears | A shorthand made of `var()`s was misparsed, with the color in the width slot | Set width, style and color separately |
| Your `!important` loses | Bricks CSS is in a cascade layer, and layered `!important` beats unlayered `!important` | Style an inner wrapper instead of fighting it |
| Modifier class has no effect | CSS is emitted only for global classes used on a rendered element | Keep dependent rules in the base class |
| Custom CSS vanishes | Unbalanced braces made the parser return an empty string | Validate the CSS before saving |
| `%root%` stays literal | It was written into global class data on the server, where PHP doesn't expand it (2.3.10) | Write the full class selector |

### Icons and media

| Symptom | Cause | Fix |
|---|---|---|
| Icons show in the builder, blank on the site | Library value `fontawesome` never triggers the stylesheet | `fontawesomeSolid`, `fontawesomeRegular` or `fontawesomeBrands` |
| Imported SVGs don't render | SVG code needs a valid signature and code execution enabled | Review the code, then re-save or sign it; see Version Notes |
| Slider arrows still visible | `arrows: false` was tested with `isset()` | Remove the key |

### Components

| Symptom | Cause | Fix |
|---|---|---|
| Loop tags show page data inside a component | `hasLoop` on the component instance was ignored | Put the loop on a wrapper div, with the instance as its child |
| Variant changes nothing | A global class with equal specificity is emitted later | Style the shell on the component's own elements, or see 2.5 below |
| Variant ignores a behavior setting | Variants affect CSS only | Use a select property |
| Toggle hides an element in both states | Any non-empty default on a Hide property reads as true (2.3.10) | No default; design it as "visible until ticked" |
| Button renders as a `span`, image is missing | An unset link or image property blanks the built-in value | Give the property a default |
| Slider inside a component never starts | Slides didn't get Bricks' framework class | Add `splide__slide` to each slide wrapper |
| Preview shows a placeholder for nested children | `render-elements` can't render an instance's nestable children | Check a real page |

### Filters and loops

| Symptom | Cause | Fix |
|---|---|---|
| Filters render nothing | Index tables are missing or not built | Enable filters through the ability, save the page, then `bricks/reindex-filters` |
| Include-terms option breaks a select | Bare term IDs | `taxonomy::term_id` |
| Loop taxonomy query ignored | WP_Query-style arrays | A list of strings, such as `["category::3"]` |
| Archive ordering applies only after filtering | A main-query loop renders from the WordPress query on first load | Also set ordering and page size in `pre_get_posts` |
| Count or pagination is stale after filtering | They don't refresh by default | Enable AJAX on the pagination element; update counts from the filter event |
| True/false field shows only one option | The indexer skips falsy values | Index a text value, or map the label for `1` |
| Page 404s after searching | The Search element submits `s`, which WordPress treats as a site search | Use a GET form with another field name |
| Can't find `#brxe-id` in loop output | Repeated elements drop the ID | Select by the `brxe-<id>` class |
| Loop rejected by the validator | `query` lacks `objectType` | Set `post`, `term`, `user` or `api` explicitly |

### HTML import

| Symptom | Cause | Fix |
|---|---|---|
| Header content is centered and stacked | `<header>` and `<footer>` become flex-column sections | Set direction, alignment and margins on the class |
| Re-import fails on duplicate class names | Import creates classes; it doesn't update them | Patch the classes, or remove the old set after checking usage |
| Loops are missing | HTML can't express them | Add `hasLoop` and `query` afterwards |
| `color-mix()` border turns `currentcolor` | The function was dropped | Patch the border's raw color |
| Response too large for the client | A full page converts to hundreds of elements | Import by section, or save it to a file and apply it by script |

## For Agents

- Treat "saved" and "rendered" as separate claims. Verify both.
- Test an unfamiliar control key on a throwaway element before using it across a page.
- Declare direction, wrap and gap explicitly on every flex class.
- When a rule doesn't apply, inspect the emitted selector and order before adding `!important`.
- When data looks correct but output is old, flush caches before editing again.
- Verify icons, filters, sliders and responsive rules on the front end, never in the canvas.
- Record the Bricks version next to any new gotcha.
- Never sign or enable code you haven't read.

## Version Notes (as of December 2026)

Bricks 2.5.1 is current. I haven't re-tested this list on 2.5. The changelogs point to these changes:

- **2.4:** Flex and grid share row and column gap controls. A setting makes global class CSS follow Class Manager order.
- **2.4.3:** Fixes for element order during ability edits and for false stale conflicts on agent files. More shadows and gradients map to native controls.
- **2.4.4:** Import accepts generated Code signatures, and changed SVG code is signed on the server. The missing-SVG problem may be gone.
- **2.5:** Style variants support global classes, the likely proper fix for losing variants. Custom CSS saved on desktop under a child selector or pseudo-class, previously inactive, now applies, so review old CSS after updating.

## Connections

- [[Bricks Builder with AI Agents]] - the workflow these checks belong to
- [[Bricks Components and Design Systems]] - more on variants, toggles and scales
- [[Bricks API Query Loops]] - failure modes specific to API loops
- [[WordPress MCP Troubleshooting]] - errors before you reach Bricks
- [[Staging-to-Live Launches and Client Handoff]] - where silent failures get expensive

## Open Questions

- Which entries survive on 2.5? A small regression page with one element per gotcha would answer this on every update.
- Could unknown setting keys be flagged automatically against the element schemas?

## Sources

- [Bricks 2.4](https://bricksbuilder.io/release/bricks-2-4/), [2.4.3](https://bricksbuilder.io/release/bricks-2-4-3/), [2.4.4](https://bricksbuilder.io/release/bricks-2-4-4/), [2.5](https://bricksbuilder.io/release/bricks-2-5/) and [2.5.1](https://bricksbuilder.io/release/bricks-2-5-1/) changelogs
- [Query Sort, Filter & Live Search, Bricks Academy](https://academy.bricksbuilder.io/builder/dynamic-content/query-filters/)
- [Components, Bricks Academy](https://academy.bricksbuilder.io/builder/features/components/)
- First-hand project notes, May-November 2026

---
tags: [wordpress, bricks, ai-agents, mcp, reference]
last_updated: 2026-12-22
