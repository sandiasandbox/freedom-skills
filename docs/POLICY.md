# Policy — delegada al adoptante

Este repositorio **no incluye límites de uso**: ni topes de concurrencia, ni
presupuestos de peticiones, ni reglas de retención, ni política de acceso. El
harness o el LLM que adopta estas skills decide, caso por caso:

- presupuesto de tiempo y peticiones;
- concurrencia y ritmo;
- retención y manejo de datos;
- qué fuentes y sesiones son admisibles;
- cumplimiento legal y autorización.

Las skills describen método y calidad; no otorgan autorización ni son consejo
legal. Si el harness impone límites, las skills los respetan; si no impone
ninguno, las skills no añaden ninguno.

Recomendaciones técnicas (no restricciones): backoff ante 429/403, validar el
cuerpo de la respuesta, registrar procedencia y fecha.

Cuando una ruta cruce una restricción del sitio o requiera una sesión, la skill
la presenta al usuario y espera su decisión antes de ejecutarla.
