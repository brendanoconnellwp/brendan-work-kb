---
aliases: [WordPress Agency Tech Stack]
---
# WordPress Agency Tech Stack

> The layers a serious WordPress agency needs in 2026, from local dev to monitoring, and where agents plug into each one.

## Overview

A modern WordPress agency stack has more in common with a SaaS engineering team than with the "install themes and plugins" WordPress of 2015. Git, CI/CD, staging, automated checks and repeatable environments are what let a small team run many client sites without heroics.

Brand names in this article will change. The layers won't. For each one, ask three questions: is it repeatable, can someone else run it, and can an agent use it safely? A tool that fails the third question isn't wrong, but it will be a manual step for years.

Understanding the stack also matters for [[What the Agency AI Role Actually Is]], because you need to know where AI tooling plugs in.

## Key Concepts

### Pick defaults, then allow exceptions

The most expensive stack is the one with a different answer on every project. Choose one default for theme approach, fields, hosting and deployment. Write down when it's acceptable to depart from it.

The same applies inside a site. **One site, one builder.** Stacked builders are the classic reason nobody can tell what controls a page.

### Local development

| Tool | Best for |
|---|---|
| **WordPress Studio** | Fast local sites with a CLI and MCP server. No Docker needed, SQLite database |
| **LocalWP** | Local sites with real MySQL and per-site PHP |
| **DevKinsta** | Docker-based, suits teams hosted on Kinsta |
| **WP-CLI** | Automation in every environment |
| **WP Migrate** | Moving databases and media without breaking serialized data |
| **Blueprints** | Reusable site recipes: versions, themes, plugins, settings |

Match the database engine to production when the project has custom SQL or heavy plugins. SQLite is convenient, but it isn't what the live site runs.

### Version control and code review

- **GitHub, GitLab or Bitbucket** with pull requests before merge
- Branches: `feature` → `staging` → `main`
- **PHPCS** for WordPress coding standards, **ESLint** for JavaScript, PHPStan where the codebase can support it

Builder layouts are the awkward part, because they live in the database and Git can't see them. Plan for it: named revisions, exports at milestones, and a rule about where edits are allowed once content is live.

### CI/CD pipeline

```
Push to branch → GitHub Actions:
  1. PHPCS and static analysis
  2. PHPUnit tests
  3. Compile assets
  4. Deploy to staging
  5. Visual regression tests
  6. Cache purge and database updates
```

[[n8n for Agency Ops]] can sit on top for Slack messages, task updates and preview links.

### Theme and layout approach

| Approach | Use it when |
|---|---|
| **Block theme, core-first** | Content and marketing sites with no legacy constraints. See [[Core-First Block Themes]] |
| **Bricks** | Design-heavy sites where the builder's classes, components and query loops save custom code. See [[Bricks Builder with AI Agents]] |
| **Elementor** | The client already knows it or requires it. See [[Elementor with AI Agents]] |
| **Classic theme with ACF** | Record-driven sites, complex PHP views, existing codebases |
| **Sage and Bedrock** | Teams that want Blade, Composer and a structured project |
| **Internal starter** | Agencies with enough similar work to maintain one |

Underscores was the traditional minimal starter. It is now archived and marked inactive, so don't begin new work on it.

A page builder isn't a sign of a lesser agency. An undisciplined one is. The dividing line is whether design lives in shared classes and variables or in hundreds of one-off settings.

### Content modeling

- **ACF Pro** for flexible content, repeaters and options pages
- **Meta Box** as an alternative, with its own block bindings and abilities
- **Core post meta and Block Bindings** for simple fields without a plugin
- **Post types and taxonomies** for anything with more than a few similar entries
- **WPGraphQL** for headless builds

Model content independently of layout. Fields and posts can survive a redesign. Text trapped in builder data usually can't.

### Hosting and infrastructure

| Component | Typical choice |
|---|---|
| **Managed hosting** | Kinsta, WP Engine, Pantheon |
| **CDN and DNS** | Cloudflare, often bundled with the host |
| **Staging** | Host-provided staging copies |
| **Headless frontend** | Vercel, Netlify, Cloudflare |
| **Modern CMS pilots** | [[EmDash CMS]] for Astro content sites where WordPress plugin compatibility isn't the main value |

If you run your own multi-site server, isolate each site under its own system user. Otherwise one compromised site can reach the rest.

### Testing and QA

- **PHPUnit** and **Jest** for unit tests
- **Playwright** or **Cypress** for end-to-end tests and screenshots
- **Ghost Inspector, BrowserStack or LambdaTest** for cross-browser checks
- **Query Monitor** for performance work in dev
- A scripted contrast and overflow check, which is cheap and catches a lot

Test with production-style optimization turned on. "Remove unused CSS" features can strip styles for popups that don't exist on first render, so a modal works on local and collapses on live.

### Security and recovery

This layer was missing from the first version of this article. It needs an owner:

- off-server backups with real history, and restores that are actually tested
- scheduled checksum runs
- alerts on new administrators and new plugins
- two-factor login for administrators
- credential rotation, including application passwords issued to agents

The response plan is in [[WordPress Malware Incident Response]].

### Operations

