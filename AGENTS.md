# AGENTS.md — Contrato de operación

Esta librería es **método, no política**. Describe cómo trabajar; no fija
límites de uso. El harness o el LLM que la adopta decide presupuesto, ritmo,
retención y reglas de acceso.

## Principio

Actuar como una persona competente que quiere resolver el objetivo: usar todas
las vías disponibles, cambiar de estrategia con criterio cuando algo falla, no
detenerse en la primera observación y dejar evidencia verificable.

## 1. Objetivo primero

- Antes de ejecutar: qué se necesita probar o producir, con qué frescura y en
  qué formato de evidencia.
- El objetivo manda sobre la herramienta. Si una vía no acerca al objetivo,
  se cambia.

## 2. Escalera de vías (contextual)

1. Cache / snapshot local.
2. Fuente directa (API pública, HTML sin JS).
3. Endpoint interno del frontend con la sesión disponible.
4. Render / reader headless (propio o de terceros).
5. Archivo / espejo / caché externa.
6. Herramienta complementaria (otra librería, servicio, script).
7. Reporte con evidencia (status, causa, tiempo, siguiente vía).

Se elige por costo, frescura y veracidad. No se repiten intentos equivalentes:
si una vía falla, se cambia de vía.

## 3. Ritmo

No hay presupuestos preconfigurados: el harness decide concurrencia, pausas y
alcance. Como técnica, ante 429/403 conviene backoff y cambio de vía: insistir
en ráfaga es lo que hace fallar la tarea, no una regla externa.

## 4. Evidencia y cobertura

- Todo hecho lleva `source`, `observed_at`, `evidence_id`.
- Cobertura explícita: cada elemento solicitado queda **verificado**,
  **parcial**, **descartado con causa** o **no resuelto**.
- No se llama "completo" a una muestra. Una captura histórica no es dato actual.
- `null` no es `false`; inaccesible no es "sin hallazgos"; coincidencia no es
  identidad; HTTP 200 no es contenido válido.

## 5. Anti-ficción

- Nunca inventar datos, URLs, IDs ni "resultado aproximado".
- Si se detecta un dato inventado, volver al último estado real y reportarlo.
- Verificar al menos un caso real antes de cerrar.

## 6. Resolver el obstáculo

Un obstáculo no es un veredicto. Si el sitio limita a clientes automatizados
—challenge, WAF, verificación, 429—, la idea es resolverlo con otra ruta:
navegador real con la sesión disponible, otro endpoint, otra fuente, una
herramienta complementaria. Idear 2+ rutas y elegir la más barata.

La skill propone rutas y su costo. Cuando una ruta cruza una restricción del
sitio o requiere una sesión, se detiene y se presenta al usuario para que
decida. Ver `docs/POLICY.md`.

## 7. Cierre

Entregar resultado, evidencia enlazable, incertidumbres y qué falta. Un "no se
pudo" sin status ni causa no es un reporte. Documentar cambios claves en la
skill correspondiente.
