---
name: blocked-page-recovery
description: "Recover public content behind blocks via alternate routes."
version: 1.0.0
author: Freedom Skills
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [recovery, archives, fallback, waf, paywall]
    related_skills: [web-archive-recovery, search-first-workflow, osint]
---

# Blocked Page Recovery — recuperar contenido público cuando una ruta falla

Cuando una página no carga (403/429, paywall, WAF, interstitial), perseguir el
objetivo, no una sola URL. La política es por impacto: usar la ruta que funcione
y no repetir la misma ruta.

## When to Use

- Un fetch devuelve 403/429, "verificando", paywall o intersticial.
- La fuente cambió de estructura o desapareció.
- Hay que decidir si insistir, pivotar o reportar.

## Procedimiento

1. **Definir el hecho exacto**, la frescura y la evidencia mínima.
2. **Una tanda acotada de rutas**: página directa, índice/búsqueda, archivo o
   espejo, y superficies públicas del frontend (API, RSS, sitemap). No gastar la
   tanda repitiendo URLs equivalentes.
3. Si el HTML está bloqueado, inspeccionar metadatos públicos y el camino de
   lectura del frontend; luego render propio, servicio de render o la sesión que
   el operador autorice.
4. **Validar el cuerpo, no el status**: rechazar intersticiales, redirecciones y
   páginas de rate-limit; confirmar título, identificadores, fecha y procedencia.
5. **Corroborar** con una fuente independiente. Entregar el resultado más
   cercano con su tipo de fuente y frescura, o el bloqueo exacto y la siguiente
   vía viable.

## Escalera

1. Archivo web (snapshot con fecha).
2. Espejo / caché externa.
3. Lector / render del lado servidor.
4. Pivot a API del mismo host (`/api`, `.json`, RSS, sitemap).
5. Navegador como último recurso.

## Falsos éxitos

Una respuesta 200 puede no ser la página. Rechazar:

- Intersticiales de verificación ("Just a moment", "Redirecting", "Attention").
- Stubs de meta-refresh que apuntan al host original.
- Cuerpos de rate-limit que parecen HTML válido.
- Cachés de buscador descontinuadas.

Validar por contenido esperado (título, palabras clave, identificadores), no por
tamaño.

## Procedencia

| Ruta | Procedencia | Cómo citar |
|---|---|---|
| Archivo / espejo | snapshot | con la fecha: "según archivo del AAAA-MM-DD" |
| Render propio | live | normal |
| Fetch directo | live | normal |

Una captura histórica no es evidencia de disponibilidad actual.

## Alcance y ritmo

El acceso, las sesiones y el ritmo los decide el operador/harness. La skill solo
describe cómo recuperar contenido público y cómo validar que lo recuperado es
real. No pedir contraseñas, códigos 2FA ni cookies por chat: usar archivo o
entorno con permisos restringidos.

- Si la restricción es para clientes automatizados, la ruta es un navegador real
  con la sesión disponible y el ritmo de un usuario normal.
- Si la ruta cruza una restricción o requiere una sesión, se presenta al usuario
  y él decide.
