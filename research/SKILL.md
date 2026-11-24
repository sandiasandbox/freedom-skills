---
name: research
description: "Research a topic with cited, verified evidence."
version: 0.1.0
author: Freedom Skills
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [research, literature-review, synthesis, evidence, verification]
---

# Research — Open-Ended Topic Research and Synthesis

Use this skill to investigate an open-ended topic, gather sources, cross-check evidence, synthesize findings, and deliver verifiable work without making anything up.

## When to Use

- Build a literature review or background section.
- Evaluate a technology or methodology against a claim.
- Gather evidence for a decision or recommendation.
- Reconstruct the state of the art on a topic.

## The workflow

1. **Define the claim** — state the thesis or question in one sentence.
2. **Propose 2+ routes** — direct sources, complementary sources, secondary sources.
3. **Execute** — read the primary source first; verify publication date, author, venue.
4. **Analyze** — extract evidence, not quotes. Note what each source proves and what it does not.
5. **Well** — assess impact on the source (avoid draining public resources).
6. **Recover** — detect invented URLs, citations of sources that don't exist, or "results" that are actually placeholders.
7. **Close** — deliver synthesis + evidence + methodology.

## Research Ladder

| Stage | Name | Action |
|---|---|---|
| 0 | **Cache** | Indexes, snippets, previously read documents. |
| 1 | **Direct source** | Contracts, papers, official pages, open APIs. |
| 2 | **Complementary source** | Verifiable third parties. |
| 3 | **Render/reader** | Web readers for poorly indexed PDFs/diagrams. |
| 4 | **Alternative source** | Another domain, another country, a web archive. |
| 5 | **Switch sources** | Do not keep trying the blocked source; take another route. |
| 6 | **Report lack of evidence** | `error` with a specific cause. |

## Evaluation Criteria (Final Self-Check)

- [ ] I stated the scope of the topic before searching.
- [ ] I proposed 2+ routes before starting.
- [ ] Every piece of evidence has a source, a date, and a verifiable link.
- [ ] I distinguished confirmed facts from inferences and labeled the inferences.
- [ ] I did not invent URLs, IDs, or citations; all are verifiable.
- [ ] If the work expanded to thousands of documents, I identified it as a separate project.
