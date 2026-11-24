---
name: credential-verification
description: "Verify API credentials by probing, not by reports."
version: 1.0.0
author: Freedom Skills
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [credentials, api-keys, preflight, verification]
    related_skills: [dev, evaluation]
---

# Credential Verification — claves que funcionan, no que dicen ser

## Principio

El estado de rotación, los contadores y los dashboards pueden estar
desactualizados. La única señal fiable es una **petición real** contra el
endpoint del proveedor con la clave exacta.

## When to Use

- El preflight falla con 401/403 aunque un reporte diga que hay crédito.
- Se cambió el manejo de `.env` y hay que actualizar sin perder claves.
- Antes de una ejecución larga: confirmar que las claves funcionan.

## Sonda

- Petición mínima al endpoint del proveedor con la clave.
- `200` + cabeceras de cuota = saludable.
- `401` = clave inválida o revocada.
- `402` = clave válida, sin saldo. El arreglo es distinto.

Para gateways LLM, usar el endpoint válido más barato del proveedor, no la
memoria muscular. Distinguir clave inválida de saldo insuficiente.

## Inventario sin filtrar secretos

Nunca imprimir valores. Extraer solo nombres y estado:

- `.env` locales.
- Variables `<VAR>_FILE` (indirección a archivo).
- Claves embebidas en documentación: señalarlas como riesgo de rotación.

## Presencia ≠ integración

- **Credenciales**: qué claves existen y dónde.
- **Integración**: qué puede llamar el agente ahora.

No decir "está integrado" porque exista una clave. Decir "está disponible pero
no integrado" o viceversa.

## Reglas

- Probar todas las claves antes de diagnosticar el pipeline.
- No imprimir valores de claves.
- Si un `.env` está versionado, respaldar antes de un pull y restaurar las
  claves activas después; no revertir la rotación en runtime.
