# Google Trends Scraper — Trending Now & Trend Duration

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
- **Active trends vs. ended**, plus **trend duration** — how long each trend has been running.
- **Interest over time** and **interest by region** for keywords you provide.
- Up to ~370 terms per run in large markets. **No item cap.**
- A run that collects nothing is **not charged at all**.

## Why this one

- **Reliability first.** The official Google Trends source is flaky; this Actor is built to
  degrade gracefully — when part of a request is throttled, it returns the regions that
  responded and reports the ones that didn't, instead of failing the whole run.
- **Honest pricing.** A small start fee plus a per-result fee that scales down with volume.
  A run that returns zero rows costs nothing.
- **Agent-ready.** Exposed to AI agents as a buyer through Apify's MCP interface.

## Output (shape)

Each row is one trend or one interest data point. Typical fields:

| field | meaning |
|---|---|
| `term` | the trending query or the keyword you asked about |
| `geo` | country or sub-region code (e.g. `US`, `US-CA`, `FR-75`) |
| `estimated_volume` | estimated search volume bucket |
| `is_active` | whether the trend is still running |
| `duration_minutes` | how long the trend has been active |
| `started_at` / `ended_at` | trend window timestamps |
| `interest_over_time` | time series for a keyword (interest mode) |
| `interest_by_region` | regional breakdown for a keyword (interest mode) |

## Quick start

Run from the [Actor page](https://apify.com/orbots/google-trends-scraper), or call it via the
Apify API:

```bash
curl -X POST "https://api.apify.com/v2/acts/orbots~google-trends-scraper/runs?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{ "mode": "trending", "geos": ["US", "GB", "BR"] }'
```

Then read the dataset from the run. Full input options and examples are on the Actor page.

## Support

Issues and feature requests: open an issue in this repository, or use the **Issues** tab on
the [Apify Actor page](https://apify.com/orbots/google-trends-scraper).

---

*orbots builds small, reliable data Actors on Apify. Data is read from publicly available
sources; see each Actor's page for details and terms.*
