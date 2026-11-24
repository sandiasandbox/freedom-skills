---
name: marketplace-scan
description: "Rank listings from classifieds and marketplaces."
version: 1.0.0
author: Freedom Skills
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [marketplace, listings, comparison, dedup, report]
    related_skills: [evaluation, research, web-archive-recovery]
---

# Marketplace Scan — Comparing and Ranking Listings

A method for handling "find me/compare <something>" requests on classifieds sites or marketplaces. It does not depend on any particular site: it describes how to cover the set, deduplicate listings, and score them using evidence.

## When to Use

- Compare prices or individual items in a specific segment.
- Audit a list of listings supplied by the user.
- Reconstruct an item's history (auction, accident, etc.).

## 1. Set the Scope

Before opening any sites, define the model/segment, years, budget, region, and required fields, and decide whether the goal is full coverage or a sample. Record the scope.

## 2. Define Comparables

- Direct comparables: same configuration, generation, and engine.
- State which "similar" items were accepted and which were excluded, with reasons.
- Do not call something comparable just because it shares the brand but not the configuration.

## 3. Coverage

- If the user supplies a list, treat it as the initial set: enumerate and audit each link.
- Mark each listing as **read**, **partial**, **excluded with reason**, or **unresolved**. Reconcile the totals.
- Do not call a sample the "complete set."

## 4. Deduplication

- Group by signature (year + km ± tolerance + price ± tolerance).
- A close match is a possible duplicate (`posible duplicado`), not a confirmed duplicate: compare photos, trim, location, and text before merging.
- If two listings state different configurations, flag the contradiction.

## 5. Pricing Layers

Keep these separate: (1) active listings, (2) appraisal or index, (3) new/list price. Do not average across layers or present them as transactions.

## 6. Evidence Matrix by Candidate

| Field | Status |
|---|---|
| Identity / registration | confirmed / unverified |
| Price and km | confirmed / seller-reported |
| History (auction, accident) | confirmed / unverified |
| Documents | opened / pending |

Confirming one field does not verify the rest. `null` is not `false`.

## 7. Ranking

Score with explicit weights (km, price, year, configuration, recency) and stated penalties (outside the region, high km, adverse history, missing critical data). Distinguish "best on paper" from "best documented."

## 8. Report

Include a one-line verdict, a market table, the ranking with direct links and the date checked, an audit of the reference item, exclusions with reasons, risks, and an action plan. Without actionable links, do not make a recommendation.

## Rules

- Do not invent prices, km, trim, or history.
- Do not treat a seller's statement as a verified fact.
- The operator/harness sets the budget and scope; the skill imposes no caps.
