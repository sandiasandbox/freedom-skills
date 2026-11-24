---
name: marketplace-scan
description: "Rank listings from classifieds and marketplaces."
version: 1.0.0
author: "Freedom Skills"
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [marketplace, listings, comparison, dedup, report]
    related_skills: [evaluation, research, web-archive-recovery]
---


# Marketplace Scan — comparing and ranking listings

Method for "find me / compare <something>" requests on classifieds or
marketplaces. It does not depend on a site: it defines coverage, deduplication,
and evidence-based scoring.

## When to Use

- Compare prices or units in a specific segment.
- Audit a list of listings supplied by the user.
- Reconstruct an item's history (auction, accident, etc.).

## When Not to Use

- A single listing lookup; use the source directly.
- Bulk harvesting of a whole catalog.
- Ranking without a fixed segment; the comparison is meaningless.

## Inputs

Required: segment, years, budget, region, and required fields. Optional: a
closed list of URLs, a reference unit, and the objective (buy, audit, price).

## Required fields per candidate

| Field | Why |
|---|---|
| Identifier / URL | Traceability |
| Year, km, trim, transmission | Comparability |
| Price and currency | Core signal |
| Seller type (private/dealer) | Context |
| Location | Region filter |
| History (auction, accident) | Risk |
| Date checked | Freshness |

## 1. Set the scope

Record model/segment, years, budget, region, and whether coverage is full or a
sample. If the user gives URLs, that list is the universe.

## 2. Define comparables

Same configuration, generation, and engine. State accepted "similar" items and
excluded ones with reasons. Shared brand is not comparability.

## 3. Coverage

Each listing ends **read**, **partial**, **excluded with reason**, or
**unresolved**. Reconcile totals: listed, read, partial, excluded, unresolved.

## 4. Deduplication

Group by signature (year + km ± tolerance + price ± tolerance). A close match is
a **possible duplicate**: compare photos, trim, location, and text before merging.
Contradictory configurations are flagged, not resolved by intuition.

## 5. Pricing layers

Keep separate: (1) active listings, (2) appraisal or index, (3) new/list price.
Do not average across layers or present them as transactions.

## 6. Evidence matrix

| Field | Status |
|---|---|
| Identity / registration | confirmed / unverified |
| Price and km | confirmed / seller-reported |
| History | confirmed / unverified |
| Documents | opened / pending |

Confirming one field does not verify the rest. `null` is not `false`.

## 7. Ranking

Score with explicit weights (km, price, year, configuration, recency) and stated
penalties (outside region, high km, adverse history, missing critical data).
Distinguish "best on paper" from "best documented".

```json
{
  "candidate": "URL",
  "score": 0,
  "weights": {"km": 0.30, "price": 0.25, "year": 0.15, "config": 0.20, "recency": 0.10},
  "penalties": ["..."],
  "evidence": {"identity": "confirmed", "price": "seller-reported"},
  "rank": 1
}
```

## 8. Report

One-line verdict, market table, ranking with direct links and date checked,
reference audit, exclusions with reasons, risks, and an action plan. No
actionable links, no recommendation.

## Pitfalls

- A listing can be reposted under a different price.
- Seller statements are not verified facts.
- A price without km or trim is not comparable.
- A sample is not the market.
- Do not invent price, km, trim, or history.

## Worked example

20 URLs → 2 unreadable, 18 read → 3 possible duplicates → 15 unique → 2 excluded
(out of region) → 13 ranked → top 3 with links, date, and evidence status.

## Done criteria

- Every requested item has a status and a total is reconciled.
- Ranking weights and penalties are declared.
- Each recommendation links to its listing and states what is unverified.
