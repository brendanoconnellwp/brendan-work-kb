# Staging-to-Live Launches and Client Handoff

> Bringing a rebuilt or changed WordPress site live without losing users, form entries or changes that exist only on production.

## Overview

A launch is a merge, not a copy. While you were building on staging, the live site kept collecting users, form entries, orders and small fixes made directly in the admin. Pushing staging over live treats all of that as if it never happened.

So the first launch question is **what exists only on live, and what happens to it?** Answer it before choosing a method.

This article draws on code-only production releases to established sites and on preparing one full rebuild. The rebuild had not launched when this was written, so its launch-day steps are a plan and are marked that way.

## Key Concepts

### Pick the launch type first

| Situation | Move | Leave alone |
|---|---|---|
| Theme or plugin code change on an established site | Code only | Live database and uploads |
| New content plus code on an established site | Code, then recreate the content on live | Never push the staging database |
| Full rebuild replacing the old site | Files and database, deliberately | Nothing survives unless you list it |
| Rebuild on a store or membership site | Needs its own migration plan | Orders, accounts and subscriptions keep changing |

The default for an established site is that **code moves up and content moves down**. Copy production to staging for a fresh baseline as often as you like. A rebuild is the exception, and it is why it needs a freeze.

### Start from a real copy of live

Building the replacement on the host's staging copy of the live site is usually better than on a separate install, because the server, PHP version and push tool match. Confirm that the copy is real. One "dev copy" turned out to be showing a blank default theme until the copy and cache were sorted out.

If the live site has ever been compromised, a copy inherits the problem. Confirm it is clean first. See [[WordPress Malware Incident Response]].

### Drift is normal, so look for it

A dry run before one production release found three things on live that weren't in the repo: a page template, a block, and field definitions that had been re-saved in the live admin. Deploying straight over them would have deleted or reverted working features.

The fix was to commit the live versions back to the production branch first, then deploy. It was a boring extra pull request and exactly the right one.

ACF makes this drift easy to create. When local JSON is enabled, saving a field group in the admin writes a file into the theme. Someone editing fields on production is therefore editing theme files on production.

### Content freeze and the gap

A push that includes the database replaces users, form entries, plugin settings and service connections. For a rebuild:

1. Agree a freeze date with the client, in writing, and say what it covers.
2. Export form entries to a file the client can keep.
3. List the live users and decide who to keep, recreate or drop.
4. Take a fresh backup and download it. A backup stored only on the host isn't enough.
5. Keep the gap between the final export and the push short. Anything submitted in between is lost.
6. Check for late entries just before pushing.

### Dry runs cost little

Before a file deployment, list what would be added, changed and deleted, then read the deletions. Check the target too. In one case an upload meant for dev went to live. The site looked fine, which made it easy to miss.

Also open the files that merge badly. A staging merge once left conflict markers inside an ACF JSON file, and ACF simply couldn't read it.

### Domains break quietly

Staging problems that are easy to blame on the design:

- The staging address had been saved with `www`, which the certificate didn't cover. Images and links broke in posts, templates, menus and SEO settings. It took a proper search and replace, not a settings change.
- `php_value` lines in `.htaccess` caused a 500 error because the host rejects them. Check the live file for the same lines.
- Staging can be hidden from search engines by a server-level `robots.txt` as well as the WordPress setting. Check both after launch.

Use relative menu links where you can, and settle `www` versus non-`www` before launch.

### Proofread migrated content

An unclosed quote made an import drop whole paragraphs without an error. A template import from another install lost class styles, created 47 duplicate classes, and replaced images it couldn't download with placeholders. Rebuilding the pages by script on staging was more reliable than importing them.

Compare each migrated page with the live original by reading it. A page that loads is not a page that is complete.

### Review every plugin

For each plugin on the old site, decide **keep, reconnect or drop**, and name what the client loses. Take most care with analytics, because a gap in tracking can't be filled later. Check licence activation limits early. Staging and live may each use one, and licences should belong to the client.

## Launch Checklist (planned sequence)

**Before**
- [ ] Freeze agreed, entries exported, users listed
- [ ] Backup downloaded, and the restore steps known
- [ ] Redirect list ready for changed URLs
- [ ] Test users, development email addresses, application passwords and agent connectors removed
- [ ] Environment type set to production
- [ ] Mail hosting checked, so a DNS change can't break email

**Push**
- [ ] Final entry check, then push
- [ ] Search and replace the domain, clear caches, save permalinks

**After**
- [ ] Submit every form and confirm the right person receives it
- [ ] Check indexing settings, `robots.txt`, canonical address and sitemap
- [ ] Reconnect analytics and SEO tools
- [ ] Activate licences
- [ ] Click through on a phone, logged out
- [ ] Watch Search Console and 404s over the following weeks

## Client Handoff

A handoff answers three questions: who edits what, how, and who to call. Give the client a short guide based on their real pages, and a recorded walkthrough if they'll be editing. State which areas are safe to edit and which need a developer.

Keep one list of what you're waiting on from the client. Small requests from calls, such as a favicon or a form recipient, went missing until someone re-read the notes. Check that list before every status update.

## For Agents

- Ask which launch type this is before suggesting commands.
- Never push a staging database to an established live site.
- Run a dry run and show the deletions. Stop on anything that exists only on live.
- Commit live-only code to the production branch before deploying over it.
- Confirm the target environment by name immediately before every upload or push.
- List the database work a code deploy won't carry: posts, terms, settings, field sync.
- Compare migrated copy with the live page, paragraph by paragraph.
- Treat the production push as the human's action unless they explicitly delegate it.
- After launch, report what was tested and what wasn't. Never say "launched successfully" from an HTTP 200 alone.

## Version Notes (as of December 2026)

- WP Engine documents a file system copy as fully destructive to the destination, with no exclusions. Its copy tool offers all or selected database tables, and warns that pushing a full database to production can lose new orders and users. Other hosts differ, so read the push tool's documentation first.
- ACF offers a field group for sync when its JSON file is newer than the database record or the record doesn't exist. After a deploy, someone still has to run the sync.

## Connections

- [[Change Desk Plan-Approve-Build Pipeline]] - small code changes with drift checks built in
- [[Working Effectively with Coding Agents]] - verification and production rules
- [[Agency AI Coding Standards]] - what should be true of the code before launch
- [[WordPress Malware Incident Response]] - clean the site before you copy it
- [[WordPress Architecture Decision Framework]] - choices that shape the launch much earlier
- [[Bricks Builder with AI Agents]] - builder-specific work on staging

## Open Questions

- Can form entries created during the gap be merged reliably, or is a short maintenance window better?
- Which launch checks are worth automating, and which need human eyes?
- How should a rebuild's rollback work once new entries have arrived on the new site?

## Sources

- [WP Engine: Copy Environment](https://wpengine.com/support/copy-site/)
- [ACF: Local JSON](https://www.advancedcustomfields.com/resources/local-json/)
- First-hand project notes, June-December 2026

---
tags: [wordpress, agency-ops, workflow, deployment, client-handoff]
last_updated: 2026-12-22
