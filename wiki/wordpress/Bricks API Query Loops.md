# Bricks API Query Loops

> Bricks can loop over a remote JSON API with no plugin. The visitor's choice travels in the URL, and the server does everything else.

## Overview

An API query loop is server-side rendering. While WordPress builds the page, Bricks requests a URL, decodes the JSON, finds an array in it and repeats an element once per item. The browser never talks to the API.

That one fact explains most of the design:

- User input has to reach the server, so it goes in the **page URL**, and changing it means a page load.
- The API sees your server's IP address, not the visitor's.
- Bricks' AJAX filters and live search don't apply here.
- Visitors control part of an outbound request from your server, so you have to limit what they can send.

I wrote a full step-by-step tutorial with a live weather demo [on my site](https://brendan-oconnell.com/bricks-builder-api-query-loop/). This article keeps the model, the decisions and the traps.

## Key Concepts

### When to use one

| Situation | Choice |
|---|---|
| Read-only list, one source, changes often | API query loop |
| A few fixed variations (cities, categories) | API loop driven by a custom field per page |
| Instant filtering, sorting or search | Sync the data into a post type and use Query Filters |
| Items need their own pages and SEO | Sync into WordPress |
| Joining several APIs or reshaping data | Custom code or a small middle layer |
| Per-visitor private data | Custom code with proper authorization |

### The four settings that matter

- **URL and parameters.** Dynamic data resolves here, in headers, and in the body. Put query-string values in URL Parameters, because Bricks drops any parameter whose value is empty. That makes optional filters simple. It also drops `0`, so a meaningful zero belongs in the URL itself.
- **Response path.** Dot notation to the array: `properties.periods`. If the path is wrong, Bricks falls back to the whole response and may loop over its top-level keys, giving you a few empty cards instead of an error.
- **Cache duration.** The default is 300 seconds. The resolved request is part of the cache key, so different searches don't collide. In my testing, error responses were cached for the same duration.
- **No-results text.** An empty list, a timeout and an HTTP error all look the same to the visitor. Word the message so it's true for each.

Inside the loop, print fields with `{query_api @key:'name'}`. Nested fields use a pipe: `{query_api @key:'title|rendered'}`. Dots are for the response path, pipes are for tags. Mixing them up is the most common mistake.

### Letting the visitor choose

The pattern is `{url_parameter:name @fallback:'default'}` in the request, plus something on the page that sets the parameter:

- **Links** back to the same page, such as `?office=LOT&x=76&y=73`. Good for a short list of choices.
- **A form with `method="get"`** for search boxes and dropdowns.

Two rules. Any tag in the URL *path* needs a fallback, or the first visit requests a malformed address. And never name a field `s`: WordPress treats it as a site search and your page returns a 404. The native Bricks Search element hardcodes that name, so it can't drive this pattern.

If the choices are a fixed list, consider skipping user input altogether. A "City" post type with the API values in custom fields gives you clean URLs, and visitors can't alter the request.

### Pagination

Bricks can paginate an API loop when the API accepts a page or offset and reports a total. Enable pagination in the API settings, add a Pagination element and target the loop.

The total path needs a source prefix, `body.` or `header.`:

| API | Style | Total path |
|---|---|---|
| WordPress REST API | Page number | `header.x-wp-totalpages` |
| Discogs | Page number | `body.pagination.pages` |

Leave off the prefix and you silently get one page. For page-number APIs the total is the number of *pages*. For offset APIs it's the number of *items*, and Bricks divides by the page size. The Academy page describes the "Offset key" in two different ways, so for offset APIs confirm page two against the raw API before trusting it.

There's no "maximum items" setting. The endpoint has to limit itself. I found one weather endpoint that ignored `limit` and returned 424 alerts, while a sibling endpoint respected it. Hiding extras with CSS still renders them.

### Worked example: weather.gov

This needs no key, which makes it the best API to learn on. Forecasts are addressed by forecast office and grid cell, so look up each location once at `/points/{lat},{lon}`.

```json
{
  "hasLoop": true,
  "query": {
    "objectType": "api",
    "api_url": "https://api.weather.gov/gridpoints/{url_parameter:office @fallback:'SGX'}/{url_parameter:x @fallback:'57'},{url_parameter:y @fallback:'14'}/forecast",
    "api_method": "GET",
    "response_path": "properties.periods",
    "cache_time": 600,
    "no_results_text": "No forecast is available for this location right now."
  }
}
```

What it taught:

- The loop element is the repeating card. The grid goes on its **parent**, or you get a stack of one-card grids.
- `/observations/latest` returns an object, which can't be looped as a list. `/observations?limit=1` returns a one-item list, which can.
- Booleans print as `1` or an empty string. Bind one to a data attribute and style `[data-daytime=""]`, no conditions needed.
- `{query_api @key:'probabilityOfPrecipitation|value' @fallback:'0'}` avoids a lonely "%" when the value is null.
- Remote images go in the Image element's external URL. They aren't imported, so they load from the API's host.

### Worked example: Discogs

A searchable record grid adds three things: authentication, user-typed input and real pagination.

- **Loop:** the database search endpoint, response path `results`, pagination total `body.pagination.pages`.
- **Search:** a plain GET form whose fields map to URL parameters. Use a name like `artist`, never `s`. Empty fields drop out of the request on their own.
- **Nested arrays:** a numeric index works as a key: `{query_api @key:'format|0'}`.
- **Auth:** when I called the API without credentials in December 2026, search, artist and release requests all returned 401. Plan on needing a token.
- **Rate limit:** the same responses reported a limit of 25 requests for unauthenticated calls. Every distinct search is a new request, so cache accordingly.

The first version of this page put search, filters and results logic into one HTML element with JavaScript. It worked, but nobody could edit it in Bricks. A native loop with a GET form does the same job with a page reload, and stays editable.

### Before production

- **Allow-list input.** The host is fixed, but a parameter in the path lets visitors reach other endpoints on that API. Map short keys to known values.
- **Expect cache flooding.** Each distinct request creates a transient and an outbound call. Allow-listing fixes this too.
- **Keep secrets in constants.** Enable "Use PHP Constant" and define `BRX_QUERY_API_KEY_<ELEMENT_ID>` in `wp-config.php`. The name includes the loop element's ID, so rebuilding or duplicating the element breaks auth.
- **Check TLS verification.** In the 2.4 source, certificate verification was off by default for these requests. Turn it on with the `bricks/query_api/request_args` filter, especially when sending a token.
- **Read the API's terms** on caching, attribution and image use.

## For Agents

- Fetch the raw JSON first. Identify the array, the field names and the endpoint's own limit.
- Build with a hardcoded URL, confirm the loop, then add dynamic parameters.
- Set `objectType` to `api`, and point `response_path` at an array, never an object.
- Use dots in the response path and pipes in tags.
- Add a fallback to every tag in the URL path.
- Build cards from plain elements. API loops don't render Bricks components.
- Don't attach Query Filters or live search, and don't replace them with a large HTML element.
- Test four URLs: no parameters, valid parameters, invalid parameters and page two.
- Never put a token in element settings, page content or a log.

## Version Notes (as of December 2026)

- API queries arrived in **Bricks 2.1** (October 2025). The Academy still labels them experimental.
- The documented limits: no Query Filters, no live search, no components, JSON only, no automatic media import, no retry or backoff.
- The caching, parameter-dropping and TLS behavior came from reading the 2.4 theme source and testing the demo. I haven't re-checked them on 2.5.
- HTML import can't create a loop. Import the layout, then add `hasLoop` and `query` with `bricks/batch-update-elements`.

## Connections

- [[Bricks Builder with AI Agents]] - building these loops through abilities
- [[Bricks Agent Gotchas Reference]] - loop and import failures outside the API case
- [[Bricks Components and Design Systems]] - what you give up when components aren't available
- [[WordPress Architecture Decision Framework]] - deciding when data should live in WordPress

## Open Questions

- Do nested API loops (a detail request per item) perform acceptably? It means one request per parent item, and I haven't tested it.
- Does the Pagination element preserve search parameters in every setup? Test this per build.
- At what traffic level does syncing into WordPress become the cheaper option?

## Sources

- [Bricks Builder API Query Loop, brendan-oconnell.com](https://brendan-oconnell.com/bricks-builder-api-query-loop/)
- [Query Data from APIs, Bricks Academy](https://academy.bricksbuilder.io/builder/dynamic-content/query-data-from-apis/)
- [Bricks 2.1 changelog](https://bricksbuilder.io/release/bricks-2-1/)
- [api.weather.gov forecast endpoint](https://api.weather.gov/gridpoints/SGX/57,14/forecast)
- [Discogs API search endpoint](https://api.discogs.com/database/search), called without credentials
- First-hand project notes, August-September 2026

---
tags: [wordpress, bricks, api, query-loops]
last_updated: 2026-12-22
