# WordPress MCP Troubleshooting

> "Connected" usually means a local process started. Test each hop separately and most mysteries turn into a five-minute fix.

## Overview

A WordPress MCP connection is a chain: AI client, local bridge, TLS, web server, WordPress login, MCP session, abilities. The status light in your client often reports on the first link only. That's why the common failure looks so odd: green status, no tools, no error.

The method is to stop asking the client and test the chain from the WordPress end, one link at a time, with a tool that can't hide the answer. Usually that is `curl`.

## Key Concepts

### Why "connected" can be a lie

The `@automattic/mcp-wordpress-remote` bridge is a small program your client launches. When it can't reach WordPress during startup, it keeps running and hands the client a degraded reply with no usable capabilities. Its README documents this. The client sees a live server that offers nothing.

So "connected with zero tools" is a symptom shared by a stopped site, a certificate failure, a bad login and a protocol mismatch. Don't pick your favourite cause. Climb the ladder.

### Bad logins can look like no login

A Basic auth request with a username that doesn't exist gave me the same response as sending no credentials at all. Nothing said "wrong user". If you typed `admin` out of habit, the server won't correct you.

## The Diagnosis Ladder

Run these in order and stop at the first failure.

### 1. Is the site up, at this exact address?

```bash
curl -sS -o /dev/null -w "%{http_code} %{redirect_url}\n" https://example.com/wp-json/
```

Expect 200 and no redirect. A 404 points to permalinks, which must not be "Plain". A redirect between `www` and non-`www` matters: bridge 0.5.6 refuses redirects to another host, and I've had a staging copy whose certificate covered only one of the two names. Fix the configured URL. Don't rely on the redirect.

### 2. Does the login work, outside MCP?

```bash
curl -sS -u "agent-user" https://example.com/wp-json/wp/v2/users/me
```

Leaving the password off makes curl prompt, which keeps it out of shell history. Read the body, not just the code:

| Response | Likely meaning |
|---|---|
| Your user as JSON | Auth is fine. Go to step 3 |
| `rest_not_logged_in`, 401 | Wrong username, wrong or revoked application password, or the server is dropping the `Authorization` header |
| `incorrect_password` with "Lost your password?" HTML | Something is sending the request through the normal login form logic |

That last one is worth remembering. On one site, freshly created application passwords all failed with login-page wording and a 500 status. The cause was the obsolete **JSON Basic Authentication** plugin, a leftover from before core had application passwords. It checked them as account passwords. Deactivating it fixed everything at once, no code needed. If a REST route speaks to you in login-screen language, look for that plugin first.

### 3. Is the MCP endpoint there?

```bash
curl -sS -o /dev/null -w "%{http_code}\n" -u "agent-user" \
  https://example.com/wp-json/mcp/mcp-adapter-default-server
```

In my setup, a healthy endpoint answered a plain GET with 405, because it expects POST. That is good news. A 404 means the adapter is inactive or its route never registered.

### 4. Does a real session return tools?

A hand-made `tools/list` without a session fails with "Missing Mcp-Session-Id header" even when you are logged in. That is a flaw in the test, not the site. Send `initialize` first, copy the `Mcp-Session-Id` response header, then call `tools/list` with it. With shell access you can skip HTTP completely:

```bash
echo '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}' \
  | wp mcp-adapter serve --user=agent-user --server=mcp-adapter-default-server
```

If this lists tools and your client doesn't, WordPress is healthy and the fault is in the bridge, TLS or client.

### 5. Are the abilities exposed?

Three tools is the normal, complete result on the default server. They are the discovery tools, and the site's abilities sit behind them. If discovery comes back empty, check that:

- the plugin's own AI or abilities switch is on (Bricks and ACF both have one)
- the ability sets `meta.public` or `meta.mcp.public`
- the ability has a registered category. Without one, registration returns `null` and says nothing unless `WP_DEBUG` is on
- the connected user is allowed to run it

## Known Causes in Detail

### Protocol-version mismatch

**Symptom:** login works, server connects, zero tools. Reconnecting shows `MCP-Protocol-Version must be 2025-11-25 for this session`.

**Cause:** bridge 0.4.0 and older always sent a fixed `2025-06-18` version header. MCP Adapter 0.7.0 began enforcing the version agreed at `initialize`. Sites on the older adapter kept working, which made it look like a problem with one site.

