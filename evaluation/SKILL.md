---
name: evaluation
description: "Judge a tool against the real job, with evidence."
version: 1.0.0
author: "Freedom Skills"
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [evaluation, due-diligence, product-fit, open-source]
    related_skills: [research, dev, search-first-workflow]
---


# Evaluation — judge a tool against the real job

Give a verdict backed by evidence, not an open-ended discussion.

## When to Use

- "What do you think of this repo/tool?"
- Decide whether to adopt something external or keep the current stack.
- A flashy project may not fit the real job.

## When Not to Use

- A trivial utility with no integration cost.
- A decision that is purely strategic, with no technical evidence to gather.
- A tool you cannot run and cannot inspect; say so instead of scoring.

## Inputs

- The job to be done, in one sentence.
- The current stack and the integration boundary.
- The decisive claim to test (performance, reliability, fit).
- The time box for the evaluation.

## Scorecard

```json
{
  "job": "...",
  "claim": "...",
  "fit": {"helps": ["..."], "mismatch": ["..."]},
  "integration": {"channels": "...", "data": "...", "security": "..."},
  "cost": {"models": "...", "infra": "...", "ops": "..."},
  "evidence": {"commits": "...", "issues": "...", "license": "..."},
  "tests": {"focused": "pass|fail", "suite": "pass|fail", "static": "pass|fail"},
  "verdict": "adopt|subsystem|copy-pattern|pilot|reject",
  "confidence": "high|medium|low"
}
```

## Verification

1. State the job and the promise being evaluated.
2. Inspect the code and tests; list documented limits.
3. Reproduce the environment without touching production.
4. Run tests focused on the promise.
5. Run the suite and static checks.
6. Classify each failure: defect, stale test, missing data, environment.
7. Check that the tests validate the promise, not just the architecture.
8. Give a direct verdict and the smallest next step.

## Verdicts

- **Adopt as core**: fits the job, integrates cheaply, tests validate the promise.
- **Subsystem / inspiration**: useful part, not the backbone.
- **Copy the pattern**: the idea is good, the code is not.
- **Limited pilot**: plausible, but decisive evidence is missing.
- **Reject**: mismatch, cost, or risk outweighs the benefit.

## Pitfalls

- Stars are not production maturity.
- A passing subset is not evidence the promise holds.
- A demo is not a deployment.
- GitHub license metadata can be wrong; read the `LICENSE` file.
- Multi-agent architecture is not business leverage.
- Do not recommend real-world use when the decisive evidence is missing.

## Worked example

Job: replace a cron job that fetches prices. Claim: the candidate handles rate
limits. Run its focused tests; run the suite; inspect retry code. The tests cover
parsing but not retries: verdict "subsystem", confidence "medium", next step "add
a retry test or keep the current client".

## Done criteria

- The scorecard is complete, with evidence per axis.
- Failures are classified, not collapsed into "failed".
- The verdict and the next step are explicit.
- Low confidence is stated, not hidden.
