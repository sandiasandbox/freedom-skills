---
name: service-recon
description: "Evidence-backed inventory of an authorized public service."
version: 1.0.0
author: Freedom Skills
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [recon, service, endpoint, inventory, evidence]
    related_skills: [blocked-page-recovery, scrapling-web-scraping]
---

# Service Recon — service inventory

Perform reconnaissance on a public service, endpoint, or host within the scope set by the operator. The goal isn't to “attack” but to produce a verifiable inventory.

## When to Use

- Inventory a service, endpoint, or host.
- Audit what a service exposes (playlists, APIs, metadata, surfaces).
- Produce an evidence-backed inventory for a scoped assessment.
- Identify public entry points before deciding what to test.

## Method rules

- Confirm the scope before testing: hosts, budget, and sessions.
- Start with the supplied URL and public metadata; do not expand to third-party infrastructure unless it is in scope.
- Keep probes bounded and low-impact: small batches, timeouts, backoff.
- Validate response bodies, not just status codes. Record headers, content type, markers, bytes, and timestamps.
- Separate confirmed facts, inferences, and untested hypotheses.
- Deliver the artifacts: a normalized inventory, a report derived from it, a reproducible script, and a summary.

## Workflow

1. **Scope and fingerprinting**: normalize the base URL; make one request to the root and one to the specified resource. Capture status, headers, title/markers, redirects, CORS, and size.
2. **Public index surfaces**: fetch the specified index; parse each entry into name, URL, group, protocol, and identifier. Preserve the raw data.
3. **Bounded validation**: use a byte window and a fixed timeout per endpoint; distinguish reachability, data availability, and decoding.
4. **Enumeration (if in scope)**: derive the range from the public index and test a bounded range; compare it with the IDs listed in the code; report the range tested and the count.
5. **Metadata and related surfaces**: take representative samples; use only low-risk public surfaces.
6. **Report**: JSON with observations and Markdown covering identity, surfaces, inventory, health, metadata, scope limits, and confidence.

## Evidence

- Include `source`, `observed_at`, and `evidence_id` for each data point.
- Classify each as “confirmed,” “hypothesis,” or “unverified.”
- Do not infer ownership of a service from IP co-location.
