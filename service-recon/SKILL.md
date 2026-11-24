---
name: service-recon
description: "Evidence-backed inventory of an authorized public service."
version: 1.0.0
author: "Freedom Skills"
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [recon, service, endpoint, inventory, evidence]
    related_skills: [blocked-page-recovery, scrapling-web-scraping]
---


# Service Recon — service inventory

Reconnaissance on a public service, endpoint, or host within the scope set by the
operator. The goal is a verifiable inventory, not an "attack".

## When to Use

- Inventory a service, endpoint, or host.
- Audit what a service exposes (indexes, APIs, metadata, surfaces).
- Produce an evidence-backed inventory for a scoped assessment.
- Identify public entry points before deciding what to test.

## When Not to Use

- Hosts outside the authorized scope.
- Authentication, billing, or admin surfaces without explicit permission.
- Exploitation, persistence, or configuration changes.

## Scope contract

Record before probing:

- exact hosts and paths;
- allowed methods and request budget;
- session or credentials, if any;
- time window;
- the person or policy that authorizes the scope.

If the scope is unclear, stop and ask.

## Workflow

1. **Fingerprint**: one request to the root and one to the supplied resource.
   Capture status, headers, title/markers, redirects, CORS, and size.
2. **Public index surfaces**: fetch the supplied index; parse entries into name,
   URL, group, protocol, and identifier. Preserve the raw artifact.
3. **Bounded validation**: byte window and fixed timeout per endpoint. Classify
   `reachable`, `data available`, `decodable` separately.
4. **Enumeration (only if in scope)**: derive the range from the public index,
   test a bounded range, and report the range and count.
5. **Metadata**: representative samples; low-risk public surfaces only.
6. **Report**: JSON plus Markdown with identity, surfaces, inventory, health,
   metadata, scope limits, and confidence.

## Inventory schema

```json
{
  "host": "...",
  "endpoint": "...",
  "method": "GET",
  "status": 200,
  "content_type": "...",
  "bytes": 1234,
  "markers": ["..."],
  "reachable": true,
  "data_available": true,
  "decodable": null,
  "observed_at": "2026-01-01T00:00:00Z",
  "evidence_id": "...",
  "confidence": "confirmed"
}
```

## Health states

| State | Meaning |
|---|---|
| Reachable | TCP/TLS and HTTP respond. |
| Data available | Body contains the expected payload. |
| Decodable | Payload parses/decodes (JSON, media, stream). |

A 200 does not imply data or decodability.

## Pitfalls

- Do not infer ownership from IP co-location.
- A banner is not proof of software; require multiple markers.
- Do not treat a public listing as permission to use private surfaces.
- Do not expand the range because the first range was empty.
- A control response can return 200 with no payload.

## Worked example

Scope: one host, GET only, 20 requests. Fingerprint returns 200 and an index.
Parse 12 entries; 9 are reachable, 7 have data, 5 decode. Report 12/9/7/5 and the
3 unlisted-tested entries, with timestamps.

## Done criteria

- Scope is recorded before the first request.
- Every endpoint has status, bytes, health state, and timestamp.
- Failed and partial entries are listed explicitly.
- The tested range and request count are reported.
