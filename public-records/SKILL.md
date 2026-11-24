---
name: public-records
description: "Research people or companies from open public records."
version: 1.0.0
author: Freedom Skills
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [public-records, people-search, company, verification]
    related_skills: [osint, research, credential-verification]
---

# Public Records — Researching People and Companies

A method for linking identity ↔ address ↔ company ↔ assets through public records, without relying on a specific provider.

## When to Use

- Verify a stated identity or address.
- Enrich a profile with public data (company, line of business, address).
- Cross-check sources that disagree.

## Principle

Start with fast routes and use multiple sources: try the cache and fast public endpoints first. Use a headless browser only as a last resort.

## Workflow

1. **Validate the input** (identifier format) before querying.
2. **Define the exact data needed** and how recent it must be.
3. **Propose 2+ independent sources**.
4. **Query in batches**; on a 429/403 response, back off and switch routes.
5. **Cross-check**: if two sources disagree, report the discrepancy. Do not pick one on intuition.
6. **Record** `source`, `observed_at`, and `evidence_id` for each field.

## Evidence

- Keep fields masked by the source exactly as shown. Never fill in missing digits.
- Distinguish "data from a source" from a "fact confirmed by two sources."
- Do not treat an address listed by a source as a confirmed current address.

## Personal Data

- Do not publish real personal data in issues, tests, or logs.
- Minimize retention: keep the data in the assignment's case file and remove it when the assignment is closed.

## Rules

- Do not invent identities, addresses, or links.
- The operator/harness sets the sources, sessions, and scope.