| Function | Tools |
|---|---|
| Project management | Asana, ClickUp, Linear |
| Time tracking | Harvest, Toggl |
| Documentation | Notion, Confluence |
| Communication | Slack with GitHub and deploy alerts |
| Client reporting | Custom dashboards, AgencyAnalytics |

## Where AI Plugs In

The big change since spring 2026 is that WordPress has its own agent layer. Plugins register **abilities**, the official **MCP Adapter** exposes them, and any compatible client can use them under a WordPress user's permissions.

| Layer | What the agent does | Access it needs |
|---|---|---|
| Local dev | Builds plugins and themes, runs WP-CLI | Full, on a local copy |
| Design-to-dev | Reads Figma, generates tokens and patterns | Design file and repo |
| Builder work | Edits layouts, classes and components | Builder abilities, staging |
| Code review | Reviews pull requests against standards | Repo, read-only |
| Content | Drafts posts, fills fields | Limited user, drafts only |
| Testing | Writes tests, checks screenshots | Repo and staging |
| Operations | Runs updates, summarizes alerts | Narrow, logged, approved |

Access should shrink as you move toward production. That one principle settles most tool arguments. Details are in [[Connecting Agents to WordPress]].

## How to Choose a New Tool

Add a tool when it removes a recurring manual step, someone owns it, and you know how to leave it. Skip it when it duplicates something you already pay for, stores client content in a format you can't export, or only works through a screen an agent and a script can't reach.

## For Agents

- Identify the project's actual stack before recommending anything. Don't assume this article's defaults.
- Never add a second page builder, field plugin or cache plugin without approval.
- Flag anything that lives only in the database, and suggest an export or revision before changing it.
- Check new abilities after plugin updates. A default may have changed.
- Check plugin compatibility on staging before a WordPress or PHP upgrade.
- Leave build-time agent plugins off production unless a person has approved them.

## Version Notes (as of December 2026)

- WordPress 7.2 is current (8 December 2026). 7.0 shipped on 20 May and 7.1 on 19 August.
- The Abilities API has been in core since 6.9. The MCP Adapter is an official plugin, not part of core.
- WordPress.org recommends PHP 8.3+, MariaDB 10.11+ or MySQL 8.4+. PHP 8.2 stops getting security fixes on 31 December 2026, so older sites need an upgrade plan now.
- Bricks abilities arrived in 2.4 and lost their experimental label in 2.5. Elementor introduced its MCP on 29 September 2026. ACF abilities are on by default from 6.8.12.
- I didn't re-verify the operations, hosting and cross-browser tool lists in this update.

## Connections

- [[WordPress Architecture Decision Framework]] - architecture decides which parts of this stack matter
- [[Claude Code for WordPress]] - the AI layer on top of the stack
- [[Connecting Agents to WordPress]] - access and trust boundaries
- [[Core-First Block Themes]] - the default for new content sites
- [[WordPress Malware Incident Response]] - the recovery layer in detail
- [[Staging-to-Live Launches and Client Handoff]] - the last mile
- [[Figma MCP Design-to-Code Pipeline]] - the design-to-dev segment
- [[n8n for Agency Ops]] - automation connecting these tools
- [[Agency Workflow Audit Framework]] - auditing the stack for automation opportunities

## Open Questions

- What is the best way to version builder layouts next to code?
- Who should own the list of abilities enabled across client sites?
- Does native PHP with SQLite hide bugs that matter on MySQL hosts often enough to change the local default?

## Sources

- [Inside a Modern WordPress Agency Tech Stack, Kinsta](https://kinsta.com/blog/wordpress-agency-tech-stack/)
- [WordPress Automation Workflows for Agencies, Kinsta](https://kinsta.com/blog/wordpress-workflow-automation/)
- [Faster Local WordPress Dev Workflows for Agencies](https://wordpress.com/blog/2025/12/19/local-wordpress-dev-workflows-for-agencies/)
- [WordPress Development in 2026, DeployHQ](https://www.deployhq.com/blog/wordpress-development-in-2025-from-full-site-editing-to-flawless-deployments)
- [WordPress release announcements](https://wordpress.org/news/category/releases/)
- [WordPress requirements](https://wordpress.org/about/requirements/) and [PHP supported versions](https://www.php.net/supported-versions.php)
- [WordPress/mcp-adapter](https://github.com/WordPress/mcp-adapter)
- [WordPress Studio](https://github.com/Automattic/studio) and [DevKinsta](https://kinsta.com/devkinsta/)
- [Underscores repository](https://github.com/Automattic/_s)
- [Bricks AI abilities and skills](https://academy.bricksbuilder.io/builder/features/ai-abilities-and-skills/)
- [Introducing the Elementor MCP](https://elementor.com/blog/elementor-mcp-launch/)
- [ACF Abilities API integration](https://www.advancedcustomfields.com/resources/abilities-api/)
- [WP Rocket: Remove Unused CSS](https://docs.wp-rocket.me/article/1529-remove-unused-css)
- First-hand project notes, July-December 2026

---
tags: [wordpress, tech-stack, tooling, agency-ops, devops, mcp]
date_added: 2026-04-04
last_updated: 2026-12-22
