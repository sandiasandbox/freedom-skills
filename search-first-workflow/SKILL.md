---
name: search-first-workflow
description: "Search existing tools before writing custom code."
version: 1.0.0
author: Freedom Skills
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [research, search, dependency, integration]
    related_skills: [evaluation, dev, core]
---

# Search-First — no escribir lo que ya existe

Antes de crear una utilidad, integración o feature, ejecutar una búsqueda
estructurada en varios canales. El objetivo no es "buscar más", sino tener un
proceso repetible para no olvidar comprobar.

## When to Use

- Empezar una feature (auth, pagos, export, etc.).
- Añadir una dependencia o integración de API.
- Estar por escribir un helper o parser.
- El usuario pide algo estándar sin especificar cómo.

## Proceso

### 1. Definir la necesidad (10 s)
Una frase: qué necesitas, en qué lenguaje, restricciones y licencia.

### 2. Búsqueda en paralelo (30–60 s)
Al menos 3 canales a la vez:

| Canal | Qué buscar |
|---|---|
| Registro de paquetes | Paquete publicado para el lenguaje |
| GitHub | Implementación open-source mantenida |
| MCP / extensiones | Integración ya existente |
| Skills locales | Procedimiento ya documentado |
| Docs oficiales | SDK o cliente del proveedor |

### 3. Evaluar candidatos
| Señal | Veredicto |
|---|---|
| Coincidencia exacta, mantenido, licencia permisiva | Adoptar |
| Coincidencia parcial, falta una pieza | Extender (wrapper fino) |
| Varios débiles | Componer |
| Nada adecuado | Construir y documentar qué se buscó |

### 4. Ejecutar
- Adoptar: instalar y usar.
- Extender: instalar + adaptador mínimo.
- Componer: unir 2–3 piezas.
- Construir: escribir desde cero y citar la búsqueda.

## Pitfalls

- Buscar solo un registro y olvidar GitHub.
- Sobrebuscar: una tanda acotada por hipótesis, deduplicar y decidir.
- Adoptar sin revisar mantenimiento (2+ años dormido = riesgo).
- Construir sin buscar: la decisión más cara.

## Reglas

- Si aparece un identificador más fuerte (nombre de paquete, endpoint, modelo),
  pivotar con ese identificador en vez de repetir búsquedas parecidas.
- Documentar qué se buscó para no repetirlo en el futuro.
