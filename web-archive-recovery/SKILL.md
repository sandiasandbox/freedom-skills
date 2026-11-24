---
name: web-archive-recovery
description: "Rebuild a site corpus from web archives."
version: 1.0.0
author: Freedom Skills
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [archive, wayback, commoncrawl, recovery, corpus]
    related_skills: [social-archive-research, blocked-page-recovery, research]
---

# Web Archive Recovery — reconstruir un corpus desde archivos web

Recuperar el contenido de un sitio caído o bloqueado usando archivos web,
feeds y CommonCrawl, con control de ritmo.

## When to Use

- Reconstruir los posts de un blog o sitio que ya no existe.
- Recuperar páginas que la web viva bloquea.
- Estimar cobertura de un corpus histórico.

## Flujo

1. **Índice de capturas** (CDX o equivalente): listar URLs y timestamps.
2. **Feeds primero** (RSS/Atom): suelen traer el texto completo y varias fechas.
3. **Listados y paginación**: descubrir slugs que no tienen captura propia;
   estimar el total desde la paginación.
4. **CommonCrawl** para periodos sin captura; validar con checksum/offset.
5. **Extraer** con un parser robusto; validar que el cuerpo sea el artículo y
   no un comentario, un widget o una página de error.

## Ritmo

- Los archivos toleran poco: una cola serial con pausa y backoff.
- No paralelizar el índice; escribir cada resultado a disco para reanudar.
- Marcar un crawl como hecho solo con una respuesta válida, no por reintentos.

## Salida

- `posts.jsonl` con texto, imágenes y enlaces; metadatos por registro.
- `COVERAGE.md` generado por código: total estimado, recuperado, faltantes.

## Reglas

- Validar el cuerpo, no el status.
- No presentar una captura como contenido actual.
- No inventar slugs ni texto faltante.
