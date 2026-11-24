---
name: core
description: "Meta-execution: goal to verified route, no fiction."
version: 1.0.0
author: "Freedom Skills"
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [meta, objective, routes, evidence, recovery]
    related_skills: [objectives, research, dev]
---


# Core — meta-execution loop

Turn an open-ended goal into a verifiable course of action. This isn't a framework or a CLI: it's a discipline any agent can follow in any domain.

## When to Use

- The goal admits more than one route, and there's no single instruction to follow.
- A route has already failed, and you need to decide whether to persist or pivot.
- You need to deliver a result with evidence and coverage.

## The loop

1. **Set the goal**: what needs to be proven or produced, how current it must be, and the evidence format. One sentence.
2. **Name 2+ independent routes** before acting.
3. **Work in batches** and measure latency, successes, and failures.
4. **Validate the body, not the status**: a 200 can be a challenge, a redirect, or a rate-limit page.
5. **Record provenance**: source, URL, date, `evidence_id`.
6. **Corroborate** with an independent source before declaring something a fact.
7. **Recover**: if you detect a made-up data point or a nonexistent URL, go back to the last verified state and report it.
8. **Close out** with evidence, coverage, and limitations.

## Route ladder (contextual)

| Order | Route | When |
|---|---|---|
| 0 | Local cache / snapshot | The data or a prior attempt already exists. |
| 1 | Direct source (API/HTML without JS) | Public and stable. |
| 2 | Internal frontend endpoint | The data lives behind an SPA. |
| 3 | Headless rendering / reader | JS is required or the content is dynamic. |
| 4 | Archive / mirror / external cache | The original blocks access or has disappeared. |
| 5 | Complementary tool | Another library, service, or script. |
| 6 | Report with evidence | Status, cause, time, next route. |

The order is a guide, not a ritual: choose by cost, freshness, and accuracy.

## Pacing

The harness sets concurrency and budget. When you encounter a 429/403, back off and change routes; hammering the same route is what fails.

## Evidence and Coverage

- Every fact comes with `source`, `observed_at`, and `evidence_id`.
- State coverage explicitly: **verified**, **partial**, **ruled out with a reason**, or **unresolved**.
- Don't call a sample the “entire population.” A historical snapshot isn't current data.

## No Fabrication

- Never invent data, URLs, IDs, or an “approximate result.”
- `null` isn't `false`; inaccessible doesn't mean “no findings.”
- A match doesn't establish identity; HTTP 200 doesn't establish valid content.
- Verify at least one real case before closing out.

## Closeout

Deliver the result, evidence you can link to, uncertainties, and what's missing. “Couldn't do it” without a status or cause isn't a report.

## Done criteria

- The objective, candidate routes, and evidence format are stated before acting.
- Each fact carries a source, date, and coverage status.
- The close states verified, partial, excluded, unresolved, and the next step.
