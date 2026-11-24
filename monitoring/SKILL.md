---
name: monitoring
description: "Track sources for changes and report with provenance."
version: 0.1.0
author: Freedom Skills
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [monitoring, tracking, changes, alerts, RSS, feed, sweeps]
---

# Monitoring — Tracking Changes and Sending Alerts

Track a source, API, or service to detect changes. Deliver notifications or summaries; monitoring is not an end in itself.

## When to Use

- Track blog posts, news, or product updates from a site without a digest.
- Monitor market data, prices, or rates for a specified range.
- Watch an API or endpoint for changes in format or availability.
- Build a change-detection pipeline for a business or research need.

## The workflow

1. **Define what changes** — exact metric, threshold, or event of interest.
2. **Choose sources** — RSS/Atom, official API, Wayback, page scrap, DNS.
3. **Set up the sweep** — bounded batch; one route per hypothesis.
4. **Detect** — new items, format drift, 403/429, content shift.
5. **Report** — format the change; mark source and freshness.
6. **Retain** — save evidence with source + date for audit trail.

## Source Ladder

| Stage | Name | Action |
|---|---|---|
| 0 | Cache | Local index, previous snapshot, README. |
| 1 | RSS/Atom/Atom | Native, paginated feeds. |
| 2 | Direct HTTP + selector | HTML pages; fall back to scraping the listing page. |
| 3 | Archive/Domain | Wayback, CommonCrawl, domain snapshot. |
| 4 | Rendered page | Use a headless browser if JS loads the data. |
| 5 | Switch routes | If the source blocks access, do not keep trying it. |

## Evidence Retention

- For each finding: `evidence_id`, `source`, `observed_at`, `change_type`.
- Distinguish between `nuevo`, `modificado`, `eliminado`, and `formato_cambio`.

## Evaluation Criteria (Final Self-Check)

- [ ] Defined what changes and the threshold, if applicable.
- [ ] Chose sources by type (RSS/API/HTML/Archive).
- [ ] Recorded each event with its source and date.
- [ ] Did not treat an undated screenshot as evidence that something was updated.
- [ ] Reported source failures (403/429) as limitations, not as "no changes."
