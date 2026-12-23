# EmDash CMS

> Cloudflare's Astro-native CMS, now past 1.0: WordPress-style publishing rebuilt around TypeScript, a SQL database, safer plugins and agents. The hard part is not the editor. It is keeping code, schema and content in step.

## Overview

EmDash is an open-source CMS that Cloudflare announced on April 1, 2026 as a "spiritual successor to WordPress." It keeps the familiar pieces (custom content types, taxonomies, menus, media library, admin, plugins) and changes the base. It runs as an Astro integration inside the site, stores content in SQL, and serves edits at runtime with no rebuild.

The first stable 1.x release reached GitHub in September 2026. I have used it on several sites since May, mostly on versions before 1.0. The editor was rarely the problem. Nearly every lost hour came from one mistaken idea: that deploying the repository deploys the site. With EmDash, it deploys only the code.

## Key Concepts

### Four things that change separately

This is the model to learn first:

| Layer | Changes through | Travels with a Git merge? |
|---|---|---|
| Templates and config | Code deploy | Yes |
| EmDash's own tables | Core migrations, automatic on first request by default | Yes, with the package version |
| Your collections and fields | The admin or `emdash schema` commands | **No** |
| Entries, menus, media | The admin, API or an import | **No** |

The seed file is the trap. It bootstraps an empty site once. The docs are blunt: deploying a changed seed file against an existing database does nothing.

### Astro-native, not headless

The site and the CMS are one project and one deployment. Developers write Astro pages and query with `getEmDashCollection()` and `getEmDashEntry()`. Editors use `/_emdash/admin`. `npx emdash types` generates types from the content model, which can be edited in the admin.

It is portable on paper: SQLite, libSQL, D1 or PostgreSQL for data; local files, R2 or S3-compatible storage for media; Workers or Node to run it. I have only used SQLite and D1 with R2.

### Plugins have two trust levels

- **Sandboxed plugins** run in an isolated runtime with declared capabilities. On Cloudflare they need the Workers Paid plan.
- **Native plugins** run inside the host process with full trust, and can add React admin screens and page components.

This is the strongest architectural argument against WordPress's model, where every plugin can touch everything.

### MCP is on by default

The endpoint at `/_emdash/api/mcp` is enabled unless you set `mcp: false`. (An earlier version of this article said the opposite.) It requires a bearer token, and access is limited by both the token's scopes and the user's role. The OAuth consent page selects every requested permission by default, so clear the ones a client does not need.

### WordPress import

| WordPress | EmDash |
|---|---|
| Custom post types | Collections |
| `WP_Query` | `getEmDashCollection()` |
| Categories, tags | Taxonomies |
| `the_content()` | `<PortableText />` |
| Post meta, ACF | Collection fields |
| Actions and filters | Plugin hooks |
| Theme directory | `src/` |

Import by uploading a WXR file or by connecting the EmDash Exporter plugin. Entering a site URL only counts public content; it imports nothing. PHP and WordPress plugins do not run.

Page-builder sites import badly. One gave me a home page full of raw template placeholders, junk collections made from field-plugin settings, and empty pages. See [[WordPress to Astro Migration]].

## Problems Met First-Hand

**The dev server was painfully slow.** Running through Cloudflare's local emulation on Windows took about 3 seconds per request, and some page loads took 25 seconds or timed out. The fix was a conditional config: plain Node with a SQLite file and local uploads in development, D1 and R2 in the build, and a flag to force the Cloudflare runtime. The trade-off is that development no longer proves Workers behaviour, so test a preview deploy. I have not retested on 1.8.

**Seeding succeeded and pages stayed empty.** The CLI wrote to `data.db` while the dev server read a local D1 file elsewhere in the project. Pass the database path explicitly, with the server stopped, then restart it.

**Production rendered empty boxes.** New fields were in the seed file and the local database, but never in production. Compare columns between the two databases, then add the missing fields to production before deploying templates that read them.

**Local content was older than live.** Once real editors work on production, the local database is a disposable copy. Export production and load it locally. Never push the other way.

**Passkeys locked me out.** A passkey belongs to one domain, so the one made on localhost does not work in production. I ended up on one site with no usable passkey and recovered by clearing setup and user rows in its database, which is only reasonable on a site with nothing to lose. Add a second sign-in method before you need it.

