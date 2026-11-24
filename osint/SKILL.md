---
name: osint
description: "Assemble verified facts about an entity from public sources."
version: 1.0.0
author: Freedom Skills
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [osint, intelligence, open-source, recon, public-data]
    related_skills: [public-records, research, web-archive-recovery]
---

# OSINT — Open-Source Intelligence

Reunir hechos verificados sobre una entidad (persona, empresa, dominio,
dirección, producto, evento) a partir de fuentes y entregar una imagen
verificada, no una suposición de un solo sitio.

## When to Use

- Investigar una persona o empresa por nombre, identificador, dominio o
  dirección.
- Verificar una afirmación contra otras fuentes.
- Reconstruir una huella digital pública.
- Detectar discrepancias entre fuentes: se reportan, no se adivinan.

## Workflow

1. **Definir los hechos exactos**: qué se necesita probar o refutar, campos
   requeridos, frescura, formato de evidencia.
2. **Proponer 2+ vías** independientes antes de consultar.
3. **Ejecutar en tandas**; medir latencia y aciertos.
4. **Validar el cuerpo, no el status**: un 200 puede ser un challenge o un
   preview.
5. **Registrar procedencia**: fuente, URL, fecha, `evidence_id`.
6. **Corroborar** con una fuente independiente antes de declarar un hecho.
7. **Mapear relaciones** entidad ↔ dirección ↔ empresa ↔ activos, cada enlace
   etiquetado.
8. **Reportar**: hechos verificados, inferencias marcadas, evidencia faltante.

## Escalera de fuentes

| Etapa | Nombre | Acción |
|---|---|---|
| 0 | Cache/local | Índices cruzados, snapshots locales. |
| 1 | HTTP directo | API pública, HTML sin JS. |
| 2 | Render headless | Navegador para SPA/JS. |
| 3 | Fuente alternativa | Otro dominio, otro país, archivo compartido. |
| 4 | Red/comunidad | Perfiles públicos, contenido de terceros. |
| 5 | Cambio de vía | Si una fuente falla, probar otra. |
| 6 | Reportar sin evidencia | `error` con status y causa. |

## Composición de evidencia

```
EVIDENCIA = {
  entity: { id, tipo, fuente_principal },
  datos: { identidad, contacto, ubicacion, redes },
  fuentes: [ { nom, url, fecha, latency_ms, evidence_id } ],
  evidencia: { coverage, remediation, observed_at }
}
```

## Pensamiento lateral

- ¿Qué otra vía entrega el mismo dato? Preferir 1 fuente compuesta sobre N
  aisladas.
- Combinar fuentes complementarias en una sola consulta compuesta.
- Usar cache y snapshot antes de tocar la red.

## Calidad

- Latencia por fuente, aciertos, número de fuentes usadas.
- Si una vía no progresa, cambiar de estrategia y volver a medir.

## Anti-ficción

- Nunca inventar datos, URLs ni "resultado aproximado".
- Si no se tiene el dato, devolver `error` con causa.
- Reportar discrepancias entre fuentes, no escoger una como definitiva.
- No incluir datos personales reales en artefactos compartibles.
