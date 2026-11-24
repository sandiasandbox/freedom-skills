---
name: public-records
description: "Research people or companies from open public records."
version: 1.0.0
author: Freedom Skills
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [public-records, people-search, company, verification]
    related_skills: [osint, research, credential-verification]
---

# Public Records — investigación de personas y empresas

Metodología para vincular identidad ↔ domicilio ↔ empresa ↔ activos usando
registros públicos, sin depender de un proveedor concreto.

## When to Use

- Verificar identidad o domicilio declarado.
- Enriquecer un perfil con datos públicos (empresa, rubro, dirección).
- Contrastar fuentes que discrepan.

## Principio

Fast-first y multi-fuente: primero cache y endpoints públicos rápidos; el
navegador headless es el último recurso, no el primero.

## Flujo

1. **Validar la entrada** (formato del identificador) antes de consultar.
2. **Definir el dato exacto** y la frescura aceptable.
3. **Proponer 2+ fuentes** independientes.
4. **Consultar en tandas**; ante 429/403, backoff y cambio de vía.
5. **Cruzar**: si dos fuentes discrepan, reportar la discrepancia; no elegir
   una por intuición.
6. **Registrar** `source`, `observed_at`, `evidence_id` por campo.

## Evidencia

- Campos enmascarados por la fuente se conservan tal cual. Nunca completar los
  dígitos faltantes.
- Distinguir "dato de fuente" de "hecho confirmado por dos fuentes".
- No convertir una dirección de fuente en domicilio actual confirmado.

## Datos personales

- No publicar datos reales en issues, tests o logs.
- Retención mínima: el dato vive en el expediente del encargo; al cerrar, limpiar.

## Reglas

- No inventar identidad, domicilio ni vínculos.
- Fuentes, sesiones y alcance: los define el operador/harness.
