---
aliases: [Claude Code for WordPress]
---
# Claude Code for WordPress

> Claude Code is good at WordPress because WordPress is full of conventions. Give it your standards, a real site to test against and a narrow way in, then review the output like a pull request.

## Overview

WordPress development is one of the strongest use cases for [[Claude-Powered Dev Workflows]]. Hooks, filters, the template hierarchy, REST routes, block markup and field registration are all well-documented patterns, so an agent can generate them reliably and you can check them mechanically.

What changed during 2026 is the feedback loop. In spring, the usual workflow was "generate files, paste, look". Now an agent can run a local site, call WP-CLI, read a builder's design system and take a screenshot of its own work. The skill has moved from prompting to setting up that loop, and to deciding how much access it gets.

## Key Concepts

### The basic setup

1. **Claude Code**, on a paid plan.
2. **A local WordPress site.** [WordPress Studio](https://wordpress.studio/) is free, runs on macOS, Windows and Linux, and needs no Docker. LocalWP also works well.
3. **A project CLAUDE.md** with your standards.
4. **A way to verify:** WP-CLI, linting and a browser the agent can drive.

Studio has a plugin and an MCP server that let Claude Code create sites, run WP-CLI and work on local sites directly. With LocalWP, wrap `wp` and `mysql` in a small script or skill so the agent always gets the right PHP and database port. I lost a lot of session time to that before writing the wrapper.

### What it does well

**Plugins**
- Scaffold a complete plugin: headers, activation hooks, settings pages
- Build REST endpoints with real permission callbacks
- Register post types, taxonomies and field groups
- Register abilities, so other agents can use the plugin safely

**Themes**
- Generate theme.json, patterns, template parts and style variations
- Build classic templates and ACF flexible content layouts
- Create PHP-only blocks for simple server-rendered output, with no build step

**Maintenance**
- Write WP-CLI scripts for bulk work
- Generate PHPUnit tests
- Write migration scripts, with a dry run first
- Trace a bug across plugin, theme and database

### Page builders are now part of the job

Builder work used to be a poor fit, because layouts live in serialized or JSON data an agent could easily corrupt. That has changed. Bricks 2.4 added AI abilities, and Elementor launched its own MCP in September 2026. Both let an agent work with native elements, classes and variables.

The rule stays the same in any builder: use its own abilities, don't write its database records by hand, and style through classes. See [[Bricks Builder with AI Agents]] and [[Elementor with AI Agents]].

### Files, abilities or raw access

| Task | Best route |
|---|---|
| Theme or plugin code | Files in a Git repo |
| Builder layouts | The builder's abilities over MCP |
| Content and field values | Abilities, using a limited user |
| Bulk operations | WP-CLI, dry run first |
| Anything on production | The narrowest option that does the job |

[[Connecting Agents to WordPress]] covers the trade-offs. When a connection looks fine but offers no tools, go to [[WordPress MCP Troubleshooting]].

## CLAUDE.md for WordPress Projects

A project-level CLAUDE.md is still the best return on ten minutes. Keep it to things the agent can't infer and you can check:

```markdown
# WordPress Project Standards

## Architecture
- Theme type: [block / classic / builder / headless]
- Layout is edited in: [block editor / Bricks / Elementor / PHP templates]
- Fields: [ACF Pro / Meta Box / core meta]
- PHP: 8.3+   WordPress: [exact version on production]

## Environments
- Local: [how to run wp here]
- Staging: [what the agent may do]
- Production: read-only unless I say otherwise

## Coding standards
- WordPress Coding Standards (PHPCS, WordPress-Extra)
- Escape all output, sanitize all input
- Nonces on form actions, capability checks on every write
- Prefix everything with [prefix]_, text domain [slug]

## Fields
- Register in code or JSON so they are version controlled
- Name groups [post-type]_[context]

## Blocks
- Core blocks first. Justify any custom block in one sentence
- Register through block.json, render with render.php
- Presets only, no hex values in patterns

## Done means
- PHPCS passes, no new entries in debug.log
- Checked at 390px and 1440px
- You list anything you couldn't verify
```

Two sections do most of the work. "Environments" stops accidents. "Done means" stops the agent declaring victory because a file was saved.

## Skills Worth Knowing

- [WordPress/agent-skills](https://github.com/WordPress/agent-skills) covers blocks, block themes, plugins, REST, the Interactivity API, abilities, WP-CLI, performance and PHPStan. Start here. Its README says the skills were AI-generated from official docs, then reviewed and edited by contributors.
- [Automattic/wordpress-agent-skills](https://github.com/Automattic/wordpress-agent-skills) holds the site-building plugins for Claude Code and Claude Cowork. It turns a description into a block theme on a local Studio site. It comes from Automattic, not Anthropic, and calls itself early beta and not production-ready.
- [claude-wordpress-skills](https://github.com/elvismdev/claude-wordpress-skills) has a finished performance review skill. The security, block, theme and plugin skills were still marked in progress when I checked.

Write your own skill for anything you've had to explain three times.

## Where This Fits in the Agency Pipeline

```
Figma design
  → Figma MCP reads design data
    → Claude Code generates patterns, templates, fields, tokens
      → Developer reviews and refines
        → CI/CD deploys to staging
          → QA and client review
            → Production
```

The developer's role shifts from writing WordPress code to **reviewing and directing** it. Review depth should follow risk. Skim a pattern. Read every line of anything that touches permissions, SQL, payments, uploads or user data.

## For Agents

- Detect theme type, builder, field plugin and versions before proposing code.
- Read the existing code's conventions and match them, even where you'd choose differently.
- Confirm the environment before the first write. Treat production as read-only by default.
- Put functionality in a plugin and presentation in the theme.
- Check capability and nonce on every state-changing request, and check permission on the specific object.
- Run database changes as a dry run and take a backup first.
- Verify in a browser and in the editor. A page that renders may still contain invalid blocks.
- Check debug.log after each change.
- Report what you didn't test.

## Version Notes (as of December 2026)

- **WordPress 7.0** shipped on 20 May 2026, not in April as this article first said. It added the provider-agnostic AI Client, Settings > Connectors, a client-side Abilities API and PHP-only blocks.
- **The Abilities API** itself arrived earlier, in 6.9 (December 2025).
- **WordPress 7.1** shipped on 19 August 2026 and **7.2** on 8 December 2026. 7.2 adds declared capabilities and stricter input handling for abilities.
- WordPress.org now recommends PHP 8.3 or newer. PHP 8.2 security support ends on 31 December 2026.
- ACF abilities are on by default from ACF 6.8.12.

## Connections

- [[Connecting Agents to WordPress]] - choosing how much access the agent gets
- [[WordPress MCP Troubleshooting]] - fixing a connection that only looks healthy
- [[Core-First Block Themes]] - the theme approach agents handle best
- [[Bricks Builder with AI Agents]] - builder work through native abilities
- [[Elementor with AI Agents]] - keeping Elementor output editable by clients
- [[WordPress Architecture Decision Framework]] - architecture determines what Claude generates
- [[WordPress Agency Tech Stack]] - where Claude plugs into the wider stack
- [[Codex Goal Command for WordPress]] - another autonomous pattern, built on goal specs and evidence
- [[Agency AI Coding Standards]] - applying these rules across a team
- [[Figma MCP Design-to-Code Pipeline]] - the input layer for design-driven work
- [[Getting Agency Teams to Actually Use AI]] - WordPress devs may resist if they see Claude as replacing their craft

## Open Questions

- How well does Claude Code handle complex ACF flexible content with nested repeaters?
- Can accessibility checks be made strong enough to trust generated markup without a manual pass?
- When should a team write an ability instead of a WP-CLI script?

## Sources

- [WordPress release announcements](https://wordpress.org/news/category/releases/)
- [WordPress 7.0 Field Guide](https://make.wordpress.org/core/2026/05/14/wordpress-7-0-field-guide/)
- [Abilities API updates in WordPress 7.2](https://make.wordpress.org/core/2026/11/19/abilities-api-updates-in-wordpress-7-2/)
- [WordPress requirements](https://wordpress.org/about/requirements/) and [PHP supported versions](https://www.php.net/supported-versions.php)
- [Build WordPress Plugins with AI, WordPress.com](https://wordpress.com/blog/2026/02/12/build-wordpress-plugins-with-ai-claude-code/)
- [Claude Cowork plugin and skills, WordPress.com](https://wordpress.com/blog/2026/02/13/new-plugin-and-skills-for-claude-cowork/)
- [MCP on WordPress Studio](https://wordpress.studio/docs/mcp-on-studio/)
- [Bricks AI abilities and skills](https://academy.bricksbuilder.io/builder/features/ai-abilities-and-skills/)
- [Introducing the Elementor MCP](https://elementor.com/blog/elementor-mcp-launch/)
- [ACF Abilities API integration](https://www.advancedcustomfields.com/resources/abilities-api/)
- First-hand project notes, July-December 2026

---
tags: [wordpress, claude-code, plugin-development, theme-development, workflow, mcp]
date_added: 2026-04-04
last_updated: 2026-12-22
