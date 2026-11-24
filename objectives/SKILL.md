---
name: objectives
description: "Turn open goals into routes, plans, and evidence."
version: 1.0.0
author: "Freedom Skills"
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [goals, planning, routes, decomposition]
    related_skills: [core, research, dev]
---


# Objectives — from an open-ended goal to a verifiable plan

Break down an open-ended goal into what it should produce, what it shouldn't produce, why it exists, and how to verify it. This doesn't impose a rigid methodology.

## When to Use

- The goal is vague (“research X,” “get Y”), and you need to narrow it without losing sight of it.
- You need to decide the scope before spending queries or time.
- You need a plan another agent can execute and audit.

## Objective Contract (META)

Valid JSON; no comments inside the object:

```json
{
  "id": "uuid",
  "title": "Verify a consultant's profile",
  "why": "Decide whether to hire; I need sufficient public evidence",
  "scope": "Scope and sources defined by the operator",
  "non_objects": ["don't invent data", "don't access private accounts", "don't reduce the result to a raw dataset"],
  "actuation": "open",
  "required": ["identity", "professional history", "contradictions"],
  "rejection": ["fuente_bloqueada", "sin_evidencia", "fuera_de_alcance"]
}
```

- `actuation: open` → the agent proposes routes. `constrained` → only the specified routes.
- `required` lists the deliverables that must exist at closeout.
- `rejection` lists the conditions for stopping and reporting.

## Steps

1. **Breakdown**: what it produces, who uses it, what invalidates it.
2. **Routes**: 2+ independent routes with their estimated costs.
3. **Plan**: sequence, milestones, evidence for each milestone, budget.
4. **Execution**: bounded batches; record provenance.
5. **Closeout**: deliverables, coverage, uncertainties, and next step.

## Rules

- Don't turn an exploratory goal into a promise of results.
- If the scope grows to thousands of records or continuous collection, renegotiate it as a separate project.
- Adjust the plan to fit the evidence; don't force it against the data.

## Done criteria

- `META` exists with `why`, `scope`, `non_objects`, `required`, and `rejection`.
- At least two routes are listed with an estimated cost.
- The plan has milestones and the evidence each milestone must produce.
- The close maps every required deliverable to its evidence, or marks it open.
