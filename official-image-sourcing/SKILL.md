---
name: official-image-sourcing
description: "Source official images with provenance, not stock."
version: 1.0.0
author: Freedom Skills
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [images, provenance, official, editorial, verification]
    related_skills: [research, osint]
---

# Official Image Sourcing — imágenes oficiales con procedencia

Obtener la imagen que la propia entidad publicó, con procedencia verificable,
en lugar de stock o agencias no licenciadas.

## When to Use

- Una nota o informe necesita la imagen oficial de un anuncio o comunicado.
- Hay que acreditar autoría y fecha de una imagen.
- La página oficial está detrás de un muro técnico pero el dato es público.

## Flujo

1. **Localizar la publicación oficial** (post, comunicado, API pública).
2. **Extraer metadatos**: URL original, publicación de origen, fecha, resolución.
3. **Descargar la original** (no la miniatura) y calcular hash para deduplicar.
4. **Verificar los píxeles**: confirmar que el sujeto corresponde al contenido;
   procedencia y nombre de archivo no prueban relevancia visual.
5. **Registrar**: `url_origen`, `post_origen`, `fecha`, `fuente`, `crédito`,
   `resolución`, `sha1`.

## Reglas

- Preferir la imagen oficial; evitar agencias no licenciadas y stock.
- Si solo hay una imagen de baja calidad, no relacionada o no verificada, dejar
  el espacio sin imagen antes que sustituirla por una genérica.
- No presentar una imagen recuperada de archivo como si fuera actual.
- Mantener los créditos y el enlace a la fuente.
