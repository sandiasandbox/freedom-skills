---
name: objectives
description: "Turn open goals into routes, plans, and evidence."
version: 0.1.0
author: Freedom Skills
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [goals, planning, routes, decomposition]
    related_skills: [core, research, dev]
---

# Objectives — de meta abierta a plan verificable

Descompone un objetivo libre en lo que debe producir, lo que no debe producir,
por qué existe y cómo se comprobará. No impone una metodología rígida.

## When to Use

- La meta es vaga ("investiga X", "consigue Y") y hay que acotarla sin perderla.
- Hay que decidir el alcance antes de gastar consultas o tiempo.
- Se necesita un plan que otro agente pueda ejecutar y auditar.

## Contrato de objetivo (META)

JSON válido; sin comentarios dentro del objeto:

```json
{
  "id": "uuid",
  "title": "Verificar perfil de consultor",
  "why": "Decidir si contratar; necesito evidencia pública suficiente",
  "scope": "Alcance y fuentes definidos por el operador",
  "non_objects": ["no inventar datos", "no acceder a cuentas privadas", "no reducir a dataset crudo"],
  "actuation": "open",
  "required": ["identidad", "trayectoria", "contradicciones"],
  "rejection": ["fuente_bloqueada", "sin_evidencia", "fuera_de_alcance"]
}
```

- `actuation: open` → el agente propone vías. `constrained` → solo las definidas.
- `required` son los entregables que deben existir al cerrar.
- `rejection` son las condiciones para detener y reportar.

## Pasos

1. **Ruptura**: qué produce, quién lo consume, qué lo invalida.
2. **Vías**: 2+ rutas independientes con su costo estimado.
3. **Plan**: secuencia, hitos, evidencia por hito, presupuesto.
4. **Ejecución**: tandas acotadas; registrar procedencia.
5. **Cierre**: entregables, cobertura, incertidumbres y siguiente paso.

## Reglas

- No convertir una meta exploratoria en una promesa de resultado.
- Si el alcance crece a miles de registros o a recolección continua, se
  renegocia como proyecto aparte.
- El plan se ajusta con la evidencia; no se fuerza el plan contra los datos.