**Sitemaps were wrong in both directions.** A home page built in code was not an EmDash entry, so it was missing. Collections with no public page were listed, which produced 111 URLs that returned 404. Turn off Routable for collections without pages, and add static routes to a sitemap of your own.

## When to Use It

**Good fit:** several editors, publishing that cannot wait for a build, structured content, a developer on call, and a team comfortable with Cloudflare or Node.

**Poor fit:** a small site with one occasional editor (a Git-based CMS is simpler), a client who needs layout control or a specific WordPress plugin, or a site nobody will upgrade. Minor releases have come every one to two weeks since 1.0, so budget for updates.

My view: ready for content sites with a developer attached. I would not make it the default for complex client work yet.

## For Agents

- State which database you are about to change: local file, local D1 or production.
- Never assume a seed or schema change reached production. Read the production fields and confirm.
- Add fields to production before deploying templates that use them. Do not remove a field without a backup; removal deletes its data.
- Create content as drafts unless told to publish.
- Use snake_case for field slugs and taxonomy names.
- Do not use `getStaticPaths` for CMS content. Query at request time.
- Use `astro dev`. The old `emdash dev` command is gone.
- If the admin turns blank in development, delete `node_modules/.vite` and restart on a fixed port.
- After a deploy, load a real content page, not just the home page.

## Version Notes (as of December 2026)

- Current release: **1.8.0**, December 14, 2026. The first stable GitHub release was 1.0.1 on September 28. Needs Node 22.23.4 or later.
- 1.0 removed `emdash dev`, `emdash auth secret` and `cloudflareCache()`, and moved comment components to `emdash/ui/comments`. Move internal imports before upgrading.
- 1.8 renamed cookies with a `__Host-` prefix. Update any CDN or firewall rules that match the old names.
- 1.8 `export-seed` finds a local D1 database by itself. The docs say the `emdash seed` CLI applies to local SQLite and file storage, not D1 or R2, which narrows my old workaround of pointing it at the local D1 file.
- Under `astro dev`, `/_emdash/api/setup/dev-bypass?content=0` skips the setup wizard with a development account, which avoids localhost passkeys.
- Sign-in options: passkeys, GitHub, Google, Microsoft, Atmosphere, and emailed links if an email provider is set. Cloudflare Access replaces the others when enabled.
- WXR uploads are limited to 256 MiB. On Workers, use the exporter plugin for files over about 30 MB.

## Connections

- [[Choosing a CMS for Astro]] - how EmDash compares with the Git-based options
- [[Astro for Client Sites]] - whether the site should be Astro at all
- [[WordPress to Astro Migration]] - inventory, redirects and launch
- [[WordPress Architecture Decision Framework]] - comparing WordPress, Astro and EmDash
- [[WordPress Agency Tech Stack]] - where EmDash sits as a pilot candidate
- [[Cloudflare MCP Enterprise Reference Architecture]] - scoped tool access, of which EmDash is a CMS example
- [[Cloudflare AI Platform Unified Inference Layer]] - the wider Cloudflare platform direction
- [[Project Think Agents as Infrastructure]] - Cloudflare as a base for agent-era software
- [[Second Brain Gameplan]] - content systems that agents can operate

## Open Questions

- Is the Cloudflare dev server fast enough on 1.8 to drop the split config?
- How good is the third-party plugin marketplace in practice?
- How well does the importer handle nested ACF fields and unusual blocks on a large site?
- What are the practical D1 limits for content-heavy sites?

## Sources

- https://blog.cloudflare.com/emdash-wordpress/
- https://github.com/emdash-cms/emdash
- https://docs.emdashcms.com/
- https://docs.emdashcms.com/guides/ai-tools/
- https://docs.emdashcms.com/guides/authentication/
- https://docs.emdashcms.com/guides/seo/
- https://docs.emdashcms.com/reference/cli/
- https://docs.emdashcms.com/reference/configuration/
- https://docs.emdashcms.com/reference/mcp-server/
- https://docs.emdashcms.com/themes/seed-files/
- https://docs.emdashcms.com/coming-from/wordpress/
- First-hand project notes, May-December 2026

---
tags: [cloudflare, emdash, cms, wordpress, astro, mcp, ai-agents]
last_updated: 2026-12-22
