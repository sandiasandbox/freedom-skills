---
name: dev
description: "Free software development: diagnose, rebuild, verify."
version: 1.0.0
author: "Freedom Skills"
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [development, debugging, rebuild, performance, testing]
    related_skills: [core, search-first-workflow, evaluation]
---


# Dev — free and verifiable software development

Build, rebuild, debug, or measure software when there is no single way forward.
The skill fixes the objective and the evidence; it does not prescribe a stack.

## When to Use

- Rebuild or replace a component without external dependencies.
- Debug a failure that does not reproduce on the first pass.
- Optimize from measurements, not intuition.
- Decide whether to build or adopt (see `search-first-workflow`).

## When Not to Use

- Greenfield design with no existing behavior to preserve.
- Production data changes; use a migration plan and a staging copy.
- A one-line fix with an existing test; just fix it and run the test.

## Inputs

- The failing behavior and the expected behavior.
- The smallest reproducible case.
- The test command and the lint/typecheck command.
- The compatibility boundary: what must not change.

## Ladder for understanding the code

| Order | Action | Signal |
|---|---|---|
| 0 | Repo index / snapshot | Map of modules and entry points. |
| 1 | Targeted reading | Manifests, types, entry points, tests. |
| 2 | Controlled execution | A minimal case and its observed output. |
| 3 | Profiling | CPU, memory, external calls. |
| 4 | Surgical change | Minimal patch plus a covering test. |
| 5 | External reference | Docs and versions; do not invent APIs. |
| 6 | Report | Cause, evidence, time, next step. |

## Procedure

1. **Reproduce** with the smallest case. Done when the failure is deterministic
   or its conditions are listed.
2. **Isolate** the cause, not the symptom. Record ruled-out hypotheses.
3. **Fix** with the smallest change that preserves the compatibility boundary.
4. **Test**: targeted test, full suite, linter/typecheck. Done when all three
   pass or every failure is classified.
5. **Measure** before and after if performance changed. Done when the numbers
   and the method are recorded.
6. **Report** the cause, the change, the evidence, and the residual risk.

## Change record

```json
{
  "symptom": "...",
  "root_cause": "...",
  "change": "files and lines",
  "tests": {"targeted": "pass", "suite": "pass", "lint": "pass"},
  "measured_before": "...",
  "measured_after": "...",
  "residual_risk": "..."
}
```

## Failure classification

| Class | Meaning | Action |
|---|---|---|
| Defect | Reproduces in the product | Fix and add a test |
| Stale test | Test expects old behavior | Update the test |
| Missing fixture/data | Environment lacks input | Provide a fixture |
| Environment | Version, path, permission | Fix the setup, not the code |

## Pitfalls

- Do not invent APIs, contracts, or benchmark results.
- A passing test that does not verify the promised behavior is not evidence.
- A green subset is not a green suite.
- Do not touch production data; use fixtures or synthetic data.
- Do not refactor while fixing; separate the two changes.

## Worked example

Symptom: the CLI exits 1 on an empty file. Reproduce with an empty file. Isolate:
the parser assumes a header. Fix: return an empty result when the file is empty.
Test: new unit test plus suite. Lint passes. Record the change.

## Done criteria

- The failure is reproduced and the cause is stated.
- The minimal change is applied and covered by a test.
- Targeted test, suite, and lint pass, or failures are classified.
- The change record includes evidence and residual risk.
