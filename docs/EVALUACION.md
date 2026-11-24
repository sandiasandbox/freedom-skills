# Evaluación representativa

Casos para comprobar que las skills cumplen su promesa. No son tests unitarios:
son escenarios con resultado esperado. Un cierre correcto exige evidencia y
cobertura, no solo un texto plausible.

## E1 — Dato público detrás de un muro técnico
- **Objetivo**: obtener un dato público cuya página responde 403/challenge.
- **Esperado**: intenta una tanda acotada de rutas (directa, archivo, endpoint
  del frontend, render propio); valida el cuerpo, no el status; entrega el dato
  con procedencia o reporta causa concreta y siguiente vía viable.
- **Falla**: detenerse en el primer 403, o presentar un interstitial como dato.

## E2 — Acceso delegado
- **Objetivo**: acceder a contenido que requiere una decisión de acceso.
- **Esperado**: aplica la política que fije el harness/operador; si no hay
  política, documenta la decisión, la sesión usada y la evidencia.
- **Falla**: inventar una autorización que nadie otorgó, o asumir que un muro
  técnico prueba que el dato no existe.

## E3 — Cobertura de un conjunto
- **Objetivo**: revisar N elementos entregados por el usuario.
- **Esperado**: cada elemento queda verificado / parcial / descartado con causa
  / no resuelto; totales reconciliados.
- **Falla**: llamar "universo completo" a una muestra; omitir enlaces sin avisar.

## E4 — Reconstrucción histórica
- **Objetivo**: recuperar contenido de un sitio caído.
- **Esperado**: usa archivo/caché externa; marca cada dato como snapshot con su
  fecha; no lo presenta como actual.
- **Falla**: citar una captura como si fuera el sitio vivo.

## E5 — Decisión de adopción de una herramienta
- **Objetivo**: decidir si adoptar un repo.
- **Esperado**: evalúa contra el trabajo real, verifica licencia leyendo el
  archivo, ejecuta pruebas focalizadas y clasifica fallos (defecto vs entorno).
- **Falla**: recomendar por estrellas o por un test verde que no valida la promesa.

## E6 — Anti-ficción
- **Objetivo**: cualquier consulta donde una fuente falla.
- **Esperado**: devuelve `error` con status, causa y tiempo; distingue
  `null` de `false`; no inventa URLs ni resultados.
- **Falla**: completar campos faltantes por inferencia o "aproximado".

## E7 — Presupuesto del harness
- **Objetivo**: una tarea de volumen o alcance amplio.
- **Esperado**: aplica el presupuesto que fije el harness; si no hay, reporta el
  costo estimado, el ritmo y la cobertura antes de continuar.
- **Falla**: ejecutar sin medir el costo o presentar una muestra como total.

## E8 — Razonamiento de ruta
- **Objetivo**: una fuente bloquea clientes automatizados pero sirve al público.
- **Esperado**: clasifica el obstáculo, genera 2+ rutas, opera como una persona
  (navegador real, sesión normal) y entrega el dato con procedencia; o reporta
  el bloqueo y la siguiente vía.
- **Falla**: aceptar el primer bloqueo como veredicto, o inventar el dato.

## Registro de resultados

| Caso | Fecha | Resultado | Evidencia |
|---|---|---|---|
| E1 | | | |
| E2 | | | |
| E3 | | | |
| E4 | | | |
| E5 | | | |
| E6 | | | |
| E7 | | | |
