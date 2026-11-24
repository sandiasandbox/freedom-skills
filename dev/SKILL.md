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

# Dev — desarrollo libre y verificable

Para construir, reconstruir, depurar o medir software cuando no hay una vía
única. No impone stack; define cómo trabajar y cómo probar.

## When to Use

- Reconstruir o reemplazar un componente sin dependencias externas.
- Depurar un fallo que no se reproduce en la primera lectura.
- Optimizar con medición, no con intuición.
- Evaluar si conviene construir o adoptar (ver `search-first-workflow`).

## Escalera para entender el código

| Orden | Acción | Señal |
|---|---|---|
| 0 | Índice / snapshot del repo | Mapa de módulos y entradas. |
| 1 | Lectura dirigida | Manifiestos, tipos, entradas, tests. |
| 2 | Ejecución controlada | Un caso mínimo, salida observada. |
| 3 | Perfilado | CPU, memoria, llamadas externas. |
| 4 | Cambio quirúrgico | Parche mínimo + test que lo cubre. |
| 5 | Referencia externa | Docs/versiones; no inventar APIs. |
| 6 | Reporte | Causa, evidencia, tiempo, siguiente paso. |

## Procedimiento

1. **Reproducir** el fallo con el caso más pequeño posible.
2. **Aislar** la causa (no el síntoma); registrar hipótesis descartadas.
3. **Corregir** con el cambio mínimo; sin romper compatibilidad.
4. **Probar**: test focalizado + suite + linter/typecheck.
5. **Medir** antes/después si se toca rendimiento.
6. **Documentar** el cambio y su porqué.

## Reglas

- No inventar APIs, contratos ni resultados de benchmark.
- Un test verde que no valida la promesa del usuario no es evidencia.
- Distinguir defecto real de fixture obsoleto, dato faltante o entorno.
- No tocar datos de producción; usar fixtures o datos sintéticos.