**Fix:** use bridge 0.5.0 or later. If you added a `CUSTOM_HEADERS` override as a workaround, remove it. It now overrides the correct header and breaks newer sessions.

The lesson outlasts the bug: a workaround needs a removal date. Three days after I added mine, the proper fix made it the problem.

### Stale npx cache

If the logs show an old bridge although your config says `@latest`, npx may be reusing a cached copy. Find the cache with `npm config get cache`, delete its `_npx` folder, and reconnect. On client machines, pin a version you have tested so an update can't surprise you mid-project.

### Local HTTPS

**Symptom:** curl works on the local site, Node tools report only "The HTTP request failed".

**Cause:** the local certificate is trusted by the operating system but not by Node, which has its own list. curl's success is what misleads you.

**Fix:** set `NODE_OPTIONS=--use-system-ca` for that server. Don't use `NODE_TLS_REJECT_UNAUTHORIZED=0`: it disables certificate checks, and settings like that get copied to production configs. Some tools also refuse plain HTTP unless told otherwise. Novamira's CLI wants `NOVAMIRA_ALLOW_INSECURE_HTTP=1` on every command, not only at login.

### Local site started after the client

Stdio servers connect when Claude Code launches. If the local site was stopped at that moment, starting it later doesn't bring the tools back by itself. In July my only reliable fix was a restart. Current docs say to open `/mcp` and choose **Reconnect**, or run `/mcp reconnect all`. Start the site first in either case. In a headless `claude -p` run, start the run again.

### The config is in a file nobody reads

User-level servers for Claude Code live in `~/.claude.json`. Some third-party setup guides name other paths, which are ignored in silence. Use `claude mcp add`, then `claude mcp get <name>` to confirm what was stored.

### It worked until the cleanup

Restoring a backup or rotating credentials can kill the agent's application password. A sudden 401 after a restore is expected. Create a new one and don't go hunting for a bug.

## For Agents

- Don't report a WordPress MCP server as working from its status alone. Prove it with one read call.
- Run the ladder in order. Change one thing at a time and re-test the same step.
- Read response bodies. `rest_not_logged_in` and `incorrect_password` have different causes.
- Record adapter, bridge and WordPress versions before proposing a fix.
- Never disable TLS verification, set a permission callback to always true, or switch to an administrator to get past an error.
- Never paste an application password into a command, log or message. Ask the person to enter it.
- If tools are missing because the site was down at launch, say so and ask for a reconnect. Don't imitate MCP by writing to the database.
- When you add a workaround, note the version that makes it unnecessary.

## Version Notes (as of December 2026)

- MCP Adapter 0.7.4 and bridge 0.5.6 are the current releases I checked.
- Adapter 0.7.2 stopped rejecting requests that leave out the version header after `initialize`. A header that is sent must still match, so an old bridge still fails.
- Bridge releases 0.5.0 to 0.5.4 each required signing in again for OAuth, because tokens were stored per version. Application passwords aren't stored that way.
- `/mcp reconnect all` needs Claude Code 2.1.284 or later.

## Connections

- [[Connecting Agents to WordPress]] - choosing the connection in the first place
- [[Bricks Agent Gotchas Reference]] - problems after the connection works
- [[Elementor with AI Agents]] - builder-specific write failures
- [[meta-box-abilities]] - a plugin whose post type abilities must be switched on
- [[Working Effectively with Coding Agents]] - the general habit of verifying instead of trusting status

## Open Questions

- Could the bridge report a failed upstream as failed, not as connected and empty?
- How long will adapter and bridge versions need to be matched by hand?

## Sources

- [MCP Adapter releases](https://github.com/WordPress/mcp-adapter/releases)
- [MCP Adapter troubleshooting guide](https://github.com/WordPress/mcp-adapter/blob/trunk/docs/troubleshooting/common-issues.md)
- [MCP Adapter CLI guide](https://github.com/WordPress/mcp-adapter/blob/trunk/docs/guides/cli-usage.md)
- [mcp-wordpress-remote releases](https://github.com/Automattic/mcp-wordpress-remote/releases) and [README](https://github.com/Automattic/mcp-wordpress-remote)
- [Claude Code MCP documentation](https://code.claude.com/docs/en/mcp)
- First-hand project notes, July-November 2026

---
tags: [wordpress, mcp, claude-code, debugging, ai-agents]
last_updated: 2026-12-22
