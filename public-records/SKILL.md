---
name: public-records
description: "Research people or companies from open public records."
version: 1.0.0
author: "Freedom Skills"
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [public-records, people-search, company, verification]
    related_skills: [osint, research, credential-verification]
---


# Public Records — researching people and companies

Link identity ↔ address ↔ company ↔ assets through public records, without
depending on a single provider.

## When to Use

- Verify a stated identity or address.
- Enrich a profile with public data (company, line of business, address).
- Cross-check sources that disagree.

## When Not to Use

- Private accounts, leaked data, or paid databases without authorization.
- Bulk collection of a population.
- Decisions that require a legally certified record.

## Inputs

- Identifier and type: name, company name, tax ID, address, domain.
- The exact field needed and the required freshness.
- The acceptable source types and the retention rule.

Validate the identifier format before querying. An invalid identifier wastes
queries and produces false negatives.

## Field matrix

| Field | Source A | Source B | Status |
|---|---|---|---|
| Name | | | confirmed / single-source / unverified |
| Address | | | confirmed / single-source / unverified |
| Company | | | confirmed / single-source / unverified |
| Role | | | confirmed / single-source / unverified |

## Workflow

1. Define the exact data and freshness.
2. Propose 2+ independent sources.
3. Query in batches; on 429/403, back off and change route.
4. Cross-check: if two sources disagree, report both and the likely cause.
5. Record `source`, `observed_at`, and `evidence_id` per field.
6. Report per field: confirmed, single-source, or unverified.

## Evidence schema

```json
{
  "field": "address",
  "value": "partial value exactly as shown",
  "source": "https://...",
  "observed_at": "2026-01-01T00:00:00Z",
  "evidence_id": "...",
  "status": "single-source",
  "note": "masked by source"
}
```

## Rules

- Keep fields masked by the source exactly as shown; never fill missing digits.
- Distinguish "data from a source" from "fact confirmed by two sources".
- An address listed by a source is not a confirmed current address.
- Do not infer a relationship without a source that states it.

## Personal data

- Do not publish real personal data in issues, tests, or logs.
- Keep the data in the assignment's case file and delete it when the assignment
  closes.
- The operator/harness sets sources, sessions, and scope.

## Pitfalls

- The same name across sources can be different people.
- A company's registered address is not its operating address.
- A masked field is a lead, not a value.
- A single aggregator is not corroboration.
- Stale records look current unless the source date is checked.

## Worked example

Input: company name. Source A returns tax ID and address; source B returns a
different address. Report both addresses, mark `address` as "discrepancy", and
record both sources and dates. Do not choose one.

## Done criteria

- Every field has a source, date, and status.
- Discrepancies are reported, not resolved by intuition.
- Masked values are preserved exactly.
- No real personal data appears in shared artifacts.
