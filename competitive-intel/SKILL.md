---
name: competitive-intel
description: "Track competitors and pricing with cited evidence."
version: 1.0.0
author: "Freedom Skills"
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [competitive-intel, pricing, monitoring, evidence]
    related_skills: [monitoring, evaluation, research]
---


# Competitive Intel — competitors and pricing with evidence

Maintain a competitor list, watch verified changes, and report them with source
and date. Never invent a competitor, a price, or a launch.

## When to Use

- Maintain a competitor and pricing map for a product or market.
- Detect changes in pricing, packaging, or positioning.
- Prepare a market brief with primary sources.

## When Not to Use

- Market sizing or financial forecasting; use `research`.
- Rumors or unverified social posts as the only source.
- Scraping behind a login without authorization.

## Step 1 — Define the universe

Classify every candidate as `confirmed`, `adjacent`, or `pending`. A competitor is
`confirmed` only with a primary source (official site, pricing page, press
release). If there are no confirmed direct competitors, say so.

## Step 2 — Choose source tiers

| Tier | Source | Use |
|---|---|---|
| 1 | Official pricing page, docs, changelog | Price and feature facts |
| 2 | Official press release, investor update | Launches and strategy |
| 3 | Reputable press | Context, never the sole source |
| 4 | Social posts, forums | Leads only |

## Step 3 — Separate price layers

Record list price, promotional price, and enterprise or custom pricing as
separate fields. Do not average them or compare different layers as if equal.

## Step 4 — Log changes

```json
{
  "competitor": "example",
  "field": "price",
  "old": "49 USD",
  "new": "59 USD",
  "currency": "USD",
  "billing": "monthly",
  "source": "https://...",
  "observed_at": "2026-01-01T00:00:00Z",
  "confidence": "high"
}
```

If the source is inaccessible, record `observed_at` and the blocker; do not write
"no change".

## Step 5 — Report

For each competitor: segment, pricing layers, key features, recent changes, and
impact. Recommend an action only when the evidence supports it.

## Pitfalls

- A similar product in another segment is not a direct competitor.
- A pricing page may show a regional or annual price by default.
- A LinkedIn post is a lead, not a confirmed launch.
- Absence of a change is not evidence of stability; the source may be cached.
- Old bookmarks and legacy pricing pages produce false "changes".

## Worked example

Universe: three confirmed, two adjacent. Track the pricing page weekly. On a
change, log old and new price, currency, billing period, source URL, and
timestamp. Report the delta and the affected segment.

## Done criteria

- Every competitor and price has a primary source and a date.
- Changes are logged as old/new pairs, not prose.
- Unconfirmed candidates are labeled, not merged into the confirmed set.
