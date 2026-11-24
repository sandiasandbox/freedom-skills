---
name: core
description: "Meta-execution: goal to verified route, no fiction."
version: 1.0.0
author: Freedom Skills
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [meta, objective, routes, evidence, recovery]
    related_skills: [objectives, research, dev]
---

# Core — meta-execution loop

Convierte un objetivo abierto en una trayectoria verificable. No es un
framework ni un CLI: es la disciplina que cualquier agente sigue en cualquier
dominio.

## When to Use

- El objetivo admite más de una vía y no hay una instrucción única.
- Ya falló una ruta y hay que decidir si insistir o pivotar.
- Hay que entregar un resultado con evidencia y cobertura.

## The loop

1. **Fijar el objetivo**: qué se necesita probar o producir, frescura y
   formato de evidencia. Una frase.
2. **Nombrar 2+ vías** independientes antes de ejecutar.
3. **Ejecutar en tandas** y medir latencia, aciertos y fallos.
4. **Validar el cuerpo, no el status**: un 200 puede ser un challenge, un
   redirect o una página de rate-limit.
5. **Registrar procedencia**: fuente, URL, fecha, `evidence_id`.
6. **Corroborar** con una fuente independiente antes de declarar un hecho.
7. **Recuperar**: si detectas un dato inventado o una URL inexistente, vuelve
   al último estado real y repórtalo.
8. **Cerrar** con evidencia, cobertura y limitaciones.

## Route ladder (contextual)

| Orden | Vía | Cuándo |
|---|---|---|
| 0 | Cache / snapshot local | Ya existe el dato o un intento previo. |
| 1 | Fuente directa (API/HTML sin JS) | Público y estable. |
| 2 | Endpoint interno del frontend | El dato vive detrás de una SPA. |
| 3 | Render / reader headless | JS obligatorio o contenido dinámico. |
| 4 | Archivo / espejo / caché externa | El original bloquea o desapareció. |
| 5 | Herramienta complementaria | Otra librería, servicio o script. |
| 6 | Reportar con evidencia | Status, causa, tiempo, siguiente vía. |

El orden es una guía, no un rito: se elige por costo, frescura y veracidad.

## Ritmo

El harness fija concurrencia y presupuesto. Como técnica, ante 429/403 conviene
backoff y cambio de vía; insistir en ráfaga es lo que falla.

## Evidencia y cobertura

- Todo hecho lleva `source`, `observed_at`, `evidence_id`.
- Cobertura explícita: **verificado**, **parcial**, **descartado con causa** o
  **no resuelto**.
- No se llama "universo completo" a una muestra. Una captura histórica no es
  dato actual.

## Anti-ficción

- Nunca inventar datos, URLs, IDs ni "resultado aproximado".
- `null` no es `false`; inaccesible no es "sin hallazgos".
- Coincidencia no es identidad; HTTP 200 no es contenido válido.
- Verificar al menos un caso real antes de cerrar.

## Cierre

Entregar resultado, evidencia enlazable, incertidumbres y qué falta. Un "no se
pudo" sin status ni causa no es un reporte.
