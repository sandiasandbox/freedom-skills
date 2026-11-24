---
name: service-recon
description: "Evidence-backed inventory of an authorized public service."
version: 1.0.0
author: Freedom Skills
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [recon, service, endpoint, inventory, evidence]
    related_skills: [blocked-page-recovery, scrapling-web-scraping]
---

# Service Recon — inventario de servicios

Recon de un servicio público, endpoint o host, dentro del alcance que defina
el operador. El objetivo no es "atacar" sino producir un inventario verificable.

## When to Use

- Inventariar un servicio, endpoint o host.
- Auditar qué expone un servicio (playlists, APIs, metadatos, superficies).
- Producir un inventario con evidencia para una evaluación acotada.
- Identificar puntos de entrada públicos antes de decidir qué probar.

## Reglas de método

- Confirmar el alcance antes de probar: hosts, presupuesto y sesiones.
- Empezar por la URL dada y metadatos públicos; no ampliar a infraestructura de
  terceros salvo que el alcance lo incluya.
- Sondas acotadas y de bajo impacto: tandas pequeñas, timeouts, backoff.
- Validar cuerpos, no solo status codes. Registrar headers, content-type,
  marcadores, bytes y timestamps.
- Separar hechos confirmados, inferencias e hipótesis no probadas.
- Entregar artefactos: inventario normalizado, reporte derivado, script
  reproducible y un resumen.

## Workflow

1. **Alcance y fingerprint**: normalizar la URL base; una petición al root y al
   recurso indicado. Capturar status, headers, título/marcadores, redirects,
   CORS, tamaño.
2. **Superficies de índice públicas**: fetch del índice indicado; parsear
   entradas a nombre, URL, grupo, protocolo, identificador. Preservar el crudo.
3. **Validación acotada**: ventana de bytes y timeout fijo por endpoint;
   distinguir alcanzabilidad, disponibilidad de datos y decodificación.
4. **Enumeración (si está en alcance)**: derivar el rango del índice público y
   probar un rango acotado; comparar con los IDs listados en código; reportar
   rango probado y conteo.
5. **Metadatos y superficies relacionadas**: muestras representativas; solo
   superficies públicas de bajo riesgo.
6. **Reporte**: JSON con observaciones y Markdown con identidad, superficies,
   inventario, salud, metadatos, límites de alcance y confianza.

## Evidencia

- Cada dato con `source`, `observed_at`, `evidence_id`.
- Clasificar "confirmado" / "hipótesis" / "no verificado".
- No inferir propiedad de un servicio por co-locación de IP.
