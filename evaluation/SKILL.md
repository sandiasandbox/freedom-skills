---
name: evaluation
description: "Judge a tool against the real job, with evidence."
version: 1.0.0
author: Freedom Skills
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

- “What do you think of this repo/tool?”
- You need to decide whether to adopt something external or keep the current stack.
- A flashy project doesn't fit the real job.

## Central Rule

Evaluate against the **job to be done**, not against novelty.

## Evaluation Criteria

1. **Real job**: state the operational need in one line.
2. **Fit vs. mismatch**: separate where it helps from where it doesn't.
3. **Integration surface**: channels, data, delivery, automation, security, human review.
4. **Cost and complexity**: too many agents, expensive models, heavy infrastructure.
5. **Freshness of evidence**: recent commits, reliability issues.
6. **License**: read the `LICENSE` file, not just the metadata.

## Verification

1. State the job and the promise being evaluated.
2. Inspect the code and tests; identify documented limits.
3. Reproduce the environment without touching production.
4. Run tests focused on the promise.
5. Run the test suite and static checks.
6. Classify each failure: defect, outdated test, missing data, environment.
7. Check that the tests validate the promise made to the user.
8. Give a direct verdict and the smallest next step.

## Verdicts

- Adopt as a core component.
- Use as a subsystem or as inspiration.
- Don't adopt; copy the pattern.
- Run a limited pilot first.

## Rules

- Stars don't indicate production maturity.
- A passing subset of tests is not evidence that the promise holds.
- Don't recommend real-world use when the decisive evidence is missing.
