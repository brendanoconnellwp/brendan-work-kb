# WordPress to Astro Migration

> Treat the old site's URLs as the specification. The new design is the easy half.

## Overview

A migration fails quietly. The new site looks good, the client approves it, and weeks later someone notices that some old pages return 404, the contact form goes nowhere, or a page that ranked well has a new heading. None of that shows in a design review.

So the work needs a check that a script can run: every URL the old site published either exists in the new build or has a deliberate redirect. Write that check on day one and keep it red until launch. Everything else hangs from it.

First decide whether to migrate at all. [[Astro for Client Sites]] covers that. If editors depend on a page builder or a plugin does real work, stop here.

## Key Concepts

### Inventory before design

Collect these while the old site is still up and you still have access:

- Every URL in the sitemap, plus old URLs that still have links or traffic
- Titles, descriptions, canonicals, headings and structured data per page
- Post types, fields and taxonomies, with a field-group export if ACF is used
- Forms, where each one delivers, and proof that it works today
- Existing redirects, including those from whatever came before WordPress
- Analytics, verification tags and embeds

The redirect history is the one people lose. On one project the platform before WordPress had its own old URLs, and that list still had not been collected when its account was due to close. Get it first.

### Export content, rebuild layout

There are three sources, and you will probably use more than one:

- **REST API**: good for posts, pages and media with clean HTML bodies. Convert to Markdown with a script.
- **Structured exports** (ACF field groups, CSV): good for anything with fields. Treat the field-group export as the truth about the model and generate the schema from it instead of retyping it.
- **The rendered page**: the fallback for content that only exists after a plugin or builder renders it.

Page-builder pages do not export in a useful form. In one import from a builder site, the home page arrived as a template dump with raw placeholders in it, field-plugin settings turned into junk content types, and builder pages came through empty. Plan to rebuild those pages by hand and import only the posts and records. See [[Bricks Builder with AI Agents]] and [[Elementor with AI Agents]] for how those builders store content.

An export script should also:

- Keep slugs exactly as they are, including odd ones with underscores
- Keep images at the same `/wp-content/uploads/...` paths, so image links from elsewhere still work
- Rewrite in-page links to the heading ids Astro generates, or tables of contents will break
- Turn video embeds into one consistent component

On one content site a script like this moved 93 posts, 16 resources and 218 images. It is one-way. The moment anyone edits the new content, running it again destroys their work, so label it that way.

### URL parity as a script

The check is small: read the live sitemap, build the site, and look for each path in the build output or the redirects file. Exit with an error if any are missing. The first run on that same site covered 115 of 129 URLs, and the 14 missing were static pages still to be rebuilt or redirected on purpose. That list was a better to-do list than anything I would have written.

Decide the trailing slash early and match the old site. Redirect feeds too, for example `/feed/` to `/rss.xml`.

Dropping content is fine if it is a decision. Old off-topic posts can be redirected to something relevant instead of moved. Avoid sending everything to the home page.

### SEO parity

A second script compares old and new page by page: title, description, canonical, Open Graph tags, number of structured data blocks, and body text with navigation and footer removed. The text comparison catches the most, because missing accordions and dropped paragraphs are hard to see by eye.

Do not improve copy during the move. On one project a changed H1 cost the page a ranking for its exact phrase. Move first, confirm rankings hold, then edit. Otherwise you cannot tell which change did the damage.

### Forms

List each form with its fields, recipient, notifications and any system it feeds. A static site needs a replacement for all of it, as covered in [[Astro for Client Sites]]. Test the old form as well. If it was already broken, you want to know before you are blamed for it.

### What editors lose and gain

Show this table to the client before the build starts, not at training.

| Lose | Gain |
|---|---|
| Publishing that appears at once (Git-based setups) | Full history and easy rollback |
| Drag-and-drop layout | Forms that cannot break the design |
| Adding a plugin for a new feature | No plugin updates to manage |
| Scheduled posts without extra setup | Validation before a page goes live |
| The admin they already know | A shorter admin showing only what they edit |

If the left column makes the client wince, a database-backed CMS removes the first and fourth rows. The second and third stay.

### Launch

1. Freeze content on the old site, or log every change made after the export.
2. Get sign-off on a branch preview URL, not a screenshot.
3. Run both parity scripts against the final build.
4. Check the small files: favicon, default share image, robots file, 404 page, analytics tag. A share image that was referenced but missing has caught me out.
5. Fetch every URL in the new sitemap and expect 200.
6. Submit every form for real.
7. Point the domain at the new host. Keep the old site reachable to you until media and content are confirmed.
8. Re-run the URL check against the live domain, then watch Search Console for 404s.

## Decision Aid

| If the old site is... | Then |
|---|---|
| Mostly posts and simple pages | Script the export, rebuild templates |
| Field-heavy with custom post types | Export the model first, then the records |
| Built in a page builder | Rebuild pages, import only records |
| Dependent on editors changing layouts | Stay on WordPress |
| Large, with frequent publishing | Consider EmDash or keep WordPress as the editor |

## For Agents

- Write the URL parity check before building templates, and run it on every build.
- Never rename a slug, change an H1 or rewrite copy during a migration unless asked.
- Treat the source site as read-only.
- Before re-running an export, check the Git log for edits to the content folder.
- Report missing URLs as a list with a proposed action for each: rebuild, redirect or drop.
- Do not count a form as done until a human confirms the message arrived.
- Compare body text against the live page, not just metadata.

## Version Notes (as of December 2026)

- Cloudflare's `_redirects` file allows 2,000 static and 100 dynamic rules, and does not apply to requests your Worker code handles. Use Bulk Redirects beyond that.
- EmDash imports WXR files or connects through its exporter plugin. Entering a site URL only counts public content and imports nothing. Pending, private, scheduled and password-protected entries all arrive as drafts.
- Pages CMS and Astro both publish WordPress migration guides, linked below.

## Connections

- [[Astro for Client Sites]] - decide whether to move at all
- [[Choosing a CMS for Astro]] - pick the editor before the content model is fixed
- [[EmDash CMS]] - importer behaviour and its limits
- [[Staging-to-Live Launches and Client Handoff]] - general launch practice
- [[Agent-Run SEO Audits]] - baseline and post-launch checks
- [[WordPress Architecture Decision Framework]] - options short of leaving WordPress

## Open Questions

- How long should the old site stay available privately after launch?
- Can the text comparison be made reliable enough to block a deploy without false alarms?

## Sources

- https://docs.astro.build/en/guides/migrate-to-astro/from-wordpress/
- https://pagescms.org/docs/migration/wordpress/
- https://docs.emdashcms.com/coming-from/wordpress/
- https://developers.cloudflare.com/workers/static-assets/redirects/
- First-hand project notes, May-December 2026

---
tags: [astro, wordpress, cms, workflow, agency-ops]
last_updated: 2026-12-22
