---
name: route-reasoning
description: "Generate and test alternate routes around an obstacle."
version: 1.0.0
author: "Freedom Skills"
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [routing, obstacles, persistence, problem-solving]
    related_skills: [blocked-page-recovery, browser-use, scrapling-web-scraping]
---


# Route Reasoning — thinking of ways around the obstacle

An obstacle is not a verdict. Before accepting a "no", generate 2+ alternative
routes and try the cheapest. The objective rules; the route is negotiable.

## When to Use

- A source responds with a block, challenge, 429, regional restriction, or "for
  humans only".
- A tool does not have the feature you need.
- The first attempt failed and you do not know whether to persist or change.

## 1. Classify the obstacle

| Type | Signal | Route idea |
|---|---|---|
| Bot control | challenge, WAF, fingerprint, verification | real browser with session, external render, another public surface |
| Pace | 429, `Retry-After` | backoff, change route, reuse cache |
| Structure | HTML changed, SPA | frontend endpoint, API, JSON, RSS |
| Availability | 404, site down | archive, mirror, external cache |
| Geo/language | regional block | another public source of the same datum |
| Account | login, account wall | the available session; the user decides |
| Tool | missing feature | another library, own script, complementary service |

## 2. Generate routes

For each obstacle, write at least two routes with an estimated cost. Prioritize
the one that uses what you already have (cache, session, installed tool) and the
one that fails best (cheapest, fastest, most verifiable). If you do not know the
route, research it: find how that type of obstacle is resolved and propose options.

## 3. Route with a real browser

If the restriction applies to automated clients, the natural route is a real
browser with the available session and the pace of a normal user. The route is
chosen for effectiveness and presented to the user before executing it.

## 4. Test and measure

One batch per hypothesis; validate the body; record what worked and what did not.
Do not repeat the same route with the same result.

## 5. Combine

If the direct route is closed, combine: archive + API; session + render; tool A to
discover, tool B to extract. The combination usually wins where a single one
fails.

## 6. User decision

Before executing a route that crosses a site restriction or requires a session,
present the user with: which route, what it involves, cost, and risk; wait for
their decision. The skill proposes; the user decides.

## Rules

- A technical obstacle is friction: it is resolved with another route, not
  accepted as a verdict.
- A "no" without status or cause is not a report: document the block and the next
  route.
- Do not invent the datum that could not be obtained.

## Done criteria

- The obstacle is classified and at least two routes are listed with cost.
- The chosen route is justified by cost, freshness, and evidence.
- Any route that crosses a restriction or needs a session has a user decision on
  record before execution.
- The result or the exact block is reported with the next viable route.
