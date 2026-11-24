---
name: maps
description: "Geocode, POIs, routes and timezones via open services."
version: 1.0.0
author: Freedom Skills
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [maps, geocoding, routing, geospatial, timezone]
    related_skills: [research, service-recon]
---

# Maps — geolocalización y rutas con servicios abiertos

Geocodificación, puntos de interés, rutas y zonas horarias usando servicios
abiertos (OpenStreetMap/Nominatim/OSRM u otros equivalentes).

## When to Use

- Convertir dirección ↔ coordenadas.
- Calcular distancia/tiempo entre puntos.
- Obtener zona horaria o límites administrativos.
- Auditar la ubicación de un inmueble o local.

## Flujo

1. **Geocodificar** con un proveedor abierto; guardar lat/lon y precisión.
2. **Validar** la coincidencia (no aceptar el primer resultado si es ambiguo).
3. **Rutear** con un motor abierto; registrar perfil (auto/peatón) y hora.
4. **Zona horaria** con una base de datos de zonas.
5. **Registrar** proveedor, fecha y parámetros.

## Reglas

- Mantener la atribución del servicio; el ritmo lo fija el operador.
- No presentar una estimación de ruta como tiempo real de tráfico.
- Convertir unidades en código, no mentalmente.
- Si un servicio falla, cambiar de proveedor; no inventar coordenadas.
