---
name: monitoring
description: "Track sources for changes and report with provenance."
version: 1.0.0
author: "Freedom Skills"
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [monitoring, tracking, changes, alerts, RSS, feed, sweeps]
---


# Monitoring — change detection with provenance

Watch a source, API, or service for changes and report what changed, when, and
where. Monitoring without a defined change is just fetching.

## When to Use

- Track posts, news, prices, or product updates.
- Watch an API or page for format or availability changes.
- Build a change-detection pipeline for a research or business need.

## When Not to Use

- One-off checks; use `research` or `blocked-page-recovery`.
- High-frequency polling of a source that forbids it.
- Real-time alerts where a delay is unacceptable.

## Step 1 — Define the change

One sentence: what changes, what threshold matters, and what should trigger a
report. Example: "any new post on the changelog" or "price differs from the last
snapshot by more than 5%".

## Step 2 — Choose sources

| Source | Best for | Notes |
|---|---|---|
| RSS/Atom | Blogs, news | Cheapest; check `content:encoded` |
| Official API | Prices, status | Stable schema; watch rate limits |
| HTML page | No feed | Parse a stable container, not the layout |
| Archive | Historical | Dated snapshots, not live |

## Step 3 — Design the sweep

- One batch per source; bounded pages.
- Store the raw response and a hash per item.
- Compare against the last snapshot, not against memory.
- Back off on 429/403; change route or pause.

## Step 4 — Detect

Classify each item as `new`, `changed`, `removed`, or `format_changed`. A layout
change is not a content change; compare the extracted fields, not the HTML.

## Event schema

```json
{
  "source": "https://...",
  "item_id": "...",
  "change_type": "new",
  "observed_at": "2026-01-01T00:00:00Z",
  "previous": null,
  "current": "https://...",
  "summary": "..."
}
```

## Step 5 — Report

Group by source, put the newest first, and include the source URL and timestamp.
For alerts, send only confirmed changes; put uncertain ones in a digest.

## Pitfalls

- A cached page looks unchanged; vary the request or check the response date.
- A blocked source is not "no changes"; report the blocker.
- Removing an item from page 1 is not removal from the site; check pagination.
- Feeds can reorder items without changing content.

## Worked example

Changelog RSS → fetch feed → hash each entry → compare with the previous
snapshot → two new entries → report title, URL, date, and source.

## Done criteria

- The change definition is written before the first sweep.
- Each event has a source, timestamp, and change type.
- Blocked or partial sweeps are reported as such.
