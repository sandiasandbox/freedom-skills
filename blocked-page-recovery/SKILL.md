---
name: blocked-page-recovery
description: "Recover public content behind blocks via alternate routes."
version: 1.0.0
author: "Freedom Skills"
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [recovery, archives, fallback, waf, paywall]
    related_skills: [web-archive-recovery, search-first-workflow, osint]
---


# Blocked Page Recovery — recovering public content when a route fails

When a page does not load (403/429, paywall, WAF, interstitial), pursue the
objective, not a single URL. The policy is impact-based: use the route that works
and do not repeat the same route.

## When to Use

- A fetch returns 403/429, "verifying", paywall, or interstitial.
- The source changed structure or disappeared.
- You have to decide whether to persist, pivot, or report.

## Procedure

1. **Define the exact fact**, the freshness, and the minimum evidence.
2. **A bounded batch of routes**: direct page, index/search, archive or mirror,
   and the frontend's public surfaces (API, RSS, sitemap). Do not spend the batch
   repeating equivalent URLs.
3. If the HTML is blocked, inspect public metadata and the frontend's read path;
   then own render, a render service, or the session the operator authorizes.
4. **Validate the body, not the status**: reject interstitials, redirects, and
   rate-limit pages; confirm title, identifiers, date, and provenance.
5. **Corroborate** with an independent source. Deliver the closest result with
   its source type and freshness, or the exact block and the next viable route.

## Ladder

1. Web archive (snapshot with date).
2. Mirror / external cache.
3. Reader / server-side render.
4. Pivot to an API on the same host (`/api`, `.json`, RSS, sitemap).
5. Browser as the last resort.

## False successes

A 200 response may not be the page. Reject:

- Verification interstitials ("Just a moment", "Redirecting", "Attention").
- Meta-refresh stubs that point to the original host.
- Rate-limit bodies that look like valid HTML.
- Discontinued search caches.

Validate by expected content (title, keywords, identifiers), not by size.

## Provenance

| Route | Provenance | How to cite |
|---|---|---|
| Archive / mirror | snapshot | with the date: "according to the archive of YYYY-MM-DD" |
| Own render | live | normal |
| Direct fetch | live | normal |

A historical capture is not evidence of current availability.

## Scope and pacing

Access, sessions, and pacing are decided by the operator/harness. The skill only
describes how to recover public content and how to validate that what was
recovered is real. Do not ask for passwords, 2FA codes, or cookies in chat: use a
file or environment with restricted permissions.

- If the restriction is for automated clients, the route is a real browser with
  the available session and the pace of a normal user.
- If the route crosses a restriction or requires a session, it is presented to
  the user and they decide.

## Done criteria

- The returned body is validated against expected content, not only the status.
- Provenance is recorded, with the snapshot date when the source is an archive.
- If every route fails, the exact block, its cause, and the next viable route are
  reported.
