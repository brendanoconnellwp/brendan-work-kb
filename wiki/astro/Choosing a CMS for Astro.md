# Choosing a CMS for Astro

> Start with who edits and how they sign in. That rules out more options than any feature list.

## Overview

If you come from WordPress, "the CMS" is one thing: login, editor, media library, database and theme. Astro splits those apart. Content can live as files in a Git repository, with an admin screen that commits changes, or in a database that the site reads when a page is requested.

That split decides how the site feels to an editor:

- **Git-based** (Sveltia, Pages CMS, Keystatic): saving makes a commit, the site rebuilds, and the change appears after the build. History and rollback come free. There is no database to look after.
- **Database-backed** (EmDash, WordPress): saving changes a record and the page can update at once. You now have a database, and with it backups, migrations and a gap between local and live content.

Neither is more advanced. A five-page business site gains nothing from a database. A newsroom will hate waiting for builds.

## Key Concepts

### The mistake worth correcting

It is often said that Git-based CMSs need every editor to have a GitHub account. That is not true of Pages CMS. Its docs say collaborators "don't need a GitHub account or access to the repository itself." Someone with write access to the repository invites them by email, and they sign in with that address. Only the person who sets up the project needs GitHub.

The same belief is half true of the others:

| CMS | What an editor needs to sign in |
|---|---|
| Pages CMS | An email invitation |
| Sveltia, default setup | A GitHub, GitLab or Gitea/Forgejo account with write access |
| Sveltia with its Additions service | A username and password, once you deploy the free service to a Cloudflare account |
| Keystatic, GitHub mode | A GitHub account with write access |
| Keystatic Cloud | A Keystatic Cloud login, no GitHub account |
| EmDash | A passkey, or Google, GitHub, Microsoft, or an emailed link if set up |
| WordPress | A username and password |

I passed over Sveltia for non-technical clients because of the account requirement and used Pages CMS instead. Sveltia Additions now removes that objection, at the cost of one more service to run. I have not deployed it.

### Comparison

| | Preview | Media | Fits |
|---|---|---|---|
| **Pages CMS** | Rely on the deployed site or a branch build | In the repository; S3 or R2 on the paid plan | A few non-technical editors on a small site |
| **Sveltia** | Preview pane beside the form, customisable | Repository, S3-compatible storage, Cloudinary and others | Technical editors, multilingual sites, larger collections |
| **Keystatic** | Did not verify | Repository, or Cloud Images | Developers who want the schema in TypeScript |
| **EmDash** | Signed, time-limited links to unpublished entries | R2, S3-compatible or local files | Several editors, instant publishing, relational content |
| **WordPress** | The one your editors know | Built-in library | Layout control, plugins, established teams |

### When to use each

**Pages CMS** is my default for a small client site. One `.pages.yml` file describes the forms, and there is nothing to install in the site. Do not use it when editors need to see a page while they type, or when some editors must be kept out of some content on the free plan: free collaborators can edit everything the config exposes.

**Sveltia** is the better editing app. I have used it on a catalogue of several hundred structured records with relation pickers, and on a site of about 3,500 pages. It also has an editorial workflow built on pull requests. Avoid the default sign-in for editors who have no other reason to hold a GitHub account.

**Keystatic** suits a developer's own site. Local mode needs no login, edits files directly, and is a quick way to test a content model. The deployed admin needs React and server routes, so a purely static site has to give that up.

**EmDash** is the choice when Git is the wrong store: many editors, publishing that cannot wait for a build, or content that behaves like records. The cost is real, and [[EmDash CMS]] lists the problems I met.

**Stay on WordPress** when editors build layouts, when a plugin is doing real work, or when the only complaint is speed. In my view a slow WordPress site is usually cheaper to fix than to replace.

### What breaks after launch

These came from Pages CMS sites, but the pattern applies to any form editor writing files that a schema later reads.

- **Dates changed by themselves.** Stored dates in a format the picker could not parse were replaced with the time of the save. Upcoming events turned into past ones and dropped off the site. Store dates in exactly the format the field is configured to write. The current docs say an unrelated save now preserves the original timestamp.
- **An entry vanished from its listing.** A save dropped a field the listing filtered on. Give every such field a default in the site's schema.
- **Times were hours off.** Builds run in UTC. A plain "09:00" has to be read in the business's own timezone.
- **Scheduled posts did not publish.** A static site only knows the date when it builds. A future-dated post needs a scheduled rebuild. Sveltia Additions offers this; otherwise use a cron job that calls a deploy hook.
- **A script erased a client's edits.** Re-running the original import overwrote files changed in the CMS. Check the Git log of the content folder before running any script that writes there.

### Scale

Build time and commit volume are the limits for Git-based tools. Media usually hurts first, because every photo stays in the repository's history for good. Once editors upload freely, move media to object storage. For database tools the limit moves to queries, backups and schema changes.

## For Agents

- Ask who edits, how many, and whether they have Git accounts before naming a CMS.
- Never say Pages CMS editors need GitHub accounts.
- Keep CMS options and schema enums identical. Change both in one commit.
- Give a default to every field that a listing filters or sorts on.
- Pull and read the content folder's history before editing or seeding content.
- Test with a real editor-level login, not the owner's.
- In Pages CMS, give `select` fields `options.values`. A bare list blocked saving on one site.
- After a test save, inspect the commit diff for fields that changed without being touched.

## Version Notes (as of December 2026)

- **Pages CMS**: hosted free. Pro is US$29 a month per project and adds roles, permissions and cloud storage. Self-hosting is possible. I did not find a live page preview in the docs I read, which is not proof there is none.
- **Sveltia CMS** 5.18.0, released very often. Editing a local repository needs a Chromium-based browser. Additions requires Sveltia 0.271.0 or later on GitHub.
- **Keystatic** core 0.6.10, with `@keystatic/astro` 6.0.0 accepting Astro 5, 6 and 7. Keystatic Cloud is free for up to three users per team.
- **EmDash** 1.8.0, with the first stable 1.x release on GitHub in September 2026.

## Connections

- [[Astro for Client Sites]] - whether Astro is right before you pick its CMS
- [[EmDash CMS]] - the database-backed option in detail
- [[WordPress to Astro Migration]] - what editors lose and gain in the move
- [[WordPress Architecture Decision Framework]] - for deciding to stay
- [[Building a Visual Editor for Astro]] - the gap none of these tools fill

## Open Questions

- Does Sveltia Additions hold up as the sign-in for non-technical clients?
- Is there a clean way to show Pages CMS editors a draft on a branch build without teaching them branches?

## Sources

- https://pagescms.org/docs/guides/collaborators/
- https://pagescms.org/docs/guides/editing/
- https://pagescms.org/docs/configuration/fields/date/
- https://pagescms.org/docs/configuration/fields/select/
- https://sveltiacms.app/en/docs/backends/github
- https://sveltiacms.app/llms.txt
- https://sveltiacms.app/docs/additions
- https://sveltiacms.app/docs/workflows/local
- https://sveltiacms.app/docs/workflows/editorial
- https://keystatic.com/docs/github-mode
- https://keystatic.com/docs/cloud
- https://keystatic.com/docs/installation-astro
- https://docs.emdashcms.com/guides/authentication/
- First-hand project notes, May-December 2026

---
tags: [astro, cms, emdash, wordpress, cloudflare, agency-ops]
last_updated: 2026-12-22
