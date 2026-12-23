# Bricks Builder with AI Agents

> An agent can make a Bricks page look right in minutes. The real job is making it right in the structure panel, so a client can still edit it a year later.

## Overview

Bricks stores a page as a tree of elements with settings, plus shared resources (global classes, variables, theme styles, components, templates). Because that is all structured data, an agent can write it directly instead of clicking through a builder.

That creates a trap. A page has two outputs: the rendered HTML, and the element tree a human opens later. Agents check the first and forget the second. Across several builds in 2026, most of my corrections to agents were about the second:

- The header and footer looked fine but were ordinary page content, not Bricks header and footer templates.
- A card icon rendered correctly but wasn't an Icon element, so nobody could swap it from the icon picker.
- Search filters worked, but as one large HTML element with JavaScript inside.
- Component show/hide toggles were wired to element Conditions instead of the Hide element control Bricks provides for that.

None of those shows up in a screenshot. So the rule for this whole topic is: **verify the render in a browser, and verify the structure as data.** Both have to pass.

## Key Concepts

### The five routes

**1. Bricks abilities over MCP.** Bricks registers its actions with the WordPress Abilities API, and the MCP Adapter plugin exposes them to a client such as Claude Code or Codex. Abilities cover elements, templates, components, classes, variables, queries and more. Each call runs as a WordPress user and goes through Bricks' permission checks. This is the default route.

**2. The same abilities over SSH and WP-CLI.** Abilities belong to WordPress, not to MCP, so the adapter is optional. With shell access you can run them from the command line, or call them in PHP inside a script:

```php
$ability = wp_get_ability( 'bricks/set-page-elements' );
$result  = $ability->execute( $input ); // run via: wp eval-file build.php --user=<admin>
```

I built a whole directory site this way: archive, single and home templates, filters and a synced map. The big gain was that the build scripts became the source of truth. Changing the design meant editing a script and re-running it, not hand-patching elements.

**3. Agent files.** Newer Bricks versions also offer a file-style workflow: resolve a resource to an editable file, change it, commit it back against the version you read. It suits agents because it looks like code editing, and it refuses a commit when the baseline has moved. That check works on the whole resource, so parallel global class commits collide. Re-resolve and commit one at a time.

**4. HTML and CSS import.** The agent writes semantic HTML and CSS, and Bricks converts it to native elements, global classes and variables. This is the fastest way to a first draft, since models write HTML better than they write any proprietary JSON. It can't express query loops, and it mistranslates some CSS, so treat it as a first pass.

**5. Novamira.** An open-source plugin that gives an agent PHP, WP-CLI, filesystem and database access inside WordPress. It isn't limited to what Bricks exposes, which makes it useful on older Bricks versions and for work outside Bricks. I used it for Bricks builds before native abilities existed. The cost is reach: a mistake can touch anything PHP can.

### How to choose

| Situation | Route |
|---|---|
| Editing an existing page or design system | Abilities over MCP |
| Large or repeatable build, and you have shell access | Abilities in scripts over WP-CLI |
| New static page from a design or mockup | HTML/CSS import, then abilities for loops and cleanup |
| Several related edits to one resource | Agent files |
| Bricks too old for abilities, or work outside Bricks | Novamira |
| Live client site with a restricted editor | Abilities, as a limited WordPress user |

Prefer the narrowest route that does the job. Raw database writes come last: they skip validation, and mixing them with ability writes loses work. An ability that patches one element may rewrite the whole tree from a slightly older read. I've watched that revert a direct database edit on the same element it had just updated.

### The build loop

1. **Inspect.** Call `bricks/start-here`, then read the design context: variables, classes, theme styles, components, templates. Record the Bricks version, because control shapes change between versions.
2. **Lay the foundation.** Tokens, then theme styles, then global classes. No page work until these exist. See [[Bricks Components and Design Systems]].
3. **Prove the control keys.** Render one throwaway element with `bricks/render-elements` and read the CSS it emits. Bricks stores unknown keys without complaint, so a successful save proves nothing.
4. **Build one section** and get it right before repeating the pattern.
5. **Wire the dynamic parts.** Add loops, filters and dynamic tags after the static layout holds.
6. **Extract components** for anything that repeats, with properties named the way an editor thinks.
7. **Read it back.** Fetch the saved tree and compare it with what you sent. Bricks normalizes some values on save.
8. **Check the front end** at desktop and around 390px in a real browser. The builder canvas isn't proof: a missing icon stylesheet, for example, is invisible there.
9. **Run the client test** below.

