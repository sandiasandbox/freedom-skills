---
name: monitoring
description: "Track sources for changes and report with provenance."
version: 0.1.0
author: Freedom Skills
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [monitoring, tracking, changes, alerts, RSS, feed, sweeps]
---

# Monitoring — rastreo de cambios y alertas

Sigue una fuente, API o servicio para detectar cambios. Entrega
notificaciones / resúmenes, no monitoreo por sí solo.

## When to Use

- Track blog posts, news, or product updates from a site without a digest.
- Monitor market data, prices, or rates for a specified range.
- Watch an API or endpoint for changes in format or availability.
- Build a change-detection pipeline for a business or research need.

## The workflow

1. **Define what changes** — exact metric, threshold, or event of interest.
2. **Choose sources** — RSS/Atom, official API, Wayback, page scrap, DNS.
3. **Set up the sweep** — bounded batch; one route per hypothesis.
4. **Detect** — new items, format drift, 403/429, content shift.
5. **Report** — format the change; mark source and freshness.
6. **Retain** — save evidence with source + date for audit trail.

## Escalera de fuentes

| Etapa | Nombre | Acción |
|---|---|---|
| 0 | Cache | Índice local, snapshot previo, README. |
| 1 | RSS/Atom/Atom | Feeds nativos, paginados. |
| 2 | HTTP directo + selector | Páginas HTML; fallback a scraping de listado. |
| 3 | Archive/Domain | Wayback, CommonCrawl, snapshot del dominio. |
| 4 | Rendered page | Browser headless si JS cargo de datos. |
| 5 | Cambio de vía | Si la fuente bloquea, no insistir. |

## Retención de evidencia

- Cada hallazgo: `evidence_id`, `source`, `observed_at`, `change_type`.
- Distingue: `nuevo`, `modificado`, `eliminado`, `formato_cambio`.

## Métrica de evaluación (auto-check al cerrar)

- [ ] Definido qué cambia y el umbral (si aplica).
- [ ] Fuentes elegidas por tipo (RSS/API/HTML/Archive).
- [ ] Cada evento registrado con source + fecha.
- [ ] No se tomó una captura como evidencia de "actualizado" sin fecha.
- [ ] Fallos de fuente (403/429) reportados como límite, no como "sin cambios".
