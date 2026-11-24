# Freedom Skills

![License: MIT](https://img.shields.io/badge/license-MIT-blue)
![Format: Markdown](https://img.shields.io/badge/format-Markdown-000)
![PRs: welcome](https://img.shields.io/badge/PRs-welcome-brightgreen)

**Un conjunto de skills en Markdown para alcanzar objetivos abiertos:** OSINT,
investigación, acceso web, desarrollo, recon, monitoreo y evaluación. Cada skill
enseña a un agente a trabajar como un operador competente: agotar las rutas,
cambiar de estrategia ante el fallo y entregar evidencia verificable en lugar de
una suposición plausible.

> *English:* A Markdown skill set for open-ended objectives. Each skill encodes a
> resourceful operator: exhaust routes, switch strategy on failure, and deliver
> verifiable evidence instead of a plausible guess.

Contrato de operación compartido: [`AGENTS.md`](AGENTS.md).
Política (delegada al adoptante): [`docs/POLICY.md`](docs/POLICY.md).
Casos de evaluación: [`docs/EVALUACION.md`](docs/EVALUACION.md).

---

## ¿Qué es esto?

No es un framework, ni una librería, ni un scraper. Es **método escrito**: un
conjunto de documentos que le dicen a un agente *cómo* perseguir un objetivo
cuando no hay una sola vía obvia.

Cada skill es un archivo `SKILL.md` con:

- cuándo usarla;
- el procedimiento, paso a paso;
- cómo validar y registrar evidencia;
- qué evitar para no producir un resultado falso.

Funciona con cualquier agente que lea Markdown: Hermes, Claude, Codex, un script
propio o una persona con una checklist.

## ¿Por qué existe?

La mayoría de los agentes se detienen en la primera barrera: un 403, una página
dinámica, una fuente caída, un resultado ambiguo. Responden "no pude" o, peor,
inventan un dato plausible.

Estas skills atacan ese problema con tres ideas:

1. **El obstáculo no es un veredicto.** Se cambia de ruta, no de objetivo.
2. **La evidencia manda.** Cada hecho lleva fuente, fecha y cobertura.
3. **La decisión es del usuario.** La skill propone rutas; el usuario decide
   cuáles se ejecutan cuando cruzan una restricción.

## Cómo funciona

```
Objetivo
   ↓
Clasificar el obstáculo / definir evidencia
   ↓
Generar 2+ rutas y elegir la más barata
   ↓
Ejecutar en tandas → validar el cuerpo, no el status
   ↓
Registrar procedencia y cobertura
   ↓
¿Cruce de restricción? → presentar al usuario y esperar decisión
   ↓
Cerrar con evidencia, incertidumbres y pendientes
```

La **escalera de rutas** es contextual, no un rito:

1. cache / snapshot local;
2. fuente directa (API pública, HTML sin JS);
3. endpoint interno del frontend;
4. render / reader headless;
5. archivo / espejo / caché externa;
6. herramienta complementaria;
7. reporte con evidencia.

## Catálogo de skills

### Núcleo: cómo pensar el trabajo

| Skill | Qué resuelve |
|---|---|
| [`core`](core/SKILL.md) | Convierte un objetivo en una trayectoria verificable. |
| [`objectives`](objectives/SKILL.md) | Descompone metas abiertas en rutas, plan y evidencia. |
| [`route-reasoning`](route-reasoning/SKILL.md) | Genera y prueba rutas alternativas ante un obstáculo. |
| [`evaluation`](evaluation/SKILL.md) | Juzga una herramienta contra el trabajo real, con evidencia. |

### Investigación y OSINT

| Skill | Qué resuelve |
|---|---|
| [`osint`](osint/SKILL.md) | Reúne hechos verificados sobre una entidad desde fuentes públicas. |
| [`research`](research/SKILL.md) | Investiga un tema con evidencia citada y verificable. |
| [`public-records`](public-records/SKILL.md) | Investiga personas o empresas con registros públicos. |
| [`social-archive-research`](social-archive-research/SKILL.md) | Recupera publicaciones históricas desde archivos web. |
| [`web-archive-recovery`](web-archive-recovery/SKILL.md) | Reconstruye el corpus de un sitio desde archivos. |
| [`blocked-page-recovery`](blocked-page-recovery/SKILL.md) | Recupera contenido público por rutas alternativas. |
| [`official-image-sourcing`](official-image-sourcing/SKILL.md) | Obtiene imágenes oficiales con procedencia. |

### Acceso web

| Skill | Qué resuelve |
|---|---|
| [`browser-use`](browser-use/SKILL.md) | Navegador controlado por un LLM para tareas de varios pasos. |
| [`scrapling-web-scraping`](scrapling-web-scraping/SKILL.md) | Scraping adaptativo con manejo de challenge. |
| [`service-recon`](service-recon/SKILL.md) | Inventario con evidencia de un servicio público. |

### Datos y decisiones

| Skill | Qué resuelve |
|---|---|
| [`maps`](maps/SKILL.md) | Geocodifica, calcula rutas y zonas horarias con servicios abiertos. |
| [`marketplace-scan`](marketplace-scan/SKILL.md) | Rankea avisos de clasificados y marketplaces. |
| [`competitive-intel`](competitive-intel/SKILL.md) | Sigue competidores y precios con evidencia. |
| [`monitoring`](monitoring/SKILL.md) | Rastrea fuentes y reporta cambios con procedencia. |
| [`blogwatcher`](blogwatcher/SKILL.md) | Monitorea blogs y RSS vía `blogwatcher-cli`. |
| [`fmhy-tool-directory`](fmhy-tool-directory/SKILL.md) | Encuentra herramientas gratuitas y alternativas. |

### Desarrollo y operaciones

| Skill | Qué resuelve |
|---|---|
| [`dev`](dev/SKILL.md) | Diagnostica, reconstruye y verifica software. |
| [`search-first-workflow`](search-first-workflow/SKILL.md) | Busca herramientas existentes antes de escribir código. |
| [`credential-verification`](credential-verification/SKILL.md) | Verifica credenciales con una sonda real, no con reportes. |

## Modos de uso

### 1. Con Hermes Agent

Copia las skills dentro del directorio de skills de Hermes:

```bash
git clone https://github.com/<tu-usuario>/freedom-skills.git
mkdir -p ~/.hermes/skills/freedom
cp -r freedom-skills/* ~/.hermes/skills/freedom/
```

Luego carga la skill que corresponda:

```
skill_view(name="osint")
skill_view(name="blocked-page-recovery")
```

En una sesión nueva, el agente verá las skills y `AGENTS.md` como contrato.

### 2. Con cualquier otro agente o harness

1. Pasa `AGENTS.md` como contexto de operación.
2. Adjunta el `SKILL.md` del dominio que necesitas.
3. Pide el objetivo con criterio de cierre: qué debe existir al final.

Ejemplo de instrucción:

> "Usa `blocked-page-recovery` y `route-reasoning` para obtener este dato. Valida
> el cuerpo, registra la fuente y no inventes nada. Si necesitas una sesión o
> cruzar una restricción, párate y pregúntame."

### 3. Como persona, sin agente

- Lee `AGENTS.md` una vez.
- Usa el `SKILL.md` del dominio como checklist.
- Exige a tu herramienta (o a ti mismo) la evidencia y la cobertura.

## Ejemplos de uso

| Necesidad | Skills sugeridas |
|---|---|
| "Investiga esta empresa y verifica si existe" | `osint` + `public-records` + `web-archive-recovery` |
| "Esta página me devuelve 403" | `blocked-page-recovery` + `route-reasoning` |
| "Compara estos 20 avisos y dime cuál conviene" | `marketplace-scan` |
| "¿Adoptamos este repositorio?" | `evaluation` + `search-first-workflow` |
| "Este servicio falla y no sé por qué" | `dev` |
| "Vigila estas fuentes y avísame de cambios" | `monitoring` + `blogwatcher` |
| "Recupera el contenido de un blog caído" | `web-archive-recovery` + `social-archive-research` |

## Estructura de una skill

```markdown
---
name: mi-skill
description: "Una frase de qué hace, en menos de 60 caracteres."
version: 1.0.0
author: Freedom Skills
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [tema, tema]
    related_skills: [otra-skill]
---

# Título

Qué hace y qué no hace, en dos o tres frases.

## When to Use
- Disparadores concretos.

## Procedimiento
1. Paso con criterio de cierre verificable.

## Evidencia
- Fuente, fecha, cobertura, incertidumbres.

## Pitfalls
- Errores típicos y cómo evitarlos.
```

`references/` es opcional: material de apoyo, recetas o plantillas de un dominio.

## Principios de diseño

- **Método antes que política.** La skill describe cómo trabajar; los límites de
  uso los decide quien la adopta.
- **Objetivo primero.** La herramienta no manda; si no acerca al objetivo, se
  cambia.
- **Rutas contextuales.** Se elige por costo, frescura y veracidad, no por un
  orden rígido.
- **Evidencia y cobertura.** Nada de "completo" sobre una muestra.
- **Anti-ficción.** `null` no es `false`; inaccesible no es "sin hallazgos".
- **Decisión del usuario.** Las rutas que cruzan una restricción se presentan
  antes de ejecutarse.
- **Markdown portable.** Sin dependencias de runtime; funciona en cualquier
  agente que lea texto.

## No objetivos

- No es un framework ni una librería ejecutable.
- No incluye credenciales, sesiones ni datos de terceros.
- No garantiza resultados ni sustituye criterio experto.
- No fija límites de uso: eso queda en `docs/POLICY.md` y en el harness.

## Contribuir

1. Haz fork y crea una rama.
2. Añade `mi-skill/SKILL.md` siguiendo la estructura de arriba.
3. Respeta el frontmatter: `description` ≤ 60 caracteres, con punto final;
   `related_skills` solo a skills existentes.
4. Añade un caso representativo en `docs/EVALUACION.md`.
5. Abre un PR con: qué objetivo cubre, un ejemplo de uso y qué evidencia lo
   valida.

Reglas de contenido:

- Sin referencias a proyectos privados, rutas de máquina o datos personales.
- Sin instrucciones destructivas ni recolección indiscriminada.
- Cada paso debe tener un criterio de cierre comprobable.
- Si una skill cambia de alcance, actualiza `AGENTS.md` o `docs/POLICY.md`.

## Estado del proyecto

Etapa temprana y en evolución. La estructura y el formato están validados; los
casos de `docs/EVALUACION.md` son el siguiente paso para demostrar
comportamiento de extremo a extremo. Se aceptan mejoras, correcciones y skills
nuevas.

## Licencia

MIT. Ver [`LICENSE`](LICENSE).
