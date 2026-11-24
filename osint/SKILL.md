---
name: osint
description: "Assemble verified facts about an entity from public sources."
version: 1.0.0
author: "Freedom Skills"
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [osint, intelligence, open-source, recon, public-data]
    related_skills: [public-records, research, web-archive-recovery]
---


# OSINT — Open-Source Intelligence

Gather verified facts about an entity (person, company, domain, address, product, or event) from sources. Deliver a verified picture, not an assumption based on a single site.

## When to Use

- Investigate a person or company by name, identifier, domain, or address.
- Check a claim against other sources.
- Reconstruct a public digital footprint.
- Identify discrepancies between sources: report them rather than guessing.

## Workflow

1. **Define the exact facts**: what needs to be proved or disproved, required fields, recency, and evidence format.
2. **Propose 2+ independent routes** before consulting any sources.
3. **Work in batches**; measure latency and successful results.
4. **Validate the response body, not the status code**: a 200 response may contain a challenge or a preview.
5. **Record provenance**: source, URL, date, `evidence_id`.
6. **Corroborate** with an independent source before stating something as fact.
7. **Map relationships**: entity ↔ address ↔ company ↔ assets, with each link labeled.
8. **Report**: verified facts, clearly marked inferences, and missing evidence.

## Source Ladder

| Stage | Name | Action |
|---|---|---|
| 0 | Cache/local | Cross-referenced indexes, local snapshots. |
| 1 | Direct HTTP | Public API, HTML without JS. |
| 2 | Headless rendering | Browser for SPA/JS. |
| 3 | Alternative source | Another domain, another country, a shared archive. |
| 4 | Network/community | Public profiles, third-party content. |
| 5 | Switch routes | If one source fails, try another. |
| 6 | Report lack of evidence | `error` with status and cause. |

## Evidence Structure

```
EVIDENCIA = {
  entity: { id, tipo, fuente_principal },
  datos: { identidad, contacto, ubicacion, redes },
  fuentes: [ { nom, url, fecha, latency_ms, evidence_id } ],
  evidencia: { coverage, remediation, observed_at }
}
```

## Lateral Thinking

- What other route provides the same data? Prefer 1 composite source to N isolated sources.
- Combine complementary sources into a single composite query.
- Use the cache and snapshots before making network requests.

## Quality

- Track latency per source, successful results, and the number of sources used.
- If a route is not making progress, change strategy and measure again.

## No Fabrication

- Never invent data, URLs, or an "approximate result."
- If the data is unavailable, return `error` with the cause.
- Report discrepancies between sources rather than treating one as definitive.
- Do not include real personal data in shareable artifacts.

## Done criteria

- The exact facts and freshness are defined before querying.
- Each fact has a source, timestamp, and coverage status.
- Discrepancies between sources are reported, not smoothed over.
- The report separates verified facts, inferences, and missing evidence.
