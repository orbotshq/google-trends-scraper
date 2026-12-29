# Google Trends Scraper: Trending Now, Keyword Interest & Trend Duration

Reliable Google Trends data on the [Apify](https://apify.com) platform, billed pay-per-event
in USD. Built and maintained by **orbots**.

> **Not affiliated with, endorsed by, or sponsored by Google LLC.** "Google" and "Google
> Trends" are trademarks of Google LLC. This is an independent tool that reads publicly
> available Google Trends data; it is not an official Google product.

**▶️ Run it on Apify:** https://apify.com/orbots/google-trends-scraper

---

## What it does

- **Trending searches** for 100+ countries and sub-regions (e.g. `US-CA`, `FR-75`), with
  estimated search volume.
- **Active trends vs. ended**, plus **trend duration**: how long each ended trend lasted.
- **Topic categories**: Google's own 19, on the terms that Google puts in one, with an
  optional `categories` filter to keep only the ones you want. Terms without a category are
  left out while the filter is on.
- **Interest over time**, **interest by region** and **related queries** (top and rising, when
  you add `related_queries` to `dataTypes`) for keywords you provide.
- **No item cap.** The US 24-hour list held 341 to 898 terms in our 31 daily runs from
  2026-10-06 to 2026-11-05.
- A run that collects nothing is **not charged at all**.

## Why this one

- **Reliability first.** The official Google Trends source is flaky; this Actor is built to
  degrade gracefully. When part of a request is throttled, it returns the regions that
  responded and reports the ones that didn't, instead of failing the whole run.
- **Price.** $0.00005 per run plus $0.0001 per row ($0.10 per 1,000), the same on every Apify
  plan. In keywords mode a term costs at most $0.001 in runs with up to 1,024 MB of memory
  (the default is 512 MB). A run that returns no rows costs nothing.
- **Built for schedules.** With `onlyNew: true` each run skips the trends that your earlier
  `onlyNew` runs returned for the same country and window. It saves money when runs overlap,
  such as the 24-hour list every few hours or the 7-day list every day. With the 24-hour list
  once a day the cost stays about the same, since lists a day apart share almost no trends.
  In keywords mode, with `related_queries` in `dataTypes`, `markNewQueries: true` marks the
  queries that your earlier runs with it on had not returned (`is_new`) and saves the new
  rising ones in a free `NEW_QUERIES.csv`. Every row still comes, and the price stays the same.
- **Agent-ready.** Exposed to AI agents through Apify's MCP server;
  see the [MCP page](https://apify.com/orbots/google-trends-scraper/api/mcp).

## Output (shape)

Each row is one trend (trending mode) or, in keywords mode, one point of the curve, one
region or one related query. Typical fields in trending mode:

| field | meaning |
|---|---|
| `type` | `trending_now` (or `interest_over_time` / `interest_by_region` / `related_queries` in keywords mode) |
| `term` | the trending query |
| `rank` | position in the feed (1 = hottest) |
| `geo` | country or sub-region code (e.g. `US`, `US-CA`, `FR-75`) |
| `search_volume` / `formatted_volume` | Google's estimated volume, as a number (`200000`) and as the label shown in the UI (`200K+`) |
| `category` / `categories` | Google's topic for the term: the main one, and the full list (`null` and `[]` when Google gives none) |
| `is_active` | whether the trend is still running |
| `started_at` / `ended_at` | when the trend started and ended, as Unix time in seconds, UTC (`ended_at` is `null` while active) |
| `duration_minutes` | how long the trend lasted, once it has ended (`null` while active) |
| `trends_url` | direct link to the term's Google Trends explore page |

## Quick start

Run from the [Actor page](https://apify.com/orbots/google-trends-scraper), or call it via the
Apify API and get the rows back in one request:

```bash
curl -X POST "https://api.apify.com/v2/acts/orbots~google-trends-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{ "mode": "trending", "trendingGeos": ["US", "GB", "BR"], "trendingHours": "24" }'
```

Replace `YOUR_APIFY_TOKEN` with your API token (Apify Console > Settings > API & Integrations).
On 2026-11-05 these three lists held 1,104 rows, which costs $0.11. For a
cheap first try, add `"maxItems": 20`: the run stops at 20 rows, all from the first country,
and costs $0.00205.

`trendingHours` is text, so keep the quotes: `"4"`, `"24"`, `"48"` or `"168"`. Add
`"onlyNew": true` for schedules, or `"categories": ["Sports"]` to keep one vertical.
Full input options and examples are on the Actor page.

## Support

Issues and feature requests: open an issue in this repository, or use the **Issues** tab on
the [Apify Actor page](https://apify.com/orbots/google-trends-scraper).

---

*orbots builds small, reliable data Actors on Apify. Data is read from publicly available
sources; see each Actor's page for details and terms.*
