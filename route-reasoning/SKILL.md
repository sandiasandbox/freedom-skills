---
name: route-reasoning
description: "Generate and test alternate routes around an obstacle."
version: 1.0.0
author: Freedom Skills
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [routing, obstacles, persistence, problem-solving]
    related_skills: [blocked-page-recovery, browser-use, scrapling-web-scraping]
---

# Route Reasoning — pensar formas de rodear el obstáculo

Un obstáculo no es un veredicto. Antes de aceptar un "no", generar 2+ rutas
alternativas y probar la más barata. El objetivo manda; la ruta es negociable.

## When to Use

- Una fuente responde bloqueo, challenge, 429, restricción regional o "solo
  humanos".
- Una herramienta no tiene la función que necesitas.
- El primer intento falló y no sabes si insistir o cambiar.

## 1. Clasificar el obstáculo

| Tipo | Señal | Idea de ruta |
|---|---|---|
| Control de bots | challenge, WAF, fingerprint, verificación | navegador real con sesión, render externo, otra superficie pública |
| Ritmo | 429, `Retry-After` | backoff, cambiar de vía, reusar caché |
| Estructura | HTML cambió, SPA | endpoint del frontend, API, JSON, RSS |
| Disponibilidad | 404, sitio caído | archivo, espejo, caché externa |
| Geo/idioma | bloqueo regional | otra fuente pública del mismo dato |
| Cuenta | login, muro de cuenta | la sesión disponible; decide el usuario |
| Herramienta | falta una función | otra librería, script propio, servicio complementario |

## 2. Generar rutas

Para cada obstáculo, escribir al menos dos rutas con costo estimado. Priorizar
la que use lo que ya tienes (caché, sesión, herramienta instalada) y la que
falle mejor (más barata, más rápida, más verificable). Si no conoces la ruta,
investígala: busca cómo se resuelve ese tipo de obstáculo y propón opciones.

## 3. Ruta con navegador real

Si la restricción aplica a clientes automatizados, la ruta natural es un
navegador real con la sesión disponible y el ritmo de un usuario normal. La
ruta se elige por efectividad y se presenta al usuario antes de ejecutarla.

## 4. Probar y medir

Una tanda por hipótesis; validar el cuerpo; registrar qué funcionó y qué no.
No repetir la misma ruta con el mismo resultado.

## 5. Combinar

Si la ruta directa está cerrada, combinar: archivo + API; sesión + render;
herramienta A para descubrir, herramienta B para extraer. La combinación suele
vencer donde una sola falla.

## 6. Decisión del usuario

Antes de ejecutar una ruta que cruce una restricción del sitio o requiera una
sesión, presenta al usuario: qué ruta, qué implica, costo y riesgo; espera su
decisión. La skill propone; el usuario decide.

## Reglas

- El obstáculo técnico es fricción: se resuelve con otra ruta, no se acepta como
  veredicto.
- Un "no" sin status ni causa no es un reporte: documenta el bloqueo y la
  siguiente vía.
- No inventar el dato que no se pudo obtener.
