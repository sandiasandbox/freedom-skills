---
name: dev
description: "Free software development: diagnose, rebuild, verify."
version: 0.1.0
author: Freedom Skills
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [development, debugging, rebuild, performance, testing]
    related_skills: [core, search-first-workflow, evaluation]
---

# Dev — free and verifiable software development

For building, rebuilding, debugging, or measuring software when there's no single way forward. It doesn't prescribe a stack; it defines how to work and how to test.

## When to Use

- Rebuild or replace a component without external dependencies.
- Debug a failure you can't reproduce on the first pass.
- Optimize based on measurements, not intuition.
- Decide whether to build or adopt (see `search-first-workflow`).

## Ladder for understanding the code

| Order | Action | Signal |
|---|---|---|
| 0 | Repo index / snapshot | Map of modules and entry points. |
| 1 | Targeted reading | Manifests, types, entry points, tests. |
| 2 | Controlled execution | A minimal case and its observed output. |
| 3 | Profiling | CPU, memory, external calls. |
| 4 | Surgical change | Minimal patch + a test that covers it. |
| 5 | External reference | Docs and versions; do not invent APIs. |
| 6 | Report | Cause, evidence, time, next step. |

## Procedure

1. **Reproduce** the failure with the smallest possible case.
2. **Isolate** the cause, not the symptom; record hypotheses you've ruled out.
3. **Fix** it with the smallest change, without breaking compatibility.
4. **Test**: targeted test + full suite + linter/type checking.
5. **Measure** before and after if the change affects performance.
6. **Document** the change and why you made it.

## Rules

- Do not invent APIs, contracts, or benchmark results.
- A passing test that doesn't verify what was promised to the user is not evidence.
- Distinguish a real defect from a stale fixture, missing data, or an environment issue.
- Do not touch production data; use fixtures or synthetic data.
