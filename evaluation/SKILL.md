---
name: evaluation
description: "Judge a tool against the real job, with evidence."
version: 1.0.0
author: Freedom Skills
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [evaluation, due-diligence, product-fit, open-source]
    related_skills: [research, dev, search-first-workflow]
---

# Evaluation — juzgar una herramienta contra el trabajo real

Veredicto con evidencia, no una discusión abierta.

## When to Use

- "¿Qué te parece este repo/herramienta?"
- Decidir entre adoptar algo externo o mantener el stack actual.
- Un proyecto llamativo no encaja con el trabajo real.

## Regla central

Evaluar contra el **trabajo a realizar**, no contra la novedad.

## Ejes

1. **Trabajo real**: una línea con la necesidad operativa.
2. **Encaje vs desajuste**: dónde ayuda y dónde no, sin respuestas mezcladas.
3. **Superficie de integración**: canales, datos, entrega, automatización,
   seguridad, revisión humana.
4. **Costo y complejidad**: demasiados agentes, modelos caros, infra pesada.
5. **Frescura de evidencia**: commits recientes, issues de fiabilidad.
6. **Licencia**: leer el archivo `LICENSE`, no solo el metadato.

## Verificación

1. Declarar el trabajo y la promesa evaluada.
2. Inspeccionar el código y las pruebas; identificar límites documentados.
3. Reproducir el entorno sin tocar producción.
4. Correr pruebas focalizadas de la promesa.
5. Correr la suite y los checks estáticos.
6. Clasificar cada fallo: defecto, test obsoleto, dato faltante, entorno.
7. Comprobar que las pruebas validan la promesa del usuario.
8. Veredicto directo y siguiente paso mínimo.

## Veredictos

- Adoptar como núcleo.
- Usar como subsistema / inspiración.
- No adoptar; copiar el patrón.
- Piloto acotado primero.

## Reglas

- Estrellas no son madurez de producción.
- Un subconjunto verde no es evidencia de la promesa.
- No recomendar uso real cuando falta la evidencia decisiva.
