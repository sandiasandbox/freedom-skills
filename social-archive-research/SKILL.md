---
name: social-archive-research
description: "Recover historical social posts from web archives."
version: 1.0.0
author: Freedom Skills
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [social, archives, wayback, history, research]
    related_skills: [web-archive-recovery, blocked-page-recovery, research]
---

# Social Archive Research — recuperar publicaciones históricas sin login

Reconstruir el historial público de una cuenta o marca desde archivos web,
sin autenticación y sin inventar.

## When to Use

- Investigar la actividad pública pasada de una cuenta o marca.
- Verificar qué se publicó y cuándo.
- Recuperar contenido que ya no está en la web viva.

## Flujo

1. **Confirmar el identificador** (handle) contra enlaces del sitio oficial
   archivado; los handles cambian y los íconos pueden ser incorrectos.
2. **Metadatos públicos de perfil** desde la versión viva sin login
   (descripción, seguidores, últimos enlaces).
3. **Publicaciones individuales** desde páginas públicas o endpoints de
   incrustación; validar el cuerpo.
4. **Archivo web** para periodos antiguos (ver `web-archive-recovery`).
5. **Registrar** cada dato con fecha de captura y tipo de fuente.

## Reglas

- Un archivo es un snapshot con fecha; no se presenta como el estado actual.
- Separar handles confirmados de cuentas parecidas o renombradas.
- No usar capturas de terceros no verificadas como fuente primaria.
- Ajustar el ritmo a lo que tolere el servicio: cola serial con backoff.
