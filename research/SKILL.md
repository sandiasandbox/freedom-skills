---
name: research
description: "Research a topic with cited, verified evidence."
version: 1.0.0
author: "Freedom Skills"
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [research, literature-review, synthesis, evidence, verification]
---


# Research — topic investigation with cited evidence

Investigate an open domain, collect sources, cross-check evidence, and deliver a
verifiable synthesis. A quote is not evidence; what the source proves is.

## When to Use

- Build a literature review or background section.
- Evaluate a technology or method against a claim.
- Gather evidence for a decision.

## When Not to Use

- A single factual lookup; use `osint`.
- Real-time monitoring; use `monitoring`.
- Legal or medical advice.

## Step 1 — Define the question

One sentence with scope, period, and the decision it supports. Write what would
falsify the answer.

## Step 2 — Source strategy

Use at least three tiers: primary (paper, official document, dataset), secondary
(review, reputable press), and independent cross-check. Prefer primary sources
for numbers and claims.

## Step 3 — Extract evidence

For each source record: claim, evidence, method, sample or scope, date, and
limitation. Separate what the source shows from what it argues.

## Step 4 — Cross-check

Compare at least two independent sources for each key claim. If they disagree,
report both and the likely cause (sample, period, definition).

## Step 5 — Synthesize

Organize by question, not by source. State confidence per finding: strong
(multiple primary sources agree), moderate (one primary plus context), weak
(single or secondary only).

## Citation schema

```json
{
  "claim": "...",
  "source": "https://...",
  "author": "...",
  "published_at": "2026-01-01",
  "evidence_type": "primary",
  "scope": "sample, period, geography",
  "limitation": "...",
  "confidence": "strong"
}
```

## Pitfalls

- A citation that exists but does not support the claim.
- A secondary source citing a primary one you never read.
- Comparing numbers with different definitions or periods.
- Extrapolating from a small or non-representative sample.
- Treating a press release as independent evidence.

## Worked example

Question → three primary sources → extract one claim each with scope → two agree,
one differs by period → synthesis states the range and the cause.

## Done criteria

- Every key claim has a citation with date and scope.
- Disagreements are reported, not averaged away.
- Confidence is stated per finding.
- Missing evidence is listed as a gap.