### The client test

Open the page in the builder as if you'd never seen it. A pass means:

- Every heading, image, button and icon is its native element.
- The structure panel has readable labels, not twelve items called "Div".
- Styling sits on named global classes, not on element IDs.
- Values are tokens, not stray pixels.
- Header and footer are templates.
- Repeating content comes from a loop or a component, not copies.
- Any HTML or Code element has a reason you could explain to the client.

I start build sessions by stating these as rules, before the agent picks its own habits. It's cheaper than refactoring. One rebuild needed a separate pass just to strip inline styles and hardcoded pixels, and the first audit missed some because it scanned page content only. Global classes, theme styles and components hold their own hardcoded values.

### Permissions and recovery

Connect the agent as a dedicated WordPress user with only the access it needs. Leave PHP execution off outside development. Know your undo path before writing: page and template writes create Bricks revisions where supported, but shared resources weren't covered by revisions before 2.5. Take a database export before a design system refactor.

## For Agents

- Read the design context before creating any class, variable or component. Reuse first.
- Never report success from a save response. Read the data back and load the front end.
- Use native elements. If you reach for an HTML or Code element, say why.
- Put styles on global classes. Don't style element IDs unless told to.
- Build headers and footers as templates with conditions.
- Pass `--user=<admin>` on every WP-CLI write to Bricks content.
- Don't mix direct database writes and ability writes on the same post.
- Purge object and page caches before concluding that an edit failed.
- Commit shared resources sequentially. On a stale baseline error, re-read, then retry.
- Check [[Bricks Agent Gotchas Reference]] when something saves but doesn't render.

## Version Notes (as of December 2026)

- **2.3 (March 2026):** HTML and CSS paste-to-convert arrived in the builder.
- **2.4 (September 2026):** AI abilities arrived, with the Bricks > AI screen. They need the WordPress Abilities API; the docs recommend WordPress 6.9 or later.
- **2.4.3 (October 2026):** Fixed false stale conflicts in `commit-agent-file`, and made element removals explicit in file edits.
- **2.5 (December 2026):** Abilities lost their experimental label. Drafts, site versions and design alternatives arrived behind an experimental setting. Shared resources gained revision history.
- An ability call that omits the `draft` parameter edits live, even if the previous call used a draft.
- On 2.4 builds the abilities registered only once the `abilitiesApi` global setting existed. Use the toggle under Bricks > AI, or set that one key by WP-CLI, then use `bricks/set-global-settings` for the rest.
- My hands-on work was on 2.3 through 2.4.4. The 2.5 items come from the changelog and docs.

## Connections

- [[Bricks Agent Gotchas Reference]] - the failure modes behind these rules
- [[Bricks Components and Design Systems]] - what the foundation step should produce
- [[Bricks API Query Loops]] - a worked case where native elements hit a limit
- [[Connecting Agents to WordPress]] - transport, credentials and client setup
- [[WordPress MCP Troubleshooting]] - when the connection itself is the problem
- [[Elementor with AI Agents]] - the same problem in a different builder
- [[Core-First Block Themes]] - the alternative when a builder isn't warranted
- [[Claude Code for WordPress]] - the wider supervised workflow

## Open Questions

- Do 2.5 drafts and review links make agent edits on live client sites comfortable? I haven't tested them on a real project.
- How far can a restricted "client editor" user be trusted with an agent of their own?
- Can the client test become an automated check: count HTML elements, ID styles and raw pixels, then fail the build?

## Sources

- [AI Abilities and Skills, Bricks Academy](https://academy.bricksbuilder.io/builder/features/ai-abilities-and-skills/)
- [HTML & CSS to Bricks, Bricks Academy](https://academy.bricksbuilder.io/builder/features/html-css-to-bricks/)
- [Bricks 2.3](https://bricksbuilder.io/release/bricks-2-3/), [2.4](https://bricksbuilder.io/release/bricks-2-4/), [2.4.3](https://bricksbuilder.io/release/bricks-2-4-3/) and [2.5](https://bricksbuilder.io/release/bricks-2-5/) changelogs
- [Novamira README](https://github.com/use-novamira/novamira)
- First-hand project notes, May-November 2026

---
tags: [wordpress, bricks, ai-agents, mcp, workflow]
last_updated: 2026-12-22
