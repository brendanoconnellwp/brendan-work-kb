# Cloudflare Cost Control

> Serverless bills come from things you forgot were awake. Find the product first, then the resource, then the behaviour, and check that the fix worked.

## Overview

Most of Cloudflare charges for activity: a request, a query, a millisecond of CPU. Those costs track use, so they rarely surprise anyone. The surprises come from three places that charge for something else:

- **Containers** charge for reserved memory while awake, busy or not.
- **Workers AI** charges for tokens, and a cron can spend them while you sleep.
- **R2** charges for what you *kept*, including things you thought had expired.

The mental model is **rent versus work**.

## Key Concepts

### Attribute in three steps

1. **Product.** The Billable Usage dashboard uses the same data as the invoice and breaks each day down by product. The *daily shape* is the clue: a flat line means something never sleeps, a nightly spike means cron, and a slow ramp means storage.
2. **Resource.** The billing view stops at the product. To find *which* container, bucket or Worker, you need that product's own metrics.
3. **Behaviour.** Knowing the bucket isn't an explanation. Ask what writes to it, and what is supposed to delete.

Step 2 is where I've got stuck. I once had a charge for neurons with no idea which app was behind it. If a Worker calls Workers AI directly, there may be no gateway log to look at. **Attribution is something you build in beforehand.** Send every model call through AI Gateway, tagged with app, client and job.

### The container that never slept

I host a visual editor in a container, and it was billing for days when I'd barely opened it. The timeout was set. The container ignored it.

The cause: when the idle timer ran out, that SDK version would only stop a container if none of the processes it had started were still running. My editor's agent process is *always* running. So each time the timer expired, the hook took its backups, the SDK declined to stop, and the timer began again. One instance ran for about 28 hours straight.

The fix was to stop the container explicitly in the expiry hook, unless someone had used it during the backup.

Three lessons:

- **A sleep setting is a request.** Confirm in the instance list that it's actually asleep.
- **Know what counts as activity.** In that setup, traffic through a tunnel didn't reset the timer, because the Durable Object never saw it. I'd added a keepalive to compensate, and keepalives are how things end up awake forever.
- **Idle costs nearly what busy costs.** On a `standard-2` instance at list price, reserved memory was about 90% of the hourly cost.

### The idle tail

Even with sleep working, you pay from the last action until the timeout. With a 30-minute keepalive window followed by a 45-minute sleep timer, a 30-minute session left the container awake for another 75 minutes. The tail cost more than the work.

In order of value:

1. Shorten stacked timers. I cut both to 10 minutes.
2. Stop when the last tab closes, instead of waiting for a timer.
3. Measure peak memory, then pick a smaller instance.
4. Ask whether the job needs a container at all. See [[Cloudflare Computer Agent Runtime]].

Shorter timers mean more cold starts, so save state before sleep. Container disk is wiped by default.

### R2: the delete that never happens

The same editor's backups went to R2, with an expiry time set on each one. The storage charge kept climbing. In that SDK version the expiry controlled whether a backup could be *restored*. It never deleted the objects.

The fix was to delete the older backup whenever a new one is recorded, keeping the current one and the one before.

I nearly used a 30-day lifecycle rule instead. It would have deleted backups that were old *because nothing had changed*, which were still the only copy. Expire by "has been replaced", not by age, unless age really is the rule.

One tool also misled me: `wrangler r2 bucket info` reported zero objects for a bucket that was far from empty. Cross-check with the dashboard or the objects API before deciding a bucket is clean.

### Using the cf CLI to attribute spend

The [[cf CLI]] covers the wider API, and it's a good job for an agent because it's mostly read-only lookups. What I'd run:

```sh
cf cli search "billable usage"           # find the command; keep the wording anonymous
cf billing usage get-v1                  # the current billing period, by product
cf containers applications list          # which container apps exist
cf containers applications instances list --help
cf r2 buckets metrics list               # account-level R2 totals
```

If you pass custom dates to `get-v1`, the range must include your **billing cycle's anchor day**, or it returns nothing. An empty result doesn't mean no charges.

For R2 by bucket, the GraphQL Analytics API has storage and operations datasets with a `bucketName` field.

### Polling versus webhooks

Polling costs the same whether or not anything happened. In a Notion-driven build pipeline, an n8n workflow that checked a board every two minutes used roughly 2,000 of 2,500 monthly executions in three days. Replacing it with a webhook fired by the status change took the idle cost to zero.

