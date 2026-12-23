# Astro for Client Sites

> Astro wins when a site is mostly pages people read, and loses when the client needs to run something inside it.

## Overview

The useful question is not "is Astro better than WordPress?" It is "does anything on this site need to happen while a visitor waits?" A brochure site, a blog, a directory or a resource library can be built once and served as files. A shop, a member area or a booking system with its own data cannot, at least not without adding the server you hoped to remove.

The second question matters as much: who changes the site after launch, and what do they expect to change? Astro gives editors forms. It does not give them a page builder. A client who rearranges their own landing pages every week will feel that loss on day one, whatever the performance score says.

This article covers the build and hosting side. For the editing side see [[Choosing a CMS for Astro]], and for moving an existing site see [[WordPress to Astro Migration]].

## Key Concepts

### When to use it

| Situation | Pick |
|---|---|
| Marketing site, blog, portfolio, few editors, structured content | Astro, static |
| Directory or archive of hundreds to a few thousand records | Astro, static, with search in the browser |
| One gated area or one live form on an otherwise static site | Astro, static pages plus a few server routes |
| Client edits layouts themselves, or relies on specific plugins | WordPress |
| Commerce, memberships, courses, complex user roles | WordPress or a dedicated product |
| Nobody on the client's side or yours will own a Git repo | WordPress |

The last row is easy to skip. An Astro site has no plugin updates to run, but it does have a repository, a build and a lockfile, and someone has to be able to fix those.

### Put facts in content, not in templates

Content collections are the part of Astro that makes client work pleasant. Each content type gets a schema, and a bad entry fails the build instead of quietly breaking a page.

The pattern that has paid off most is one settings file holding the business name, phone, address, hours and booking link. The header, footer, contact page and structured data all read from it. An editor changes the phone number once and it cannot disagree with itself across the site. The same idea works for shared FAQs: store each question once with a list of pages it should show on.

Validation cuts both ways. An editor who saves an entry the schema rejects has broken the deploy, and they will not see why. Make fields forgiving where you can (sensible defaults, optional fields) and strict only where a missing value would break the page.

### Hosting on Cloudflare

A fully static Astro site needs no adapter at all. Cloudflare serves the built files, and `_redirects` and `_headers` files in `public/` handle the rest. Add the adapter only when a route must render on demand.

Things that went wrong, and what fixed them:

- **Merges stopped reaching production for about a month and nobody noticed.** The lockfile had drifted from `package.json`, so the frozen install failed on every build. The live site just stayed old. Keep one lockfile, and check the live page after a merge, not the merge button.
- **Images worked locally and broke when built on Linux.** The lockfile held only the Windows build of the image library, so the host's build emitted raw `/_image/` URLs that a static site cannot serve. Pin the Linux binary as well, then check that live image URLs start with `/_astro/`.
- **Security headers were missing on most pages.** The rule matched `/` and `*.html`, but the site's URLs had no extension. Match `/*`.

Branch preview URLs are the best part of this setup for clients. They review a real build on a real URL, and approval is a merge.

### Forms

A static page cannot receive a form post. Options are a hosted form service, a small Worker that validates and sends email, or an embed from the scheduling tool the client already uses. Prefer the embed for bookings.

Test the delivery, not the thank-you message. While replacing one legacy site I found a booking form that showed success and sent nothing. Submit a real entry, and have the client confirm it arrived.

### Search

For a few hundred to a few thousand records, loading a compact index and filtering in the browser has been enough. I have used it on a site of roughly 3,500 pages, with facets. Ship only the fields that results need, not whole entries.

### Login

This is the clearest limit. A dashboard that saves favourites in the browser is a prototype: the data lives on one device and nothing is protected. Real accounts need a database, sessions, password recovery and someone responsible for them. If that is the core of the project, choose a platform that already has it. If the need is just "keep this section private to staff", an access gate in front of the route is simpler (my recommendation from the docs, not something I have run for a client).

### Handoff

Hand over four things: the hosting account in the client's name, the repository, an editor login, and one page that says what can be edited, how long a change takes to appear, and who to call when it does not. Every save is a commit and every commit is a deploy, so "I saved it but it isn't there" usually means a wait of a minute or a failed build. Tell them which, up front.

## Traps Met in Practice

- **Nested defaults vanish.** `z.object({ ... }).default({})` returns the empty object without filling in the inner defaults. Use `.prefault({})`, which feeds the value back through the schema. This came with Zod 4 in Astro 6, and still catches older schemas moved to 7.
- **Words run together.** Astro 7 strips whitespace between inline elements by default, so a link starting on a new source line lost the space before it. Add `{" "}` or change `compressHTML`.
- **You are looking at an old build.** A preview server that did not really stop kept serving the old site on 4321, while the new one moved to 4322 without fuss. Check the port and the process before debugging CSS that "won't update".
- **Page styles lose to layout styles.** With equal specificity, order decides, and the page's CSS came first. Raise specificity on purpose.
- **Scoped styles stop at the component edge.** An SVG rendered by a child component ignores the parent's rule unless you use `:global(svg)`.

## For Agents

- Before proposing Astro, list every feature that needs a server, an account or a database. If that list is the core of the project, say so.
- Keep business details in one settings file. Never hard-code a phone number or address in a template.
- Run a full build after schema or content changes. The dev server is not proof.
- Confirm which port and process you are testing before reporting a visual bug.
- After a deploy, fetch the live page and check for the change, a working image URL and the expected headers.
- Submit each form once and confirm receipt with a human.
- Commit exactly one lockfile.

## Version Notes (as of December 2026)

- Astro 7.5.3 is current. Version 7 uses the Rust compiler only, which reports unclosed tags as errors and no longer corrects invalid nesting.
- `compressHTML` defaults to `'jsx'` in version 7. Remark and rehype plugins need `@astrojs/markdown-remark`, because the default Markdown processor changed.
- `@astrojs/cloudflare` 15 requires Astro 7.4 or later and uses `cloudflare.config.ts` with the `cf` CLI. Astro's docs recommend Workers over Pages for new projects.
- `astro dev --background` arrived in 7.0 and `astro preview --background` in 7.2. The automatic background mode for agents covers macOS and Linux, not Windows.
- Cloudflare's limits: 20,000 static files per Worker version on the free plan and 100,000 on paid; `_redirects` takes 2,000 static and 100 dynamic rules.

## Connections

- [[Choosing a CMS for Astro]] - the editing half of this decision
- [[WordPress to Astro Migration]] - how to move without losing URLs or rankings
- [[WordPress Architecture Decision Framework]] - the same choice seen from the WordPress side
- [[EmDash CMS]] - when an Astro site needs a database-backed admin
- [[cf CLI]] - the deploy tool the current Cloudflare adapter expects
- [[Staging-to-Live Launches and Client Handoff]] - launch and handover practice for any platform

## Open Questions

- At what record count does browser-side search stop being good enough on ordinary phones?
- How do small clients handle repository ownership a year after handoff?

## Sources

- https://docs.astro.build/en/guides/upgrade-to/v7/
- https://docs.astro.build/en/guides/upgrade-to/v6/
- https://docs.astro.build/en/reference/cli-reference/
- https://docs.astro.build/en/guides/deploy/cloudflare/
- https://docs.astro.build/en/guides/integrations-guide/cloudflare/
- https://zod.dev/v4/changelog
- https://developers.cloudflare.com/workers/platform/limits/
- https://developers.cloudflare.com/workers/static-assets/redirects/
- First-hand project notes, May-December 2026

---
tags: [astro, wordpress, cloudflare, cms, agency-ops]
last_updated: 2026-12-22
