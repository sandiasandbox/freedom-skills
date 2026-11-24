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

# Research — Temática y síntesis libre

Skill para investigar un dominio abierto, recolectar fuentes, cruzar
evidencias, sintetizar y entregar un trabajo verificable sin inventar.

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

## Escalera de investigación

| Etapa | Nombre | Acción |
|---|---|---|
| 0 | **Cache** | Índices, snippets, lectura previa de documentos. |
| 1 | **Fuente directa** | Contratos, papers, páginas oficiales, APIs abiertas. |
| 2 | **Fuente complementaria** | Terceros verificables. |
| 3 | **Render/lector** | Lectores web para PDFs/esquemas mal indexados. |
| 4 | **Fuente alternativa** | Otro dominio, otro país, archivo web. |
| 5 | **Cambio de fuente** | No insistir en la bloqueada; cambiar de vía. |
| 6 | **Reportar sin evidencia** | `error` con causa concreta. |

## Métrica de evaluación (auto-check al cerrar)

- [ ] He declarado el alcance del tema antes de buscar.
- [ ] Propuse 2+ vías antes de ejecutar.
- [ ] Cada evidencia tiene fuente, fecha y enlace verificable.
- [ ] Distinguí hechos confirmados de inferencias marcadas como tales.
- [ ] No inventé URLs, IDs o citas: todas verificables.
- [ ] Si escalé a miles de documentos, declarado como proyecto aparte.