| Use | When |
|---|---|
| Webhook | The source can send one. Filter before starting a run, then re-read the record |
| Slow poll | No webhook, and minutes of delay are fine. Poll cheaply and exit early |
| Durable Object alarm | You know *when* to look again. One wake beats a hundred checks |
| Webhook plus a daily check | Missing an event would really hurt |

### CI minutes are a shared budget

GitHub's free allowance for private repos is shared across the account. One of my scheduled jobs re-embedded about 42,000 text chunks every day, around 55 minutes a run, and used up the allowance for every other project.

It now runs weekly, embeds only new items, and exits early when there's nothing to do. That takes about five minutes. **Check for new work first, and before installing anything.**

## Controls Worth Setting

| Control | Does it stop spending? |
|---|---|
| Budget alert | No. It emails you when account-wide usage spend crosses a line |
| Workers or Durable Objects spending limit | Yes, but account-wide for that product, so every app using it can go down |
| AI Gateway policy | Yes, for model calls that go through the gateway |
| Your own caps in code | Yes, and the most precise: runs per job, calls per day, steps per turn |

A Workers limit doesn't cover Workers AI or R2. Start with a low budget alert, gateway budgets on AI, and caps in code. Save hard limits for accounts where an outage is better than a bill.

## For Agents

- Find the product, then the resource, before proposing a fix. Don't guess from project names.
- Treat an empty usage result as a failed query until proven otherwise.
- Keep billing work read-only. Ask before deleting objects, stopping instances or creating a spending limit.
- After fixing an idle problem, list instances once the timeout has passed and confirm it stopped.
- Every scheduled job needs a cheap "nothing new" exit, a cap and an owner.
- Any code that writes backups must also contain the code that deletes them.
- Never add a keepalive without a maximum lifetime.

## Version Notes (as of December 2026)

- Workers AI includes 10,000 neurons a day, then $0.011 per 1,000 on Workers Paid. On the free plan, calls fail past the allowance.
- Containers bill memory and disk as provisioned and CPU as used. Workers Paid includes 25 GiB-hours of memory a month, which a 6 GiB instance uses in just over four hours.
- R2 Standard storage rises from $0.015 to $0.0185 per GB-month on January 1, 2027. Existing pay-as-you-go subscriptions move on March 15, 2027. Deletes are free.
- AI Gateway spend limits are deprecated in favour of Policies.
- The never-sleeping container was on a prerelease 0.x Sandbox SDK. SDK 1.0 works differently: you own the Durable Object and call `setInactivityTimeout()` yourself.
- Workers Builds includes 6,000 build minutes a month on paid plans and 3,000 on free.
- CLI commands were checked by search and help text against `cf` 1.0.0-beta.30. Names may change.

## Connections

- [[cf CLI]] - the tool behind the attribution steps
- [[Agent Architecture Patterns on Cloudflare]] - choosing primitives before they cost money
- [[Building a Visual Editor for Astro]] - the project where containers earn their keep
- [[Cloudflare AI Platform Unified Inference Layer]] - central logging for model spend
- [[Change Desk Plan-Approve-Build Pipeline]] - where the polling lesson came from
- [[n8n for Agency Ops]] - execution limits and triggers
- [[Autonomous Research Agents]] - capping an agent that creates its own work

## Open Questions

- What's the cleanest way to charge container hours back to one client or project?
- Can container snapshots make waking fast enough to use a two-minute timeout?

## Sources

- [Containers pricing](https://developers.cloudflare.com/containers/pricing/)
- [Workers AI pricing](https://developers.cloudflare.com/workers-ai/platform/pricing/)
- [R2 pricing](https://developers.cloudflare.com/r2/pricing/) and [R2 metrics](https://developers.cloudflare.com/r2/platform/metrics-analytics/)
- [Billable usage](https://developers.cloudflare.com/billing/manage/billable-usage/), [budget alerts](https://developers.cloudflare.com/billing/manage/budget-alerts/) and [spending limits](https://developers.cloudflare.com/billing/manage/spend-management/)
- [AI Gateway policies](https://developers.cloudflare.com/ai-gateway/features/policies/)
- [Durable Object Container API](https://developers.cloudflare.com/containers/api/durable-object-container/)
- [Workers Builds limits](https://developers.cloudflare.com/workers/ci-cd/builds/limits-and-pricing/)
- [GitHub Actions billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions)
- First-hand project notes, August-November 2026

---
tags: [cloudflare, cost-control, ai-gateway, workflow, agency-ops]
last_updated: 2026-12-22
